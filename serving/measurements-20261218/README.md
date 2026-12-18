# Measurements 2026-12-18 (Radiance 2.9.0 IQR-V4 + llama.cpp Vulkan 77ea610)

Hardware: 4× AMD Radeon AI PRO R9700 (32 GB each, 250 W/card cap; PCIe Gen5 widths: GPU 0 x8, GPU 1 x4, GPU 2 x8, GPU 3 x4), Ryzen 7 9700X, 128 GB DDR5-5200 (123.5 GiB usable), ROCm 7.2.4, Mesa RADV 25.2.8.

All measurements use `local-llm-perf-bench/server-bench/bench_stream.py` with vendor sampling through `llama-swap` (`chat` ~700 tok prose, `code16k` Python `argparse.py` + rewrite).

## Qwen3.8-Flash-Next Uncensored (`radiance:1.13.0` FP8 → `radiance:2.9.0` IQR-V4)

Upgraded from `stilldeadcode/radiance:1.13.0` (`qwen3.8-next-flash-uncensored-fp8-iq4r-moe.rad`, baseline in `serving/measurements-20261213/v7-final-tp2-01-ngram-ram-visram-200k.json`) to `stilldeadcode/radiance:2.9.0` with `StillDeadcode/qwen3.8-next-flash-uncensored-iqr-v4` (`qwen3.8-next-flash-uncensored-iqr-v4.rad`, 113.3 GiB), YAML config, `KVDT=i8`, `HOSTPOOL=12288`, `NGRAM=ram`, `VISION=ram`, `200k` ctx, `NSPEC=4`, `draft-coupling: on`.

> Note: `stilldeadcode/radiance:2.10.1` hit a `moe_gemm_q_gated` trellis kernel resolution error on `qwen3.8-next-flash-uncensored-iqr-v4.rad` at startup; `2.9.0` resolved all kernels cleanly.

| Variant | Config highlights | chat x1 (tok/s) | code16k x1 (tok/s) | code16k TTFT (cold / warm) | chat x2 (per / total) | code16k x2 (per / total) | Container RAM | Notes |
|---|---|---:|---:|---:|---:|---:|---:|---|
| Baseline (`1.13.0` `v7-final`) | `fp8-iq4r-moe.rad`, `WIRE=exact`, `KVDT=bf16`, `HOSTPOOL=8192` | 148.7–161.8 | 174.8–198.3 | 2.25 s / 0.04 s | 124.5–134.5 / 249.1–269.0 | 150.3–163.8 / 300.7–327.6 | 70.6 GiB | Previous production config |
| `qwen38-r290-exact-i8` | `2.9.0`, `iqr-v4.rad`, `GPUS=0,1`, `WIRE=exact`, `KVDT=i8`, `NSPEC=4` | 189.7–220.8 (+36.5%) | 233.6–252.4 (+27.3%) | 2.15 s / 0.30 s | 161.5–161.6 / 322.9–323.2 (+20.1%) | 151.1–171.0 / 302.1–342.0 (+4.4%) | 66.6 GiB | Initial 2.9.0 baseline on `0,1` (x8+x4) |
| `qwen38-r290-gpu02-tuned` | `2.9.0`, `GPUS=0,2` (dual x8), `draft-window: adaptive` (max 6), `draft-hybrid: on`, `prefill-span: 4`, `max-num-batched-tokens: 8192`, `queue-reserve: 2` | 199.2–222.7 (+37.6%) | 241.8–260.9 (+31.6%) | 1.60 s / 0.21 s (`7216 pp/s`) | 157.7–189.3 / 315.5–378.6 (+40.7%) | 155.4–196.3 / 310.9–392.5 (+19.8%) | 66.6 GiB | Dual PCIe Gen5 x8 eliminates x4 bottleneck; 100% lossless |
| **`qwen38-r290-gpu02-ostuned-1350`** | **Same + OS tuning (`iommu=pt`, `pcie_aspm=off`, `amdgpu.runpm=0`, CPU `performance`, `swappiness=10`) + R9700 `MCLK=1350 MHz` / `VDDGFX=-40 mV` (250 W cap untouched)** | **208.2–225.7** (+39.5%) | **229.9–282.5** (+42.5%) | **1.57 s / 0.20 s** (`7336 pp/s`) | **161.1–175.6 / 322.2–351.2** | **178.8–223.3 / 357.7–446.7** (+36.4%) | **66.6 GiB** | **Final kept config** — bit-exact verified `1350 MHz` MCLK (+7.2% BW) |
| `qwen38-r290-wht6-i8` | `2.9.0`, `iqr-v4.rad`, `WIRE=wht6`, `KVDT=i8`, `HOSTPOOL=12288` | 191.9–202.6 | 232.8–245.2 | 2.00 s / 0.29 s | 163.2–173.2 / 326.4–346.5 | 144.7–173.9 / 289.3–347.9 | 66.6 GiB | Rolled back — lossy all-reduce and slower at x1 |

## Qwen4-35B-A3B Uncensored (`radiance:2.9.0`, IQ8R-V4 + DFlash2 + control vector, GPUs 1+3)

Added `StillDeadcode/qwen4-35b-a3b-iqr-v4` (`qwen4-35b-a3b-iq8r-v4-df2-1215.rad`, 54.5 GiB) with `StillDeadcode/radiance-vectors` runtime uncensoring control vector (`qwen4-35b-a3b-qwen4exp-2048-40-control-vector.gguf`), `GPUS=1,3` (co-runs with `qwen3.8` on `0,2`), `KVDT=i8`, `NGRAM=ram`, `NSPEC=3`, `262k` ctx × 8 slots, 20 s cold start.

| File | chat x1 (tok/s) | code16k x1 (tok/s) | code16k cold TTFT | chat x2 (per / total) | code16k x2 (per / total) | chat x4 (per / total) | code16k x4 (per / total) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **`qwen4-35b-iq8r-df2-gpu13.json`** | **209.3–210.5** | **249.1–281.2** | **1.03 s** (`11,196 pp/s`) | **160.6–161.9 / 321.2–323.7** | **203.2–208.2 / 406.4–416.4** | **126.6–132.3 / 506.3–529.3** | **167.8–174.6 / 671.4–698.4** |

## DeepSeek-V4.1-Flash-1214 Uncensored (`llama.cpp` `77ea610` ROCm, 4 GPU, `IQ1_M` + `DSpark`)

Added `AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF` (`IQ1_M` 7 shards = 114 GiB weights + 103 GiB `IQ4_NL` lazy-read Engram + 8.0 GiB `DSpark` draft) on `llama.cpp` `77ea610` ROCm (`gfx1201`, rocWMMA FA) across all 4× R9700 GPUs (`HIP_VISIBLE_DEVICES=0,1,2,3`, 100% main-model VRAM residency, DSpark trunk on GPU 3 with `-ncmoed 99`, `--spec-type draft-dspark,ngram-mod --spec-draft-n-max 5`).

> Note: Vulkan (`77ea610`) measured 21.1–23.5 tok/s (2.7× slower than ROCm); `--split-mode tensor` in `llama.cpp` `77ea610` hits a CPU spin-hang during `deepseek41` `IQ1_M` tensor sharding (both `mmap` and `dio`).

| File | Config | chat x1 (tok/s) | code16k x1 (tok/s) | code16k cold TTFT |
|---|---|---:|---:|---:|
| `deepseek-v41-rocm-4gpu-dspark5.json` | `llama.cpp` `77ea610` ROCm 4-GPU layer split + DSpark `n-max 5` + `ngram-mod` | 37.5 | 57.6 | 25.90 s (`443 pp/s`) |
| **`deepseek-v41-maya-tp2-ar2.json`** | **Project Maya `maya-ds4` (`gfx1201`), `--gpus 0,2,1,3 --tp 2` (PSU-safe 2×TP2), `DS4_AR2=2`, `DS4_AR2_DECODE=2`, `DS4_DRAFT_COST=1`, `DS4_DSPARK_SAMPLE=1`, `DS4_ROUTE_FUSE=2`, `DS4_DECODE_TRIM=15`** | **72.8–74.5** (+99%) | **63.6–78.4** (+36%) | **21.68 s** (`529 pp/s`) |
| Maya `maya-ds4` TP=4 (`Test M-TP4-5`) | Project Maya `maya-ds4` (`gfx1201`), `--gpus 0,2,1,3 --tp 4`, `MAYA_DS4_TP_GGUF_UNEVEN=1`, `DS4_AR_F16=1`, `DS4_AR_ZC=1`, `DS4_AR_HOST=4`, `DS4_MOE_LATE_PART=1`, `DS4_DRAFT_COST=1`, `--dspark-conf 0.10`, `--suffix-draft 24` | 87.0–95.0 (+153%) | 99.8–124.1 (+115%) | 14.38 s (`798 pp/s`) |
| **`deepseek-v41-maya-tp4-ostuned-1350.json`** | **Project Maya `maya-ds4` TP=4 + OS tuning + `1350 MHz / -40 mV`, `--reserve-mib 768`, `--prefill-chunk 2048`, `--suffix-draft 10`, `DS4_RING_MB=128`, `DS4_ROUTE_FUSE=2`, `DS4_LATE_POST=1`, `DS4_MARKOV_Q8=1`, `DS4_PROMPT_FAST=1`, `DS4_DRAFT_COST=1` (no `DS4_AR_HOST=4` → PSU-safe at 250 W/card!)** | **93.9–101.1** (+170%) | **110.9–123.3** (peak 130.6) (+127%) | **14.77 s** (`777 pp/s`) |

> PSU note: Removing `DS4_AR_HOST=4` (which spiked 16 CPU threads concurrently with 4×250 W GPUs) and setting `--prefill-chunk 2048` + `--reserve-mib 768` makes true 4-GPU TP=4 100% PSU-safe at the rig's full 250 W/card cap (`1,005 W` peak across 4 GPUs, zero GTT eviction, 99.9–100.0% VRAM expert hit). `--tp 2` (`deepseek-v4.1-flash-uncensored`) remains available as a 2-GPU-active backup.

## Mistral 5 Nano 95B Uncensored (`NemoChonk-Nano-95B-A7B-Heretic`, Project Maya `maya-nemochonk` `gfx1201`)

Added `synthetic0x/NemoChonk-Nano-95B-A7B-Heretic-GGUF` (`MXFP4_MOE`, 51.39 GiB native MXFP4 experts + Q8_0 dense, Heretic minimal-KL uncensoring) + `ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF` (`mtp` MXFP4 drafter, 3.29 GiB) on Project Maya `maya-nemochonk` (`gfx1201` ROCm, HIP Graph capture, `--kv q8`, `--drafting mtp+lookup`, `MAYA_NC_AR_F16=1`, `MAYA_NC_AR_P2P=0` host-AR-f16, `MAYA_NC_PREFILL_AR_I8=1`).

| File | Config | Cold start | chat x1 (tok/s) | code16k x1 (tok/s) | code16k cold TTFT |
|---|---|---:|---:|---:|---:|
| `mistral5-nano-95b-maya-tp2.json` | 2-GPU dual-x8 TP=2 (`--gpus 0,2`, `131k` ctx, `1.41 GiB` KV) | 7.4 s | 121.5–130.3 | 127.7–129.3 | 12.07 s (`904 pp/s`) |
| **`mistral5-nano-95b-maya-tp4.json`** | **4-GPU TP=4 (`--gpus 0,2,1,3`, `262k` ctx, `5.48 GiB` KV, `host-AR-f16`, MTP+lookup, PSU-safe at 250 W/card)** | **18–19.5 s** | **147.8–159.4** (+23%) | **155.1–165.3** (peak 174.5 / 206 bursts) (+35%) | **9.91 s** (`1,100 pp/s`) |

> Notes: On AM5 consumer PCIe root complex, `host-AR-f16` (`MAYA_NC_AR_P2P=0`) beat `P2P-f16` by +12% decode and +30% prefill. `--parallel 2` disabled the single-stream MTP fast path (`119 tok/s` vs `165–175 tok/s`), so production uses `--parallel 1`. Live `llama-swap` smoke test (answer + tool call): PASS.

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
