# App settings

[Home](Home) · [Widgets](Widgets) · [Widget designer](Widget-Designer)

Open the Chronograph app's settings from Homey's app settings. The screen has
three tabs: **Chronographs**, **Widgets**, and **General**.

## Chronographs

The page groups stopwatches, timers and transitions separately. Running or
paused chronographs show their name, status and duration. Use the controls
beside an active entry to **pause**, **resume**, or **stop** it. Stopping removes
the current instance; starting a new one is done through a Flow or a widget.

The page also lists configured names. A configured name is not necessarily
running: check the active list and status before assuming an instance exists.
Saving an enabled Flow helps make its names available for selection.

## Widgets

This tab contains the reusable **design styles** and **color schemes** editor.
Designs control layout and visibility; color schemes control appearance.
Built-in choices are read-only on Homey. Copy one to make your own, preview
it, then save. A design and a color scheme can be chosen independently for
each widget.

The preview's buttons and inputs simulate a chronograph; they do not control
your real stopwatches, timers or transitions. See the [widget designer](Widget-Designer)
for the editor and [widgets](Widgets) for dashboard setup.

## General

**Amount of Decimals** sets the number of decimal places for converted duration
values returned by **Get the duration** Flow actions. Choose from 0 to 10.
This setting does not change how a chronograph measures time or the widget's
separate **Show milliseconds** option.

Use **Save** to persist settings changes. Preview interactions are not real
chronograph actions.
