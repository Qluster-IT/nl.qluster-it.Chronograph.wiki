[Home](Home) · [Flows](Flows) · [Actions](Flows-Actions)

# Resume transition

## What it does

Resumes a matching paused transition; it does not create one.

## Before you start

- Use the exact **type and name** you want to target. A transition and another chronograph type with the same name are separate.
- This action requires the named transition to exist and be paused; it does not create one.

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
- Resumes an existing paused instance only. It reports an error if no matching chronograph exists.

## Example

Start `Living room dim` with a Flow and pause it. Set Name to `Living room dim` in a later Flow. **Expected result:** it continues from its saved elapsed time; it reports an error if absent.

## Related pages

[Full actions guide](Flow-Actions) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
