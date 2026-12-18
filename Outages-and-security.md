# Outages and security

## During an outage

Measurements and events wait in RAM, with their own time, until Kiwibi confirms that it has stored them. The last 60 are kept, which is one hour at one per minute. Restarting the board clears them.

A message received twice counts only once, and a command that was already executed is not run again (the last 16 are remembered, until the board restarts).

**Photos are the exception**: too large to wait in RAM, they are not kept by the component. Keep them on the board, for instance on a microSD card, and send them again with the same `id` until `OnPhotoAnswered` has given an answer. Send only one at a time.

## Kiwibi stays optional

Without a connection code, do not call `Start`: the board contacts no server and does everything else. Keep to this rule in your programs, and offer a way to forget the connection.

## Security

- The connection is encrypted (TLS) and the server's certificate is verified. An unencrypted `mqtt://` address is refused.
- Each message is **also** encrypted with a secret specific to the board (AES-256-GCM). The MQTT server, and a gateway if there is one, carry it without being able to read or alter it.
- **The connection code contains the board's key.** Never write it to a log or to a Git repository. The best option is to enter it in the board's settings page and keep it in non-volatile storage (NVS).
- Without flash encryption, someone holding the board can read this code. If a board is lost, change its key in Kiwibi.
