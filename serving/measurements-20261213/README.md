# Measurements 2026-12-13 (128 GB DDR5-5200 upgrade)

Rig upgrade: **64 GB (2×32 GB) → 128 GB (4×32 GB DDR5-5200, 123.5 GiB usable)**, 4× AMD Radeon AI PRO R9700 (32 GB each, 250 W/card cap; upstream PCIe Gen5 widths: GPU 0 x8, GPU 1 x4, GPU 2 x8, GPU 3 x4), Ryzen 7 9700X, ROCm 7.2.4, Radiance `1.13.0`.

All measurements use `local-llm-perf-bench/server-bench/bench_stream.py` with vendor sampling (`temperature=1.0`, `top_p=0.95`, `top_k=20`) through `llama-swap` (`chat` ~700 tok prose, `code16k` Python `argparse.py` ~11.5k tok + rewrite).

## Qwen3.8-Flash-Next Uncensored (`.rad`, `WIRE=exact`, `KVDT=bf16`, `NSPEC=4`, `draft-coupling on`)

| Variant | Config highlights | chat x1 (tok/s) | code16k x1 (tok/s) | code16k TTFT | chat x2 (per/total) | code16k x2 (per/total) | Container RAM | Notes |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `v0-base-tp2-01-disk` | GPUs 0,1, `NGRAM=disk`, `HOSTPOOL=8192`, `131k`, `KVRES=0` | 144.3–146.3 | 188.7–203.5 | 3.27 s | 115.3 / 230.5 | 146.1 / 292.1 | 21.1 GiB | Pre-upgrade baseline |
| `v1-tp2-01-ngram-ram` | GPUs 0,1, **`NGRAM=ram`**, `HOSTPOOL=8192`, `131k`, `KVRES=0` | **176.9** | **225.5** | 2.80 s | 113.9 / 227.8 | 138.3 / 276.6 | 68.7 GiB | +21% chat x1, +11% code x1 |
| `v2-tp2-02-ngram-ram` | GPUs 0,2 (x8+x8), `NGRAM=ram`, `HOSTPOOL=8192`, `131k`, `KVRES=0` | 165.3–165.9 | 153.1–158.2 | **1.77 s** | 126.2 / 252.5 | 160.7 / 321.4 | 68.7 GiB | Faster prefill & conc=2, blocks GPU 2+3 co-running |
| `v3-tp4-ngram-ram-262k` | GPUs 0,1,2,3, `TP=4`, `NGRAM=ram`, `HOSTPOOL=0`, `262k`, `SEQS=4` | **190.6** (rep 0) | — | — | — | — | — | **PSU tripped** during synchronized 4-GPU `code16k` prefill at 250 W/card (hard power-off, 0 MCE/OOM) |
| `v4-tp2-01-ngram-ram-kvres32k-200k` | GPUs 0,1, `NGRAM=ram`, `KVRES=32768`, `200k` | 114.1 | 134.4 | 3.70 s | 102.8 / 205.7 | 107.2 / 214.5 | 78.8 GiB | **Rejected**: KV streaming cut decode speed by 35–40% |
| `v5-tp2-01-ngram-ram-200k-visram` | GPUs 0,1, `NGRAM=ram`, `VISION=ram`, `HOSTPOOL=10240`, `200k`, `KVRES=0` | 155.1 | 154.3–188.0 | 2.25 s | 124.8 / 249.7 | 149.5 / 299.0 | 74.6 GiB | 100% 2×200k in VRAM; `HOSTPOOL=10240` slightly fewer VRAM experts than `8192` |
| **`v7-final-tp2-01-ngram-ram-visram-200k`** | **GPUs 0,1, `NGRAM=ram`, `VISION=ram`, `HOSTPOOL=8192`, `200k`, `KVRES=0`, `GPUHEAD=96`** | **148.7–161.8** | **174.8–198.3** | **2.25 s** | **124.5–134.5 / 249.1–269.0** | **150.3–163.8 / 300.7–327.6** | **70.6 GiB** | **Kept (#1 flagship)**; 0 headroom warnings, 0 swap |

## Dual parallel Qwen3.8-Flash-Next (`v6-dual-tp2-ram-plus-disk`)

Instance #1 on GPUs 0+1 (`NGRAM=ram`, `VISION=ram`, `200k` ctx, ~70.6 GiB RAM) + Instance #2 on GPUs 2+3 (`NGRAM=disk`, `VISION=ram`, `HOSTPOOL=8192`, `200k` ctx, ~22.8 GiB RAM, 35 s cold start). Combined RAM ~93.4 GiB (0 swap).

| Workload | Streams | Inst #1 avg (tok/s) | Inst #2 avg (tok/s) | Combined total (tok/s) | Peak 4-GPU power |
|---|---|---:|---:|---:|---:|
| `chat` | 1 + 1 (2 agents) | 135.5–163.6 | 130.7–155.8 | **291.3–294.2** | 998–1001 W |
| `chat` | 2 + 2 (4 agents) | 123.7–130.5 | 123.3–129.3 | **494.0–519.7** | 1009–1017 W |
| `code16k` | 1 + 1 (2 agents) | 187.5–205.0 | 195.5–210.2 | **397.7–400.4** | 1007–1018 W |
| `code16k` | 2 + 2 (4 agents) | 137.7–151.7 | 146.0–152.4 | **580.2–595.4** | 1009–1014 W |
