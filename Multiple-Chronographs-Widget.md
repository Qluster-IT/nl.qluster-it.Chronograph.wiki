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

### Example layouts

These dark-mode examples use the default color scheme and automatic design
selection. The first image arranges designer previews in one column. In the
two-column layout the third entry wraps to a second row; in three columns all
three fit on one row. Since each entry spans one column, the automatic design
is **Small** in two columns and **Tiny** in three.

**One column**

![Multiple Chronographs widget in one column](images/widgets/multiple-chronographs-dark.png)

**Two columns**

![Multiple Chronographs widget in two columns](images/widgets/multiple-chronographs-2-columns-dark.png)

**Three columns**

![Multiple Chronographs widget in three columns](images/widgets/multiple-chronographs-3-columns-dark.png)

Each entry can use any design and color scheme shown on its type's page:
[Timer](Timer-Widget), [Stopwatch](Stopwatch-Widget), or
[Transition](Transition-Widget).

### Mixed designs and color schemes

These dark-mode examples use **Cards** row separation, with a different
built-in design and color scheme for each chronograph.

The first stack uses Timer: **Centered / Ocean**, Stopwatch: **Dashboard /
Forest**, and Transition: **Vertical / Sunset**.

![Three chronographs stacked with different designs and color schemes](images/widgets/multiple-chronographs-mixed-1-dark.png)

The second stack uses Timer: **Focus / Twilight**, Stopwatch: **Centered /
Amber**, and Transition: **Dashboard / Blossom**.

![Another stack of chronographs with different designs and color schemes](images/widgets/multiple-chronographs-mixed-2-dark.png)

## Add and configure

Add the **Multiple Chronographs** widget to a Homey dashboard, then select the
chronographs and configure their columns, spans, designs, color schemes, and
other display options. See [Dashboard widgets](Widgets#multiple-chronographs)
for the setup steps and [Widget designer](Widget-Designer) to create custom
designs or schemes.
