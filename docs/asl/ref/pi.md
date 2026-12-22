@@@ atlas-signature
<empty>
-->
TimeSeriesExpr
@@@

Generates a line where each datapoint has the value of the mathematical constant pi. It takes no
input. It is mostly used to build the angles for the trigonometric operators.

## Parameters

None. It takes no input.

## Examples

@@@ atlas-example { hilite=:pi }
pi: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:pi
pi / 2: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=:pi,2,:div
@@@

## Related Operations

* [:sin](sin.md) - The sine
* [:cos](cos.md) - The cosine
* [:tan](tan.md) - The tangent
* [:sec](sec.md) - The secant
* [:csc](csc.md) - The cosecant
* [:cot](cot.md) - The cotangent
