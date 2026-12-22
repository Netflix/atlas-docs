@@@ atlas-signature
expr: TimeSeriesExpr
-->
TimeSeriesExpr
@@@

Compute a new time series where each interval has the cotangent of the value from the input
time series, taken as radians. It is `cos/sin`, so an interval where the sine is exactly 0 is NaN. Intervals with no data stay NaN.

## Parameters

* **expr**: The time series expression to take the cotangent of, in radians

## Examples

@@@ atlas-example { hilite=:cot }
pi / 2: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:pi,2,:div,:cot
pi / 4: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:pi,4,:div,:cot
@@@

## Related Operations

* [:sin](sin.md) - The sine
* [:cos](cos.md) - The cosine
* [:tan](tan.md) - The tangent
* [:sec](sec.md) - The secant
* [:csc](csc.md) - The cosecant
* [:pi](pi.md) - The constant for angles
