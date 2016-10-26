# Datalog Provenance (Examples) #

GProM support the generation of provenance graphs that explain why a tuple exists in the result of a Datalog query respective why it is missing from the result. (Explanations for running scripts and about Datalog are available at the page `lang_datalog` https://github.com/IITDBGroup/gprom/wiki/lang_datalog). Several example programs, provenance requests (more in the `examples/datalogAndProvGraphs` directory), and the provenance graphs (more in the `examples/datalogAndProvGraphs/graphs` directory) are shown below.

## Examples for Why Provenance ##
+ `Why` there exists what `a` can reach indirectly, but not directly, over the relation `HOP`
<gallery>
File:ProvGame_why_only2hop_a_Y.jpg|thumbtime=21|Man in suit tie and hat at 21 seconds.
File:ProvGraph_why_only2hop_a_Y.jpg|thumbtime=0:23|Monoplane seen at 23 seconds.
</gallery>

{{multiple image
 | align = left

 | image1 = ProvGame_why_only2hop_a_Y.jpg
 | width1 = 143
 | alt1 = game-why(only2hop(a,Y))
 | link1 = https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_why_only2hop_a_Y.jpg
 | caption1 = Provenance Game

 | image2 = ProvGraph_why_only2hop_a_Y.jpg
 | width2 = 143
 | alt2 = graph-why(only2hop(a,Y))
 | link2 = https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_only2hop_a_Y.jpg
 | caption2  = Provenance Graph
}}



  * `Provenance Game` [[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_why_only2hop_a_Y.dl]]
[[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_why_only2hop_a_Y.jpg|alt=why(only2hop(a,Y))]]
  * `Provenance Graph` https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_only2hop_a_Y.dl
[[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_only2hop_a_Y.jpg||alt=why(only2hop(a,Y))]]

+ `Why` `c` can be reached within 3 hops from `a` over the relation `HOP`
  * `Provenance Game` https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_why_3hop_a_c.dl
[[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_why_3hop_a_c.jpg|alt=why(3hop(a,c))]]
  * `Provenance Graph` https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_3hop_a_c.dl
  [[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_3hop_a_c.jpg|alt=why(3hop(a,c))]]


## Examples for Why-Not Questions ##
+ `Why-not` `c` can be reachable from `a` indirectly over the relation `HOP`
  * `Provenance Game` https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGame_whynot_2hop_c_a.dl
[[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGame_whynot_2hop_c_a.jpg|alt=whynot(2hop(c,a))]]

+ `Why-not` `c` can be reachable from `a` within 3 hops over the relation `HOP`
  * `Provenance Graph` https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_whynot_3hop_c_a.dl
[[https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_whynot_3hop_c_a.jpg|alt=whynot(3hop(c,a))]]
