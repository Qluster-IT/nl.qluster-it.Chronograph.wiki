# Widget designer

[Home](Home) · [App settings](App-Settings) · [Widgets](Widgets)

The **Widgets** tab in Chronograph app settings lets you build reusable
designs and themes. A design controls the arrangement of elements;
a theme controls their colors. They are separate, so you can mix and match
them on individual dashboard widgets.

## Contents

- [Create and save your own](#create-and-save-your-own)
- [Try the designer preview](#try-the-designer-preview)
- [WidgetKeeper design and theme](#widgetkeeper-design-and-theme)
- [Import and export](#import-and-export)
- [Community templates](#community-templates)
- [Preview](#preview)
- [Designs](#design-styles)
- [Themes](#themes)
- [Arrange a design](#arrange-a-design)
- [Widget border and padding](#widget-border-and-padding)
- [Button appearance](#button-appearance)
- [Status bar](#status-bar)
- [Theme colors](#themes-1)

## Create and save your own

1. Open **Chronograph app settings → Widgets**.
2. Select **Designs** or **Themes**.
3. Select a built-in preset and copy it, or create a custom item.
4. Give your custom item a meaningful name, adjust it and inspect the preview.
5. Press **Save** to persist changes.
6. In each dashboard widget's settings, select your design and/or theme.

Built-in designs and themes are read-only on Homey. Their preview controls
still work, but editing-only fields are hidden. Built-ins cannot be deleted.
Deleting a custom item requires confirmation and takes effect immediately;
it does not save other pending edits. Deleting a design does not delete a
theme, or vice versa.

The fixed footer places **Undo** and **Redo** on either side of **Save**.
Undo and Redo apply to the currently selected design or theme. Switching to
another item or editing mode with unsaved changes asks whether to discard
those changes. Save first to keep them. Your browser may also warn when you
leave settings with unsaved changes.

Use **Designer help** above the layout editor to collapse or expand its
instructions. The choice is saved immediately and remembered when you reopen
settings.

## Try the designer preview

1. Open **Chronograph app settings → Widgets** and choose **Designs**.
2. Select the built-in **Small** design. Choose the **Default** theme,
   **Timers**, **Running**, **Light**, **Single widget**, and **Compact**
   size in the preview controls.
3. Try another state or size and compare the layout. To change the design
   itself, choose **Copy**, name the copy, edit it and save it.
4. Choose the saved design in a dashboard widget's settings.

![Current Light-mode preview controls for Theme, Chronograph type, State, Preview mode and Multi-widget columns](images/widgets/designer-current-light.png)

*The live settings screen lets you compare themes, types and states in
Light mode. Preview values do not control a real chronograph.*

## WidgetKeeper design and theme

The built-in **WidgetKeeper** design offers Compact, Normal and Large
layouts intended to sit alongside WidgetKeeper dashboard tiles. Select the
**WidgetKeeper** theme separately for its blue running-state gradient, or
combine the design with another theme. Copy either built-in item to customize it.

![Current WidgetKeeper design and theme in a 350-pixel Light-mode preview](images/widgets/widgetkeeper-current-light.png)

*The Large running-timer preview, with the WidgetKeeper design and theme,
captured from HP2023 in Light mode. The sample is not a running timer.*

## Import and export

[![The actual Chronograph widget designer in Light mode](images/widgets/designer-current-light.png)](images/widgets/designer-current-light.png)

*The actual Chronograph widget designer in Light mode. The text explains the separate steps for older JSON designs.*

Select a custom design or theme and choose **Export** to download it as a
JSON file named after the item, including its current edits. Built-in designs and
themes cannot be exported; copy one first if needed. Choose **Import**
and select a supported Chronograph JSON file to create a new editable copy.
Its type is detected automatically; existing designs and themes are never
overwritten. Name collisions receive a numbered suffix. Review the imported
item and press **Save** to keep it. Switching away from an unsaved item during
import asks whether to discard it.

### Community templates

**Templates** opens the Widget Exchange, where you can share a design,
theme, or both as a compact text format called **TWF**. This is separate from
the individual JSON import and export in the designer.

#### Export a template

1. Save your custom design and/or theme in the designer. To share a built-in
   item, copy and save it first.
2. Open **Templates → Export**. Select the saved design, theme, or both.
   Leave an item at **None** if you do not want to include it.
3. Check the preview and choose **Create TWF**. You can copy just the TWF
   or use the prepared forum post and preview images.

![Template export screen with the saved Control Deck design and its preview](images/widgets/template-export.png)

*A saved custom design is selected for export without a theme. The preview
uses the default theme for the missing counterpart.*

The prepared forum post uses English labels and placeholder text; design and
theme names are kept as entered.

Selecting a design or theme immediately shows a normal-sized timer preview;
the default design or theme is used for an unselected counterpart.

Creating the TWF shows a progress indicator while the app encodes the template
and renders its previews. It also prepares six preview grids: stopwatches,
timers and transitions in Light mode, followed by the same three in Dark mode.
Each grid shows the Compact, Normal and Large sizes in running, paused and
stopped states, with each widget rendered at 350 pixels wide. Text can still be
truncated if a design allocates too little space to it. If only a design or
theme is included, the previews use the default counterpart.

When the previews are ready, the app attempts to copy the post and images
automatically. If copying fails, choose **Copy post and images** to retry. Once
copied, choose **Post on Forum**. In the forum reply composer, select the **A**
on the right of the editor switch to use the rich-text editor and paste once.
Wait for the image uploads to finish before posting. The forum uploads the
images; no Homey address is included. The Markdown editor does not handle
the images in this combined paste. Clipboard support depends on the browser;
if copying fails, you can still copy the TWF separately. **Post on Forum**
opens the topic; it does not submit a post.

#### Browse community templates

The Widget Exchange reads shared templates from its
[community topic](https://community.homey.app/t/162213). Open **Templates →
Templates** to search or sort the list by **Newest**, **Oldest**, **Name**,
**Likes**, or **Favorites**. The catalog remembers your selected sort order.
Use the eye button to show or hide rendered timer previews. When previews are
enabled, opening an entry replaces its thumbnail with the description and
posted images. Use the star to mark it as a favorite. From the expanded entry,
you can import the template for review or open its forum post. Refresh the
list to load new posts.

Select a posted image to open it in the image viewer. Use the zoom buttons,
Ctrl+mouse-wheel, or touch gestures to zoom. When zoomed in, drag with the
mouse or pan with touch to inspect the image.

![Template catalog with two community designs and their rendered timer previews](images/widgets/template-catalog.png)

*The catalog with previews enabled. Entries and their previews depend on what
has been shared in the community topic.*

#### Import and review

1. Open **Templates → Import**, paste a Chronograph TWF with or without its
   code-block fences, and choose **Read template**. Alternatively, choose
   **Import** on a catalog entry.
2. Check the preview, choose the included design and/or theme to import, and
   adjust their names if you like. Use the size, type and state selectors to
   inspect different combinations. If an item is not included, select a
   local design or theme as its preview counterpart.
3. Choose **Save** to create the selected copies. Existing items are not
   overwritten; a name already in use gets a numbered suffix.
4. Select the imported design and/or theme in a dashboard widget's settings.

![Template import review with an automatically suffixed design name and a timer preview](images/widgets/template-import-review.png)

*The imported design is ready for review, not yet saved. `Control Deck (2)`
avoids a collision with an existing design; the default theme is used for
the preview.*

## Preview

Select the chronograph **type**, widget **size**, **state**, and Light or Dark
**Preview mode** to inspect the design. Preview mode initially follows the
browser's color scheme and does not change the saved design or theme. In
design mode, choose a theme to preview with it; in color mode, choose a design.
The preview buttons simulate starting, pausing, resuming and stopping, and the
inputs accept sample values. They do not operate real chronographs or save
sample values.

The size selector stays at the top while scrolling through the designer.

If visibility settings hide a preview control, use the state selector to
change or reset the preview. Layouts are shared by widget types, but the
preview shows only elements applicable to the selected type; stopwatches do
not have a progress bar or duration start form.

Choose **Single widget** or a one-, two-, or three-column multi-widget preview.
Multi-widget mode shows three sample tiles. Each tile's chronograph type can
be selected independently; the design, size, state and theme are
shared. For one or two columns, preview row separation as none, widget-style
cards or a line, and choose the line color. The preview does not change actual
dashboard widgets or save these preview choices.

Selecting the widget, a row, a column or an element highlights it in the
preview when it is visible. In a multi-widget preview, the selection is
highlighted in each tile where it appears.

The designer separates layout editing from color editing. The following
Light-mode screenshots show only the relevant controls in HP2023's app
settings. Open an image to inspect the controls more closely.

<a id="design-styles"></a>
### Designs

Select **Designs** to arrange widget elements and choose the preview
type, size, state, and theme. The full grid, including all rows and the
Unused area, is shown below.

[![Current widget design grid with rows, columns, elements and Unused area](images/widgets/designer-grid-current-light.png)](images/widgets/designer-grid-current-light.png)

**Screenshot:** The complete design editor, including the row and column
layout grid and the Unused area. Select an element before moving it.

### Themes

Select **Themes** to preview and edit colors independently of the
design. Choose a design and widget type for the preview.

[![Current Widget theme controls for border color, background and fill](images/widgets/designer-colors-current-light.png)](images/widgets/designer-colors-current-light.png)

**Screenshot:** Select Widget in a custom theme to see its border, background
and fill controls. The selected design determines how these colors appear.

## Arrange a design

Built-in designs include **Default**, **Centered**, **Dashboard**, **Focus**,
**Settings**, **Vertical**, **Small**, **Tiny**, **WidgetKeeper**, and
**Transitions**. Small and Tiny are designed for narrower widgets. The
Transitions preset adds elapsed and total time to the layout.

Each size has its own layout, organized into 1–10 rows and groups of columns.
Select **Widget** to choose the number of rows for the current size. Reducing
the number requires confirmation: removed rows lose their settings, their
elements move to Unused, and spanning columns are shortened. Undo restores
the previous layout.

Select the Widget bar, a row, column, or element to see its options.
Tap or click the selected item again to deselect it.
**Select the item first before dragging it.** Drag a row label to reorder rows,
the top line of a column to reorder columns within its row, or an element to
move it into a group. An insertion indicator shows where an element will land.
Move an element to **Unused** to remove it from that layout; drag it back to
restore it.

- Set each column's horizontal or vertical element arrangement, alignment,
  vertical alignment, width mode, and span.
- A row has four span units, including any units occupied by columns spanning
  down from earlier rows. Increasing a column span can reduce or remove other
  columns; reducing it adds empty one-unit columns at the row's end.
- A column can span multiple rows. It is shown across those rows in the
  editor, fits its content, and leaves fewer span units for their other
  columns. When space is needed, wider columns in affected rows are reduced
  before extra columns are merged. Review the affected rows after changing
  spans or row order.
- Fit-to-content columns take their natural width where space permits; other
  columns share remaining width according to their spans. Narrow content may
  be truncated.
- Set column gaps on a row, element gaps in a column and line height on
  applicable text elements. Leave an override empty to use its default.
- Set row alignment, top padding and visibility for inactive, paused, running
  and start-form-open states. A start-form timeout on a visible row can close
  the form automatically; the earliest configured timeout applies.
- Select an element to set an optional per-size size override. Leave it empty
  to use the app default. Configure start-field rows independently for timers
  and transitions, and optionally allow some elements to shrink on narrow widgets.
- For an **Icon**, **Duration**, **Elapsed duration**, **Total time** or
  **Status bar** element, enable **Reserve space when hidden** to keep its
  space in that size's layout when it is hidden or not applicable to the
  selected type. This helps keep other elements aligned across types and
  states. A hidden row itself does not reserve space.
- Set the size's height mode to **Auto**, **Minimum including input fields**,
  or **Minimum excluding input fields**. The latter can grow when the start
  form appears.

Rows and columns are configured per size and shared across states. Each size
also has a base element layout; state-specific element positions override the
base only where explicitly changed. Start-form positions inherit the inactive
layout before their own overrides. Check all relevant states and sizes after
editing. Start and Play / Resume are separate elements.

Use **Copy layout from** to copy another size's row count, layout and
positioning into the selected size. This replaces its layout after
confirmation, but leaves other size-specific settings, such as button text
and element sizes, unchanged.

### Widget border and padding

Select **Widget** in a custom design to set the border width and top, right,
bottom and left padding for each size. **Homey default** keeps the standard
frame or padding. An explicit border width of `0` removes the app-drawn
outline and frame rim or shadow; `1`–`20` pixels adds an outline. Existing
designs with previously saved zero widths retain their Homey frame.

Select **Widget** in a theme to set the outline color, with optional
state-specific overrides. The outline is drawn inside Homey's native frame;
the native frame's shadow cannot be restyled by the app.

For a shared multi-widget frame, the largest requested padding on each side
is used. The shared frame is borderless only when every design in that frame
requests it. With widget-style card separation, these rules apply separately
to each row.

## Button appearance

Select a button element to choose a round or square shape. The shape applies
to all widget sizes unless **Override for this size** is enabled. Disabling
the override restores the shared shape for that size.

Select a button element to configure its text separately for each widget size.
With **Use default text** checked, the translated default appears as a
placeholder. Uncheck it to enter custom text; custom text is the same in every
language. Leave it empty to show only the button icon.

## Status bar

Timer and transition designs can include a status bar. Configure its direction,
timer fill/empty behavior and optional transition step markers in the design;
set its background and fill colors in the theme. The preview uses sample
progress. The real widget uses the active chronograph's progress and, for
transitions, its actual step count. The bar is not displayed on stopwatches.

## Themes

Select the widget background or an element to edit its colors. Buttons have
separate background, border and text/icon colors. Select **None** for a
transparent background or no border. Set the base colors in the inactive
state; other states inherit those colors unless you override them. Choose
**Inherit** to remove an individual override. Colors are shared across widget
sizes. Preview combinations with different designs and states before saving.
The Cancel button retains its original theme border unless you choose a
specific border color or **None**.

Color selectors also offer a color picker and a HEX value in `#RRGGBB`
format. Widget backgrounds can use a solid fill or a top-to-bottom gradient;
other states inherit the base fill unless overridden. **App default** means
the element's normal appearance, not a global theme accent.

Choose the built-in **Settings** design and **Settings** theme together
for an appearance inspired by the chronograph list in app settings.
