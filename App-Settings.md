# App settings

[Home](Home) · [Widgets](Widgets) · [Widget designer](Widget-Designer)

In Homey's web interface, open **Settings → Apps → Chronograph → Configure**.
The screen has three tabs: **Chronographs**, **Widgets**, and **General**.
The route may look different in the Homey mobile app.

## Contents

- [Chronographs](#chronographs)
- [Widgets](#widgets)
- [General](#general)

## Chronographs

The page groups stopwatches, timers and transitions separately. Running or
paused chronographs show their name, status and duration. Use the controls
beside an active entry to **pause**, **resume**, or **stop** it. Stopping removes
the current instance; starting a new one is done through a Flow or a widget.

The page also lists configured names. A configured name is not necessarily
running: check the active list and status before assuming an instance exists.
Saving an enabled Flow helps make its names available for selection.

![Chronographs settings showing active stopwatch status and configured names](images/app-settings-chronographs-browser.png)

*Active chronographs and configured names are shown separately.*

## Widgets

This tab contains reusable **designs** and **themes**. Designs control layout
and visibility; themes control appearance. Built-in choices are read-only on
Homey. Copy one to make your own, preview it, then save. A design and a theme
can be chosen independently for each widget.

The editor supports per-design and per-theme **Undo** and **Redo** with
unsaved-change prompts, JSON import and export for individual items, and
copying layouts between sizes. Its preview can show three sample tiles in up
to three columns. In one- or two-column mode, it can also preview row
separation as none, cards or a line, with a selectable line color. Selecting
the widget, a row, column or visible element highlights it in the preview.
The fixed footer places **Save** between **Undo** and **Redo**.

Layouts support 1–10 rows per size. Button shapes can be shared across sizes
or overridden for an individual size, and themes can set button
borders. Button text and hidden-space reservation are also configured per
design size. You can preview Light and Dark modes, adjust widget borders and
padding, and use custom colors and gradients. See the
[widget designer](Widget-Designer) for details.

The preview's buttons and inputs simulate a chronograph; they do not control
your real stopwatches, timers or transitions. See the [widget designer](Widget-Designer)
for the editor and [widgets](Widgets) for dashboard setup. Open **Templates**
to [share, browse or import community designs and themes](Widget-Designer#community-templates).

## General

**Amount of Decimals** sets the number of decimal places for converted duration
values returned by **Get the duration** Flow actions. The default is `2`;
choose from `0` to `10`.
This setting does not change how a chronograph measures time or the widget's
separate **Show milliseconds** option.

![General settings tab showing Amount of Decimals set to 2](images/app-settings-general.png)

*The General tab with the default of two decimal places. Save becomes
available after changing the setting.*

Use **Save** to persist settings changes. Preview interactions are not real
chronograph actions.
