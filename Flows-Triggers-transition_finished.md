[Home](Home) · [Flows](Flows) · [Triggers](Flows-Triggers)

# Transition is finished

## What it does

Starts the Flow when the transition reaches its target duration and finishes.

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

## Behavior and limitations

- The Name field accepts `*` for matching multiple names.

## Example

**Before you start:** create a timer or transition with a finite duration. Set Name to `Kitchen fan` and connect this trigger to the device action to perform at completion. **Expected result:** the action runs when the named countdown or transition completes naturally.

## Related pages

[Full triggers guide](Flow-Triggers) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
