[Home](Home) · [Flows](Flows) · [Actions](Flows-Actions)

# Stop all timers

## What it does

Stops and removes all active timers at once.

## Before you start

- No individual name is needed; this action targets every active timer.

## Arguments

This card has no arguments.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- No name is required; this always applies to all active instances of this type.
- Stopping removes active instances; they cannot be resumed. A stop action does not fire a natural-finish trigger.

## Example

Run this when you intend to stop every active timer. **Expected result:** all timers are removed; their finish triggers do not run.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
