# Tests on a PC

The message format and the encryption can be tested without a board, on Linux or WSL, with `gcc` and `g++`:

```sh
kiwibi/host_test/run.sh <cJSON.c folder> <ESP-IDF folder>
```

`cJSON.c` is in the `managed_components` folder of a project that has already been built, such as `examples/basic`.
