[Home](Home) · [Flows](Flows) · [Actions](Flows-Actions)

# Pause timer

## What it does

Pauses the named timer without removing it.

## Before you start

- Use the exact **type and name** you want to target. A timer and another chronograph type with the same name are separate.
- The named timer must exist and be running; pausing does not remove it.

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

## Example

Start a named timer first, then set this card to the same name and run it. **Expected result:** the chronograph pauses and remains available to resume. An absent instance reports an error.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
