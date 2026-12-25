# Format des messages

Adresses MQTT, où `kiwibi` est la racine donnée par le code de connexion :

| Adresse | Sens | Contenu, une fois déchiffré |
|---|---|---|
| `kiwibi/v1/<carte>/status` | carte → serveur, gardé | `{"online":true,"version":"1.0.0","sdk":"0.10.0","capabilities":["switch"],"state":{"switch":"on"},"health":{"wifi":-61,"uptime":3600,"lowest_heap":51200}}` ; `health` est facultatif |
| `kiwibi/v1/<carte>/contract` | carte → serveur, gardé | le contrat, voir ci-dessous. `status` porte alors `"contract":1` |
| `kiwibi/v1/<carte>/elements` | carte → serveur, gardé | `[{"id":"a4c1…","kind":"light","name":"Salon","reachable":true,"state":{"on":"on"}}]` ; un ordre d'élément arrive comme `{"type":"light.on","data":{"element":"a4c1…","value":"on"}}` |
| `kiwibi/v1/<carte>/telemetry` | carte → serveur | `{"id":"…","at":"2026-12-17T08:30:00Z","values":{"temperature":21.4}}` |
| `kiwibi/v1/<carte>/events` | carte → serveur | `{"id":"…","at":"…","type":"motion","data":{}}` |
| `kiwibi/v1/<carte>/photos` | carte → serveur | le même JSON qu'un événement, un retour à la ligne, puis l'image JPEG telle quelle |
| `kiwibi/v1/<carte>/acks/<id>` | serveur → carte | `{"status":"stored"}` ou `{"status":"rejected","reason":"…"}` |
| `kiwibi/v1/<carte>/commands/<id>` | serveur → carte | `{"type":"switch","expiresAt":"…","data":{"state":"on"}}` |
| `kiwibi/v1/<carte>/replies/<id>` | carte → serveur | `{"status":"done"}` ou `{"status":"failed","error":"…"}` |

**Code de connexion** : `mqtts://<carte>:<clé>@<adresse>:<port>/<racine>#<certificat>`. La clé a 64 caractères : la première moitié est le mot de passe MQTT ; la seconde, jamais envoyée, sert à chiffrer les messages. Le certificat, en base64, est absent si le serveur a un certificat public ordinaire.

**Chiffrement** : un octet de version (1), 12 octets tirés au hasard, le message chiffré, puis 16 octets de contrôle. La clé AES est l'empreinte SHA-256 de la seconde moitié de la clé. L'adresse MQTT est contrôlée elle aussi : un message recopié vers une autre adresse est refusé.

**Contrat** : ce qui est vide peut être omis ; un simple code dans une liste renvoie au vocabulaire commun.

```json
{ "contract": 1, "model": "desk_lamp", "name": "Lampe de bureau", "maker": "Atelier", "category": "light",
  "measures": [{ "code": "glow", "name": "Éclat", "unit": "lm", "decimals": 0, "about": "Lumière émise par la lampe." },
               { "code": "presence_level", "name": "Présence", "unit": "%", "decimals": 0, "confidential": true }],
  "events":   [{ "code": "knocked", "name": "Lampe renversée", "alert": true }],
  "orders":   [{ "code": "glow_level", "name": "Intensité", "group": "Lumière", "warning": null, "lifetime": 30, "resend": true,
                 "parameters": [{ "code": "value", "kind": "number", "name": "Intensité", "required": true,
                                  "min": 1, "max": 100, "unit": "%", "choices": [], "from": null, "confidential": false }],
                 "about": "Règle la lumière de 1 à 100 %." },
               "reboot"] }
```

`about` (mesure, événement, ordre) et `confidential` (mesure, événement, paramètre) sont décrits dans [Décrire sa carte](Contrat#descriptions-et-données-confidentielles-040).

`kind` : `text`, `number`, `choice` (avec `choices` : `[{"code":"warm","name":"Chaude"}]`), `switch`, `time`, `days`. Une sorte inconnue est traitée comme un texte.

Un ordre de plus de 4 Ko environ n'est pas lu.
