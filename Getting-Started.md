# Getting started

[Home](Home) · [Flows](Flows) · [Devices](Devices) · [Widgets](Widgets)

## Before you start

Install Chronograph on Homey. You can create named chronographs with Flow
cards; there is no separate setup step. For dashboard widgets, you need Homey
software **12.3.0 or later**. Widgets are not supported on Homey Cloud.

## Contents

- [Choose the right chronograph](#choose-the-right-chronograph)
- [Your first timer](#your-first-timer)
- [Names and the picker](#names-and-the-picker)
- [Time, pausing and restart](#time-pausing-and-restart)
- [Duration expressions](#duration-expressions)

## Choose the right chronograph

| Type | How it works | Example |
| --- | --- | --- |
| **Stopwatch** | Counts elapsed time upwards until you stop it. | Measure a workout. |
| **Timer** | Counts down from a duration. When it reaches the end, it finishes. | Run a fan for 10 minutes. |
| **Transition** | Advances through time from a start value to an end value, producing step values for Flows. | Gradually change a light setting. |

A transition does **not** operate a device by itself. A separate Flow must
listen for its steps and use the emitted value in the device action.

## Your first timer

Try a 15-second countdown without a physical device. This example uses an
Advanced Flow and Homey's Timeline notifications.

1. Connect a **Start** card to Chronograph's **Start or replace timer**.
   Choose or enter the name `Wiki demo timer`, set the duration to `15`, and
   choose `seconds`.
2. Add **Timer is started** and **Timer is finished** triggers for the same
   name. Connect each to a Timeline **Create a notification** action, with
   different messages.
3. Save and enable the Advanced Flow, then start it. Check Timeline for the
   start message and, about 15 seconds later, the finish message.

![Advanced Flow with a 15-second timer and two Timeline notification branches](images/example-advanced-timer.png)

*The start action and the two timer event branches are part of one Advanced Flow.*

See the [complete timer example](Examples#try-a-timer-with-an-advanced-flow)
for the exact messages and connections. You can also use separate regular
Flows for the start and event branches.

While the timer runs, check it under **Chronograph app settings →
Chronographs**. To display it as a Homey device or on a dashboard, add a
timer device or widget for the same name. See [Devices](Devices) and
[Widgets](Widgets).

## Names and the picker

Most cards have both a **Pick** field and a **Name** field. Select or type and
select a name in the picker, or enter a name in the text field. If both are
filled, **the picker takes precedence**. Names can appear in the picker after
the enabled Flow containing them has been saved. When using a token or a wildcard
pattern, use the name field and leave the picker empty.

Use the same type and name across the action and trigger cards that should work
together. Starting a chronograph with a name already in use for that type
replaces it. A paused chronograph still exists; a stopped or finished one does
not.

### Wildcards

Supported cards accept `*` in the name field to match zero or more characters;
for example, `Room *` can match `Room kitchen` and `Room hall`. This is useful
for matching trigger names and for pause, resume-existing, adjust and stop
operations. Running conditions can test whether **any** matching chronograph of
that type is running. Wildcard matching is case-sensitive. Wildcards are not names
for creating a new chronograph, and are not supported by every card.

## Time, pausing and restart

Durations can use milliseconds, seconds, minutes, hours or days where offered.
Pause freezes elapsed time; resume continues the existing chronograph. Stopping
removes it. Timers and transitions also finish and are removed at their target.
Chronographs are persisted across Homey restarts.

Starting, adjusting, stopping and pausing have different Flow events. In
particular, **resuming is not a new start event**. The started and finished
trigger cards are not interchangeable with stopped.

## Duration expressions

Supported duration fields on the current start, start-or-resume and adjust
cards use a restricted subset of MathJS for arithmetic and selected functions.
Examples:

```text
ceil(99.5) / 5
pick(1, 3, 5, 9) * 2
random(10, 30)
abs(-10)
```

Available functions are `abs`, `ceil`, `floor`, `round`, `random`, `min`,
`max` and `pick`. `random(min, max)` includes the lower bound but excludes
the upper bound. The selected unit applies to the evaluated result. You can
also use Flow tokens in these fields. See
[MathJS expressions in Flow cards](Math-Expressions) for supported cards,
functions, limitations and practical examples.
