# Multiple Chronographs widget

[Dashboard widgets](Widgets) · [Stopwatch widget](Stopwatch-Widget) ·
[Timer widget](Timer-Widget) · [Transition widget](Transition-Widget)

The Multiple Chronographs widget displays up to ten configured stopwatches,
timers, and transitions in one dashboard widget. Each entry has its own
name, design, color scheme, size, and controls.

## Layout and appearance

Choose one to three columns and set the column span for each entry. Entries
wrap onto the next row when they do not fit. If no design is selected, the
widget chooses **Default** for an entry spanning the full widget width. In a
two-column layout, a one-column entry uses **Small**. In a three-column layout,
a two-column entry uses **Small** and a one-column entry uses **Tiny**. An
explicitly selected design, including Default, takes precedence.
Small and Tiny reserve space for start fields in Normal and Large layouts;
Compact can grow when the start form opens.

To keep elements aligned when a chronograph type lacks a **Duration** or
**Status bar**, enable **Reserve space when hidden** for that element in the
design size. See [Widget designer](Widget-Designer#arrange-a-design).

When no layout size is selected, or **Automatic** is selected, an entry uses
Compact when it spans fewer columns than the widget and Normal when it spans
the full width. Selecting Compact, Normal, or Larger overrides this choice.
An unset column span uses one column.

**Row separation** can be off, show each row as a widget-style card, or draw a
line between rows. See [Dashboard widgets](Widgets#multiple-chronographs) for
the complete setting descriptions.

### Example layouts

These dark-mode examples each show six chronographs in this order: Stopwatches,
then Timers, then Transitions. The one-column layout uses the normal default
design without row separation. In two columns, the widget automatically uses
**Small** designs and teal lines between rows. In three columns, it automatically
uses **Tiny** designs and separates rows into cards.

**One column — default design**

![Six chronographs in one column with the default design](images/widgets/multiple-chronographs-dark.png)

**Screenshot:** Six tiles in one column, using the default design and no row
separation.

**Two columns — automatic Small design and line separation**

![Six chronographs in two columns with Small designs and teal row separators](images/widgets/multiple-chronographs-2-columns-dark.png)

**Screenshot:** A two-column layout that selects Small designs for these
entries and draws teal separators between rows.

**Three columns — automatic Tiny design and card separation**

![Six chronographs in three columns with Tiny designs and card row separation](images/widgets/multiple-chronographs-3-columns-dark.png)

**Screenshot:** A three-column layout with Tiny designs and each row shown as
a separate card.

Each entry can use any design and color scheme shown on its type's page:
[Stopwatch](Stopwatch-Widget), [Timer](Timer-Widget), or
[Transition](Transition-Widget).

### Mixed designs and color schemes

Each dark-mode example shows two Stopwatches, then two Timers, then two
Transitions. The first uses **Cards** row separation and a different built-in
design and color scheme for each entry.

The entries use Stopwatch: **Dashboard / Forest** and **Centered / Amber**;
Timer: **Focus / Ocean** and **Settings / Blossom**; and Transition:
**Vertical / Sunset** and **Dashboard / Twilight**.

![Six chronographs with different designs and color schemes, separated into cards](images/widgets/multiple-chronographs-mixed-1-dark.png)

**Screenshot:** Cards separation with a different design and color scheme for
each stopwatch, timer and transition.

The second example mixes full-width, two-column, and one-column entries in a
three-column layout. It shows the default design at full width, automatic
**Small** and **Tiny** designs for narrower entries, and orange row-separation
lines.

![Six chronographs with mixed column spans, automatic designs, and orange row-separation lines](images/widgets/multiple-chronographs-mixed-2-dark.png)

**Screenshot:** Mixed column spans in a three-column layout, with automatic
Small and Tiny designs and orange row separators.

## Add and configure

Add the **Multiple Chronographs** widget to a Homey dashboard, then select the
chronographs and configure their columns, spans, designs, color schemes, and
other display options. See [Dashboard widgets](Widgets#multiple-chronographs)
for the setup steps and [Widget designer](Widget-Designer) to create custom
designs or schemes.
