# Multiple Chronographs widget

[Dashboard widgets](Widgets) · [Stopwatch widget](Stopwatch-Widget) ·
[Timer widget](Timer-Widget) · [Transition widget](Transition-Widget)

Show up to ten configured stopwatches, timers and transitions in one
dashboard widget. Each entry has its own name, design, theme, size and
controls. An entry's controls affect only that chronograph.

## Layout and appearance

Choose one to three columns and set the column span for each entry.
Entries wrap to the next row when they do not fit. With no design selected,
a full-width entry uses **Default**. In two columns, a one-column entry uses
**Small**; in three columns, a two-column entry uses **Small** and a
one-column entry uses **Tiny**. Selecting a design explicitly overrides
that automatic choice, including when you select Default.

Small and Tiny reserve space for start fields in Normal and Large layouts;
Compact can grow when the start form opens. To keep entries aligned when a
type lacks a Duration or Status bar, enable **Reserve space when hidden**
for that element in the design size. See [the layout guide](Widget-Designer#arrange-a-design).

An automatic layout size uses Compact for entries narrower than the widget
and Normal for full-width entries. You can override that size. The complete
widget, not each individual entry, is about 350 pixels wide in the examples.
An unset column span uses one column.

**Row separation** can be None, widget-style rows, widget-style cards, or
Line. Row and card modes offer Normal, Small, or Tiny spacing. Line color
applies only to Line. Each grid row is as tall as its tallest entry.

### Example layouts

These are Light-mode captures of HP2023's live designer previews, not
running dashboard chronographs. Each shows one Stopwatch, one Timer and one
Transition, in that order. The preview shares one design across its three
sample entries; dashboard entries can select designs independently.

**One column — Default design, no row separation**

![Three sample chronographs in one column, captured at 350 pixels wide](images/widgets/multiple-current-1-light.png)

*Each chronograph spans the full width of this single-column preview.*

**Two columns — Small design and line separation**

![Stopwatch and Timer on the first row and Transition below in a two-column Small-design preview](images/widgets/multiple-current-2-light.png)

*The third entry wraps to a new row. The line separates rows.*

**Three columns — Tiny design and card separation**

![Three chronographs across one 350-pixel row using Tiny design and card separation](images/widgets/multiple-current-3-light.png)

*Narrow entries have less space for names. Use short alternative names or
fewer columns if labels become hard to read.*

### Mixed designs and themes

Choose a design and theme separately for each dashboard entry. You can also
mix full-width and narrower entries by changing their spans. A selected
design wins over the automatic Small/Tiny choice, so check that it fits the
space you give it. Compare the type-specific Light-mode galleries:
[Stopwatch](Stopwatch-Widget), [Timer](Timer-Widget) and
[Transition](Transition-Widget).

## Add and configure

1. Save enabled Flows containing the fixed names you want to display.
2. Add **Multiple Chronographs** to a Homey dashboard.
3. Select each chronograph's type and name in its numbered settings.
4. Choose columns, spans, optional alternative names, designs and themes.
   Leave unused entries empty.
5. Save the widget settings. Start a chronograph from its Flow and check the
   matching entry.

The multi-widget start form uses the last available Flow/API values; it has
no per-entry default-duration settings. Enter missing values before starting.
See [start-form defaults](Widgets#start-form-defaults) and
[the designer](Widget-Designer) for custom layouts.
