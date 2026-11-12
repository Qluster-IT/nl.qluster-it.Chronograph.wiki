# Chronograph API

[Home](Home) · [Flow actions](Flow-Actions) · [Widgets](Widgets)

Chronograph exposes a Homey app API for listing, inspecting, pausing, resuming
and stopping active timers, stopwatches and transitions. This page also
describes the separate widget-scoped API used by Chronograph's widgets.

The app ID is **`nl.fellownet.chronograph`**. Paths in this reference are
relative to the relevant Homey API client, not standalone internet URLs. The
app's API endpoints are not public: callers must use Homey's authorized API
mechanisms. Keep credentials private; do not put tokens in scripts shared
with others. Homey's Apps SDK documentation states that apps on Homey Cloud
cannot expose a Web API.

## Calling the app API

### From HomeyScript

Install HomeyScript on your Homey and run a script such as:

```javascript
const app = await Homey.apps.getApp({ id: 'nl.fellownet.chronograph' });
const timers = await app.get({ path: '/timers/' });
console.log(timers);
```

The result contains active timer instances, not all configured timer names.
For example, list the running timers and their remaining seconds:

```javascript
const app = await Homey.apps.getApp({ id: 'nl.fellownet.chronograph' });
const timers = await app.get({ path: '/timers/' });

for (const timer of timers) {
  if (timer.running) {
    console.log(timer.name, (timer.targetDuration - timer.duration) / 1000);
  }
}
```

Elapsed and target durations are snapshots taken when the request runs; a
running timer continues advancing after the response. A paused timer also
appears in the list, but `running` is `false`.

The app object returned by HomeyScript's `Homey.apps.getApp` is a HomeyAPI app
object. Its methods take an options object:

| Method | Options | Purpose |
| --- | --- | --- |
| `app.get` | `{ path }` | GET an endpoint. |
| `app.put` | `{ path, body }` | PUT JSON data to an endpoint. |
| `app.delete` | `{ path }` | DELETE an endpoint. |
| `app.post` | `{ path, body }` | POST data where an endpoint supports it. |
| `app.call` | `{ method, path, body }` | Call an endpoint using an explicit HTTP method. |

These methods return promises. Chronograph's app API does not expose a POST
endpoint. See the [HomeyAPI app reference](https://athombv.github.io/node-homey-api/HomeyAPIV3Local.ManagerApps.App.html).
Older examples using `apiGet` or `apiDelete` are obsolete; the returned
collection is already an array, so it does not need `JSON.parse`.

For example, pause the first running timer, then resume it:

```javascript
const app = await Homey.apps.getApp({ id: 'nl.fellownet.chronograph' });
const timers = await app.get({ path: '/timers/' });
const timer = timers.find(item => item.running);
if (timer) {
  const path = '/timers/' + encodeURIComponent(timer.id);
  await app.put({ path, body: { running: false } });
  await app.put({ path, body: { running: true } });
}
```

To stop a specific active timer using its ID, use
`await app.delete({ path: '/timers/' + encodeURIComponent(id) })`. For
example, `app.call({ method: 'GET', path: '/timers/' })` is the general
equivalent of `app.get({ path: '/timers/' })`. A timer can finish between
the list request and a later operation, so callers should handle errors.

### From another Homey app

Declare the permission `homey:app:nl.fellownet.chronograph` in the calling
app's manifest, then use the Homey Apps SDK's app API client. This client is
different from the HomeyAPI app object used by HomeyScript and takes a path
string rather than an options object:

```javascript
const chronographApi = this.homey.api.getApiApp('nl.fellownet.chronograph');
if (!await chronographApi.getInstalled()) {
  throw new Error('Chronograph is not installed');
}
const timers = await chronographApi.get('/timers/');
this.log(timers);
```

See Homey's [Web API documentation](https://apps.developer.homey.app/advanced/web-api)
for permissions, client methods and authentication. API availability depends
on the installed Chronograph version.

## App API endpoint reference

All collection endpoints below return **active instances**, including paused
instances. Stopped or finished instances are no longer active.

| Method | Path | Description | Result |
| --- | --- | --- | --- |
| `GET` | `/timers/` | List active timers. | Array of chronograph objects. |
| `GET` | `/timers/:id` | Get one active timer by ID. | Chronograph object. |
| `PUT` | `/timers/:id` | Pause or resume by ID. | Updated chronograph object. |
| `DELETE` | `/timers/:id` | Stop by ID. | `true`. |
| `GET` | `/stopwatches/` | List active stopwatches. | Array of chronograph objects. |
| `GET` | `/stopwatches/:id` | Get one active stopwatch by ID. | Chronograph object. |
| `PUT` | `/stopwatches/:id` | Pause or resume by ID. | Updated chronograph object. |
| `DELETE` | `/stopwatches/:id` | Stop by ID. | `true`. |
| `GET` | `/transitions/` | List active transitions. | Array of chronograph objects. |
| `GET` | `/transitions/:id` | Get one active transition by ID. | Chronograph object. |
| `PUT` | `/transitions/:id` | Pause or resume by ID. | Updated chronograph object. |
| `DELETE` | `/transitions/:id` | Stop by ID. | `true`. |
| `GET` | `/chronographs/` | List all active instances of all three types. | Array of chronograph objects. |
| `GET` | `/chronographs/:id` | Get one active instance by ID. | Chronograph object. |
| `PUT` | `/chronographs/:id` | Pause or resume by ID. | Updated chronograph object. |
| `DELETE` | `/chronographs/:id` | Stop by ID. | `true`. |
| `GET` | `/allchronographs/` | List configured names grouped by type, whether currently active or not. | Object of name arrays. |

Use the ID returned by a collection request as `:id`; it is not the displayed
name. URL-encode the ID when constructing a path. Type-specific collection
endpoints filter by type, but the individual app API endpoints look up by ID
without independently checking the type. Always use an ID obtained from the
matching collection, or use `/chronographs/:id` for a type-independent lookup.

`GET /allchronographs/` returns names, **not IDs or active-state objects**.
Its keys depend on the app's configuration; for example:

```json
{
  "timer": ["Kitchen fan"],
  "stopwatch": ["Workout"],
  "transition": ["Living room dim"]
}
```

Names may come from saved Flow card arguments or saved start values. This
listing is not a guarantee that a chronograph is currently running or that
the name has an active ID in the other collection endpoints.

### Chronograph object

An active-instance response contains these fields:

| Field | Meaning |
| --- | --- |
| `id` | Identifier for the active instance's type and name. |
| `name` | Chronograph name. |
| `data` | Type-specific data. `type` identifies the type; transitions also contain `from`, `to` and effective `steps`. Saved `flowValues` may be present. |
| `duration` | Elapsed time in **milliseconds**, including for timers. |
| `targetDuration` | Target duration in **milliseconds** for timers and transitions. Stopwatches have no target; non-finite numeric values can appear as `null` in JSON. |
| `running` | `true` when running, `false` when paused. |

For a timer or transition, subtract `duration` from `targetDuration` to find
remaining milliseconds. A transition's `steps` may be lower than the requested
count for very short durations. The contents of `data` are implementation
details and can vary by type, creation method and app version.

### Pause and resume

Send a JSON body containing an explicit boolean:

```json
{ "running": false }
```

Use `false` to pause and `true` to resume. The updated object is returned.
Sending the current state leaves it unchanged. Always supply a boolean:
the app API uses the value's JavaScript truthiness, so omitting it or sending
a string such as `"false"` can cause an unintended action.

For example, in the Chronograph app's own settings page, Homey's API bridge
uses the following callback form:

```javascript
Homey.api('PUT', '/chronographs/' + encodeURIComponent(id),
  { running: false }, (error, updated) => {
    if (error) {
      console.error(error);
      return;
    }
    console.log(updated);
  });
```

Here `id` must be an ID from an active collection response. The settings-page
bridge is not the same client as HomeyScript or the widget API.

### Stop and errors

`DELETE` stops the instance and returns `true`. An individual `GET`, `PUT` or
`DELETE` for an ID that is no longer active throws an `entity not found`
error. An instance can finish or be stopped between listing and updating it,
so handle errors in your caller. Treat a stop as a destructive operation:
it removes the active instance rather than pausing it.

The app API has no `POST` start or adjust endpoint. Start or adjust an instance
using [Flow actions](Flow-Actions). The widget-only start endpoint below is a
different API and is not an app API route.

## Widget-scoped API

Each Chronograph widget has its own Homey widget API. These endpoints are
called from the widget with its own `Homey.api` bridge; they are **not**
interchangeable with the similarly named app API endpoints above. Each widget
is restricted to its own type and configured names.

| Widget | Get configured instance | Start | Pause / resume | Stop |
| --- | --- | --- | --- | --- |
| Timer | `GET /timer/:id` | `POST /timer/:id/start` | `PUT /timers/:id` | `DELETE /timers/:id` |
| Stopwatch | `GET /stopwatch/:id` | `POST /stopwatch/:id/start` | `PUT /stopwatches/:id` | `DELETE /stopwatches/:id` |
| Transition | `GET /transition/:id` | `POST /transition/:id/start` | `PUT /transitions/:id` | `DELETE /transitions/:id` |

Each widget also exposes `GET /widget-styles`, returning the saved design and
color-scheme collection. An ID must identify a configured chronograph of the
widget's type, even for an inactive instance.

### Widget GET response

The response contains `id`, `name`, `type`, `active`, `running`, `duration`,
`targetDuration` and `defaults`. Durations are in milliseconds. An inactive
configured instance has `active: false`, `running: false`, `duration: 0` and
`targetDuration: null`; an active transition also includes its effective
`steps`. `defaults` can contain `time`, `unit`, `from`, `to` and `steps`
from saved Flow/API start values or a saved start card. Values may be absent.
As with the app API, stopwatches have no target duration.

### Widget start body

| Field | Types | Meaning |
| --- | --- | --- |
| `time` | Timer, transition | Required number or numeric string, at least `1` in the selected unit. |
| `unit` | Timer, transition | `milliseconds`, `seconds`, `minutes`, `hours`, or `days`. Defaults to `seconds` when omitted. |
| `from` | Transition | Required numeric start value. |
| `to` | Transition | Required numeric end value. |
| `steps` | Transition | Required step count, at least `2`; effective steps may be limited for short durations. |

The stopwatch start needs no fields; send an empty object. For example, from
a timer widget, with `id` set to the selected configured timer's ID:

```javascript
const started = await Homey.api(
  'POST', '/timer/' + encodeURIComponent(id) + '/start',
  { time: 10, unit: 'minutes' }
);
console.log(started);
```

The start response is `true`. The instance must not already be active; an
active or paused instance must be stopped before a new widget start. A widget
start does not overwrite the saved Flow/API defaults. The widget API expects
a numeric duration, not a math expression.

Widget `PUT` requires a JSON body with a **boolean** `running` property; it
rejects missing or non-boolean values. `DELETE` stops the active instance and
returns `true`. Both operations require an active instance. Unknown configured
IDs, wrong types, inactive operations, already-active starts and invalid
input produce errors; handle them in the widget.
