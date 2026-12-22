@@@ atlas-signature
newStep: Duration
cf: ConsolidationFunction
expr: TimeSeriesExpr
-->
TimeSeriesExpr
@@@

Computes a consolidated time series if the new step is larger than the step size for the graph.
If the new step is not an even multiple of the graph step, the consolidated series is rounded up to
the next even multiple. A new step that is not larger than the step of the graph changes nothing.

## Parameters

* **expr**: The time series expression to consolidate
* **cf**: The consolidation function: `avg`, `sum`, `min` or `max`
* **newStep**: The new step, a duration such as `5m` or `1h`

## Examples

@@@ atlas-example { hilite=:consolidate }
Step of the graph: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:random
Average of 5 minutes: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:random,avg,5m,:consolidate
@@@

## Related Operations

* [:cf-avg](cf-avg.md) - Force average consolidation
* [:cf-max](cf-max.md) - Force maximum consolidation
* [:cf-min](cf-min.md) - Force minimum consolidation
* [:cf-sum](cf-sum.md) - Force sum consolidation
