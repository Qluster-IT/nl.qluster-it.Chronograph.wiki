# Timer device

[Home](Home) · [Devices](Devices) · [Stopwatch](Devices-Stopwatch) · [Transition](Devices-Transition)

The Timer device represents one named countdown. It is optional: a Flow can
start and react to a timer without a device.

## Contents

- [Before you add it](#before-you-add-it)
- [What it shows](#what-it-shows)
- [Controls](#controls)
- [Flowcards](#flowcards)
- [Example](#example)

## Before you add it

1. Create a Flow with **Start or replace timer** or **Start or resume timer**.
   Enter a fixed name, such as `Kitchen fan`, and a positive duration.
2. Save and enable the Flow so the name is available.
3. In Homey, choose **Add device → Chronograph → Timer**, then select
   `Kitchen fan`.
4. Run the Flow to start the countdown.

The picker lists configured names for the selected type. A timer named
`Kitchen fan` is separate from a stopwatch or transition with the same name.

## What it shows

The **Duration** capability shows the time remaining, in seconds. It updates
while the timer is running and stays at the remaining value while paused. The
**Started** indicator means the timer exists; it remains on while paused.
When the countdown reaches zero, the timer finishes and is removed.

![Timer device status showing Started as No and no duration](images/device-timer-inactive-status.png)

*The status panel shows whether the timer exists and its remaining duration.*


## Controls

![Timer device Pause / Resume and Start / Stop controls](images/device-timer-controls.png)

*Use the device controls to pause, resume, start or stop the timer.*

- **Pause / Resume** freezes the countdown or continues it from the remaining
  time.
- **Start / Stop** stops the current timer or starts it using the arguments
  retained from its most recent start Flow.

Run the timer from a Flow once before relying on the device Start control. The
device does not provide a form for changing the duration. Use a Flow or the
[timer widget's start form](Widgets#start-form-defaults) to choose new values.

## Flowcards

Chronograph does not add device-scoped Flow cards. These app-level cards address the selected type and exact name; the optional device represents that same chronograph.

### Triggers

[Complete triggers index](Flows-Triggers)

| Card | Purpose |
| --- | --- |
| [Timer is started](Flows-Triggers-timer_started) | Starts the Flow when a new timer starts; resuming does not count as a new start. |
| [Timer is finished](Flows-Triggers-timer_finished) | Starts the Flow when the timer reaches its target duration and finishes. |
| [Timer is stopped](Flows-Triggers-timer_stopped) | Starts the Flow when the timer is explicitly stopped. |
| [Timer reached an elapsed duration](Flows-Triggers-timer_elapsed) | Starts the Flow when the selected amount of time has elapsed since the timer started. |
| [Timer reached a remaining time](Flows-Triggers-timer_split) | Starts the Flow when the timer reaches the selected remaining-time threshold. |
| [Timer is paused](Flows-Triggers-timer_paused) | Starts the Flow when the running timer is paused. |

### Conditions

[Complete conditions index](Flows-Conditions)

| Card | Purpose |
| --- | --- |
| [Timer is running or not](Flows-Conditions-timer_running) | Tests whether a matching timer is currently running. |
| [Timer longer or shorter than](Flows-Conditions-timer_compare) | Tests whether the timer has more than the selected time remaining. |

### Actions

[Complete actions index](Flows-Actions)

| Card | Purpose |
| --- | --- |
| [Start or replace timer](Flows-Actions-timer_start_v2) | Creates or replaces the named timer with the supplied start values. |
| [Resume timer](Flows-Actions-timer_resume_existing) | Resumes a matching paused timer; it does not create one. |
| [Start or resume timer](Flows-Actions-timer_resume_v2) | Starts the timer if absent, resumes it if paused, and leaves it running if already active. |
| [Pause timer](Flows-Actions-timer_pause) | Pauses the named timer without removing it. |
| [Adjust timer](Flows-Actions-timer_adjust_v2) | Adds or subtracts elapsed time on the named timer. |
| [Stop timer](Flows-Actions-timer_stop) | Stops and removes the named timer. |
| [Get the duration of a timer](Flows-Actions-timer_get_duration) | Returns elapsed and remaining time in numeric and formatted Flow tokens. |
| [Stop all timers](Flows-Actions-timer_stop_all) | Stops and removes all active timers at once. |


## Example

To switch off a fan after 10 minutes, start timer `Kitchen fan` for `10`
minutes in the same Flow that turns the fan on. In a separate Flow, use
[Timer is finished](Flows-Triggers-timer_finished) for `Kitchen fan` and
connect it to the fan's **Turn off** action.

**Expected result:** the device shows the remaining seconds. The fan turns off
when the timer finishes. If you stop the timer early, it does not count as
finished; use a separate [Timer is stopped](Flows-Triggers-timer_stopped)
Flow if early stopping should also turn off the fan.

For shared pairing and control details, see [Devices](Devices). For more
reproducible Flows, try the [15-second timer with Timeline notifications](Examples#try-a-timer-with-an-advanced-flow).
