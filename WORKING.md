# WORKING — proven settings for a Tesla V100 32 GB (copy as-is)

Verified launch configurations: **card → model/quant → memory → numbers → where the evidence is**.
Every row is backed by a journal entry and raw data in `results/`. Nothing is picked "by eye": if a
setting is here, it has passed the `standard-v1` protocol or an A/B with proof from `environ`.

This file covers the **32 GB** cards. For the **16 GB** V100 line see the sibling log
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb)
(`WORKING.md` there, entry 013 = the ported 16 GB test).

---

## Anchor: V100 SXM2 32 GB + Qwen3.8-Flash-Next IQ3_XXS, 262,144 context

Evidence: [No. 002](journal/entries/002.md) (protocol), [No. 005](journal/entries/005.md) (decode),
[No. 009](journal/entries/009.md) (expert cache), [No. 015](journal/entries/015.md) (live A/B),
raw: [`results/2026-11-05-standard-v100-sxm2-r1/`](results/2026-11-05-standard-v100-sxm2-r1/).

Conditions: driver `580.178.04-server`, PCIe 3.0 x16, 300 W limit, Ryzen 5 5600G, 96 GB RAM 3200,
Ubuntu 22.04.

Engine arguments (profile `launch-lan-open`):

```json
{
  "args": [
    "--max-context", "262144",
    "--kv", "int8",
    "--kv-resident", "32768",
    "--expert-cache", "auto",
    "--prefill", "auto",
    "--draft", "dflash2",
    "--spec", "6",
    "--draft-conf", "0.65"
  ],
  "user_args_extra": ["--conversation-cache-mib 16384", "--prompt-cache 12"]
}
```

env (the `env` channel of the run config is mandatory; keys are lost on migration/update — RULES #11):

```json
{
  "STRATA_SM70_TABLE": "1",
  "STRATA_FUSE_DECODE": "1",
  "STRATA_ARGMAX_ROWS_SM70": "1",
  "STRATA_GR_NORM_FAST": "1",
  "STRATA_PF_WMMA": "1"
}
```

Starter with a memlock cap (without it the engine locks the PLE table and loses the page cache):

```bash
ulimit -l 8192
strata launch --preset lan-open --yes --no-tui
```

What you get (engine timings, n=3, idle):

| Measurement | Value |
|---|---|
| prefill | **1280** (4k) / **1584** (16k) tok/s |
| decode | **72.8** / **71.9**, short run **90.8** |
| TTFT | 0.71–10.37 s |
| long-context prefill | 1560 → 1364 → 1271 tok/s at 26.5K / 106K / 201K tokens |
| decode vs context | 70.4 / 68.6 / 63.4 tok/s at 4.5K / 35K / 139K |
| needle (context) | 9/9 FOUND at 26.5K / 106K / 200.8K tokens |
| expert cache | 15,289 slots, 24.4 GiB VRAM, hit 96.2–99.0% |
| KV streaming | 97.9–99.0% of reads hit VRAM with 200K-token sessions |
| `PF_WMMA` | **+8.3…+10.0%** prefill, 16/16 pairs; 20/20 and 24/24 answers identical |

Verify the toggles are really in the process (this is part of the setting, not an option):

```bash
pid=$(pgrep -x strata-host)
tr '\0' '\n' < /proc/$pid/environ | grep '^STRATA_'
```

> The anchor was measured on 2026-11-05, before the 32 GB SXM2 card moved to host 2. On host 1 the
> card is now a 16 GB SXM2 (entry No. 019); the anchor line is not currently re-measurable there.

---

## V100 PCIe 32 GB + Qwen3.8-Flash-Next IQ3_S, 131,072 context

Evidence: [No. 017](journal/entries/017.md), raw:
[`results/2026-11-08-standard-v100-pcie-32gb-iq3s-sm70/`](results/2026-11-08-standard-v100-pcie-32gb-iq3s-sm70/),
ready config: [`configs/v100-pcie-iq3s-sm70.json`](configs/v100-pcie-iq3s-sm70.json).

Conditions: driver 581.57, PCIe 3.0 x16, **250 W** limit (peak 237 W), Xeon E5-2690 v4,
**63.8 GiB RAM**, Windows.

Difference from the anchor — only `--max-context 131072`, `--spec 4`, `--vram-reserve-mib 1280`,
`--spec-min-p 0.5` (full list in the config file). env — the same five keys.

| Measurement | stock | +5 toggles |
|---|---|---|
| prefill | 1220.7 / 1538.3 | 1247.1 / **1583.9** |
| decode | 69.5 / 66.2 | 66.1 / **74.1** |
| `PF_WMMA` A/B | 1387.0 | **1463.1** tok/s (+5.5%) |
| decode core (4 toggles) | — | **+5…+7%**, 11 of 12 pairs |
| quality | — | 24/24 answers byte-identical |

Memory caveat: a 77.9 GB model does not fit a 64 GiB cold cache — the first round after idle loses
everything (recorded as a harness failure). Treat the round after a pause as warm-up, not a
measurement.

---

## V100 SXM2 32 GB + DeepSeek-V4.1-Flash IQ2_XXS 2.00 bpw

Evidence: [No. 018](journal/entries/018.md), raw:
[`results/2026-11-20-v100-sxm2-dsv41-context/`](results/2026-11-20-v100-sxm2-dsv41-context/).

Conditions: the fleet's second host, Xeon E5-2673 v3, **125 GB RAM**, NVMe under the pack, engine
`strata-dsv41` 0.1.59 (sm_70).

| Context | prefill tok/s | decode tok/s | TTFT |
|---|---|---|---|
| 1k | 160 | 12.1 | 6.4 s |
| 16k | 468 | 11.6 | — |
| 64k | 584 | 11.6 | — |
| 128k | **627** | 10.4 | 209 s |

Takeaway for replicators: on Volta this model is alive but slow; prefill grows with length, decode
is flat ~10–13. NVMe under the pack gives +11–16% prefill (observation, not an A/B).

---

## Lapilli/Basalt v0.6.0-v100.1 on V100 SXM2 32 GB (`.basalt` packs)

Evidence: [No. 020](journal/entries/020.md) (Qwen3.8-Flash-Next UD-Q4_K_XL),
[No. 021](journal/entries/021.md) (Inkling 2 Mini NVFP4 DQ8), raw:
[`results/2026-11-28-v100-sxm2-basalt-v06-vs-v04/`](results/2026-11-28-v100-sxm2-basalt-v06-vs-v04/),
[`results/2026-11-28-v100-sxm2-inkling2-mini-nvfp4-dq8/`](results/2026-11-28-v100-sxm2-inkling2-mini-nvfp4-dq8/).

Conditions: second host `omarchy` — Xeon E5-2673 v3 (24 threads, **no AVX-512** → expert kernels on
AVX-2), 125 GiB RAM, driver 580.178.04, CUDA 12.9.86, gcc-14.

Build for sm_70 (389/389 targets, no errors):

```bash
cmake -S . -B build70-v06 -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=70 -DBASALT_MODELS=qwen4exp,inkling2,hy4flash \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda-12.9/bin/nvcc \
  -DCMAKE_CUDA_HOST_COMPILER=/usr/bin/gcc-14 \
  -DCMAKE_C_COMPILER=/usr/bin/gcc-14 -DCMAKE_CXX_COMPILER=/usr/bin/g++-14 \
  -DCMAKE_CUDA_FLAGS="-allow-unsupported-compiler" -DCMAKE_CUDA_RUNTIME_LIBRARY=Shared
cmake --build build70-v06 -j 8
```

For Inkling/`hy4flash` on CUDA 12.8+ a `CMakeLists.txt` patch is additionally required:
`basalt_arch_120a` compiles Qwen/Jina kernels only for `sm_120a`, otherwise window-gemm fails with
`no kernel image is available for execution on the device`. Patch backup —
`CMakeLists.txt.pre-sm70-fix` (No. 021).

Qwen Flash-Next service at 262k:

```bash
bin/basalt serve --config configs/serve-262k-v06.json --reasoning-budget-tokens 256
```

| Model | Context | prefill tok/s | decode tok/s |
|---|---|---|---|
| Qwen3.8-Flash-Next UD-Q4_K_XL (77.5 GiB) | 262144 (bench 133249) | 1437.5 / 1465.5 / 1456.5 / 1330 (16k/32k/64k/131k) | 68.4 / 146.8 / 72.2 (conv/struct/prose) |
| Inkling-2-Mini NVFP4 DQ8 (19 GiB) | 65536 (deep 505469) | 1427 / 1352 / 1218; 1019 / 680 / 467 (16k/32k/64k; 131k/262k/524k) | 121.2 / 215.7 / 101.6 |

Note: v0.6 vs v0.4 — no regression and no proven win (all deltas ≤1.9%, `-r 1`). Inkling at 512k
evicts experts to RAM (`ram_experts_mib=7059`), decode after the long prefill drops to ~26 tok/s.
Non-anchor.

---

## Drafters on V100 (what to take so you don't measure it yourself)

Evidence: [No. 014](journal/entries/014.md), [No. 016](journal/entries/016.md).

| Model | No drafter | MTP | DFlash2 | DSpine |
|---|---|---|---|---|
| Qwen3.8-27B IQ3_XXS | 34.39 | 62.69 | **71.08** (n7) | 62.03 |
| Qwen3.8-27B UD-Q4_K_M | 34.68 | 74.57 | 77.85 | **80.84** (n15) |

DFlash2 ≈ **2×** without caveats. DSpine needs a build patch (fix in No. 016) and works only in the
`llama.cpp` fork branch `dspine` on sm_70; it does not exist in Strata. Max context for UD-Q4_K_M +
DSpine: `n15 ≥ 131072`, `n8 ≥ 229376`.

---

## What is NOT a setting in these files

- Numbers from the HTTP stream — the journal requires engine timings ([`RULES.md`](RULES.md) #6).
- Decode without 4 repeats on an idle server — observation, not a conclusion (#5).
- A difference <3 tok/s — noise (#5).
