# Measurements — 2026-12-19 (`Qwen4-35B-A3B` Optimization & 4-GPU `x4` Swarm)

All runs executed with `bench_stream.py` under vendor sampling (`temp=0.6`, `top_p=0.95`, `top_k=20`), `stilldeadcode/radiance:2.9.0`, `KVDT=i8`, `NGRAM=ram`, `VISION=ram`, `MAXLEN=262144`, and `gpu-tuning.service` (`250 W/card`, `COMPUTE`, `1350 MHz MCLK`, `-40 mV UV`).

| File | Config | `chat` x1 | `code16k` x1 | `chat` x4 tot | `code16k` x4 tot | `chat` x8 tot | `code16k` x8 tot |
|---|---|---:|---:|---:|---:|---:|---:|
| `qwen4-35b-2gpu-nspec3-default.json` | 2 GPU (`1,3`), `TP=2`, `SEQS=8`, `NSPEC=3` (winner) | **248.8** | **335.4** | **581.1** | **743.4** | — | — |
| `qwen4-35b-2gpu-nspec7-adaptive.json` | 2 GPU (`1,3`), `NSPEC=7`, `adaptive`/`hybrid`/`MBT=8192` | 236.9 | 313.3 | 584.8 | 519.9 | — | — |
| `qwen4-35b-2gpu-nspec3-hybrid.json` | 2 GPU (`1,3`), `NSPEC=3`, `adaptive`/`hybrid`/`MBT=8192` | 231.4 | 312.1 | 600.6 | 456.7 | — | — |
| `qwen4-35b-4gpu-tp4-x4.json` | 4 GPU (`0,2,1,3`), `TP=4`, `SEQS=16`, `NSPEC=3` (winner) | **310.4** | **389.1** | **738.2** | **1,431.0** | **1,071.4** | **3,146.1** |
