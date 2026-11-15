[Home](Home) · [Flows](Flows) · [Conditions](Flows-Conditions)

# A delay has passed

## What it does

Waits for the selected duration, then lets the Flow continue.

## Before you start

- Add this condition after the event that should begin the wait, then choose a duration and unit.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Duration | number | Minimum: 0 Step: 0.01 |
| Unit | dropdown | Choose: milliseconds, seconds, minutes |

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- This card has no name field.
- This is a Flow wait, not a named timer. It does not create a chronograph or provide chronograph status.

## Example

Set Duration to `30` and Unit to `seconds`, then add the action to run after the wait. **Expected result:** the Flow continues after 30 seconds; this card does not create a named timer.

## Related pages

[Full conditions guide](Flow-Conditions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
