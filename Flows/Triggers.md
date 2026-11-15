# Triggers

[Home](Home) · [Flows](Flows)

This index links to every current **triggers** card page. The older [full triggers guide](Flow-Triggers) remains available with broader usage advice.

## Contents

- [Stopwatches](#stopwatches)
- [Timers](#timers)
- [Transitions](#transitions)
- [General](#general)

## Stopwatches

| Card | Purpose |
| --- | --- |
| [Stopwatch is started](Flows/Triggers/stopwatch_started) | Starts the Flow when a new stopwatch starts; resuming does not count as a new start. |
| [Stopwatch is stopped](Flows/Triggers/stopwatch_stopped) | Starts the Flow when the stopwatch is explicitly stopped. |
| [Stopwatch reached a duration](Flows/Triggers/stopwatch_split) | Starts the Flow when the stopwatch crosses the selected elapsed-time threshold. |
| [Stopwatch is paused](Flows/Triggers/stopwatch_paused) | Starts the Flow when the running stopwatch is paused. |

## Timers

| Card | Purpose |
| --- | --- |
| [Timer is started](Flows/Triggers/timer_started) | Starts the Flow when a new timer starts; resuming does not count as a new start. |
| [Timer is finished](Flows/Triggers/timer_finished) | Starts the Flow when the timer reaches its target duration and finishes. |
| [Timer is stopped](Flows/Triggers/timer_stopped) | Starts the Flow when the timer is explicitly stopped. |
| [Timer reached an elapsed duration](Flows/Triggers/timer_elapsed) | Starts the Flow when the selected amount of time has elapsed since the timer started. |
| [Timer reached a remaining time](Flows/Triggers/timer_split) | Starts the Flow when the timer reaches the selected remaining-time threshold. |
| [Timer is paused](Flows/Triggers/timer_paused) | Starts the Flow when the running timer is paused. |

## Transitions

| Card | Purpose |
| --- | --- |
| [Transition is started](Flows/Triggers/transition_started) | Starts the Flow when a new transition starts; resuming does not count as a new start. |
| [Transition is finished](Flows/Triggers/transition_finished) | Starts the Flow when the transition reaches its target duration and finishes. |
| [Transition is stopped](Flows/Triggers/transition_stopped) | Starts the Flow when the transition is explicitly stopped. |
| [Transition reached a step](Flows/Triggers/transition_split) | Starts the Flow at transition steps and provides the interpolated value and endpoint flags. |
| [Transition is paused](Flows/Triggers/transition_paused) | Starts the Flow when the running transition is paused. |

## General

| Card | Purpose |
| --- | --- |
| [Every interval](Flows/Triggers/interval_elapsed) | Starts enabled Flows repeatedly at the selected interval. |

[Back to all Flow cards](Flows) · [Examples](Examples) · [Troubleshooting](Troubleshooting)
