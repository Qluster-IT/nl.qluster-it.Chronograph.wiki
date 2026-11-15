[Home](Home) · [Flows](Flows) · [Actions](Flows/Actions)

# Stop transition

## What it does

Stops and removes the named transition.

## Before you start

- Use the exact **type and name** you want to target. A transition and another chronograph type with the same name are separate.
- Make sure the named chronograph exists before using this action; resume-existing, pause, adjust, stop and duration actions need an active or paused instance.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- The Name field accepts `*` to operate on matching chronographs.
- Stopping removes active instances; they cannot be resumed. A stop action does not fire a natural-finish trigger.

## Example

Start the `Living room dim` transition, then run this card for Name `Living room dim`. **Expected result:** it is removed before its target duration.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
