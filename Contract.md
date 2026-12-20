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

kiwibi.Start(code, "1.0");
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

### Rules

- **Codes**: lowercase without accents, digits and `_`, a letter first, 40 characters at most. They are only valid for your board: two developers can pick the same one without clashing.
- **The shared vocabulary stays shared.** `temperature`, `humidity`, `motion`… keep the same meaning and unit everywhere: no need to describe them, and a different description is ignored. A command declared without a description (`OnOrder(name, function)`) also refers to that vocabulary.
- **Limits**: 16 KB for the contract, 64 measurements and events, 64 commands, 10 parameters per command, names of 60 characters on one line, units of 12 characters.
- **An incorrect contract is rejected as a whole**, and Kiwibi keeps the previous one. So check codes and limits. Beyond 16 KB, the component does not send it and says so in the board's log.
- **A program without `Describe`** publishes no contract: Kiwibi then forgets the one of a previous program.
- Names are shown as they are, in the language you choose.
