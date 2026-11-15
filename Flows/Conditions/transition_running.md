[Home](Home) · [Flows](Flows) · [Conditions](Flows/Conditions)

# Transition is running or not

## What it does

Tests whether a matching transition is currently running.

## Before you start

- Use the exact **type and name** you want to target. A transition and another chronograph type with the same name are separate.
- This condition tests running state; a paused, absent or finished transition is not running.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- The Name field accepts `*`; the condition is true when at least one matching chronograph is running.

## Example

**Before you start:** run a start Flow for a transition named Hall light and add this condition to a second Flow. **Expected result:** the condition is true while it is running, and false while paused or absent. Invert it in Homey to test the opposite.

## Related pages

[Full conditions guide](Flow-Conditions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
