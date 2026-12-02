# Glossary — terminology & common data (English)

Standardized vocabulary used across `README.md`, `RULES.md`, `TEMPLATE.md`, `journal/`, `feed.jsonl`,
and the website. Use these exact spellings for **common data** and SEO/GEO consistency.

## Core entity

| Term | Definition |
| --- | --- |
| **AI Flight Log** | This append-only, measurement-first engineering journal. |
| **flight log** | Dated append-only record; failures first-class; raw evidence; corrections are new entries. |
| **entry** | One dated journal record `journal/entries/NNN.md` + one `feed.jsonl` line. |
| **No. NNN** | Entry number, zero-padded 3 digits, append-only, never renumbered. (`№` is not used.) |
| **anchor** | The fixed comparison line (RULES #4); `anchor: true`. |
| **non-anchor** | Experimental variant not on the anchor line; `anchor: false`. |
| **correction** | `kind: correction` entry that fixes a prior entry without changing measured numbers. |
| **scope note** | Entry that records repository scope (e.g. No. 022: No. 019 is a 16 GB test). |

## Hardware

| Term | Definition |
| --- | --- |
| **Tesla V100 SXM2 32 GB** | NVIDIA Volta GPU, GV100, 32,768 MiB HBM2, SXM2→PCIe adapter, compute-only, `sm_70`, PCI ID `10de:1db5`. |
| **Tesla V100 PCIe 32 GB** | Same silicon on a PCIe card, 250 W limit; the contributor host. |
| **V100-SXM2-32GB** | Canonical short name (`V100 SXM2-32GB`, `V100 32GB`). |
| **Volta** | GPU architecture; `sm_70`. Not Turing (`sm_75`), not Ampere. |
| **`sm_70`** | CUDA compute capability; engine kernels must include `sm_70`. |
| **HBM2** | High-bandwidth memory; 32 GB per card; stock **877.5 MHz**. |
| **PCIe 3.0 x16** | Host link; current = max; no downgrade (`LnkSta 8GT/s x16`). |
| **ECC** | Error-correcting memory; enabled; `uncorrectable ECC` = hardware fault. |
| **R580** | NVIDIA driver branch; **580.178.04**; last with Volta; not `-open`. |
| **SXM2** | GPU socket; requires an adapter for PCIe here. |
| **compute-only** | No video outputs; desktop on the Ryzen iGPU. |

## Software / engine

| Term | Definition |
| --- | --- |
| **Strata** | Primary inference engine. App 0.2.x, control **0.1.61**, engine **0.1.60** `linux-x86_64-cuda-cuda12` (anchor line 0.1.57–0.1.60). |
| **Lapilli** | Second engine line; **v0.6.0-v100.1** (`6f0a1e6b`); **Basalt** fork; `ildargiv/lapilli-v100`. Non-anchor. |
| **Basalt** | Lapilli's model pack format; `.basalt`; `basalt-bench` for numbers, `basalt serve` for the API. |
| **llama.cpp `dspine`** | Third engine line; fork `Ajay9o9/llama.cpp` branch `dspine` (`d493f84`), CUDA sm_70; 27B drafters. Non-anchor. |
| **CUDA 12.9** | Toolkit for the `sm_70` builds; not CUDA 13 on Volta. |
| **engine `class`** | Number class `engine`: engine-internal timings. |
| **`standard-v1`** | `strata bench run` benchmark protocol (21 requests, sanity 12/12). |

## Model

| Term | Definition |
| --- | --- |
| **Qwen3.8-Flash-Next** | MoE LLM; anchor quant IQ3_XXS; API name `qwen3.8-flash-next-iq3_xxs`. |
| **GSQ-RCO IQ3_XXS** | Anchor quantization; pack `iq3_xxs`; GGUF; **71 GB**, 2 shards. |
| **IQ3_S** | ~3-bit i-quant; PCIe host and 16 GB tests; 78 GB. |
| **UD-Q4_K_XL** | Unsloth dynamic 4-bit quant; `.basalt`; 77.5 GiB placed, ~108 GB file. |
| **DeepSeek-V4.1-Flash** | Second model family; ISTA-DAS **IQ2_XXS 2.00 bpw**; 138 GB; pack `maya-ds4`. |
| **Inkling-2-Mini** | Third model; **NVFP4 DQ8**; 19 GiB; arch `inkling2`; 65,536 context, 505,469-token prefill tested. |
| **MoE** | Mixture-of-Experts; Qwen3.8-Flash-Next: 512 experts / 10 active. |
| **native context** | **262,144** tokens (Qwen3.8-Flash-Next). |
| **DFlash2** | Speculative draft model; `qwen3.8-flash-next-dflash2.q4_0-selq4.pack`. |
| **DSpine** | Speculative drafter for 27B in the `dspine` llama.cpp fork; needs a code-bridge patch. |

## Runtime knobs

| Term | Definition |
| --- | --- |
| **expert cache** | VRAM cache of MoE experts; `--expert-cache auto`; **slots** + **GiB**. |
| **expert cache slot** | One cached expert slot; **15,289** / 24.4 GiB on the 32 GB anchor. |
| **expert hit rate** | % of expert accesses served from VRAM; **96.2–99.0%** on the 32 GB anchor. |
| **KV cache** | Key/value cache; `--kv int8`; `q4_0`/`q8_0`/`f16` variants. |
| **`--kv int8`** | 8-bit KV cache (anchor). |
| **`--kv-resident`** | Tokens kept KV-resident; **32768** (anchor). |
| **`--vram-reserve-mib`** | VRAM reserved for non-cache; **1280** on the PCIe config. |
| **`--expert-cache auto`** | Engine sizes the expert cache to free VRAM. |
| **`--max-context`** | **262144** (anchor); bench may use 133,249. |
| **`--spec` / speculative** | Speculative decoding; `--spec 6`; DFlash2; `--draft-conf 0.65`. |
| **`STRATA_PF_WMMA`** | Prefill toggle; **+9.4%** on SXM2, +5.5% on PCIe; not bit-exact. |
| **sm_70 switches** | `STRATA_SM70_TABLE`, `STRATA_FUSE_DECODE`, `STRATA_ARGMAX_ROWS_SM70`, `STRATA_GR_NORM_FAST` (bit-exact). |
| **`STRATA_ROUTE_PRIOR`** | Routing prior from the 12 GB card era; **not used** on the 32 GB anchor. |
| **`BASALT_MODELS`** | CMake model-family list; `qwen4exp,inkling2,hy4flash` for all tested packs. |
| **`-ngl` / `--n-gpu-layers`** | GPU layers; 99/999 = all. |

## Measurement

| Term | Definition |
| --- | --- |
| **prefill** | Prompt processing; **prefill tok/s**. |
| **decode** | Token generation; **decode tok/s**. |
| **pp / tg** | `basalt-bench` / llama.cpp prompt t/s and generation t/s. |
| **TTFT** | Time to first token (client). |
| **`client` class** | TTFT + tok/s over HTTP streaming; includes TTFT + network/queue; lower prefill than `engine`. |
| **`engine` class** | Engine-internal timing; not client TTFT. |
| **reused / read** | `prompt … = N reused + M read`; cached prefix vs freshly read tokens. |
| **n** | Repeats; **n=4** minimum for a conclusion; n=1 = observation. |
| **within noise** | Difference **< 3 tok/s**. |
| **`under-traffic`** | Run while agent traffic is present. |
| **warmup** | Pre-series warmup run (excluded); the first round after idle on a cold cache is warm-up. |
| **idle server** | No other load; required for a clean n=4. |
| **needle-in-a-haystack** | Long-context recall test; `needle_bench.py`; **9/9 FOUND** at 26.5K/106K/200.8K. |
| **fresh read** | 0 reused tokens; the anchor uses depth-10% fresh arms. |

## Failure

| Term | Definition |
| --- | --- |
| **failure class** | `hardware` / `driver` / `engine` / `config` / `operator` / `harness`. |
| **`hardware`** | Card/host fault. |
| **`driver`** | GPU driver. |
| **`engine`** | Inference engine. |
| **`config`** | Wrong settings. |
| **`operator`** | Human action error. |
| **`harness`** | Measurement-tool error. |
| **OOM** | Out of memory; `cudaMalloc OOM`. |
| **uncorrectable ECC** | Unrecoverable memory error; HBM degradation. |
| **`not measured`** | Required value when not measured; never invent. |

## Units

`MiB`/`GiB` (memory), `GB` (model size on disk), `MHz` (HBM; 877.5), `W`, `°C`, `tok/s`, `s`, `ms`,
`tokens`, `MiB/s`, `n=`. Context `262144`. Percent `%`.
