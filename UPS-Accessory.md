Homebridge UPS exposes an accessory for each UPS device, with an _Outlet_ service, a _Battery_ service, and a _History_ service for Eve history.

## Outlet Service
The table below lists the characteristics of the _Outlet_ service,
mapped to the corresponding
[NUT variable(s)](https://networkupstools.org/docs/developer-guide.chunked/apas02.html).

Characteristic | NUT variable | RW | Description
-- | -- | -- | --
_On_ | `ups.state` | R | Indicates whether UPS is using mains power.<br>The characteristic is read/write, but changing it won't do anything.
_In Use_ | | R | Indicates whether `upsmon` clients are connected.
_Total Consumption_ | | R | Total lifetime consumption of devices powered through the UPS in kWh.<br>This is computed by Homebridge UPS for the benefit of Eve history, and only reflects the lifetime consumption while Homebridge UPS is running.
_Consumption_ | `ups.realpower.nominal`<br>`ups.load` | R | Current consumption of devices powered through the UPS in Watt.
_Voltage_ | `input.voltage` | R |The input voltage of the UPS device.
_Last Updated_ | | R | The date/time when Homebridge UPS last polled the UPS device through `upsd`.
_Mute_ | `ups.beeper.status` | RW | Whether the audible alarm is disabled or muted.
_Status Fault_ | `ups.state`<br>`ups.alarm` | R | Whether the UPS device reports an alarm.<br>The alarm message is logged as a warning to the Homebridge log and reported under _Last Event_.
_Last Event_ | `ups.test.result`<br>`ups.alarm` | R | The last test result and alarm message.<br>Issue _Identify_ from HomeKit to start a quick test.
_Lock Physical Controls_ | | RW | This dummy characteristic is required for Eve to show history for _On_.

Note that Apple's Home doesn't support all of HomeKit.
You need another HomeKit app, like [Eve](https://www.evehome.com/en/eve-app),
to use the full features of Homebridge UPS.

## Battery Service
The _Battery_ service has the following Characteristics:

Characteristic | NUT variable | RW | Description
-- | -- | -- | --
_Battery Level_ | `battery.charge` | R | Battery level in %.
_Charging State_ | `ups.state` | R | Whether battery is charging.
_Low Battery Threshold_ | `battery.charge.low`<br>`ups.state` | RW | Threshold for low battery alarm.<br>Reported as 100% when UPS device reports that battery needs to be changed, so battery alarm is visible in HomeKit.
_Status Low Battery_ | | R | Computed from _Battery Level_ and _Low Battery Threshold_.
_Voltage_ | `battery.voltage` | R | The battery voltage.
_Remaining Duration_ | `battery.runtime` | R | The expected remaining duration, when the UPS is on battery power.