# Flow cards: conditions

[Home](Home) · [Triggers](Flow-Triggers) · [Actions](Flow-Actions)

Conditions are the **And** part of a Flow. Homey can invert a condition when you
need the opposite result. For named cards, use the same type and name as the
chronograph you started.

Browse the [Conditions index](Flows/Conditions) for a dedicated page for
every current condition card.

## Contents

- [Is running](#is-running)
- [Compare a duration](#compare-a-duration)
- [A delay has passed](#a-delay-has-passed)

## Is running

**Stopwatch is running or not**, **Timer is running or not**, and **Transition
is running or not** test whether the named chronograph is currently running.
A paused chronograph exists but is not running. A nonexistent one is also not
running.

For wildcard names, the condition is true if **at least one** matching
chronograph of that type is running. For example, `Room *` checks all matching
room timers when used on the timer condition.

**Example:** When motion is detected, check whether timer `Hall light` is
running. Use the inverted condition to start the timer only if it is not running.
Remember that an already paused timer also meets “not running”; use a different
Flow if you need to treat paused timers separately.

## Compare a duration

| Condition | Duration compared |
| --- | --- |
| **Stopwatch longer or shorter than** | Elapsed time. |
| **Timer longer or shorter than** | Remaining countdown time. |
| **Transition longer or shorter than** | Elapsed time. |

Select the name, threshold and unit. The underlying comparison is strictly
**greater than**; use Homey's inverted condition for the opposite result.
An exact threshold is therefore not greater than itself. These cards need an
existing chronograph and report an error if it does not exist.

**Example:** When a button is pressed, check whether the `Oven` timer has more
than 2 minutes remaining before showing an early reminder.

## A delay has passed

**A delay has passed** waits for the selected duration before the condition
resolves. It is not a named timer and does not check the state of a chronograph.
Use it when the Flow itself needs to wait.
