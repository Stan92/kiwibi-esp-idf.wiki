# In another language

The contract is just one more message: any program that speaks MQTT and can encrypt with AES-256-GCM can connect to Kiwibi, following the [message format](Message-format).

[`examples/python`](https://github.com/Stan92/kiwibi-esp-idf/tree/main/examples/python) holds a 250-line Python client (`kiwibi.py`) and a self-describing lamp (`lamp.py`), for a computer or a Raspberry Pi:

```sh
pip install paho-mqtt cryptography
KIWIBI_CODE="mqtts://…" python lamp.py
```
