# Datalog Provenance (Examples) #

GProM support the generation of provenance graphs that explain why a tuple exists in the result of a Datalog query respective why it is missing from the result. (Explanations for running scripts and about Datalog are available at the page `lang_datalog` https://github.com/IITDBGroup/gprom/wiki/lang_datalog). Several example programs, provenance requests (more in the `examples/datalogAndProvGraphs` directory), and the provenance graphs (more in the `examples/datalogAndProvGraphs/graphs` directory) are shown below.

+ `Example 1` why there exists what 'a' can reach indirectly, but not directly, over the relation `HOP`
  * `Provenance Game` [[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_why_only2hop_a_Y.dl|alt=why(only2hop(a,Y))]]
[[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_why_only2hop_a_Y.jpg|alt=why(only2hop(a,Y))]]
  * `Provenance Graph` https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_only2hop_a_Y.dl
  [[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_only2hop_a_Y.jpg||alt=why(only2hop(a,Y))]]

+ `Example 2` why `c` can be reached within 3 hops from `a` over the relation `HOP`
  * `Provenance Game` https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_why_3hop_a_c.dl
[[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_why_3hop_a_c.jpg|alt=why(3hop(a,c))]]
  * `Provenance Graph` https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_3hop_a_c.dl
  [[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_3hop_a_c.jpg|alt=why(3hop(a,c))]]


## Datalog Dialect ##

So far our parser and internal model supports non-recursive Datalog with negation, the ability to specify an answer relation, and constructs that ask for game provenance. A Datalog rule consists of a head (a relational atom) and a body (a list of relational and comparison atoms and is denoted as `head :- body .`. An relational atom is an identifier followed by a list of arguments in parenthesis. Arguments can be constants (string constants enclosed in `'` and numeric constants) or variables.

A few example Datalog rules are shown below:

```
Q(X) :- R(X,Y), S(Y,Z).
Q(X) :- R(X,Y), X < 5, X < Y.
```

### Rule Safety ###

We require all rules to be safe:

* all variables in the head have to appear in a positive relational atom in the body
* all variables in a negative relational atom in the body have to occur in at least one positive relational atom in the body
* all variables used in a comparison atom have to occur in at least one positive relational atom in the body

### Expressions in the Rule Head ###

We allow function application, constants, and arithmetic expressions in the head of a rules. This works like projection in relational algebra. For example:

```
Q(X,3+ Y) :- R(X,Y).
```

### Datalog Programs ###

A Datalog program consists of a number of rules and optionally an answer relation specification. In the translation to SQL this answer relation will be the one computed by the resulting SQL query. For example, in the following Datalog program we will compute IDB relation `Q`

```
Q(X) :- R(X,Y).
Q2(X) :- Q(X).
ANS : Q.
```

**Currently we do not support recursive programs**

### Provenance Features ###

Our Datalog dialect currently supports two types of provenance questions. Both ask for the game provenance rooted a particular IDB relational atom with constant values. `WHY(Q(C))` where `C` is a list of constants computes the move relation for the game provenance graph that explains why `Q(C)` is won, i.e., why `Q(C)` is in the result of the program. `WHYNOT(Q(C))` computes the move relation for the game provenance graph for why `Q(C)` is lost, i.e., why `Q(C)` is not in the result of the program. For example, the following computes why `a` is reachable in 3 hops from `a`:

```
3hop(X,Y) :- hop(X,A), hop(A,B), hop(B,Y).
WHY(3hop('a','a')).
```

### RPQ support ###

We support RPQ (Regular Path Queries) as a macro-like construct that is expanded into a set of Datalog rules before analyzing and translating the program. Note that some RPQ language constructs will result in recursive queries that are currently not supported by GProM. For such queries you can request GProM to return the resulting Datalog program.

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

