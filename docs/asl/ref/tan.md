@@@ atlas-signature
expr: TimeSeriesExpr
-->
TimeSeriesExpr
@@@

Compute a new time series where each interval has the tangent of the value from the input
time series, taken as radians. The value is large near odd multiples of pi / 2. It is `sin/cos`, so an interval where the cosine is exactly 0 is NaN, which
includes an input of exactly `:pi,2,:div`. Intervals with no data stay NaN.

## Parameters

* **expr**: The time series expression to take the tangent of, in radians

## Examples

@@@ atlas-example { hilite=:tan }
0: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=0,:tan
pi / 4: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:pi,4,:div,:tan
@@@

## Related Operations

* [:sin](sin.md) - The sine
* [:cos](cos.md) - The cosine
* [:sec](sec.md) - The secant
* [:csc](csc.md) - The cosecant
* [:cot](cot.md) - The cotangent
* [:pi](pi.md) - The constant for angles
