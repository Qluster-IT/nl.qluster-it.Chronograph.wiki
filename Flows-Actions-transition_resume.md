[Home](Home) · [Flows](Flows) · [Actions](Flows-Actions)

# Start or resume transition

## What it does

Starts the transition if absent, resumes it if paused, and leaves it running if already active.

## Before you start

- Use the exact **type and name** you want to target. A transition and another chronograph type with the same name are separate.
- Save and enable this Flow so its name appears in related cards, device setup and widget pickers.

## Arguments

| Field | Type | How to use it |
| --- | --- | --- |
| Pick | autocomplete | Choose or type a configured name. |
| Name (* BLL supported) | text | Used if Pick is empty; Pick wins if both are set. Accepts BLL code when Better Logic Library is installed. |
| From | number | Minimum: 0 Step: 0.01 |
| To | number | Minimum: 0 Step: 0.01 |
| Steps | number | Minimum: 2 Step: 1 At least 2; short transitions can use fewer effective steps. |
| Duration (* BLL supported) | text | Accepts BLL code when Better Logic Library is installed. |
| Unit | dropdown | Choose: seconds, minutes, hours, days |

Enter a name in **Name** or choose one in **Pick**. The picker takes precedence if both are set. Names appear in suggestions after a relevant enabled Flow has been saved. `*` matching is supported only where noted below; it cannot be used to create a chronograph.

## Output tokens

This card does not provide output tokens.

## Behavior and limitations

- Use one fixed name; start cards do not accept wildcard names.
- The supplied start values are validated even if the chronograph already exists. They are used only to create a new instance; resuming does not reset an active duration.

## Example

Set Name to `Living room dim`, From `0`, To `1`, Steps `11`, Duration `5`, Unit `minutes`. **Expected result:** it creates a missing transition or resumes an existing one; its values are used only when creating it.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
