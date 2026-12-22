@@@ atlas-signature
expr: StyleExpr
-->
TimeSeriesExpr
@@@

Removes all presentation settings (color, legend, line style, axis and the like) from an expression,
which leaves the time series expression underneath. It is used to take the query of an expression
that was styled, for example to build another expression from it.

## Parameters

* **expr**: The styled expression to remove the presentation settings from

## Examples

@@@ atlas-example { hilite=:strip-style }
Styled: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=name,sps,:eq,:sum,f00,:color,custom,:legend
Stripped: /api/v1/graph?w=200&h=125&no_legend=1&s=e-3h&e=2012-01-01T07:00&tz=UTC&l=0&q=name,sps,:eq,:sum,f00,:color,custom,:legend,:strip-style
@@@

## Related Operations

* [:color](color.md) - A color for a line
* [:legend](legend.md) - A legend for a line
