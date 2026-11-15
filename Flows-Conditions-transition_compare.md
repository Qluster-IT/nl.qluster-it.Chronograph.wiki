[Home](Home) · [Flows](Flows) · [Conditions](Flows-Conditions)

# Transition longer or shorter than

## What it does

Tests whether the transition's elapsed time is greater than the selected threshold.

## Before you start

- Use the exact **type and name** you want to target. A transition and another chronograph type with the same name are separate.
- The named transition must exist. A paused transition remains available for duration comparison.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |
| Duration | number | Minimum: 0 Step: 0.01 |
| Unit | dropdown | Choose: seconds, minutes, hours, days |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- Use one exact name. This card does not match wildcard names.

## Example

**Before you start:** run a start Flow for a transition named Kitchen fan, then add this condition to a Flow. Set Duration to 2 and Unit to minutes. **Expected result:** the condition is true only when elapsed time is greater than two minutes; invert it for the opposite comparison.

## Related pages

[Full conditions guide](Flow-Conditions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
