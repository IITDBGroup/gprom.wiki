# Datalog Provenance #

GProM support the generation of provenance graphs that explain why a tuple exists in the result of a Datalog query respective why it is missing from the result. Explanations for running scripts and about Datalog are available at the page `lang_datalog` (https://github.com/IITDBGroup/gprom/wiki/lang_datalog). Some example programs with provenance requests (more in the `examples/datalogAndProvGraphs` directory), and the provenance graphs (more in the `examples/datalogAndProvGraphs/graphs`) are shown below over the example relation `Hop`.

## Example Relation Hop ##
| From | To |
|---|---|
| a | a |
| a | b |
| b | a |
| b | c |


## Examples for Why Provenance ##
+ `Why` there exists what `a` can reach indirectly, but not directly, over the relation `Hop`
  * [only2hop(X,Y) :- hop(X,A), hop(A,Y), not hop(X,Y). WHY(only2hop('a',Y)).](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_why_only2hop_a_Y.dl)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_why_only2hop_a_Y.jpg" width="350">
 

+ `Why` `c` can be reached within 3 hops from `a` over the relation `Hop`
  * [hop3(X,Y) :- hop(X,A), hop(A,B), hop(B,Y). WHY(hop3('a','c')) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_3hop_a_c.dl)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_3hop_a_c.jpg" width="340">


+ `Why` there exists what `a` is connected, but not to `c`
  * [XwithYnotZ(X,Y) :- hop(X,Y), not Q(X). Q(X) :- hop(X,'c'). WHY(XwithYnotZ('a',Y)) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_XwithYnotZ_a_Y.dl
)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_XwithYnotZ_a_Y.jpg" width="370">


## Examples for Why-Not Questions ##
+ `Why-not` `c` can be reachable from `a` indirectly over the relation `Hop`
  * [hop2(X,Y) :- hop(X,A), hop(A,Y). WHYNOT(hop2('c','a')).](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_whynot_2hop_c_a.dl)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_whynot_2hop_c_a.jpg" width="400">

+ `Why-not` `c` can be reachable from `a` within 3 hops over the relation `Hop`
  * [hop3(X,Y) :- hop(X,A), hop(A,B), hop(B,Y). WHYNOT(hop3('c','a')) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_whynot_3hop_c_a.dl)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_whynot_3hop_c_a.jpg" width="1000">

+ `Why-not` `c` can be connected to `a`, but not with `b`
  * [XwithYnotZ(X,Y) :- hop(X,Y), not Q(X). Q(X) :- hop(X,'a'). WHYNOT(XwithYnotZ('c','b')) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_whynot_XwithYnotZ_c_b.dl
)

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_whynot_XwithYnotZ_c_b.jpg" width="240">