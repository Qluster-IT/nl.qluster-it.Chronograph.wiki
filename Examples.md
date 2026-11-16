# Examples

[Home](Home) · [Flows](Flows) · [Getting started](Getting-Started) · [Troubleshooting](Troubleshooting)

These examples use names and values you can change. Replace a device action
with the matching card for your own Homey device. Save and enable each Flow
before testing it.

## Contents

- [Before you start](#before-you-start)
- [Notify when a stopwatch reaches 30 minutes](#notify-when-a-stopwatch-reaches-30-minutes)
- [Restart a timer when motion is detected](#restart-a-timer-when-motion-is-detected)
- [Pause and continue a timer without resetting it](#pause-and-continue-a-timer-without-resetting-it)
- [Gradually dim a light](#gradually-dim-a-light)

## Before you start

- Install Chronograph on Homey.
- In the examples below, `Workout`, `Hall light`, `Oven` and
  `Living room dim` are sample names; choose your own fixed names.
- For a transition, the target device must accept a numeric value in the range
  you use. Many dim-level cards use `0` to `1`, but check your device's card.
- A chronograph exists only after its start Flow runs. The name picker may
  need the Flow to be saved and enabled first.
- The screenshots show Chronograph actions from saved example Flows on Homey.
  Their **When** card is **This Flow is started**, so you can run them manually.
  The sensor, light and notification cards described below are examples to
  adapt to your own devices; they are not shown in these screenshots.

## Notify when a stopwatch reaches 30 minutes

**Prerequisites:** Chronograph and a Homey notification action.

1. Create and enable a Flow:
   - **When:** your chosen event, such as starting an activity.
   - **Then:** Chronograph → **Start or replace stopwatch**; Name `Workout`.
2. Create and enable another Flow:
   - **When:** Chronograph → **Stopwatch reached a duration**; Name
     `Workout`, Duration `30`, Unit `minutes`.
   - **Then:** send a notification such as `Workout has reached 30 minutes`.
3. Start the first Flow and wait for the threshold, or test with a shorter
   duration first.

![Homey Flow action starting the Workout stopwatch](images/example-start-stopwatch.png)

*The saved example starts or replaces the stopwatch named `Workout`.*

**Expected result:** the notification Flow runs when the stopwatch crosses
30 minutes. The threshold is attached when the stopwatch starts, so save the
enabled threshold Flow before starting a new stopwatch.

**Card connections:** the threshold trigger needs no token connection for the
fixed notification text. If your message should include the chronograph name,
connect the trigger's **Name** token to the notification text.

## Restart a timer when motion is detected

Use this when each new motion event should give a light a fresh countdown.

**Prerequisites:** a motion sensor with a motion-detected trigger, a light
with on/off actions, and Chronograph.

1. Create and enable a Flow:
   - **When:** your sensor detects motion.
   - **Then:** turn the light on.
   - **Then:** Chronograph → **Start or replace timer**; Name `Hall light`,
     Duration `2`, Unit `minutes`.
2. Create and enable a second Flow:
   - **When:** Chronograph → **Timer is finished**; Name `Hall light`.
   - **Then:** turn the light off.
3. Test it: trigger motion, wait about one minute, then trigger motion again.

![Homey Flow action starting the Hall light timer for two minutes](images/example-start-hall-timer.png)

*The saved example starts or replaces `Hall light` with a two-minute countdown.*

**Expected result:** the second motion replaces the first countdown. The light
turns off about two minutes after the last motion, not two minutes after the
first one.

**Card connections:** the sensor trigger starts the first Flow. In the second
Flow, the timer-finished trigger directly starts the light's off action; there
is no output token to connect.

If your sensor already has a suitable “no activity for…” trigger, compare it
with a separate countdown before deciding which approach is simpler. This
pattern matches the scenario in the
[community timer-retrigger discussion](https://community.homey.app/t/chronograph-app-retrigger-timer/94936).

## Pause and continue a timer without resetting it

**Prerequisites:** Chronograph and a timer named `Oven`.

1. Start `Oven` with **Start or replace timer**, Duration `20`, Unit `minutes`.
2. In the Flow where you need to pause it, add **Pause timer** for `Oven`.
3. When you are ready to continue, add **Resume timer** for `Oven`.

**Expected result:** pausing freezes the remaining time; resuming continues
from that point. The separate **Start or resume timer** action can create the
timer if it is absent, but it does not reset an already-running timer.

## Gradually dim a light

**Prerequisites:** a dimmable light whose dim action accepts values from `0`
to `1`, and Chronograph.

1. Create and enable a Flow:
   - **When:** Chronograph → **Transition reached a step**; Name
     `Living room dim`.
   - **Then:** your light → set dim level. Connect the trigger's
     **Transitionvalue** token to the dim-level argument.
2. Create a second Flow:
   - **When:** a button, schedule or other event you choose.
   - **Then:** Chronograph → **Start or replace transition**; Name
     `Living room dim`, From `0`, To `1`, Steps `11`, Duration `5`,
     Unit `minutes`.
3. Save and enable both Flows, then start the transition.

![Homey Flow action starting the Living room dim transition from zero to one](images/example-start-transition.png)

*The saved example starts `Living room dim` with 11 steps over five minutes.*

**Token mapping:** `Transition reached a step` → **Transitionvalue** →
light's dim-level argument. The **First step** and **Last step** flags are
optional; use them in additional conditions if you need actions only at an
endpoint.

**Expected result:** the Flow sends an initial value of `0`, intermediate
values as the transition advances, and a final value of `1`. The light changes
gradually if its driver accepts those values and can apply them at that rate.
The transition itself does not control the light; the first Flow connects the
value to the device.

**Trade-off:** more steps can look smoother but ask Homey and the device
integration to perform more updates. The app limits the effective step count
for short transitions, and device response time can affect the visible result.
Test a short duration first.

The exact-name picker and token use are important when adapting older forum
examples; see the
[transition dimming discussion](https://community.homey.app/t/dimmen-in-der-chronograph-app-funktioniert-nicht/112217).

For more options, see the [Flow-card indexes](Flows) and
[troubleshooting](Troubleshooting).
