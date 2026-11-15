[Home](Home) · [Flows](Flows) · [Triggers](Flows/Triggers)

# Transition is paused

## What it does

Starts the Flow when the running transition is paused.

## Before you start

- Use the exact **type and name** you want to target. A transition and another chronograph type with the same name are separate.
- Save and enable this trigger Flow so its name is available and the Flow can respond to the event.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

| Token (key) | Type | Meaning |
| --- | --- | --- |
| Name (`name`) | string | The exact configured chronograph name. |
| Duration (s) (`seconds`) | number | Elapsed time at the event, in seconds. |

## Behavior and limitations

- The Name field accepts `*` for matching multiple names.

## Example

**Before you start:** start the named transition and add a separate Flow using this card with the same name. Connect it to a notification. **Expected result:** the notification runs when the transition is paused; the instance remains available to resume.

## Related pages

[Full triggers guide](Flow-Triggers) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
