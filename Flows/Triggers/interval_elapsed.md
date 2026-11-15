[Home](Home) · [Flows](Flows) · [Triggers](Flows/Triggers)

# Every interval

## What it does

Starts enabled Flows repeatedly at the selected interval.

## Before you start

- Set Amount to a whole number of at least `1` and choose seconds, minutes, hours or days.
- Only enabled Flows run on this schedule.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Amount | number | Minimum: 1 Step: 1 |
| Unit | dropdown | Choose: seconds, minutes, hours, days |

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- No name field; choose an interval amount and unit.
- Amount must be a whole number of at least 1; units are seconds, minutes, hours or days. Enabled Flows with the same interval share a schedule. Deadlines survive restarts; missed intervals are not replayed.

## Example

**Before you start:** choose an event-independent Flow to run on a schedule. Set Amount to `5` and Unit to `minutes`, then connect the trigger to a notification. **Expected result:** each enabled Flow using that interval runs every five minutes, subject to Homey scheduling delay.

## Related pages

[Full triggers guide](Flow-Triggers) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
