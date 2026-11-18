# Examples

[Home](Home) · [Flows](Flows) · [Getting started](Getting-Started) · [Troubleshooting](Troubleshooting)

These examples use names and values you can change. Replace a device action
with the matching card for your own Homey device. Save and enable each Flow
before testing it.

## Contents

- [Before you start](#before-you-start)
- [Notify when a stopwatch reaches 30 minutes](#notify-when-a-stopwatch-reaches-30-minutes)
- [Try a timer with an Advanced Flow](#try-a-timer-with-an-advanced-flow)
- [Restart a timer when motion is detected](#restart-a-timer-when-motion-is-detected)
- [Pause and continue a timer without resetting it](#pause-and-continue-a-timer-without-resetting-it)
- [See transition values in Timeline](#see-transition-values-in-timeline)
- [Gradually dim a light](#gradually-dim-a-light)

## Before you start

- Install Chronograph on Homey.
- In the examples below, `Workout`, `Hall light`, `Oven` and
  `Living room dim` are sample names; choose your own fixed names.
- For a transition, the target device must accept a numeric value in the range
  you use. Many dim-level cards use `0` to `1`, but check your device's card.
- Save and enable a Flow containing a fixed name before selecting it for a
  device or widget. That configures the name; an active chronograph is
  created only when its start action runs. Dynamically resolved names do not
  become configured choices just because they were started.
- The screenshots show saved examples on Homey. The single-card screenshots
  come from Flows started manually; the sensor, light and notification cards
  described alongside them must be adapted to your own devices.
- Advanced Flows let you show several triggers and their actions together.
  You can also build the same patterns with separate regular Flows.

## Notify when a stopwatch reaches 30 minutes

**Prerequisites:** Chronograph and a Homey notification action.

1. Create an Advanced Flow. Connect a **Start** card, or a trigger for your
   chosen activity, to Chronograph → **Start or replace stopwatch**; Name
   `Workout`.
2. Add Chronograph → **Stopwatch reached a duration**; Name `Workout`,
   Duration `30`, Unit `minutes`. Connect it to a notification action with
   text such as `Workout has reached 30 minutes`.
3. Save and enable the Advanced Flow before starting the stopwatch. Wait for
   the threshold, or test with a shorter duration first.

![Homey Flow action starting the Workout stopwatch](images/example-start-stopwatch.png)

*The saved example starts or replaces the stopwatch named `Workout`.*

**Expected result:** the notification action runs when the stopwatch crosses
30 minutes. The threshold is attached when the stopwatch starts, so save and
enable the Advanced Flow before starting a new stopwatch.

**Card connections:** the threshold trigger needs no token connection for the
fixed notification text. If your message should include the chronograph name,
connect the trigger's **Name** token to the notification text.

## Try a timer with an Advanced Flow

This short example shows two timer events and their actions in one Advanced
Flow. It uses Homey's Timeline notifications rather than a physical device.

**Prerequisites:** Chronograph and access to Advanced Flow.

1. Create an Advanced Flow. Connect **Start** to Chronograph → **Start or
   replace timer**. Choose `Wiki demo timer` in **Pick**, or enter it in
   **Name** with **Pick** empty. Set Duration to `15` and Unit to `seconds`.
2. Add Chronograph → **Timer is started** for `Wiki demo timer`. Connect it
   to Timeline → **Create a notification**, with text `Wiki demo timer started`.
3. Add Chronograph → **Timer is finished** for the same name. Connect it to
   another **Create a notification** card with text `Wiki demo timer finished`.
4. Save and enable the Advanced Flow, then start it using its **Start** card.
   Check Homey's Timeline for both messages.

![Advanced Flow starting a timer and sending separate started and finished notifications](images/example-advanced-timer.png)

*The top branch starts the countdown; the two event branches create the
corresponding Timeline messages.*

**Expected result:** the started message appears when the timer starts and
the finished message appears about 15 seconds later. Each event starts its
own branch; no line is needed between the start action and the event cards.
No tokens are needed for the fixed message text.

## Restart a timer when motion is detected

Use this when each new motion event should give a light a fresh countdown.

**Prerequisites:** a motion sensor with a motion-detected trigger, a light
with on/off actions, and Chronograph.

1. Create an Advanced Flow. Connect your sensor's motion trigger to the
   light's on action and to Chronograph → **Start or replace timer**; Name
   `Hall light`, Duration `2`, Unit `minutes`.
2. Add Chronograph → **Timer is finished**; Name `Hall light`. Connect it to
   the light's off action.
3. Save and enable the Advanced Flow. Trigger motion, wait about one minute,
   then trigger motion again.

![Homey Flow action starting the Hall light timer for two minutes](images/example-start-hall-timer.png)

*The saved example starts or replaces `Hall light` with a two-minute countdown.*

**Expected result:** the second motion replaces the first countdown. The light
turns off about two minutes after the last motion, not two minutes after the
first one.

**Card connections:** the motion trigger starts the light-on and timer
actions. The timer-finished trigger separately starts the light-off action;
there is no output token to connect.

If your sensor already has a suitable “no activity for…” trigger, compare it
with a separate countdown before deciding which approach is simpler. This
pattern matches the scenario in the
[community timer-retrigger discussion](https://community.homey.app/t/chronograph-app-retrigger-timer/94936).

## Pause and continue a timer without resetting it

[![Start timer Oven: 20 minutes; Pause timer: freeze remaining time; Resume timer: continue remaining time; Start or replace instead resets the timer](images/pause-resume.svg)](images/pause-resume.svg)

*Connection illustration: pause without a fresh countdown. Follow the steps below for the exact fields and checks.*

**Prerequisites:** Chronograph and a timer named `Oven`.

1. Start `Oven` with **Start or replace timer**, Duration `20`, Unit `minutes`.
2. In the Flow where you need to pause it, add **Pause timer** for `Oven`.
3. When you are ready to continue, add **Resume timer** for `Oven`.

**Expected result:** pausing freezes the remaining time; resuming continues
from that point. The separate **Start or resume timer** action can create the
timer if it is absent, but it does not reset an already-running timer.

## See transition values in Timeline

Try a transition without connecting a physical device. This Advanced Flow
shows how to pass each step's value to another card.

**Prerequisites:** Chronograph and access to Advanced Flow.

1. Connect **Start** to Chronograph → **Start or replace transition**.
   Choose `Wiki demo transition` in **Pick**, or enter it in **Name** with
   **Pick** empty. Set From `0`, To `1`, Steps `3`, Duration `10` and Unit
   `seconds`.
2. Add Chronograph → **Transition reached a step** for the same name.
   Connect it to Timeline → **Create a notification**.
3. Enter `Wiki transition value: ` in the notification text and insert the
   trigger's **Transitionvalue** token after it.
4. Save and enable the Advanced Flow, then start it using its **Start** card.
   Check Homey's Timeline over the next 10 seconds.

![Advanced Flow passing the Transitionvalue token to a Timeline notification](images/example-advanced-transition.png)

*The step trigger sends its **Transitionvalue** token to the notification
text on the lower branch.*

**Expected result:** Timeline receives values `0`, `0.5` and `1`. The step
trigger starts its own branch each time; it does not need a line from the
start-transition action. The transition does not control a device unless you
connect its values to a device action.

## Gradually dim a light

**Prerequisites:** a dimmable light whose dim action accepts values from `0`
to `1`, and Chronograph.

1. Create an Advanced Flow. Add Chronograph → **Transition reached a step**;
   Name `Living room dim`. Connect it to your light's set-dim-level action.
   Connect the trigger's **Transitionvalue** token to the dim-level argument.
2. Connect a **Start** card, button, schedule or other event to Chronograph →
   **Start or replace transition**; Name `Living room dim`, From `0`, To `1`,
   Steps `11`, Duration `5`, Unit `minutes`.
3. Save and enable the Advanced Flow, then start the transition.

![Homey Flow action starting the Living room dim transition from zero to one](images/example-start-transition.png)

*The saved example starts `Living room dim` with 11 steps over five minutes.*

**Token mapping:** `Transition reached a step` → **Transitionvalue** →
light's dim-level argument. The **First step** and **Last step** flags are
optional; use them in additional conditions if you need actions only at an
endpoint.

**Expected result:** the Flow sends an initial value of `0`, intermediate
values as the transition advances, and a final value of `1`. The light changes
gradually if its driver accepts those values and can apply them at that rate.
The transition itself does not control the light; the step-trigger branch
connects the value to the device.

**Trade-off:** more steps can look smoother but ask Homey and the device
integration to perform more updates. The app limits the effective step count
for short transitions, and device response time can affect the visible result.
Test a short duration first.

The exact-name picker and token use are important when adapting older forum
examples; see the
[transition dimming discussion](https://community.homey.app/t/dimmen-in-der-chronograph-app-funktioniert-nicht/112217).

For more options, see the [Flow-card indexes](Flows) and
[troubleshooting](Troubleshooting).
