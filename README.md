# farsmc.md — مدل زبانی فارسی روی ESP32

**farsmc.md** is a micro Persian language model that runs entirely on an
**ESP32-S3** microcontroller — no internet, no server: the model, its weights
and its inference engine all live on the chip, and later it will also *speak*
with a tiny on-chip formant voice.

It is the embedded sibling of [fars.md](https://github.com/farsmd/fars.md):
the Persian corpus, tokenizer and training pipeline come from there; this
repo designs the micro model, its quantization, the C inference engine and
the firmware.

- Target hardware: ESP32-S3, 16 MB flash, 8 MB PSRAM
- Model budget: ~10–20M parameters, small Persian vocab, int8/int4 quantized
- Expected speed: a few tokens per second on-chip (measured and recorded honestly when we get there)

Every stage is committed and released in this repo; steps live in `farsmc.md`,
the from-zero log in `JOURNAL.md`.
