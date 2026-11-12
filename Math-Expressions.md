# MathJS expressions in Flow cards

[Home](Home) · [Getting started](Getting-Started) · [Flow actions](Flow-Actions)

Chronograph can calculate a duration when a Flow runs. Instead of entering
only a number, enter an expression in a supported duration field. Chronograph
uses a restricted subset of [MathJS](https://mathjs.org/) syntax; not every
MathJS function or feature is available.

## Where to use expressions

Use the **duration** field of these current action cards:

| Action | Supported types |
| --- | --- |
| Start or replace | Timer and transition |
| Start or resume | Timer and transition |
| Adjust | Timer, stopwatch and transition |

Stopwatch start has no duration field. Other fields, including transition
start/end values and step count, are not MathJS expression fields.

The expression evaluates to a number in the **unit selected on the card**.
For example, `2 * 5` with **minutes** selected gives 10 minutes. A start-or-resume
card evaluates its parameters even when an existing instance is resumed; it
does not replace that instance's duration with the expression result.

## Better Logic Library coding

Chronograph now supports BLL coding in Flow fields marked
**BLL supported**. Install the Better Logic Library app to use it. For
example, a duration can contain `{[3 + 2]} * 2`:
BLL resolves its expression first, then Chronograph evaluates the resulting
duration. Name text fields also support BLL coding; the picker still takes
precedence when both fields are filled.

For BLL syntax and examples, see the
[Better Logic Library coding wiki](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Coding).

Expressions in split-trigger names are resolved when the chronograph starts
or is restored, and again when the trigger matches an event. If the expression
changes in between, it may no longer match the scheduled split. A name
resolved by a start action becomes available to the chronograph pickers after
the action runs. Without the Better Logic Library app, BLL coding is left
unchanged.

## Arithmetic

| Expression | Result | Meaning |
| --- | ---: | --- |
| `2 + 3` | 5 | Addition |
| `10 - 4` | 6 | Subtraction |
| `3 * 4` | 12 | Multiplication |
| `15 / 3` | 5 | Division |
| `15 % 10` | 5 | Remainder |
| `2 ^ 3` | 8 | Power |
| `(2 + 3) * 4` | 20 | Parentheses group operations |

Spaces and uppercase or lowercase function names are allowed. Use a period
for decimal numbers in expressions, for example `1.5 * 2`. A standalone
decimal number such as `1,5` is also accepted, but a comma
inside an expression separates function arguments; do not write `1,5 * 2`
to mean one and a half times two.

## Functions

| Function | Example | Result |
| --- | --- | --- |
| `abs(x)` | `abs(-10)` | `10`, the absolute value. |
| `ceil(x)` | `ceil(1.2)` | `2`, rounded up. |
| `floor(x)` | `floor(1.9)` | `1`, rounded down. |
| `round(x)` | `round(2.5)` | `3`, rounded to the nearest integer. |
| `min(...)` | `min(5, 10, 15)` | `5`, the smallest value. |
| `max(...)` | `max(5, 10, 15)` | `15`, the largest value. |
| `random(min, max)` | `random(10, 30)` | A random number greater than or equal to `10` and less than `30`; it can be fractional. |
| `pick(...)` | `pick(1, 3, 5, 9)` | One randomly selected value from the list. |

Chronograph's simplified `pick` syntax accepts a list of **non-negative whole
numbers**. For example, `pick(1, 3, 5)` works; decimal values, negative
values and nested expressions inside `pick` are not supported. Other
functions such as `sqrt` are not part of the supported subset.

## Flow examples

### A random countdown

1. Add **Start or replace timer**, name it `Random light`, and choose **minutes**.
2. Enter `random(10, 30)` as the duration.
3. Use a separate **Timer is finished** Flow to turn off the light.

The timer starts for at least 10 minutes but less than 30 minutes. For whole
minutes, use `floor(random(10, 31))` to choose an integer from 10 through 30.

### Choose from preset durations

Enter `pick(5, 10, 15)` and select **minutes**. The timer will use one of
those three durations each time the start action runs.

### Calculate from a Flow token

Insert a numeric Homey Flow token into the duration field, then add arithmetic
around it. For example, insert a token that supplies a duration in minutes
and multiply it by `2`. If the token evaluates to `5`, the expression
produces `10` and, with **minutes** selected, starts a 10-minute timer.
Make sure the token resolves to a number and that your calculation produces
a valid duration.

### Adjust elapsed time

Use **Adjust timer** with `-2 * 2` and choose **minutes** to subtract
4 minutes from elapsed time. This increases the remaining countdown by up to
4 minutes, limited by the elapsed time already accumulated. Positive
adjustments move elapsed time forward instead. See
[Flow actions](Flow-Actions#pause-adjust-and-stop).

## Troubleshooting

- Check parentheses, function names and commas. Use `.` for decimal values
  inside expressions and select the intended unit separately.
- Check that tokens resolve to numeric values and that the result is valid
  for the action. Timer starts require a positive duration; transition starts
  accept a non-negative duration. Avoid division by zero.
- Unsupported or malformed expressions may not produce a useful duration.
  In particular, do not rely on every invalid adjustment being rejected:
  test the calculation and its effect before using it in an important Flow.
- The [widget start form](Widgets#start-form-defaults) requires a numeric
  duration; it is not the Flow-card expression field.
