# Chronograph manual

[![Stopwatch: measure elapsed time; Timer: count down to a finish event; Transition: pass each step value to a device; Use Flows, optional devices or widgets](images/chronograph-overview.svg)](images/chronograph-overview.svg)

*Connection illustration: three ways to follow time. Follow the steps below for the exact fields and checks.*

Chronograph adds named stopwatches, timers and transitions to Homey. Use them in
Flows to schedule actions, measure elapsed time, or gradually change a value.
You can monitor and control them from app settings, a Homey device, or a
dashboard widget.

| I want to… | Start here |
| --- | --- |
| Understand the three chronograph types | [Getting started](Getting-Started) |
| Create a timer, stopwatch or transition | [Getting started](Getting-Started) |
| Follow a complete Flow example | [Examples](Examples) |
| React when something starts, finishes or reaches a point | [Flow triggers](Flow-Triggers) |
| Test whether something is running or has passed a duration | [Flow conditions](Flow-Conditions) |
| Start, pause, adjust, resume or stop a chronograph | [Flow actions](Flow-Actions) |
| Browse every current Flow card | [Flows](Flows) |
| Calculate a duration using MathJS expressions and Flow tokens | [Math expressions](Math-Expressions) |
| Use Better Logic Library code in supported Flow fields | [BLL coding](BLL-Coding) |
| Monitor chronographs or change app settings | [App settings](App-Settings) |
| Add a Homey device to monitor and control a chronograph | [Devices](Devices) |
| Add and configure a dashboard widget | [Widgets](Widgets) |
| Create a widget design or color scheme | [Widget designer](Widget-Designer) |
| Integrate with scripts or another Homey app | [API reference](API) |
| Fix a problem with a Flow, device or widget | [Troubleshooting](Troubleshooting) |

## What can I build?

- **A stopwatch:** measure how long an activity takes, or react when it reaches a threshold.
- **A timer:** turn on a fan for 10 minutes and notify yourself when it finishes.
- **A transition:** gradually change a light's brightness using values produced at each step.

## For Homey app developers

The `chronograph-npm` package helps another Homey app retrieve Chronograph
data and listen for realtime updates. Install it with
`npm install chronograph-npm` and add the
`homey:app:nl.fellownet.chronograph` permission to your app. See the
[package on npm](https://www.npmjs.com/package/chronograph-npm) and its
[documentation and examples](https://github.com/Qluster-IT/nl.qluster-it.ChronographNPM#readme).

Chronographs are identified by their **type and name**. For example, a timer and
a stopwatch can both be called `Kitchen` without being the same chronograph.
They are created by Flow actions; a separate setup step is not required.

## Before you start

Install Chronograph on Homey and use its Flow cards in a Flow or Advanced Flow.
For dashboard widgets, this app requires Homey software **12.3.0 or later**;
widgets are not supported on Homey Cloud. Card names can differ in other
languages and between app versions.

> This manual follows the current Chronograph app source. Features available to
> you may differ depending on the app version installed on your Homey.
