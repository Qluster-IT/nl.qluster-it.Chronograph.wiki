# Flows

[Home](Home) · [Getting started](Getting-Started) · [Examples](Examples) · [Troubleshooting](Troubleshooting)

Use Chronograph cards in regular Flows or Advanced Flows. All cards below are app-level: choose a stopwatch, timer or transition by its name. They work with the optional device types, but are not attached to an individual device.

## App flowcards

These tables list every current card, grouped by function and chronograph type. Select a card for its arguments, outputs, behavior, limitations and a worked example. Chronograph types are listed in the order **Stopwatches, Timers, Transitions**.

### Triggers

See the [complete triggers index](Flows/Triggers) or the [full triggers guide](Flow-Triggers).

#### Stopwatches

| Card | Purpose |
| --- | --- |
| [Stopwatch is started](Flows/Triggers/stopwatch_started) | Starts the Flow when a new stopwatch starts; resuming does not count as a new start. |
| [Stopwatch is stopped](Flows/Triggers/stopwatch_stopped) | Starts the Flow when the stopwatch is explicitly stopped. |
| [Stopwatch reached a duration](Flows/Triggers/stopwatch_split) | Starts the Flow when the stopwatch crosses the selected elapsed-time threshold. |
| [Stopwatch is paused](Flows/Triggers/stopwatch_paused) | Starts the Flow when the running stopwatch is paused. |

#### Timers

| Card | Purpose |
| --- | --- |
| [Timer is started](Flows/Triggers/timer_started) | Starts the Flow when a new timer starts; resuming does not count as a new start. |
| [Timer is finished](Flows/Triggers/timer_finished) | Starts the Flow when the timer reaches its target duration and finishes. |
| [Timer is stopped](Flows/Triggers/timer_stopped) | Starts the Flow when the timer is explicitly stopped. |
| [Timer reached an elapsed duration](Flows/Triggers/timer_elapsed) | Starts the Flow when the selected amount of time has elapsed since the timer started. |
| [Timer reached a remaining time](Flows/Triggers/timer_split) | Starts the Flow when the timer reaches the selected remaining-time threshold. |
| [Timer is paused](Flows/Triggers/timer_paused) | Starts the Flow when the running timer is paused. |

#### Transitions

| Card | Purpose |
| --- | --- |
| [Transition is started](Flows/Triggers/transition_started) | Starts the Flow when a new transition starts; resuming does not count as a new start. |
| [Transition is finished](Flows/Triggers/transition_finished) | Starts the Flow when the transition reaches its target duration and finishes. |
| [Transition is stopped](Flows/Triggers/transition_stopped) | Starts the Flow when the transition is explicitly stopped. |
| [Transition reached a step](Flows/Triggers/transition_split) | Starts the Flow at transition steps and provides the interpolated value and endpoint flags. |
| [Transition is paused](Flows/Triggers/transition_paused) | Starts the Flow when the running transition is paused. |

#### General

| Card | Purpose |
| --- | --- |
| [Every interval](Flows/Triggers/interval_elapsed) | Starts enabled Flows repeatedly at the selected interval. |

### Conditions

See the [complete conditions index](Flows/Conditions) or the [full conditions guide](Flow-Conditions).

#### Stopwatches

| Card | Purpose |
| --- | --- |
| [Stopwatch is running or not](Flows/Conditions/stopwatch_running) | Tests whether a matching stopwatch is currently running. |
| [Stopwatch longer or shorter than](Flows/Conditions/stopwatch_compare) | Tests whether the stopwatch's elapsed time is greater than the selected threshold. |

#### Timers

| Card | Purpose |
| --- | --- |
| [Timer is running or not](Flows/Conditions/timer_running) | Tests whether a matching timer is currently running. |
| [Timer longer or shorter than](Flows/Conditions/timer_compare) | Tests whether the timer has more than the selected time remaining. |

#### Transitions

| Card | Purpose |
| --- | --- |
| [Transition is running or not](Flows/Conditions/transition_running) | Tests whether a matching transition is currently running. |
| [Transition longer or shorter than](Flows/Conditions/transition_compare) | Tests whether the transition's elapsed time is greater than the selected threshold. |

#### General

| Card | Purpose |
| --- | --- |
| [A delay has passed](Flows/Conditions/delay_passed) | Waits for the selected duration, then lets the Flow continue. |

### Actions

See the [complete actions index](Flows/Actions) or the [full actions guide](Flow-Actions).

#### Stopwatches

| Card | Purpose |
| --- | --- |
| [Start or replace stopwatch](Flows/Actions/stopwatch_start) | Creates or replaces the named stopwatch with the supplied start values. |
| [Resume stopwatch](Flows/Actions/stopwatch_resume_existing) | Resumes a matching paused stopwatch; it does not create one. |
| [Start or resume stopwatch](Flows/Actions/stopwatch_resume) | Starts the stopwatch if absent, resumes it if paused, and leaves it running if already active. |
| [Pause stopwatch](Flows/Actions/stopwatch_pause) | Pauses the named stopwatch without removing it. |
| [Adjust stopwatch](Flows/Actions/stopwatch_adjust_v2) | Adds or subtracts elapsed time on the named stopwatch. |
| [Stop stopwatch](Flows/Actions/stopwatch_stop) | Stops and removes the named stopwatch. |
| [Get the elapsed duration of a stopwatch](Flows/Actions/stopwatch_get_duration) | Returns elapsed stopwatch time in numeric and formatted Flow tokens. |
| [Stop all stopwatches](Flows/Actions/stopwatch_stop_all) | Stops and removes all active stopwatches at once. |

#### Timers

| Card | Purpose |
| --- | --- |
| [Start or replace timer](Flows/Actions/timer_start_v2) | Creates or replaces the named timer with the supplied start values. |
| [Resume timer](Flows/Actions/timer_resume_existing) | Resumes a matching paused timer; it does not create one. |
| [Start or resume timer](Flows/Actions/timer_resume_v2) | Starts the timer if absent, resumes it if paused, and leaves it running if already active. |
| [Pause timer](Flows/Actions/timer_pause) | Pauses the named timer without removing it. |
| [Adjust timer](Flows/Actions/timer_adjust_v2) | Adds or subtracts elapsed time on the named timer. |
| [Stop timer](Flows/Actions/timer_stop) | Stops and removes the named timer. |
| [Get the duration of a timer](Flows/Actions/timer_get_duration) | Returns elapsed and remaining time in numeric and formatted Flow tokens. |
| [Stop all timers](Flows/Actions/timer_stop_all) | Stops and removes all active timers at once. |

#### Transitions

| Card | Purpose |
| --- | --- |
| [Start or replace transition](Flows/Actions/transition_start) | Creates or replaces the named transition with the supplied start values. |
| [Resume transition](Flows/Actions/transition_resume_existing) | Resumes a matching paused transition; it does not create one. |
| [Start or resume transition](Flows/Actions/transition_resume) | Starts the transition if absent, resumes it if paused, and leaves it running if already active. |
| [Pause transition](Flows/Actions/transition_pause) | Pauses the named transition without removing it. |
| [Adjust transition](Flows/Actions/transition_adjust) | Adds or subtracts elapsed time on the named transition. |
| [Stop transition](Flows/Actions/transition_stop) | Stops and removes the named transition. |
| [Get the duration of a transition](Flows/Actions/transition_get_duration) | Returns elapsed and remaining time in numeric and formatted Flow tokens. |
| [Stop all transitions](Flows/Actions/transition_stop_all) | Stops and removes all active transitions at once. |

## Related guides

- [Math expressions](Math-Expressions) for supported duration calculations.
- [Better Logic Library coding](BLL-Coding) for fields marked **BLL supported**.
- [Examples](Examples) for complete Flows with prerequisites, token connections and expected results.
- [Getting started](Getting-Started) for names, units and the first timer.
- [Devices](Devices) for the Stopwatch, Timer and Transition device types.
