---
title: "Formula operations"
version: "v4.2.6"
last_updated: "2026-11-26"
owner: "Product"
status: "stable"
---

# Formula operations

A formula calculates a new metric from other metrics and numbers. This page lists everything you can write in it. To create the calculated metric and choose how it is calculated, see [Metrics and formulas](metricas.md).

The formula is applied to each point of the series: at a 1-hour resolution, it is calculated once per hour with that hour's values.

## Metric references

| Write | Meaning |
| --- | --- |
| `@123` | The value of the metric with ID 123 at each point. |
| `@123[-1]` | The value of that metric at the previous point. `@123[-4]` is the value four points earlier. |

- The ID appears in the **ID** column of the metric list and can be copied from the [selector](selector.md).
- Previous points are counted at the formula's resolution: at a 1-hour resolution, `@123[-1]` is the value one hour earlier. At the start of the period there may be no previous point, and the result has no data.
- **Aggregate first, calculate afterwards** mode does not accept `[-n]`.
- A formula can use other calculated metrics. Each one is calculated first and then aligned with the formula's resolution.

## Numbers

Write decimals with a point, for example `0.5` or `.5`. Scientific notation is also accepted: `1.5e3` is 1500. Do not use thousands separators or units.

## Arithmetic operators

| Operator | Operation | Example |
| --- | --- | --- |
| `+` | Addition | `@1 + @2` |
| `-` | Subtraction, or sign change before a value | `@1 - @2`, `-@1` |
| `*` | Multiplication | `@1 * 0.9` |
| `/` | Division | `@1 / 1000` |
| `%` | Remainder of a division | `@1 % 60` |

Multiplication, division and remainder are solved before addition and subtraction: `2 + 3 * 4` gives 14. Use parentheses to change the order: `(@1 + @2) / 2`.

## Comparisons and logical operators

They are used to write the condition of a [conditional formula](#conditions).

| Operator | True when | Example |
| --- | --- | --- |
| `>` | The first value is greater | `@1 > 28` |
| `<` | The first value is smaller | `@1 < 18` |
| `>=` | It is greater or equal | `@1 >= 28` |
| `<=` | It is smaller or equal | `@1 <= 18` |
| `==` | They are equal | `@1 == 0` |
| `&&` | Both conditions are true | `@1 > 0 && @2 > 0` |
| `!` | The condition is not true | `!(@1 == 0)` |

When either of two conditions is enough, join them with `||`: `@1 > 28 || @2 > 28`.

:::info-yellow
The platform does not accept `!=`. To check that two values differ, use `!(@1 == 5)` or swap the condition's results: `(@1 == 5) ? 0 : 1`.
:::

## Conditions

A conditional formula chooses a result based on a condition:

```text
(condition) ? result_if_true : result_if_false
```

- `(@777 > 5000) ? 5000 : @777` caps the value at 5000.
- `(@701 > 28) ? 1 : 0` marks with 1 the points above 28. With **sum** aggregation, it counts them.
- `(@222 > 1000) ? ((@333 > 500) ? @333 : @444) : @555` nests one condition inside another.

Use `false` as a result to leave the point without data: `(@888 > 0) ? @888 : false` discards negative values and zeros. It differs from `0`, which stores a value.

## Functions

| Function | Result | Example |
| --- | --- | --- |
| `abs(x)` | Absolute value | `abs(@1 - @2)` |
| `pow(x, y)` | `x` raised to `y` | `pow(@1, 2)` |
| `sqrt(x)` | Square root | `sqrt(@1)` |
| `exp(x)` | `e` raised to `x` | `exp(@1)` |
| `log(x)` | Natural logarithm | `log(@1 + 1)` |
| `log(x, b)` | Logarithm in base `b` | `log(@1 + 1, 10)` |
| `sin(x)`, `cos(x)`, `tan(x)` | Sine, cosine and tangent, with `x` in radians | `cos(deg2rad(@1))` |
| `deg2rad(x)` | Converts degrees to radians | `deg2rad(@1)` |
| `rad2deg(x)` | Converts radians to degrees | `rad2deg(@1)` |
| `rand(min, max)` | Random number between `min` and `max`; `rand()` gives one between 0 and 1 | `rand(1, 10)` |

Write function names in lowercase. You can use a function inside another, for example `sqrt(pow(@1, 2) + pow(@2, 2))`. `rand` is only useful for tests: it does not depend on any measurement.

The platform does not accept `round`, `min` or `max`. For the smaller of two values, write `(@1 < @2) ? @1 : @2`; for the larger, `(@1 > @2) ? @1 : @2`. To show fewer decimals, set the number format of the widget or variable that displays the metric.

## Examples

| Formula | Result |
| --- | --- |
| `@111 - @111[-1]` | Consumption of each interval from a cumulative counter. |
| `(@222 + @333) / 2` | Average of two meters. |
| `@444 / 1000` | Converts Wh to kWh. |
| `@555 * 100 / @556` | Share of a sector in the total, as a percentage. |
| `sqrt(pow(@601, 2) + pow(@602, 2))` | Apparent power (kVA) from active power (kW) and reactive power (kvar). |
| `(@1 > 0 && @2 > 0) ? @1 / @2 : false` | Divides only when both values are positive. |
| `(@1 > 0) ? log(@1) : false` | Logarithm of positive values only. |

## When a point has no data

- **A value is missing.** If the formula only adds and subtracts, a missing value counts as 0. With any other operation, the point has no data.
- **The operation has no result.** For example, a division by zero, the square root of a negative number or the logarithm of 0 or a negative number.
- **The condition returns `false`.**

No data does not mean zero: the point is not stored and does not count in sums or averages.

## Messages when saving

When saving, the platform tests the formula with sample values, including 0.

| Message | What to do |
| --- | --- |
| Sintaxis error | Check for unsupported characters, a lone `=`, `!=` or a mistyped reference such as `@123[-1d]`. |
| The parentheses are not well balanced. | Each `(` needs its `)`. |
| The formula invokes unknown functions. | Use only the functions in the table, in lowercase. |
| The formula produces an invalid result. | Some test value gives infinity, such as `log(@1)` with 0. Guard it with a condition: `(@1 > 0) ? log(@1) : false`. |
| The formula may result in division by zero. | It is a warning: you can save it. Points with a 0 divisor will have no data. |
| The formula is a constant. | It is a warning: the formula does not use any metric. |
| Calculation by period does not yet support references with time offsets. | Remove the `[-n]` references or use **Calculate first, aggregate afterwards** mode. |
