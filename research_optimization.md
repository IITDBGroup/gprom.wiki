# Heuristic and Cost-based Optimization for Provenance in GProM

GProM supports **Heuristic** and **Cost-based** optimization for provenance computation. Heuristic optimization applies algebraic equivalences technique to speed up provenance computations by rewriting a query into an equivalent one which with lower cost. Since in provenance computation we have equivalent ways of translating an annotated algebra operator into standard relational algebra, cost-based optimization should choose the one which results in a better plan.

## Heuristic Optimization

We implement a set of provenance specific rules, you can apply them by adding following options.

    -optimization.push_selections
    -optimization.merge_operators
    -optimization.factor_proj_attr_in_expr
    -optimization.materialize_merge_unsafe_proj
    -optimization.remove_redundant_projections
    -optimization.remove_redundant_duplicate_operator
    -optimization.remove_unnecessary_window_operators
    -optimization.remove_unnecessary_columns	
    -optimization.pull_up_deplicate_remove_operators	
    -optimization.pulling_up_provenance_proj
    -optimization.push_selections_through_joins	
    -optimization.selection_move_around

## Example
Following we provide several examples to show the difference before and after applying each rules.

### Selection Move Around

Query:

     "SELECT * FROM R,(SELECT * FROM S WHERE C=5) sub WHERE A=C AND B=D"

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



