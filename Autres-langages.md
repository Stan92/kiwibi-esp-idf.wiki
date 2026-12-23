# Dans un autre langage

Le contrat n'est qu'un message de plus : tout programme qui parle MQTT et sait chiffrer en AES-256-GCM peut se relier à Kiwibi, d'après le [format des messages](Format-des-messages). Chaque dossier ci-dessous contient un petit client et la même lampe qui se décrit.

| Dossier | Pour | Dépendances | Essayé |
|---|---|---|---|
| [`examples/python`](https://github.com/Stan92/kiwibi-esp-idf/tree/main/examples/python) | un ordinateur, un Raspberry Pi. Aussi `gateway.py` : une passerelle et deux fausses ampoules, pour les éléments (0.5.0) | `paho-mqtt`, `cryptography` | contre un serveur Kiwibi, sur PC |
| [`examples/dotnet`](https://github.com/Stan92/kiwibi-esp-idf/tree/main/examples/dotnet) | .NET 10 : ordinateur, Raspberry Pi, service | `MQTTnet` | contre un serveur Kiwibi, sur PC |
| [`examples/micropython`](https://github.com/Stan92/kiwibi-esp-idf/tree/main/examples/micropython) | une carte sous MicroPython (essayé avec la version 1.29) | aucune : un seul fichier | contre un serveur Kiwibi, avec MicroPython pour PC ; pas sur une carte |

```sh
# Python
pip install paho-mqtt cryptography
KIWIBI_CODE="mqtts://…" python lamp.py

# .NET
KIWIBI_CODE="mqtts://…" dotnet run
```

Dans ces clients, la catégorie est un argument de `describe` : `describe("desk_lamp", "Lampe de bureau", category=kiwibi.Category.LIGHT)` ; en .NET, `Describe(…, category: Category.Light)`. Les mêmes constantes existent pour les mesures et les événements (`kiwibi.Measure.TEMPERATURE`, `Measure.Temperature`). `about` et `confidential` sont des arguments nommés : `describe_measure("glow", "Éclat", about="…", confidential=True)`, `number("value", 1, 9, confidential=True)` ; en .NET, `DescribeMeasure(…, about: "…", confidential: true)`, `Parameter.Number(…) with { Confidential = true }` et `new OrderInfo(…) { About = "…" }`. La langue est elle aussi un argument de `describe` (`language="en"`) ; les traductions passent par `translate("en", {kiwibi.Key.signal("glow"): "Glow"})`, en .NET `Translate("en", new Dictionary<string, string> { [Key.Signal("glow")] = "Glow" })`. Au-delà de 16 Ko, ils n'envoient pas le contrat et l'écrivent sur la sortie.

Sous MicroPython, copiez `kiwibi.py` et `lamp.py` sur la carte, puis remplissez le Wi-Fi et le code de connexion en tête de `lamp.py`. Trois différences avec les autres clients :

- **`device.check()` s'appelle souvent**, dans la boucle du programme : c'est lui qui lit les ordres, se reconnecte et renvoie ce qui attend.
- **Le certificat du serveur doit être fourni** (`authority=`, au format DER) quand le code de connexion n'en contient pas : MicroPython ne connaît aucune autorité. Sans lui, le client refuse de se connecter plutôt que de faire confiance à n'importe qui.
- **Le chiffrement est calculé en Python**, MicroPython n'offrant pas AES-GCM : comptez une fraction de seconde par message sur une carte, et environ 3 Ko de mémoire.
