# Measurements 2026-12-18 (Radiance 2.9.0 IQR-V4 + llama.cpp Vulkan 77ea610)

Hardware: 4× AMD Radeon AI PRO R9700 (32 GB each, 250 W/card cap; PCIe Gen5 widths: GPU 0 x8, GPU 1 x4, GPU 2 x8, GPU 3 x4), Ryzen 7 9700X, 128 GB DDR5-5200 (123.5 GiB usable), ROCm 7.2.4, Mesa RADV 25.2.8.

All measurements use `local-llm-perf-bench/server-bench/bench_stream.py` with vendor sampling through `llama-swap` (`chat` ~700 tok prose, `code16k` Python `argparse.py` + rewrite).

## Qwen3.8-Flash-Next Uncensored (`radiance:1.13.0` FP8 → `radiance:2.9.0` IQR-V4)

Upgraded from `stilldeadcode/radiance:1.13.0` (`qwen3.8-next-flash-uncensored-fp8-iq4r-moe.rad`, baseline in `serving/measurements-20261213/v7-final-tp2-01-ngram-ram-visram-200k.json`) to `stilldeadcode/radiance:2.9.0` with `StillDeadcode/qwen3.8-next-flash-uncensored-iqr-v4` (`qwen3.8-next-flash-uncensored-iqr-v4.rad`, 113.3 GiB), YAML config, `KVDT=i8`, `HOSTPOOL=12288`, `NGRAM=ram`, `VISION=ram`, `200k` ctx, `NSPEC=4`, `draft-coupling: on`.

> Note: `stilldeadcode/radiance:2.10.1` hit a `moe_gemm_q_gated` trellis kernel resolution error on `qwen3.8-next-flash-uncensored-iqr-v4.rad` at startup; `2.9.0` resolved all kernels cleanly.

| Variant | Config highlights | chat x1 (tok/s) | code16k x1 (tok/s) | code16k TTFT (cold / warm) | chat x2 (per / total) | code16k x2 (per / total) | Container RAM | Notes |
|---|---|---:|---:|---:|---:|---:|---:|---|
| Baseline (`1.13.0` `v7-final`) | `fp8-iq4r-moe.rad`, `WIRE=exact`, `KVDT=bf16`, `HOSTPOOL=8192` | 148.7–161.8 | 174.8–198.3 | 2.25 s / 0.04 s | 124.5–134.5 / 249.1–269.0 | 150.3–163.8 / 300.7–327.6 | 70.6 GiB | Previous production config |
| **`qwen38-r290-exact-i8`** | **`2.9.0`, `iqr-v4.rad`, `WIRE=exact`, `KVDT=i8`, `HOSTPOOL=12288`** | **189.7–220.8** (+36.5%) | **233.6–252.4** (+27.3%) | **2.15 s / 0.30 s** | **161.5–161.6 / 322.9–323.2** (+20.1%) | **151.1–171.0 / 302.1–342.0** (+4.4%) | **66.6 GiB** | **Kept** — lossless wire, fastest x1, 4 GiB less RAM |
| `qwen38-r290-wht6-i8` | `2.9.0`, `iqr-v4.rad`, `WIRE=wht6`, `KVDT=i8`, `HOSTPOOL=12288` | 191.9–202.6 | 232.8–245.2 | 2.00 s / 0.29 s | 163.2–173.2 / 326.4–346.5 | 144.7–173.9 / 289.3–347.9 | 66.6 GiB | Rolled back — lossy all-reduce and slower at x1 |

Dual-instance co-running (`#1` on GPUs 0+1 with `NGRAM=ram` + `#2` on GPUs 2+3 with `NGRAM=disk`) validated with smoke tests (answer + tool call + vision on both): `#1` 66.2 GiB + `#2` 18.8 GiB = 85.0 GiB combined RAM (down from 93.4 GiB on `1.13.0`), `#2` cold start 26 s (down from 35 s).

## llama.cpp Vulkan (`0ce8cd1` → `77ea610`, `1.2.0-dev`)

Built from commit `77ea610` with Vulkan SDK `1.4.363.0` (`-DGGML_VULKAN=ON -DGGML_NATIVE=ON -DCMAKE_BUILD_TYPE=Release`).

### Gemma 4 26B-A4B (`Q8_0`, 1 GPU, MTP + ngram-mod, `temp=1.0 top_p=0.95 top_k=64`)

| Build | chat x1 (tok/s) | code16k x1 (tok/s) | chat x2 (per / total) | code16k x2 (per / total) |
|---|---:|---:|---:|---:|
| `0ce8cd1` (`gemma4-base-0ce8cd1.json`) | 137.3–141.3 | 127.5–135.4 | 86.6–88.9 / 173.2–177.8 | 73.7–89.4 / 147.5–178.8 |
| **`77ea610`** (`gemma4-new-77ea610.json`) | 137.6–139.8 (-1.1%) | **135.5–141.4** (+4.4%) | **93.7–96.9 / 187.4–193.8** (+9.0%) | **82.7–90.6 / 165.4–181.3** (+1.3%) |

### Bielik 11B v3.0 (`Q8_0`, 1 GPU, `temp=0.7 top_p=0.95 top_k=40`)

| Build | chat x1 (tok/s) | code16k x1 (tok/s) | code16k cold TTFT |
|---|---:|---:|---:|
| `0ce8cd1` (`bielik-base-0ce8cd1.json`) | 47.3–48.1 | 38.6–38.7 | 7.53 s |
| **`77ea610`** (`bielik-new-77ea610.json`) | 47.0–47.4 (-1.5%) | 37.6–37.7 (-2.6%) | **6.76 s** (-10.2% / +11.4% prefill) |
