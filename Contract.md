# Describing your board: the contract

Without a contract, Kiwibi only knows names from a board: their description must already be in its catalogue. With a contract, **the board describes itself**, and Kiwibi builds its page from that description: the model, measurements with their unit, and for each command the right button, slider, list or form. Nothing has to be added to Kiwibi.

```cpp
// The model. This call is what makes the contract published.
kiwibi.Describe("desk_lamp", "Desk lamp", "Workshop");

// A measurement and an event of this board's own.
kiwibi.DescribeMeasure({"glow", "Glow", "lm", 0});            // code, name, unit, decimals
kiwibi.DescribeEvent({"knocked", "Lamp knocked over", true});  // true: shown as a problem

// A command and its description: name, parameters, group.
kiwibi.OnOrder("glow_level", {"Level", {kiwibi::Number("value", 1, 100, "%")}, "Light"},
               [](const kiwibi::Fields& data) {
                   lamp.Set(atoi(data.at("value").c_str()));
                   kiwibi.SetState({{"glow_level", data.at("value")}});   // a setting: the board reports its value
                   return kiwibi::Done();
               });
kiwibi.OnOrder("mood", {"Mood", {kiwibi::Choose("value", {{"warm", "Warm"}, {"cold", "Cold"}})}, "Light"}, …);
kiwibi.OnOrder("blink", {"Blink", {}, "Light", "The lamp will blink."}, …);   // no parameter: a button

kiwibi.Start(code, "1.0.0");
```

Everything is declared before `Start`. The contract is published on every connection; Kiwibi only reads it again when it has changed.

### Command parameters

| Function | What Kiwibi shows | What the board receives |
|---|---|---|
| `Switch(code)` | a toggle | `on` or `off` |
| `Number(code, min, max, unit)` | a bounded field | a number, as text: `40` |
| `Choose(code, choices)` | buttons or a list, 20 choices at most | the code of the choice |
| `ChooseFrom(code, setting)` | a list whose choices the board publishes itself, one per line, in that setting (`SetState`) | the choice |
| `Text(code, length)` | a text field | the text |
| `Time(code)` | a time picker | `07:30` |
| `Days(code)` | the days of the week | `135`: Monday, Wednesday, Friday |
| `Color(code)` | a colour dot and a picker (0.5.0) | `ff8800`, at full intensity |
| `Of(kind, code)` | a kind newer than this component. A Kiwibi that does not know it shows a text field | depends on the kind |

Each parameter accepts `.Named("Time")`, for a name other than the command's, `.Optional()`, and `.Confidential()` (see below).

A command also has, in this order: a **group** (commands of the same group are shown in the same card), a **warning** to confirm before sending, a **lifetime** in seconds (30 by default: a lamp must not turn on an hour later), and the right to be **sent again** when the board comes back if it got no reply (do not grant it to a reboot). Its description, `about`, is set separately: `info.about = "…";`.

### Descriptions and confidential data (0.4.0)

Kiwibi may hand an account's data to an AI service (its assistant, its digest, the AI app a user links to their account). Two optional fields tell Kiwibi how to treat your board's data:

```cpp
// "about": what is measured, in one sentence.
kiwibi.DescribeMeasure({"gas", "Gas", "kΩ", 0, "Sensor resistance: the higher, the cleaner the air."});
// "confidential": goes to no AI service.
kiwibi.DescribeMeasure({"presence_level", "Presence", "%", 0, "", true});
kiwibi.DescribeEvent({"someone", "Someone", false, "", true});
// A command parameter: its value stays in Kiwibi.
kiwibi::OrderInfo note{"Message", {kiwibi::Text("text", 80).Confidential()}};
note.about = "Shows the text on the board's screen.";
kiwibi.OnOrder("note", note, …);
```

- **`about`** is shown under the chart or the command. **Kiwibi's assistant only reads it once an administrator of the account has read and accepted it**; if your program changes the text, it must be accepted again. One sentence on one line, 120 characters at most, with no web or e-mail address, tag, brace or invisible character. A description that breaks these rules is dropped, without rejecting the rest of the contract; the component says so in the board's log (`Contrat : description de « gas » ecartee…`).
- **`confidential`** keeps the data away from AI services: its values, its events, and the alerts about it. An administrator of the account may open it, device by device. It stays visible in Kiwibi like the rest.
- An older Kiwibi ignores both fields.

### Objects behind the board: elements (0.5.0)

A gateway carries other objects behind it: Zigbee bulbs, for example. Kiwibi shows them in a card of their own, one line per object, with its controls on the line. They are called **elements**.

```cpp
kiwibi.Describe("light_gateway", "Light gateway", "Workshop");

// The kind of object, then its commands. "Lights": the card's title in Kiwibi.
kiwibi.DescribeElementKind("light", "Light", "Lights");
kiwibi::OrderInfo level{"Brightness", {kiwibi::Number("value", 1, 100, "%")}};
level.lifetimeSeconds = 90;   // over the radio, a bulb may take more than a minute to answer
kiwibi.OnElementOrder("light", "brightness", level,
                      [](const std::string& order, const std::string& element, const kiwibi::Fields& data) {
                          zigbee.SetLevel(element, atoi(data.at("value").c_str()), order);   // goes over the radio
                          return kiwibi::Later();   // the answer will come later
                      });

// Later, when the bulb has answered (from any task):
kiwibi.Reply(order, kiwibi::Done());                         // or kiwibi::Refused("bulb unreachable")

// The full list of objects, in their current state: on every change.
kiwibi.SetElements({{"a4c138963672c25b", "light", "Living room", true, {{"on", "on"}, {"brightness", "80"}, {"white", "2700"}}, std::nullopt}});
```

- **`DescribeElementKind(kind, name, group)`** and **`OnElementOrder(kind, code, description, handler)`**: before `Start`, after `Describe`. Kiwibi calls the command `light.brightness`; the handler receives the command's id, the target object's id and the parameters.
- **`Later()`** says the command is on its way: Kiwibi shows it as "Sent" until the answer, given by **`Reply(command, result)`** before its lifetime ends. One answer per command. `Later()` is for element commands only.
- **`SetElements(list)`**: the full list. An object missing from it has been removed. Call it from any task, even before `Start`; it is sent on connection, then on every reconnection, at most once a second, and never when it has not changed. `false`: list refused (64 objects and 16 KB at most, unique ids).
- **An object's id** is stable: lowercase letters, digits and `_`, 40 characters at most, may start with a digit (a bulb's IEEE address fits). The **name** may change, or be empty: Kiwibi then shows the kind and the end of the id, "Light cd12".
- **`reachable`**: empty until the board knows; `false` greys the line out, with the last known state.
- **The state** is keyed by command code. For bulbs, Kiwibi knows `on` (`on` or `off`), `brightness` (1 to 100), `white` (in kelvins) and `color` (`ff8800`, without intensity): only one of the last two is in effect. The `name` and `remove` commands go into the line's menu; give `remove` a warning.
- **`Color(code)`**: a colour parameter, six lowercase hexadecimal digits. Kiwibi brings it to full intensity.
- **Kiwibi's assistant** reads the objects' names, but not their state, unless an administrator opens it. Mark the name parameter and the "unreachable" event as confidential.
- **Limits**: 8 kinds, 16 commands per kind.

### Category (0.6.0)

The board's main role, for its icon in Kiwibi. **One per board**, even if it does several things: a watch that plays the radio stays a watch, and its radio appears on its page with its commands.

```cpp
kiwibi.Describe("round", "Round watch");
kiwibi.SetCategory(kiwibi::Category::Watch);
```

| Code | Constant | For |
|---|---|---|
| `sensor` | `Category::Sensor` | sensor: temperature, humidity, air… |
| `motion` | `Category::Motion` | presence detector |
| `contact` | `Category::Contact` | door or window opening |
| `camera` | `Category::Camera` | camera |
| `light` | `Category::Light` | lamp, bulb |
| `plug` | `Category::Plug` | smart plug |
| `switch` | `Category::Switch` | switch, relay |
| `climate` | `Category::Climate` | heating, air conditioning, ventilation |
| `meter` | `Category::Meter` | electricity or water meter |
| `display` | `Category::Display` | screen |
| `watch` | `Category::Watch` | watch, clock |
| `radio` | `Category::Radio` | radio |
| `speaker` | `Category::Speaker` | speaker, doorbell |
| `gateway` | `Category::Gateway` | gateway to other devices |
| `other` | `Category::Other` | other |

- **Optional**: without it, Kiwibi guesses from the measurements, events and commands. An administrator can also choose it in Kiwibi; the board's own category wins.
- **An unknown category** blocks nothing: Kiwibi ignores it and accepts the contract. The component reports it in the board's log (`ContractWarnings`).
- A Kiwibi that does not know categories yet ignores this field.

### Versions (0.7.0)

The board sends Kiwibi two numbers, shown on its page: **your program's**, given to `Start`, and **this component's**, added by itself.

Give your program a version in the form `1.2.0` (three numbers), in the project's `CMakeLists.txt`, then pass it to `Start`:

```cmake
set(PROJECT_VER "1.2.0")
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
```

```cpp
#include "esp_app_desc.h"
kiwibi.Start(code, esp_app_get_description()->version);
```

Without `PROJECT_VER`, ESP-IDF uses the last git commit id (`3628ec0-dirty`). A version of another form is not refused: the component writes it in the board's log, and Kiwibi shows it as it is.

### Languages (0.8.0)

Everyone sees Kiwibi in their own language (French or English). The board's texts too, if it translates them: names, parameters, choices, warnings, groups, element kinds and descriptions.

```cpp
namespace Key = kiwibi::Key;
kiwibi.SetLanguage("fr");   // the language of the texts written above; French if nothing is said
kiwibi.Translate("en", {{Key::Name(), "Desk lamp"},
                        {Key::Signal("glow"), "Glow"},
                        {Key::About("glow"), "Light given out, measured by the lamp's sensor."},
                        {Key::Group("Lumière"), "Light"},
                        {Key::Order("mood"), "Mood"},
                        {Key::Choice("mood", "value", "warm"), "Warm"}});
```

| Key | The text |
|---|---|
| `Key::Name()` | the model's name (`Describe`) |
| `Key::Signal(code)`, `Key::About(code)` | a measurement's or event's name, its description |
| `Key::Order(code)`, `Key::OrderAbout(code)`, `Key::Warning(code)` | a command's name, its description, its warning |
| `Key::Parameter(command, parameter)`, `Key::Choice(command, parameter, choice)` | a parameter's or a choice's name |
| `Key::Group(name)` | a group of commands, by its name in the board's language |
| `Key::Kind(kind)`, `Key::Order("light.on")` | an element kind, one of its commands |

- **Optional**: what is not translated stays in the board's language.
- **The shared vocabulary is already translated** by Kiwibi: `temperature`, `reboot`… need nothing.
- A key that names no text, or a translation into the board's own language, is ignored without refusing the contract; the component reports it in the log (`ContractWarnings`).
- A translated description follows the same rule as the others (120 characters, no address or tag). If one of them changes, the consent given to the assistant lapses, as for the original description.
- Translations count towards the contract's 16 KB.
- An older Kiwibi ignores these two fields.

### The board's health (0.9.0)

Nothing to write: the component does it, so Kiwibi can tell whether a board crashes or has a weak Wi-Fi signal ("Fleet status" page).

- **At each startup**, the `restarted` event (`Event::Restarted`), with the reason in `reason`: `power_on`, `software` (restart asked by the program), `crash`, `watchdog` (program stuck), `brownout` (voltage too low), `sleep` (woken from deep sleep), `button` (reset button), `unknown`. It is kept like any event and sent at the first connection.
- **In the status** (`health`), at connection and then every 5 minutes: the Wi-Fi signal in dBm (`wifi`, absent without Wi-Fi), the seconds since startup (`uptime`) and the lowest free memory since startup, in bytes (`lowest_heap`).
- The Python, .NET and MicroPython examples send neither: these fields are optional. An older Kiwibi ignores them.

### Why the board could not connect (0.10.0)

When a board cannot reach Kiwibi, Kiwibi cannot know why: the board does not talk to it. So the component keeps the last connection error and sends it with the next successful connection, once, in `health.last_error`: `{"code":"wifi_password","count":37,"at":1798224291}` (`at`: Unix seconds, absent if the board did not know the time).

| Code | What happened |
|---|---|
| `wifi_not_found` | Wi-Fi network not found (name, 2.4 GHz band, distance) |
| `wifi_password` | Wi-Fi password refused |
| `no_ip` | joined the Wi-Fi, but got no IP address within 30 s |
| `dns` | server name not found |
| `tls` | encrypted link refused (certificate, board's clock) |
| `mqtt_refused` | Kiwibi refuses the key (board unlinked, new key created) |
| `mqtt_unreachable` | server unreachable |

```cpp
nvs_flash_init();
esp_event_loop_create_default();
kiwibi::WatchConnection();   // before Wi-Fi: otherwise its startup errors are not seen
// … connect the Wi-Fi, then kiwibi.Start(…) …

// On the board's web page or screen, when Kiwibi cannot be reached:
if (const auto last = kiwibi::LastConnectionError())
{
    printf("%s, %u times\n", kiwibi::CodeOf(last->error), static_cast<unsigned>(last->count));
}
```

- `Start` also calls `WatchConnection`: without the call before Wi-Fi, only the errors after `Start` are seen.
- The error is kept in non-volatile storage (NVS namespace `kiwibi`), even across restarts: written at the 1st, 2nd, 4th, 8th… repetition, so as not to wear the flash. Without `nvs_flash_init()`, it stays in RAM.
- While the board has no IP address, failures to reach the server are not recorded: the cause is already the Wi-Fi.
- Python, .NET and MicroPython fill the same field with what they know (`dns`, `tls`, `mqtt_refused`, `mqtt_unreachable`), in memory only: `last_error` (Python, MicroPython) or `LastError` (.NET).

### Rules

- **Codes**: lowercase without accents, digits and `_`, a letter first, 40 characters at most. They are only valid for your board: two developers can pick the same one without clashing.
- **The shared vocabulary stays shared.** `temperature`, `humidity`, `motion`… keep the same meaning and unit everywhere: no need to describe them, and a different description is ignored. A command declared without a description (`OnOrder(name, function)`) also refers to that vocabulary.
- **Limits**: 16 KB for the contract, 64 measurements and events, 64 commands, 10 parameters per command, names of 60 characters on one line, units of 12 characters.
- **An incorrect contract is rejected as a whole**, and Kiwibi keeps the previous one. So check codes and limits. Beyond 16 KB, the component does not send it and says so in the board's log.
- **A program without `Describe`** publishes no contract: Kiwibi then forgets the one of a previous program.
- Names are shown as they are, in the board's language, unless they are [translated](#languages-080).
