@@@ atlas-signature
expr: TimeSeriesExpr
-->
TimeSeriesExpr
@@@

Compute a new time series where each interval has the sine of the value from the input
time series, taken as radians. The output is between -1 and 1. Intervals with no data stay NaN.

## Parameters

* **expr**: The time series expression to take the sine of, in radians

## Examples

@@@ atlas-example { hilite=:sin }
0: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=0,:sin
pi / 2: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:pi,2,:div,:sin
@@@

## Related Operations

* [:cos](cos.md) - The cosine
* [:tan](tan.md) - The tangent
* [:sec](sec.md) - The secant
* [:csc](csc.md) - The cosecant
* [:cot](cot.md) - The cotangent
* [:pi](pi.md) - The constant for angles
