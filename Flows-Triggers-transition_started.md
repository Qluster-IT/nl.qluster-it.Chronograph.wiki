[Home](Home) · [Flows](Flows) · [Triggers](Flows-Triggers)

# Transition is started

## What it does

Starts the Flow when a new transition starts; resuming does not count as a new start.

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
| Duration (s) (`seconds`) | number | The configured target duration, in seconds. |

## Behavior and limitations

- The Name field accepts `*` for matching multiple names.

## Example

**Before you start:** create a Flow that starts the named transition, then create another Flow using this trigger for the same name. Connect it to a notification. **Expected result:** the notification runs on a new start; resuming a paused instance does not fire this card.

## Related pages

[Full triggers guide](Flow-Triggers) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
