# Multiple Chronographs widget

[Dashboard widgets](Widgets) · [Timer widget](Timer-Widget) ·
[Stopwatch widget](Stopwatch-Widget) · [Transition widget](Transition-Widget)

The Multiple Chronographs widget displays up to ten configured timers,
stopwatches, and transitions in one dashboard widget. Each entry has its own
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

When no layout size is selected, or **Automatic** is selected, an entry uses
Compact when it spans fewer columns than the widget and Normal when it spans
the full width. Selecting Compact, Normal, or Larger overrides this choice.
An unset column span uses one column.

**Row separation** can be off, show each row as a widget-style card, or draw a
line between rows. See [Dashboard widgets](Widgets#multiple-chronographs) for
the complete setting descriptions.

### Example entries

These dark-mode designer previews show the Default design and color scheme for
each type. Their arrangement illustrates a one-column Multiple Chronographs
widget; spacing and separation in the dashboard depend on its settings.

![Multiple Chronographs example in dark mode](images/widgets/multiple-chronographs-dark.png)

Each entry can use any design and color scheme shown on its type's page:
[Timer](Timer-Widget), [Stopwatch](Stopwatch-Widget), or
[Transition](Transition-Widget).

## Add and configure

Add the **Multiple Chronographs** widget to a Homey dashboard, then select the
chronographs and configure their columns, spans, designs, color schemes, and
other display options. See [Dashboard widgets](Widgets#multiple-chronographs)
for the setup steps and [Widget designer](Widget-Designer) to create custom
designs or schemes.
