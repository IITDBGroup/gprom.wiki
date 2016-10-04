# Game Provenance Support

## Datalog Language Support

The datalog parser is activated by changing the parser, analyzer, and translator plugins to `dl` using the following command line options.

```
 -Pparser dl -Panalyzer dl -Ptranslator dl
```

This will cause GProM to translate the input datalog program into relational algebra (and translate this into SQL). Use `-Pexecutor run` to run the SQL code or ` -Pexecutor sql` to just print the SQL code to `stdout`.

If the program asks for provenance (see below) then the  `-Pexecutor gp` option will cause GProM to output a dot script for the game provenance.

## Datalog Dialect

So far our parser and internal model supports non-recursive datalog with negation, the ability to specify an answer relation, and constructs that ask for game provenance. A datalog rule consists of a head (a relational atom) and a body (a list of relational and comparison atoms and is denoted as `head :- body .`. An relational atom is an identifier followed by a list of arguments in parenthesis. Arguments can be constants (string constants enclosed in `'` and numeric constants) or variables.

A few example datalog rules are shown below:

```
Q(X) :- R(X,Y), S(Y,Z).
Q(X) :- R(X,Y), X < 5, X < Y.
```

### Rule Safety

We require all rules to be safe:

* all variables in the head have to appear in a positive relational atom in the body
* all variables in a negative relational atom in the body have to occur in at least one positive relational atom in the body
* all variables used in a comparison atom have to occur in at least one positive relational atom in the body

### Expressions in the Rule Head

We allow function application, constants, and arithmetic expressions in the head of a rules. This works like projection in relational algebra. For example:

```
Q(X,3+ Y) :- R(X,Y).
```

### Datalog Programs

A datalog program consists of a number of rules and optionally an answer relation specification. In the translation to SQL this answer relation will be the one computed by the resulting SQL query. For example, in the following datalog program we will compute IDB relation `Q`

```
Q(X) :- R(X,Y).
Q2(X) :- Q(X).
ANS : Q.
```

**Currently we do not support recursive programs**

### Game Provenance Features

Our datalog dialect currently supports two types of provenance questions. Both ask for the game provenance rooted a particular IDB relational atom with constant values. `WHY(Q(C))` where `C` is a list of constants computes the move relation for the game provenance graph that explains why `Q(C)` is won, i.e., why `Q(C)` is in the result of the program. `WHYNOT(Q(C))` computes the move relation for the game provenance graph for why `Q(C)` is lost, i.e., why `Q(C)` is not in the result of the program. For example, the following computes why `a` is reachable in 3 hops from `a`:

```
Thop(X,Y) :- hop(X,A), hop(A,B), hop(B,Y).
WHY(Thop('a','a')).
```

### RPQ support

We support RPQ (Regular Path Queries) as a macro-like construct that is expanded into a set of datalog rules before analyzing and translating the program. Note that some RPQ language constructs will result in recursive queries that are currently not supported by GProM. For such queries you can request GProM to return the resulting datalog program.

The new construct is `RPQ(query,resultType,edgeRelation,resultRelation)`.

* `query` is an RPQ expression enclosed in single quotes `'a.b.c*'`
* `resultType` determines what kind of results are produced:
  * `RESULT` returns a relation with two attributes storing pairs of nodes that are connected via at least one path that matches the regular path expression
  * `PROV` returns a relation with five attributes that stores result nodes (first two attributes) paired with edges from the input graph that lie on paths between the result nodes that match the regular path expression
  * `SUBGRAPH` returns the subgraph induced by the regular path expression, i.e., the subgraph of the input graph limited to edges that lie on paths matched by the regular path expression.
* `edgeRelation` the relation with stores the input graph, i.e., labelled edges as tuples `(inNode,label,outNode)`
* `resultRelation` the storing the query results

for example to find all nodes that are reachable from node 'n1' with a path `a.b.`:

```
RPQ('a.b',RESULT,e,RP).
Q(Y) :- RP(X,Y), X = 'n1'.
```

## Translation of Datalog Into Relational Algebra

All rules that have the same IDB atom in the head are translated into a single algebra expression as follows:

* We first create an algebra expression for each such rule
* then we union all these algebra expressions and add a duplicate removal operator

A rule is translated into a join of all the translated goals of the rule where goal translations are joined based on reoccurance of variables. Then all comparison atoms are translated into a selection and the head is turned into a projection. Initially, all goals will be translated into table accesses (even for IDB relations).

In the first phase of the translation a single algebra expression is created for every IDB relation. In the second phase these individual expressions are connected by replacing table accesses for IDB relations with references to the algebra expressions that compute them. The result is an algebra graph which explicitly encode reuse.

For example consider the translation of the program shown below:

```
Q(X,Y) :- h(X,A), h(A,B), h(B,Y). 
h(X,Y) :- hop(X,Y). 
ANS : Q."
```

At first we create an expression for each of the two IDB relations (`Q` and `h`).

```
H(X,Y) :- HOP(X,Y).

DuplicateRemoval (x0 x1) 
  Projection [X Y ] (x0 x1)
    Projection [I O ] (X Y)
      TableAccess [HOP] (I O)
```

and

```
Q(X,Y) :- H(X,A),H(A,B),H(B,Y).

DuplicateRemoval  (x0 x1)
  Projection [X Y] (x0 x1) 
    Join [(B = B)] (X A A1 B B1 Y) 
      Join [(A = A)]  (X A A1 B) 
        Projection [A0 A1]  (X A)
          TableAccess [H]  (A0 A1) 
        Projection [A0 A1]  (A B)
          TableAccess [H]  (A0 A1) 
      Projection [A0 A1]  (B Y) 
        TableAccess [H]  (A0 A1)
```

In the second phase each `TableAccess [H]  (A0 A1)` is replaced with a reference to the translation of `H`. The resulting query (translated into a tree for presentation) is:

```
DuplicateRemoval [DUPREM] (x0 x1 ) [0x7fe69bf0a460]()
  Projection [X Y ] [PROJECTION] (x0 x1 ) [0x7fe69bf0be80](0x7fe69bf0a460 )
    Join [(B = B)] [JOIN] (X A A1 B B1 Y ) [0x7fe69bf0c350](0x7fe69bf0be80 )
      Join [(A = A)] [JOIN] (X A A1 B ) [0x7fe69bf0cce0](0x7fe69bf0c350 )
        Projection [x0 x1 ] [PROJECTION] (X A ) [0x7fe69bf0d410](0x7fe69bf0cce0 )
          DuplicateRemoval [DUPREM] (x0 x1 ) [0x7fe69bf0d8e0](0x7fe69bf0d410 0x7fe69bf0fd10 0x7fe69bf10c50 )
            Projection [X Y ] [PROJECTION] (x0 x1 ) [0x7fe69bf0ddb0](0x7fe69bf0d8e0 )
              Projection [I O ] [PROJECTION] (X Y ) [0x7fe69bf0e280](0x7fe69bf0ddb0 )
                TableAccess [HOP] [REL] (I O ) [0x7fe69bf0e750](0x7fe69bf0e280 )
        Projection [x0 x1 ] [PROJECTION] (A B ) [0x7fe69bf0fd10](0x7fe69bf0cce0 )
          DuplicateRemoval [DUPREM] (x0 x1 ) [0x7fe69bf0d8e0](0x7fe69bf0d410 0x7fe69bf0fd10 0x7fe69bf10c50 )
            Projection [X Y ] [PROJECTION] (x0 x1 ) [0x7fe69bf0ddb0](0x7fe69bf0d8e0 )
              Projection [I O ] [PROJECTION] (X Y ) [0x7fe69bf0e280](0x7fe69bf0ddb0 )
                TableAccess [HOP] [REL] (I O ) [0x7fe69bf0e750](0x7fe69bf0e280 )
      Projection [x0 x1 ] [PROJECTION] (B Y ) [0x7fe69bf10c50](0x7fe69bf0c350 )
        DuplicateRemoval [DUPREM] (x0 x1 ) [0x7fe69bf0d8e0](0x7fe69bf0d410 0x7fe69bf0fd10 0x7fe69bf10c50 )
          Projection [X Y ] [PROJECTION] (x0 x1 ) [0x7fe69bf0ddb0](0x7fe69bf0d8e0 )
            Projection [I O ] [PROJECTION] (X Y ) [0x7fe69bf0e280](0x7fe69bf0ddb0 )
              TableAccess [HOP] [REL] (I O ) [0x7fe69bf0e750](0x7fe69bf0e280 )
```






	
