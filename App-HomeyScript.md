# HomeyScript integration

[![The actual HomeyScript setup screen on the test Homey](images/homeyscript-chronograph-browser.png)](images/homeyscript-chronograph-browser.png)

*The actual HomeyScript setup screen on the test Homey. Install HomeyScript before using the code on this page; no script was installed or run for this capture.*

[Home](Home) · [API](API)

HomeyScript can read and control Chronograph through Homey's app API. It is an
optional alternative to the normal Flow cards.

## Set up and test

1. Install [HomeyScript](https://homey.app/a/com.athom.homeyscript/) and
   [create a test chronograph](Getting-Started).
2. Follow [Calling from HomeyScript](API#calling-from-homeyscript), starting
   with a read request.
3. Confirm the returned type, name and state match your test chronograph.
4. Try a harmless start or stop using the current [API reference](API).

Current individual endpoints use names, and generic individual endpoints
also need a type. Old ID-based paths are not the current interface.
Use HomeyScript's options-object methods rather than copying the Homey Apps
SDK client's different calling style.

Do not use an untested script to control an important timer or alarm.
