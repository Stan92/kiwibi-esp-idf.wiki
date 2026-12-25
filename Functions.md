# Functions

| Function | Purpose |
|---|---|
| `OnOrder(name, function)` | declares a command. Kiwibi only offers declared commands, in this order |
| `Start(code, version)` | connects, then reconnects by itself after an outage. `version` is your program's version, in the form `1.2.0`: see [Versions](Contract#versions-070) |
| `Stop()` | announces that the board is leaving, then disconnects. Also call it before a deliberate restart |
| `IsConnected()` | tells whether the board is currently connected |
| `Measure(values)` | sends numbers |
| `Report(name, data)` | reports an event; the data is optional |
| `SendPhoto(id, time, name, data, image, size)` | sends an event with its JPEG photo, 256 KB at most |
| `OnPhotoAnswered(function)` | tells whether a photo was stored or rejected |
| `SetState(values)` | publishes the state of actuators and settings. Sends nothing if nothing changed |
| `Describe(model, name, maker)` | publishes the board's [contract](Contract) |
| `SetCategory(category)` | gives the board's main role, for its [icon](Contract#category-060) |
| `SetLanguage(language)`, `Translate(language, texts)` | the language of the board's texts, and their [translations](Contract#languages-080) |
| `OnOrder(name, description, function)` | declares a command and describes it to Kiwibi |
| `DescribeMeasure(…)`, `DescribeEvent(…)` | describes a measurement or an event that is not in the catalogue |
| `DescribeElementKind(…)`, `OnElementOrder(…)` | describes a kind of [element](Contract#objects-behind-the-board-elements-050) (a bulb) and its commands |
| `SetElements(list)` | announces the list of elements and their state |
| `kiwibi::WatchConnection()` | watches the Wi-Fi to know [why the board does not connect](Contract#why-the-board-could-not-connect-0100); before Wi-Fi |
| `kiwibi::LastConnectionError()` | the last connection error, to show on the board |
| `Reply(command, result)` | answers an element command whose handler returned `Later()` |

### Names

The names below come from the Kiwibi catalogue, its shared vocabulary, where each quantity has its unit, so the unit is never sent. For everything else, the board [describes itself](Contract).

- **Measurements**: `temperature` (°C), `humidity` (%), `pressure` (hPa), `light` (lux), `sound` (dB), `gas_resistance` (Ω), `gas_level` (%), `chip_temperature` (°C), `storage_free` (%), `battery` (%, 0 to 100), `battery_voltage` (V).
- **Events**: `motion`, `gas_alarm`, `window_open`, `air_poor`, `moved`, `person`, `snapshot`.
- **Commands**: `notify`, `drawing`, `switch`, `reboot`, `shutdown`, `ask`, and settings such as `volume`, `brightness` or `alarm`.

Two sensors of the same quantity on one board are told apart with a dot: `temperature.outside`. Adding names to the catalogue does not require changing this component.

Since 0.6.0, `kiwibi/Vocabulary.h` (included by `Client.h`) provides them as constants: `kiwibi::Measure::Temperature`, `kiwibi::Event::Motion`… A typo does not compile. A name added to Kiwibi after this version is written out in full.

### Settings

A setting is a command whose current value is published by the board:

- one parameter: the value is named after the command, `volume` → `40`;
- several: the command name, then the parameter name, `alarm_time` → `07:30`.

Values are text: `on` or `off`, a number, a time such as `07:30`, or days such as `135` for Monday, Wednesday and Friday.

Also call `SetState` when the setting is changed on the board itself: Kiwibi always shows what the board publishes.

### Good to know

- Call `Start`, `Stop`, `Measure`, `Report` and `SendPhoto` from one single task. `SetState` may also be called from a command's function.
- A command's function runs in the MQTT client's task: it must return quickly, and protect whatever it shares with the rest of the program.
- For `reboot`, record the request and restart a little later, so that the reply has time to leave.
- Set the board's clock (SNTP): otherwise Kiwibi uses the time of reception, and the board cannot discard an outdated command.
