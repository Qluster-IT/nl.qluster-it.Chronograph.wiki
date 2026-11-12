# Better Logic Library coding

[Home](Home) · [Flow actions](Flow-Actions) · [Math expressions](Math-Expressions)

Chronograph supports Better Logic Library (BLL) coding in Flow fields marked
**BLL supported**. Install the Better Logic Library app to use it. For the
syntax and full language reference, see the
[BLL coding wiki](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Coding).

In supported text fields, put each JavaScript expression inside `{[ ... ]}`.
BLL evaluates the expression and substitutes its result before Chronograph
processes the field. Do not add BLL code to fields that are not marked as
supported.

## Examples

### Build a timer name

Enter this in a supported **Name** field:

```text
Focus {[1 + 1]}
```

BLL resolves `1 + 1` to `2`, so Chronograph receives the name `Focus 2`.
When both the name field and a name picker are set, the picker takes
precedence.

### Calculate part of a duration

Enter this in a supported timer duration field and select **minutes**:

```text
{[3 + 2]} * 2
```

BLL first evaluates `{[3 + 2]}` to `5`. Chronograph then evaluates the
remaining MathJS expression, `5 * 2`, and starts a 10-minute timer. This lets
BLL supply a value while MathJS performs the duration calculation.

### Resolve a split-trigger name

In a supported split-trigger name field, enter:

```text
Split {[2 + 3]}
```

The resolved name is `Split 5`. Split-trigger names are resolved when a
chronograph starts or is restored, and again when a trigger matches an event.
If the expression's result changes in between, the name may no longer match
the scheduled split.

## Notes

- Use BLL code only in fields marked **BLL supported**, and make sure the
  Better Logic Library app is installed and running.
- Without the Better Logic Library app, BLL code is left unchanged and will
  not produce the substituted value.
- A name resolved by a start action becomes available in Chronograph's name
  pickers after that action runs.
- BLL resolves code before Chronograph evaluates any remaining supported
  MathJS duration expression. See [Math expressions](Math-Expressions) for
  MathJS syntax and functions.

