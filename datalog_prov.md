# Datalog Provenance #

GProM support the generation of provenance graphs that explain why a tuple exists in the result of a Datalog query respective why it is missing from the result. Explanations for running scripts and about Datalog are available at the page `lang_datalog` (https://github.com/IITDBGroup/gprom/wiki/lang_datalog). Some example programs with provenance requests (more in the `examples/datalogAndProvGraphs` directory), and the provenance graphs (more in the `examples/datalogAndProvGraphs/graphs`) are shown below.

## Examples for Why Provenance ##
+ `Why` there exists what `a` can reach indirectly, but not directly, over the relation `HOP`
  * [only2hop(X,Y) :- hop(X,A), hop(A,Y), not hop(X,Y). WHY(only2hop('a',Y)).](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_why_only2hop_a_Y.dl)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_why_only2hop_a_Y.jpg" width="350">
 

+ `Why` `c` can be reached within 3 hops from `a` over the relation `HOP`
  * [hop3(X,Y) :- hop(X,A), hop(A,B), hop(B,Y). WHY(hop3('a','c')) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_3hop_a_c.dl)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_3hop_a_c.jpg" width="350">


+ `Why` Alex Benton is connected to Paul Erdoes via a path of length 3
  * [only3hop(X,Y) :- DBLP_1M(X,A), DBLP_1M(A,B), DBLP_1M(B,Y), not hop1(X), not hop2(X).](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_only3hop_AlexBenton_PaulErdoes.dl
)
  * [hop1(X) :- DBLP_1M(X,'Paul Erdoes).](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_only3hop_AlexBenton_PaulErdoes.dl
)
  * [hop2(X) :- DBLP_1M(X,A), DBLP_1M(A,'Paul Erdoes').](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_only3hop_AlexBenton_PaulErdoes.dl
)
  * [WHY(only3hop('Alex Benton','Paul Erdoes')) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_only3hop_AlexBenton_PaulErdoes.dl
)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_only3hop_AlexBenton_PaulErdoes.jpg" width="1000">


## Examples for Why-Not Questions ##
+ `Why-not` `c` can be reachable from `a` indirectly over the relation `HOP`
  * [hop2(X,Y) :- hop(X,A), hop(A,Y). WHYNOT(hop2('c','a')).](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_whynot_2hop_c_a.dl)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_whynot_2hop_c_a.jpg" width="400">

+ `Why-not` `c` can be reachable from `a` within 3 hops over the relation `HOP`
  * [hop3(X,Y) :- hop(X,A), hop(A,B), hop(B,Y). WHYNOT(hop3('c','a')) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_whynot_3hop_c_a.dl)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_whynot_3hop_c_a.jpg" width="1000">