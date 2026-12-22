@@@ atlas-signature
expr: TimeSeriesExpr
-->
TimeSeriesExpr
@@@

Compute a new time series where each interval has the secant of the value from the input
time series, taken as radians. It is `1/cos`, so an interval where the cosine is exactly 0 is NaN. Intervals with no data stay NaN.

## Parameters

* **expr**: The time series expression to take the secant of, in radians

## Examples

@@@ atlas-example { hilite=:sec }
0: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=0,:sec
pi / 3: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:pi,3,:div,:sec
@@@

## Related Operations

* [:sin](sin.md) - The sine
* [:cos](cos.md) - The cosine
* [:tan](tan.md) - The tangent
* [:csc](csc.md) - The cosecant
* [:cot](cot.md) - The cotangent
* [:pi](pi.md) - The constant for angles
