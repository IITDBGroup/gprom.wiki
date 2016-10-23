# Triggering Provenance Capture

Users can ask for the provenance of a query by using the new `PROVENANCE OF` construct. E.g.,

```sql
PROVENANCE OF (SELECT * FROM r);
```

Such an expression will be rewritten into a instrumented query that returns the provenance of the input query. The result of a query instrumented for provenance capture is the original query result paired with provenance.  Additional attributes are added to the result schema to store the provenance. For example, if `SELECT * FROM r` returns

```
 a | b | c 
---+---+---
 1 | 2 | 3
 1 | 3 | 4
 2 | 5 | 3
 2 | 1 | 7
 3 | 4 | 8
 3 | 5 | 9
```

then `PROVENANCE OF (SELECT * FROM r);` will return:

```
 a | b | c | prov_r_a         | prov_r_b         | prov_r_c 
---+---+---+------------------+------------------+------------------
 1 | 2 | 3 |                1 |                2 |                3
 1 | 3 | 4 |                1 |                3 |                4
 2 | 5 | 3 |                2 |                5 |                3
 2 | 1 | 7 |                2 |                1 |                7
 3 | 4 | 8 |                3 |                4 |                8
 3 | 5 | 9 |                3 |                5 |                9
```


A `PROVENANCE OF` request is treated as a query construct, e.g., it can be used as a subquery.

```sql
SELECT *
FROM 
    PROVENANCE OF (SELECT * FROM r) AS p
WHERE prov_r_a = 3;
```

# Provenance for Queries

## Compute Provenance of a Query Executed in the Past

Using the `AS OF` clause the user can request the provenance of a query as it would have been if the query would have been executed at some time in the past. `AS OF` can either be specified as a timestamp `TIMESTAMP '2013-12-01 08:00:00'` or using an SCN `SCN 12345`.

```sql
PROVENANCE AS OF TIMESTAMP '2013-12-01 08:00:00' OF (SELECT * FROM r);
```


## Types of Database Operations that are Supported for Provenance Tracking

The examples above all compute the provenance of queries. Our system also supports provenance computation for DML statements (`UPDATE`, `DELETE`, and `INSERT`) and transactions.

If the user asks for the provenance of an update, we first execute the update and then compute its provenance. For example:

```sql
PROVENANCE OF (UPDATE R SET a = a * 2 WHERE b = 5);
```

This statement will be executed by executing the update `UPDATE R SET a = a * 2 WHERE b = 5` and afterwards we will compute the provenance of the update operation. Per default this will be the provenance of the whole updated table. If the user only wants to see the provenance of updated tuples she has to use the `WITH ONLY UPDATED` option:

```sql
PROVENANCE WITH ONLY UPDATED OF (UPDATE R SET a = a * 2 WHERE b = 5);
```
There two ways to compute the provenance of a transaction. Either the user specifies the transaction as a sequence of SQL statements in the provenance clause or specifies the XID (transaction identifier) of a transaction that was executed at some point in the past. In both cases the user has to specify the provenance of which table modified by the transaction should be tracked. 

```sql
PROVENANCE OF TRANSACTION 12345;
```

or

```sql
PROVENANCE OF (UPDATE R SET a = a + 2 WHERE b = 5; DELETE FROM R WHERE b > 3;);
```

If no table is specified then such a statement computes the provenance of the table modified by the last statement in the transaction. If you want to compute the provenance of a different table modified by the transaction then you have to use the `WITH TABLE X` option:

```sql
PROVENANCE WITH TABLE S OF (UPDATE S SET c = 14; DELETE FROM R WHERE b < 5;);
```
The provenance computation for transactions also supports the `ONLY UPDATED` option.

## Provenance Computation Options

The user can select the provenance to by using the optional  `TYPE (provenancetype)` . The default is the standard perm provenance semantics ( **PI-CS** ). For example,

```sql
PROVENANCE TYPE COPY OF (SELECT * FROM r);
```



# Custom Provenance Attributes and Controlling Provenance Capture

We enable the user to choose how far to trace back provenance and to instruct our system to use certain attributes as provenance. 

By using the `BASERELATION` keyword after a `FROM` clause item within a provenance statement, the user instructs the system to not trace provenance into the subquery, but instead treat it as an input relation.

```sql
PROVENANCE OF (
    SELECT month, total
    FROM (SELECT month, creditc, SUM(amount) AS total
         FROM purchase p
         GROUP BY month, creditc) BASERELATION AS monthly
);
```

The query above


By using the `HAS PROVENANCE (attrList)` expression after a `FROM` clause item the user instructs the system to consider these attributes as the provenance of the from clause item

```sql
PROVENANCE OF (
    SELECT sum(a)
    FROM R HAS PROVENANCE (myProvAttr1, myProvAttr2)
    GROUP BY b
);
```

Similarly, if only certain attributes should be duplicated as provenance this can be specified by using `USE PROVENANCE (attrList)`:

```sql
PROVENANCE OF (
    SELECT sum(a)
    FROM R USE PROVENANCE (a)
    GROUP BY b 
);
```

The user can also ask the system to show provenance for intermediate results of a query.

```sql
PROVENANCE OF (
  SELECT count(*) AS highTotals
  FROM 
             (SELECT sum(amount) AS total
             FROM accounts
             GROUP BY user
             HAVING total > 10000) SHOW INTERMEDIATE PROVENANCE AS sub
);
```

In this example, the result we should the provenance of each tuple in the result would be paired with its provenance in the accounts table and with its provenance in the results of the subquery `sub`. Consider the following accounts table:

```
  usr   | amount 
--------+--------
 Peter  |   6000
 Peter  |   8000
 Peter  |     50
 Astrid |    100
 Astrid |    100
 Astrid |   9900
```

The result would be

```
 hightotals | prov_sub_total | prov_accounts_usr        | prov_accounts_amount 
------------+----------------+--------------------------+-----------------------------
          2 |          14050 | Peter                    |                        6000
          2 |          14050 | Peter                    |                        8000
          2 |          14050 | Peter                    |                          50
          2 |          10100 | Astrid                   |                         100
          2 |          10100 | Astrid                   |                         100
          2 |          10100 | Astrid                   |                        9900
```
