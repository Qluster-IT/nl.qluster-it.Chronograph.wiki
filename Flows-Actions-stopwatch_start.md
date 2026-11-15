[Home](Home) · [Flows](Flows) · [Actions](Flows-Actions)

# Start or replace stopwatch

## What it does

Creates or replaces the named stopwatch with the supplied start values.

## Before you start

- Use the exact **type and name** you want to target. A stopwatch and another chronograph type with the same name are separate.
- Save and enable this Flow so its name appears in related cards, device setup and widget pickers.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- Starting the same stopwatch name replaces its active instance. A stopwatch does not need a duration.
- Starting the same type and name replaces the active instance. A timer requires a positive duration; a transition accepts a non-negative duration and at least two steps.

## Example

Create a Flow triggered by the start of an activity, then set Name to `Workout`. **Expected result:** each run creates a new stopwatch; an existing one with that name is replaced.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
