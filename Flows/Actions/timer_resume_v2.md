[Home](Home) · [Flows](Flows) · [Actions](Flows/Actions)

# Start or resume timer

## What it does

Starts the timer if absent, resumes it if paused, and leaves it running if already active.

## Before you start

- Use the exact **type and name** you want to target. A timer and another chronograph type with the same name are separate.
- Save and enable this Flow so its name appears in related cards, device setup and widget pickers.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |
| Duration (* BLL supported) | text | Accepts BLL code when Better Logic Library is installed. |
| Unit | dropdown | Choose: seconds, minutes, hours, days |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- Use one fixed name; start cards do not accept wildcard names.
- The supplied start values are validated even if the chronograph already exists. They are used only to create a new instance; resuming does not reset an active duration.

## Example

Set Name to `Kitchen fan`, Duration to `10`, and Unit to `minutes`. **Expected result:** it starts a missing timer, resumes a paused one, or leaves a running one unchanged; it does not reset an existing timer.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
