# Message format

MQTT topics, where `kiwibi` is the root given by the connection code:

| Topic | Direction | Content, once decrypted |
|---|---|---|
| `kiwibi/v1/<board>/status` | board → server, retained | `{"online":true,"version":"1.0.0","sdk":"0.10.0","capabilities":["switch"],"state":{"switch":"on"},"health":{"wifi":-61,"uptime":3600,"lowest_heap":51200}}`; `health` is optional |
| `kiwibi/v1/<board>/contract` | board → server, retained | the contract, see below. `status` then carries `"contract":1` |
| `kiwibi/v1/<board>/elements` | board → server, retained | `[{"id":"a4c1…","kind":"light","name":"Living room","reachable":true,"state":{"on":"on"}}]`; an element command arrives as `{"type":"light.on","data":{"element":"a4c1…","value":"on"}}` |
| `kiwibi/v1/<board>/telemetry` | board → server | `{"id":"…","at":"2026-12-17T08:30:00Z","values":{"temperature":21.4}}` |
| `kiwibi/v1/<board>/events` | board → server | `{"id":"…","at":"…","type":"motion","data":{}}` |
| `kiwibi/v1/<board>/photos` | board → server | the same JSON as an event, a line feed, then the JPEG image as is |
| `kiwibi/v1/<board>/acks/<id>` | server → board | `{"status":"stored"}` or `{"status":"rejected","reason":"…"}` |
| `kiwibi/v1/<board>/commands/<id>` | server → board | `{"type":"switch","expiresAt":"…","data":{"state":"on"}}` |
| `kiwibi/v1/<board>/replies/<id>` | board → server | `{"status":"done"}` or `{"status":"failed","error":"…"}` |

**Connection code**: `mqtts://<board>:<key>@<address>:<port>/<root>#<certificate>`. The key has 64 characters: the first half is the MQTT password; the second half, never sent, is used to encrypt messages. The certificate, in base64, is omitted if the server has an ordinary public certificate.

**Encryption**: one version byte (1), 12 random bytes, the encrypted message, then a 16-byte tag. The AES key is the SHA-256 hash of the second half of the key. The MQTT topic is authenticated too: a message copied to another topic is rejected.

**Contract**: empty fields may be left out; a bare code in a list refers to the shared vocabulary.

```json
{ "contract": 1, "model": "desk_lamp", "name": "Desk lamp", "maker": "Workshop", "category": "light",
  "measures": [{ "code": "glow", "name": "Glow", "unit": "lm", "decimals": 0, "about": "Light given off by the lamp." },
               { "code": "presence_level", "name": "Presence", "unit": "%", "decimals": 0, "confidential": true }],
  "events":   [{ "code": "knocked", "name": "Lamp knocked over", "alert": true }],
  "orders":   [{ "code": "glow_level", "name": "Level", "group": "Light", "warning": null, "lifetime": 30, "resend": true,
                 "parameters": [{ "code": "value", "kind": "number", "name": "Level", "required": true,
                                  "min": 1, "max": 100, "unit": "%", "choices": [], "from": null, "confidential": false }],
                 "about": "Sets the light from 1 to 100 %." },
               "reboot"] }
```

`about` (measurement, event, command) and `confidential` (measurement, event, parameter) are described in [Describing your board](Contract#descriptions-and-confidential-data-040).

`kind`: `text`, `number`, `choice` (with `choices`: `[{"code":"warm","name":"Warm"}]`), `switch`, `time`, `days`. An unknown kind is handled as text.

A command larger than about 4 KB is not read.
