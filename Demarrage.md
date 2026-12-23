# Démarrage

## Ce qu'il faut

- ESP-IDF 5.3 ou plus récent. Compilé avec la version **6.1.1** ; les autres n'ont pas été essayées.
- Une carte ESP32 avec une connexion à Internet ou au réseau local. Essayé sur **ESP32-P4** et **ESP32-S3**.
- Un **code de connexion**, donné par Kiwibi quand on y ajoute un appareil.

## Installation

Dans le fichier `main/idf_component.yml` de votre projet :

```yaml
dependencies:
  kiwibi:
    git: https://github.com/Stan92/kiwibi-esp-idf.git
    path: kiwibi
    version: v0.8.0
```

`idf.py build` télécharge alors le composant, ainsi que le client MQTT et cJSON d'Espressif.

Pour travailler sur le composant lui-même, indiquez plutôt votre copie : `path: ../chemin/vers/kiwibi-esp-idf/kiwibi`, sans les lignes `git` et `version`.

## Premiers pas

```cpp
#include "kiwibi/Client.h"

static kiwibi::Client client;

void Connecter(const std::string& code)   // une fois le Wi-Fi connecté
{
    // 1. Ce que la carte sait faire : à déclarer avant Start.
    client.OnOrder("switch", [](const kiwibi::Fields& data) {
        const auto state = data.find("state");
        if (state == data.end())
        {
            return kiwibi::Refused("état absent");   // la raison est montrée à l'utilisateur
        }
        gpio_set_level(GPIO_NUM_2, state->second == "on");
        client.SetState({{"switch", state->second}});
        return kiwibi::Done();
    });

    // 2. La liaison. false : le code est incorrect.
    client.Start(code, "1.0.0");
}

void ChaqueMinute()
{
    client.Measure({{"temperature", 21.4}, {"humidity", 48}});   // 3. Des mesures
}

void SurMouvement()
{
    client.Report("motion");   // 4. Un événement
}
```

Un projet complet, Wi-Fi compris, se trouve dans [`examples/basic`](examples/basic) :

```sh
cd examples/basic
idf.py set-target esp32s3
idf.py menuconfig          # « Example Connection Configuration » pour le Wi-Fi, « Kiwibi » pour le code
idf.py build flash monitor
```
