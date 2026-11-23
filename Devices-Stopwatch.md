# Stopwatch device

[Home](Home) · [Devices](Devices) · [Timer](Devices-Timer) · [Transition](Devices-Transition)

The Stopwatch device represents one named stopwatch. It is optional: create
and use stopwatches in Flows without adding a device.

## Contents

- [Before you add it](#before-you-add-it)
- [What it shows](#what-it-shows)
- [Controls](#controls)
- [Flowcards](#flowcards)
- [Example](#example)

## Before you add it

1. Create a Flow with **Start or replace stopwatch** or
   **Start or resume stopwatch** and enter a fixed name, such as `Workout`.
2. Save and enable the Flow so the name is available.
3. In Homey, choose **Add device → Chronograph → Stopwatch**, then select
   `Workout`.
4. Run the Flow to start the stopwatch.

The picker lists configured names for the selected type. A stopwatch named
`Workout` is separate from a timer or transition with the same name.

## What it shows

The **Duration** capability shows elapsed time in seconds. It updates while
the stopwatch is running and stays at its last value while paused. The
**Started** indicator means the stopwatch exists; it remains on while paused.
Stopping removes the active stopwatch.

![Flow action to get the elapsed duration of the Workout stopwatch](images/stopwatch-device-status-browser.png)

*The Flow action retrieves the elapsed duration of the named stopwatch.*


## Controls

![Stopwatch device Pause / Resume and Start / Stop controls](images/device-stopwatch-controls.png)

*Use the device controls to pause, resume, start or stop the stopwatch.*

- **Pause / Resume** freezes the elapsed time or continues from the paused
  value.
- **Start / Stop** stops the current stopwatch or starts it again using the
  arguments retained from its most recent start Flow.

Run the stopwatch from a Flow once before relying on its device Start control.
The device does not provide a form for entering a new stopwatch name. Use a
Flow if you want to start another stopwatch or change its name.

## Flowcards

Chronograph does not add device-scoped Flow cards. These app-level cards address the selected type and exact name; the optional device represents that same chronograph.

### Triggers

[Complete triggers index](Flows-Triggers)

| Card | Purpose |
| --- | --- |
| [Stopwatch is started](Flows-Triggers-stopwatch_started) | Starts the Flow when a new stopwatch starts; resuming does not count as a new start. |
| [Stopwatch is stopped](Flows-Triggers-stopwatch_stopped) | Starts the Flow when the stopwatch is explicitly stopped. |
| [Stopwatch reached a duration](Flows-Triggers-stopwatch_split) | Starts the Flow when the stopwatch crosses the selected elapsed-time threshold. |
| [Stopwatch is paused](Flows-Triggers-stopwatch_paused) | Starts the Flow when the running stopwatch is paused. |

### Conditions

[Complete conditions index](Flows-Conditions)

| Card | Purpose |
| --- | --- |
| [Stopwatch is running or not](Flows-Conditions-stopwatch_running) | Tests whether a matching stopwatch is currently running. |
| [Stopwatch longer or shorter than](Flows-Conditions-stopwatch_compare) | Tests whether the stopwatch's elapsed time is greater than the selected threshold. |

### Actions

[Complete actions index](Flows-Actions)

| Card | Purpose |
| --- | --- |
| [Start or replace stopwatch](Flows-Actions-stopwatch_start) | Creates or replaces the named stopwatch with the supplied start values. |
| [Resume stopwatch](Flows-Actions-stopwatch_resume_existing) | Resumes a matching paused stopwatch; it does not create one. |
| [Start or resume stopwatch](Flows-Actions-stopwatch_resume) | Starts the stopwatch if absent, resumes it if paused, and leaves it running if already active. |
| [Pause stopwatch](Flows-Actions-stopwatch_pause) | Pauses the named stopwatch without removing it. |
| [Adjust stopwatch](Flows-Actions-stopwatch_adjust_v2) | Adds or subtracts elapsed time on the named stopwatch. |
| [Stop stopwatch](Flows-Actions-stopwatch_stop) | Stops and removes the named stopwatch. |
| [Get the elapsed duration of a stopwatch](Flows-Actions-stopwatch_get_duration) | Returns elapsed stopwatch time in numeric and formatted Flow tokens. |
| [Stop all stopwatches](Flows-Actions-stopwatch_stop_all) | Stops and removes all active stopwatches at once. |


## Example

To track a workout, start the `Workout` stopwatch when the activity begins.
Pause it for a break and resume it afterward. Add
[Stopwatch reached a duration](Flows-Triggers-stopwatch_split) to notify you
when it passes a chosen threshold.

**Expected result:** the device displays elapsed seconds while the stopwatch
runs; pausing freezes the display and stopping removes the active instance.

For the shared pairing and control details, see [Devices](Devices). For Flow
examples, see [Examples](Examples).
