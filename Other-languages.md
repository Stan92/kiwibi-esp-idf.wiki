# In another language

The contract is just one more message: any program that speaks MQTT and can encrypt with AES-256-GCM can connect to Kiwibi, following the [message format](Message-format). Each folder below holds a small client and the same self-describing lamp.

| Folder | For | Dependencies | Tried |
|---|---|---|---|
| [`examples/python`](https://github.com/Stan92/kiwibi-esp-idf/tree/main/examples/python) | a computer, a Raspberry Pi. Also `gateway.py`: a gateway and two fake bulbs, for elements (0.5.0) | `paho-mqtt`, `cryptography` | against a Kiwibi server, on a PC |
| [`examples/dotnet`](https://github.com/Stan92/kiwibi-esp-idf/tree/main/examples/dotnet) | .NET 10: computer, Raspberry Pi, service | `MQTTnet` | against a Kiwibi server, on a PC |
| [`examples/micropython`](https://github.com/Stan92/kiwibi-esp-idf/tree/main/examples/micropython) | a board running MicroPython (tried with version 1.29) | none: a single file | against a Kiwibi server, with the PC build of MicroPython; not on a board |

```sh
# Python
pip install paho-mqtt cryptography
KIWIBI_CODE="mqtts://…" python lamp.py

# .NET
KIWIBI_CODE="mqtts://…" dotnet run
```

In these clients, the category is an argument of `describe`: `describe("desk_lamp", "Desk lamp", category=kiwibi.Category.LIGHT)`; in .NET, `Describe(…, category: Category.Light)`. The same constants exist for measurements and events (`kiwibi.Measure.TEMPERATURE`, `Measure.Temperature`). `about` and `confidential` are keyword arguments: `describe_measure("glow", "Glow", about="…", confidential=True)`, `number("value", 1, 9, confidential=True)`; in .NET, `DescribeMeasure(…, about: "…", confidential: true)`, `Parameter.Number(…) with { Confidential = true }` and `new OrderInfo(…) { About = "…" }`. The language is also an argument of `describe` (`language="en"`); translations go through `translate("en", {kiwibi.Key.signal("glow"): "Glow"})`, in .NET `Translate("en", new Dictionary<string, string> { [Key.Signal("glow")] = "Glow" })`. Beyond 16 KB, they do not send the contract and print a message.

With MicroPython, copy `kiwibi.py` and `lamp.py` to the board, then fill in the Wi-Fi and the connection code at the top of `lamp.py`. Three differences from the other clients:

- **`device.check()` is called often**, in the program's loop: it reads commands, reconnects and resends what is waiting.
- **The server's certificate must be provided** (`authority=`, in DER format) when the connection code holds none: MicroPython knows no certificate authority. Without it, the client refuses to connect rather than trust anyone.
- **Encryption is computed in Python**, since MicroPython has no AES-GCM: expect a fraction of a second per message on a board, and about 3 KB of memory.
