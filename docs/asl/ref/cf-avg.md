@@@ atlas-signature
expr: TimeSeriesExpr
-->
DataExpr
@@@

Force the consolidation function to be average when aggregating data points within time intervals.
This operator overrides the default consolidation behavior to ensure that when multiple data points
fall within a single time step, the average value is used rather than other methods like summing
or taking the maximum.

!!! warning
    **Performance Impact**: This operator can make queries significantly more expensive by preventing
    consolidation pushdown and is rarely needed or desirable.

## Parameters

* **expr**: The time series expression to apply average consolidation to

## How Consolidation Works

When the step size for a graph is larger than the reporting interval of the data, multiple
data points may fall within a single graph interval. The consolidation function determines
how these points are combined:

* **Default behavior**: Most aggregation functions use their natural consolidation (e.g., `:sum` uses avg consolidation)
* **Override behavior**: `:cf-avg` forces average consolidation regardless of the aggregation function

## Examples

Force average consolidation for a max aggregation:

```asl
name,requests,:eq,:max,:cf-avg
```

This ensures that when multiple max values exist within a time interval, the average of those
maximums is displayed rather than the maximum.

## Related Operations

* [:cf-min](cf-min.md) - Force minimum consolidation
* [:cf-max](cf-max.md) - Force maximum consolidation
* [:cf-sum](cf-sum.md) - Force sum consolidation
* [:consolidate](consolidate.md) - Consolidate an expression to a larger step

## See Also

* [Consolidation](../../concepts/consolidation.md) - Detailed explanation of consolidation concepts
