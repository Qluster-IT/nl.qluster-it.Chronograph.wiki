[Home](Home) · [Flows](Flows) · [Actions](Flows/Actions)

# Adjust transition

## What it does

Adds or subtracts elapsed time on the named transition.

## Before you start

- Use the exact **type and name** you want to target. A transition and another chronograph type with the same name are separate.
- Make sure the named chronograph exists before using this action; resume-existing, pause, adjust, stop and duration actions need an active or paused instance.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |
| Adjustment (* BLL supported) | text | Accepts BLL code when Better Logic Library is installed. |
| Unit | dropdown | Choose: seconds, minutes, hours, days |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- The Name field accepts `*` to operate on matching chronographs.
- Adjustment changes elapsed time, not the target duration; elapsed time cannot go below zero. For timers, a negative adjustment gives more remaining time and a positive adjustment makes the timer finish sooner.

## Example

Start a named transition first. Set Name to Kitchen fan, Adjustment to -2, and Unit to minutes. **Expected result:** elapsed time moves back by two minutes (not below zero); for a timer, this gives up to two minutes more remaining.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
