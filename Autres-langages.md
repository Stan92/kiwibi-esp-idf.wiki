# Dans un autre langage

Le contrat n'est qu'un message de plus : tout programme qui parle MQTT et sait chiffrer en AES-256-GCM peut se relier à Kiwibi, d'après le [format des messages](Format-des-messages).

[`examples/python`](https://github.com/Stan92/kiwibi-esp-idf/tree/main/examples/python) contient un client Python de 250 lignes (`kiwibi.py`) et une lampe qui se décrit (`lamp.py`), pour un ordinateur ou un Raspberry Pi :

```sh
pip install paho-mqtt cryptography
KIWIBI_CODE="mqtts://…" python lamp.py
```
