# home_hero — home page hero card

![Hero card](screenshots/hero.png)

Greeting (Good morning / afternoon / evening / night + date), weather (day/night icon, current temperature,
condition), today's min/max and sunrise/sunset, and an exception-driven alert chip row (see
`home_hero_alerts`, see below). Everything is configurable through props with this house's items as
defaults, so a page needs no config: add `widget:home_hero` in a full-width grid column.

## Props
| Group | Prop | Default | Description |
|---|---|---|---|
| Weather | `tempItem` | `Netatmo_Weather_Station_Outdoor_Temperature` | Current outdoor temperature |
| | `conditionItem` | `OpenWeatherMap_Forecast_API_Current_Condition` | Condition text |
| | `iconItem` | `…Forecasts_ForecastToday_Iconid` | OWM icon id (`03d`); day/night variant is chosen from sunrise/sunset |
| | `minItem` / `maxItem` | `…ForecastToday_Min/Maxtemperature` | Today's range |
| | `sunriseItem` / `sunsetItem` | `LocalSun_Rise_Start` / `LocalSun_Set_Start` | DateTime items |
| Behaviour | `weatherPage` | Outdoor page | Opened when the weather block (or a warning chip) is tapped |
| | `showSunTimes` | `true` | Show sunrise/sunset |
| | `name` | empty | Appended to the greeting |
| Doorbell | `doorbellLabelItem`, `doorbellTimeItem`, `doorbellSnapshotFolder`, `doorbellMinutes` | `GF_Entryway_Doorbell_LastEventLabel`, `…_LastEventTime`, `doorbell`, `10` | Chip "Person at the front door · 3 min ago" for N minutes after an event; tap opens the 4 latest snapshots (`snapshot.jpg`, `snapshot_1..3.jpg` in the folder, see doorbell_card) fullscreen. Empty time item = no chip |
| Alerts | `smokeGroup`, `weatherWarningsGroup`, `batteryGroup`, `firmwareGroup`, `humidityGroup`, `thingsGroup`, `pickupsGroup` | `gSmokeAlerts`, `gWeatherWarnings`, `gBatteryWarnings`, `gFirmwareUpdates`, `gHumidityWarnings`, `gThingWarnings`, `gWastePickups` | Passed to `home_hero_alerts`. `firmwareGroup` members are Switches (ON = update available) with `display` metadata `{device, location, updateVia, updateUrl}`; `updateVia` (e.g. `Shelly Manager`) is shown at the right of each sheet row, and a row with `updateUrl` opens that page when tapped |
| | `smokeActiveItem` | `SmokeAlarm_Active` | Switch that stays ON after a smoke alarm until it is cleared. The smoke chip shows while it is ON ("False alarm?" once the detectors are quiet); a tap asks for confirmation and sends OFF. Empty = chip only during the alarm, no action |

Look and feel (colours, chip order, greeting hours) is deliberately not configurable.

## Widget family — install all of these together
One logical widget, six definitions, all in [`widgets.yaml`](widgets.yaml) (openHAB's multi-widget `widgets:` map
format; each key is the widget UID). Main UI has no include mechanism and bottom sheets must be separate widgets. In the
widget editor create one widget per key (UID = key) and paste that entry's body. Only `home_hero` is placed on a page.

| UID | Role |
|---|---|
| `home_hero` | the card (place this one) |
| `home_hero_alerts` | chip row |
| `home_offline_devices` | offline sheet |
| `home_low_batteries` | battery sheet |
| `home_firmware_updates` | firmware-update sheet |
| `home_humidity` | humidity sheet |

Also needs the waste widgets (`waste_pickup_chips`, `waste_pickup_schedule`, `waste_pickup_row`) from
[`../waste_pickup_card/`](../waste_pickup_card/). The doorbell chip reads the snapshot folder written by the
[`../doorbell_card/`](../doorbell_card/) rule. On the page give the entry a `config` object
(`{}` is enough) or the editor shows no props.

## How it fits together
`home_hero` embeds `home_hero_alerts` (the chip row). Chips open bottom sheets: `home_low_batteries`, `home_firmware_updates`, `home_humidity`,
`home_offline_devices` and, for waste, `waste_pickup_schedule`; the doorbell chip opens the latest doorbell snapshots in the fullscreen photo browser. The
chips' data is prefetched with the page, so sheets open instantly. Chips and rows render through repeaters, so the page
editor shows exactly the chips that are currently active instead of every variant.

## Changelog

### Version 2.2.0

- Firmware sheet: a row whose item has `updateUrl` in its `display` metadata opens that page when tapped (e.g. the Shelly binding's Shelly Manager)

### Version 2.1.0

- Alerts: new firmware-update chip (blue, download icon + count) for the new prop `firmwareGroup` (default `gFirmwareUpdates`); a tap opens the new `home_firmware_updates` sheet listing each device, its location and where to install the update

### Version 2.0.0

- **BREAKING** Alerts: the doorbell chip opens the 4 latest snapshots in the fullscreen photo browser instead of the `doorbell_live` popup; prop `doorbellCamera` replaced by `doorbellSnapshotFolder` (default `doorbell`)

### Version 1.5.0

- Alerts: new prop `smokeActiveItem` — the smoke chip stays visible after the detectors go quiet and a tap, after a confirmation dialog, marks the alarm as false (sends OFF to the item; an openHAB rule restores the house)

### Version 1.4.1

- Alerts: humidity rows take the room name from the point's `display` metadata (`config.location`), falling back to the item label — humidity point labels are now plain `Humidity` (no room repeated), so the old `label.replace(' Humidity','')` would have shown `Humidity` for every room

### Version 1.4.0

- Offline sheet: each row's subtitle is the room of the Thing (`Hobby Room`) instead of the binding name, so identical devices (seven "Homematic Temperature Sensor") can be told apart. The room comes from `display` metadata (`config.location`) on the `Thing_*` status items, written from the Thing's location by the openHAB rule *Update Things Items*; things without a room (accounts, bridges, a few Hue items) still show the binding name. `home_offline_devices` row `k` is now the room

### Version 1.3.1

- Doorbell chip: the icon now tells the event (bell = rang, person, car, motion waves = other motion) and the text is only the time (`2 min ago` / `just now`); the event label moved into the icon

### Version 1.3.0

- Shorter chips: the icon says what it is, so smoke, batteries, humidity and offline chips show only the icon and a count (`🔋 2`); the doorbell chip is `Label · now / N min` (the event label is the information, "ago" dropped). The weather warning and waste chips keep their text because the text is the content. Tap targets and sheets are unchanged

### Version 1.2.0

- The humidity chip and its sheet only show **critical** humidity (above the per-item red threshold, chip in red). Elevated humidity no longer raises a chip — it only needs action when it stays elevated, which the threshold alert rules handle

### Version 1.1.0

- Doorbell chip: shows the last doorbell event for `doorbellMinutes` after it happened (new Doorbell props); tap opens the `doorbell_live` popup
- Editor-safe: chips are rendered through repeaters instead of `visible`, so the page editor shows only the active chips (no stacked duplicates)
- Metrics row (min/max, sunrise, sunset) left-aligned; card corners 18 px to match the other home page cards

### Version 1.0.0

- Initial release: greeting, weather, min/max and sun times; alert chips in urgency order (smoke, weather warnings, waste, batteries, humidity, offline) with detail sheets; every item and group is a prop
