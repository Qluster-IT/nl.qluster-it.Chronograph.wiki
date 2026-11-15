[Home](Home) · [Flows](Flows) · [Triggers](Flows/Triggers)

# Stopwatch reached a duration

## What it does

Starts the Flow when the stopwatch crosses the selected elapsed-time threshold.

## Before you start

- Use the exact **type and name** you want to target. A stopwatch and another chronograph type with the same name are separate.
- Save and enable this trigger Flow before starting the chronograph; its saved threshold or name is applied when the chronograph starts.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |
| Duration | number | Minimum: 0 Step: 0.01 |
| Unit | dropdown | Choose: seconds, minutes, hours, days |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

| Token (key) | Type | Meaning |
| --- | --- | --- |
| Name (`name`) | string | The exact configured chronograph name. |
| Duration (s) (`seconds`) | number | The threshold configured on this trigger, in seconds. |

## Behavior and limitations

- The Name field accepts `*` for matching multiple names.

## Example

**Before you start:** save and enable the threshold Flow before starting the stopwatch. Set Name to `Workout`, Duration to `30`, and Unit to `minutes`; connect the trigger to a notification. **Expected result:** the Flow runs when the stopwatch crosses 30 minutes.

## Related pages

[Full triggers guide](Flow-Triggers) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
