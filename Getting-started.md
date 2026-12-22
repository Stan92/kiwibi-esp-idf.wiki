# Getting started

## Requirements

- ESP-IDF 5.3 or later. Built with version **6.1.1**; other versions have not been tried.
- An ESP32 board connected to the Internet or to your local network. Tested on **ESP32-P4** and **ESP32-S3**.
- A **connection code**, given by Kiwibi when you add a device.

The comments in the source code are in French.

## Installation

In your project's `main/idf_component.yml`:

```yaml
dependencies:
  kiwibi:
    git: https://github.com/Stan92/kiwibi-esp-idf.git
    path: kiwibi
    version: v0.7.0
```

`idf.py build` then downloads the component, along with Espressif's MQTT client and cJSON.

To work on the component itself, point to your own copy instead: `path: ../path/to/kiwibi-esp-idf/kiwibi`, without the `git` and `version` lines.

## Getting started

```cpp
#include "kiwibi/Client.h"

static kiwibi::Client client;

void Connect(const std::string& code)   // once Wi-Fi is connected
{
    // 1. What the board can do: declare it before Start.
    client.OnOrder("switch", [](const kiwibi::Fields& data) {
        const auto state = data.find("state");
        if (state == data.end())
        {
            return kiwibi::Refused("missing state");   // the reason is shown to the user
        }
        gpio_set_level(GPIO_NUM_2, state->second == "on");
        client.SetState({{"switch", state->second}});
        return kiwibi::Done();
    });

    // 2. The connection. false: the code is invalid.
    client.Start(code, "1.0.0");
}

void EveryMinute()
{
    client.Measure({{"temperature", 21.4}, {"humidity", 48}});   // 3. Measurements
}

void OnMotion()
{
    client.Report("motion");   // 4. An event
}
```

A complete project, Wi-Fi included, is in [`examples/basic`](examples/basic):

```sh
cd examples/basic
idf.py set-target esp32s3
idf.py menuconfig          # "Example Connection Configuration" for Wi-Fi, "Kiwibi" for the code
idf.py build flash monitor
```
