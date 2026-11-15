[Home](Home) · [Flows](Flows) · [Actions](Flows/Actions)

# Stop all transitions

## What it does

Stops and removes all active transitions at once.

## Before you start

- No individual name is needed; this action targets every active transition.

## Arguments

This card has no arguments.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- No name is required; this always applies to all active instances of this type.
- Stopping removes active instances; they cannot be resumed. A stop action does not fire a natural-finish trigger.

## Example

Run this when you intend to stop every active transition. **Expected result:** all transitions are removed before their target duration.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
