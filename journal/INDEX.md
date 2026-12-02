# INDEX — measurements by card, model and memory

Built from [`feed.jsonl`](feed.jsonl). Columns match queries like
`V100 32GB Qwen decode tok/s`, `V100 32GB GGUF`, `DeepSeek V4.1 Flash V100`, `96GB RAM LLM V100`.
Copy-ready settings — [`../WORKING.md`](../WORKING.md), dead ends — [`../DEAD-ENDS.md`](../DEAD-ENDS.md).

| No. | Date | Card / VRAM | RAM | Model / quant (size) | Context | prefill → decode, tok/s | Result |
|---|---|---|---|---|---|---|---|
| [001](entries/001.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB (Ryzen 5600G) | Qwen3.8-Flash-Next **IQ3_XXS** (71 GB) | 262144 | 998→1633 / 75.5–81.1 | card brought up: 595 cannot see Volta, x1 link, 187 W ghost cap |
| [002](entries/002.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | **1280 / 1584** → **72.8 / 71.9** (short 90.8) | standard-v1: 21/21, sanity 12/12, n=3; **anchor** |
| [003](entries/003.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | fresh-read 1560 / 1364 | needle 6/6 FOUND (32k/128k × depths 10/50/90) |
| [004](entries/004.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 (200,852 actual) | 1560 → 1364 → **1271** | needle 3/3 at 200.8K; full context closed |
| [005](entries/005.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | 1417 / 1554 → **70.4 / 68.6 / 63.4** at 4.5K/35K/139K | decode anchor; short arm = spec noise |
| [006](entries/006.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | −0.1% on `PF_WMMA` | **invalid measurement**: toggle never reached the engine (see 012) |
| [007](entries/007.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | calibrate: decode 85.1–93.3 | defaults win, `settings {}` |
| [008](entries/008.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | — (GEMM harness) | — | cancelled | **INVALID**: published before the run finished |
| [008-i](entries/008-i.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | — (cuBLAS 12.9) | — | fp16→fp32 **90.75 TF/s** | correction; `COMPUTE_16F` accepted on Volta |
| [009](entries/009.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | hit rate 96.2–97.9% | expert cache **15,289 slots**; "squeeze" refuted |
| [010](entries/010.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | — (cuBLAS, repaired) | — | fp16 90.62 · FP32 **13.69** · BF16 **9.78** | no native BF16 — emulation, slower than FP32 |
| [011](entries/011.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | `GDN_REC_WARP=2`: 1559.3 vs 1554.7 = **+0.3%** | toggle off (below noise) |
| [012](entries/012.md) | 2026-11-05 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | **1701.0 vs 1554.7 = +9.4%** | correction to 006: the toggle works, it was not applied |
| [013](entries/013.md) | 2026-11-06 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | +6…+24% prefill | quality **20/20 vs 20/20**, zero substantive diffs → adopted in agent profile |
| [014](entries/014.md) | 2026-11-09 | V100 SXM2 **32 GB** | 96 GB | Qwen3.8-27B **IQ3_XXS** 10.4 GB / **UD-Q4_K_M** 16.46 GB | 32768 | IQ3_XXS: none 34.39 → **DFlash2 67.76**; UD-Q4_K_M: MTP 74.57 → **DFlash2 76.26** | DFlash2 ≈2×; DSpine not confirmed (no code bridge) |
| [015](entries/015.md) | 2026-11-09 | V100 SXM2 **32 GB** | 96 GB | IQ3_XXS (71 GB) | 262144 | `PF_WMMA` **+8.3%** (0.1.57) and **+10.0%** (0.1.59) | 0.1.59 is not a speed upgrade; the key was lost again on update |
| [016](entries/016.md) | 2026-11-09 | V100 SXM2 **32 GB** | 96 GB | Qwen3.8-27B IQ3_XXS / UD-Q4_K_M | up to **229,376** | IQ3_XXS DFlash2 **71.08** (n7); UD-Q4_K_M DSpine **80.84** (n15) | DSpine fixed; Flash-Next `conf 0.65` → acceptance 85% |
| [017](entries/017.md) | 2026-11-08 | V100 **PCIe 32 GB** (250 W) | **64 GB** (Xeon 2690 v4) | Qwen3.8-Flash-Next **IQ3_S** 78 GB | 131072 | 1220.7/1538.3 → 69.5/66.2; `PF_WMMA` **+5.5%** | recipe transfers to PCIe; 78 GB do not fit 64 GiB RAM (cold round) |
| [018](entries/018.md) | 2026-11-20 | V100 SXM2 **32 GB** (host 2) | **125 GB** (Xeon 2673 v3) | DeepSeek-V4.1-Flash **IQ2_XXS 2.00 bpw** (138 GB) | 1k…128k | 160 → **627** / **12.1 → 10.4** | context line; NVMe under the pack +11–16% (observation) |
| [019](entries/019.md) | 2026-11-23 | V100 SXM2 **16 GB** (`10de:1db1`) | **96 GB** (Ryzen 5600G) | Qwen3.8-Flash-Next **IQ3_S** 78 GB | 262144 | 624/670 (4k) · 1274 (17k) → **53.0 / 66.2 / 64.4** | **16 GB-card test** (canonical: sibling No. 013); expert cache 4,447 slots, hit 62–79%; `under-traffic`, non-anchor |
| [020](entries/020.md) | 2026-11-28 | V100 SXM2 **32 GB** (host 2, `omarchy`) | 125 GB (Xeon 2673 v3) | Qwen3.8-Flash-Next **UD-Q4_K_XL `.basalt`** 77.5 GiB | 262144 (bench 133249) | prefill 1434–1466 → 1329; decode **68 / 147 / 72**; new−old ≤1.9% | Lapilli/Basalt v0.4 → v0.6 (`6f0a1e6b`): no regression, no proven win; smoke `PONG v06`; needs n≥4 and a rebuild with inkling2/hy4flash |
| [021](entries/021.md) | 2026-11-28 | V100 SXM2 **32 GB** (host 2, `omarchy`) | 125 GB (Xeon 2673 v3) | Inkling-2-Mini **NVFP4 DQ8** 19 GiB | 65536 (deep prefill 505469) | 1427 → 1218 (16k→64k), 1019 / 680 / 467 (131k/262k/524k); decode **121 / 216 / 102** | 512k prefill on 1×V100 without OOM; decode = README, prefill −7…−9%; sm_70 needs a local CMake patch |
| [022](entries/022.md) | 2026-12-02 | — | — | — | — | — | **scope pointer**: No. 019 is a 16 GB test; canonical copy is sibling No. 013 |

## How to read the "Result" column

- `failure` / `INVALID` — an entry of equal rank: it has a symptom and a workaround (see `DEAD-ENDS.md`).
- `observation` — a value below the RULES #5 threshold (decode without 4 repeats, difference <3 tok/s) —
  a guide, not an anchor.
- There is one anchor line: V100 SXM2-32GB + IQ3_XXS + 262K + `--kv int8` + the bit-exact sm_70
  switches. Everything else is a separate entry.
