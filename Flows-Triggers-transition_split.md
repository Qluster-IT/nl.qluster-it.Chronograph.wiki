[Home](Home) · [Flows](Flows) · [Triggers](Flows-Triggers)

# Transition reached a step

## What it does

Starts the Flow at transition steps and provides the interpolated value and endpoint flags.

## Before you start

- Use the exact **type and name** you want to target. A transition and another chronograph type with the same name are separate.
- Save and enable this trigger Flow before starting the transition so it can receive the values produced at each step.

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
| Duration (s) (`seconds`) | number | Elapsed time at this transition step, in seconds. |
| Transitionvalue (`value`) | number | Interpolated transition value at this step, rounded to two decimal places. |
| First step (`first`) | boolean | True for the transition start value; otherwise false. |
| Last step (`last`) | boolean | True for the transition end value; otherwise false. |

## Behavior and limitations

- The Name field accepts `*` for matching multiple names.

## Example

**Before you start:** save and enable a Flow using the same fixed transition name before starting it. Set Name to `Living room dim`, then connect **Transitionvalue** to the light dim-level argument. **Expected result:** the Flow receives a value at the start, intermediate steps, and the end; the light changes only if its action accepts that value range. You can first [send the values to Timeline](Examples#see-transition-values-in-timeline) without a light.

## Related pages

[Full triggers guide](Flow-Triggers) · [All cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
