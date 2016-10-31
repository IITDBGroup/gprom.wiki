# Heuristic and Cost-based Optimization for Provenance in GProM

GProM supports **Heuristic** and **Cost-based** optimization for provenance computation. Heuristic optimization applies relational algebra equivalences technique to speed up provenance computations by rewriting a query into an equivalent one which with the expectation to have a lower cost. Cost-base optimization chooses between alternative options for instrumenting a query for provenance capture and controls the application of some of the algebraic equivalence rules we support.

+ `-heuristic_opt`   
Apply heuristic application of all relational algebra optimization rules. Default value: *FALSE*.

+ `-cbo`   
Apply cost-based optimization. Default value: *FALSE*.

## Heuristic Optimization

+ `-optimization.*optimization_option*`  
Activate optimization option. Most options correspond to equivalence preserving relational algebra transformations. `-optimization.*optimization_option*` activates the option. To deactivate an option use `-optimization.*optimization_option* FALSE`. For example, `-optimization.merge_operators` activates a rule that merges adjacent selections and projections in a query.

+ `-optimization.push_selections`
+ `-optimization.merge_operators`
+ `-optimization.factor_proj_attr_in_expr`
+ `-optimization.materialize_merge_unsafe_proj`
+ `-optimization.remove_redundant_projections`
+ `-optimization.remove_redundant_duplicate_operator`
+ `-optimization.remove_unnecessary_window_operators`
+ `-optimization.remove_unnecessary_columns`
+ `-optimization.pull_up_deplicate_remove_operators`	
+ `-optimization.pulling_up_provenance_proj`
+ `-optimization.push_selections_through_joins`
+ `-optimization.selection_move_around`

Following we provide the detail for each rules.

### Selection Move Around

This optimization applies standard selection move-around techniques.For example, in `JOIN(A=B)(SELECTION(A=5)(R), S)` if schemas are `R(A)` and `S(B)` then we can pull-up `SELECTION(A=5)` through the join to get `SELECTION(A=5)(JOIN(A=B)(SELECTION(A=5)(R), S))`, then based on the equivalence `A=B` enforced by the join add the predicate `B=5` to get `SELECTION(A=5 AND B=5)(JOIN(A=B)(SELECTION(A=5)(R), S))` and then push down `B=5` into the right input of the join to get `SELECTION(A=5 AND B=5)(JOIN(A=B)(SELECTION(A=5)(R), SELECTION(B=5)(S)))`. Finally we remove the redundant predicate  `SELECTION(A=5 AND B=5)` to get `JOIN(A=B)(SELECTION(A=5)(R), SELECTION(B=5)(S))`

####Example
Query:

     "SELECT * FROM R,(SELECT * FROM S WHERE C=5) sub WHERE A=C"

Result:

<div id="image-table">
    <table align="center">
        <tr>
            <td style="padding:5px">
                <img src="https://github.com/IITDBGroup/gprom/blob/master/examples/optimizationGraphs/graphs/select_move_around_bef.png" width="125">
            </td>
            <td style="padding:5px">
             ---->
            </td>
            <td style="padding:5px">
                <img src="https://github.com/IITDBGroup/gprom/blob/master/examples/optimizationGraphs/graphs/select_move_around_aft.png" width="125">
             </td>
        </tr>
        <tr>
           <td>Before Optimizer</td>
           <td> </td>
           <td>After Optimizer</td>
        </tr>
    </table>
</div>



