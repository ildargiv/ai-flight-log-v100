# Flight log

Index of dated entries. **Language policy:** English-only (US); entries, rules, template, and this
index are English; quoted engine output is verbatim; raw `logs/` may contain original-language
fragments preserved as evidence. **Append-only** — corrections are new `correction` entries, see
[`../RULES.md`](../RULES.md). Anchor line: see [`../README.md`](../README.md#model-and-configuration).

**Scope:** Tesla V100 **32 GB** cards (SXM2 `10de:1db5`, PCIe 32 GB). 16 GB tests live in
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb); No. 019 was a 16 GB
test published here before the split — see the pointer [No. 022](entries/022.md).

**Machine feed:** [`feed.jsonl`](feed.jsonl) (schema in `RULES.md` #7). **Raw runs:**
[`../results/`](../results/). **Terminology:** [`../GLOSSARY.md`](../GLOSSARY.md).

| No. | Date | Engine | Kind / class | Summary (EN) |
| --- | --- | --- | --- | --- |
| [001](entries/001.md) | 2026-11-05 | 0.1.56 → 0.1.57-cuda12 | mixed / driver + hardware + config + operator + harness | V100 brought up: 595 cannot see Volta, SXM2 adapter link fell to x1, a 3060-era service capped 187 W, `user_args` is the only config channel; first n=1 numbers prefill 998–1633 / decode 75.5–81.1. |
| [002](entries/002.md) | 2026-11-05 | 0.1.57-cuda12 | success / bench (anchor) | standard-v1 complete, **21/21**, sanity **12/12**, n=3 idle: prefill **1280** (4k) / **1584** (16k), decode **72.8 / 71.9**, short 90.8, TTFT 0.71–10.37 s. Anchor line. |
| [003](entries/003.md) | 2026-11-05 | 0.1.57-cuda12 | success / bench | Needle 32k/128k × depths 10/50/90: **6/6 FOUND**; fresh-read prefill 1560 / 1364 tok/s; depth-90 arms inherit the prefix and are not anchorable; 262k label skipped (larger than context). |
| [004](entries/004.md) | 2026-11-05 | 0.1.57-cuda12 | success / bench, `under-traffic` | Needle 250k label / **200,852** actual tokens × 10/50/90: **3/3 FOUND**; anchor prefill curve 1560 → 1364 → **1271** tok/s at 26.5K/106K/201K. |
| [005](entries/005.md) | 2026-11-05 | 0.1.57-cuda12 | success / bench (anchor) | Decode anchor n=4 idle: **70.4 / 68.6 / 63.4** tok/s at 4.5K/35K/139K; prefill plateau 1417–1554; the short arm (105.5 ±20) is speculative-acceptance noise, not anchorable. |
| [006](entries/006.md) | 2026-11-05 | 0.1.57-cuda12 | failure-expected / harness | Paired A/B `PF_WMMA` at 35K, n=4: prefill **−0.1%** against a claimed +10%; decode within overlapping ranges. Later invalidated by No. 012 — the toggle never reached the engine. |
| [007](entries/007.md) | 2026-11-05 | 0.1.57-cuda12 | neutral / tuning | `engine calibrate` (703 s, exclusive): defaults win on every axis, `settings {}` — nothing to apply; lead: expert cache 15,162 vs 11,857 slots. |
| [008](entries/008.md) | 2026-11-05 | n/a (cuBLAS harness) | invalid / harness | **INVALID** — published before the run finished; its 134.5 TF/s and BF16 numbers were never measured. Superseded by 008-i. |
| [008-i](entries/008-i.md) | 2026-11-05 | cuBLAS 12.9 | correction / harness | Real GEMM: fp16→fp32 median **90.75 TF/s**; `COMPUTE_16F` accepted on Volta; D/E refused by a harness bug; new rule: no entry before raw files exist. |
| [009](entries/009.md) | 2026-11-05 | 0.1.57-cuda12 | correction / config | "Conv-cache squeezes the expert cache" **refuted**: 15,289 slots / 24.81 GiB in both arms; the 66–75% hit rate was the double-launch race; clean hit 93.0–97.9%. |
| [010](entries/010.md) | 2026-11-05 | cuBLAS 12.9 (repaired) | success / bench | GEMM-bis all arms: fp16→fp32 **90.62** (reproduces 008-i within 0.15%), FP32 **13.69**, BF16 accepted but **emulated 9.78 TF/s** — slower than FP32, no native path. |
| [011](entries/011.md) | 2026-11-05 | 0.1.57-cuda12 | success / tuning | Verified `GDN_REC_WARP=2` A/B (environ proof): prefill 1559.3 vs 1554.7 = **+0.3%**, under noise; stays off. |
| [012](entries/012.md) | 2026-11-05 | 0.1.57-cuda12 | correction / config | **Correction to No. 006**: the toggle never reached the engine. Verified `PF_WMMA` = **+9.4%** prefill (1701.0 vs 1554.7, n=4, 13/16 pairs); adoption awaits a quality A/B. |
| [013](entries/013.md) | 2026-11-06 | 0.1.57-cuda12 | success / bench | Quality A/B `PF_WMMA`: **20/20 vs 20/20**, 19/20 sha-identical (the one diff is JSON whitespace, also present inside stock); speed direction reproduced; adopted in the agent profile, anchor stays stock. |
| [014](entries/014.md) | 2026-11-09 | llama-dspine `d493f84` (sm_70) / 0.1.59 install | mixed / engine + harness | 27B drafter bake-off: DFlash2 ≈2× confirmed (IQ3_XXS **67.76** tok/s, 54.1%, acc_len 4.78); UD-Q4_K_M DFlash2 76.26 vs MTP 74.57; DSpine arm not confirmed (no code bridge). |
| [015](entries/015.md) | 2026-11-09 | 0.1.57 → 0.1.59-cuda12 | mixed / engine + config | Live fresh A/B: `PF_WMMA` prefill **+8.3%** (0.1.57) and **+10.0%** (0.1.59); 0.1.59 itself no speed gain (−0.2 / −0.95%); the env key is lost on migration/update — environ proof mandatory. |
| [016](entries/016.md) | 2026-11-09 | llama-dspine `d493f84` + Strata 0.1.59 | mixed / engine + config + harness | 27B: DSpine activation fixed and confirmed; IQ3_XXS DFlash2 n7 **71.08** tok/s, UD-Q4_K_M DSpine n15 **80.84** (copy 123.7), max context n8 ≥229,376; Flash-Next `draft-conf 0.65` acceptance 85%. |
| [017](entries/017.md) | 2026-11-08 | 0.1.56-cuda12 | success / bench | **V100 PCIe 32 GB + IQ3_S**: the sm_70 recipe transfers — `PF_WMMA` **+5.5%** prefill, decode core **+5…+7%** (11/12 pairs), quality **24/24** byte-identical. |
| [018](entries/018.md) | 2026-11-20 | strata-dsv41 0.1.59 (sm_70) | success / bench | DeepSeek-V4.1-Flash **IQ2_XXS 2.00 bpw** context line on host 2: prefill **160 → 627**, decode **12.1 → 10.4**, TTFT 6.4 → 209 s over 1k→128k; NVMe under the pack +11–16% (observation). |
| [019](entries/019.md) | 2026-11-23 | 0.1.60-cuda12 / Control 0.1.61 | mixed / bench + config + hardware + harness, `under-traffic` | **16 GB-card test** (canonical copy: sibling No. 013). IQ3_S 78 GB at 262,144 still serves; expert cache **4,447 slots / 8.48 GiB**, hit 62–79%; prefill 624/670 (4k), 1274 (17k), decode 53.0/66.2/64.4; five sm_70 switches absent from environ. |
| [020](entries/020.md) | 2026-11-28 | Lapilli/Basalt v0.6.0-v100.1 (`6f0a1e6b`) | mixed / bench + engine + config | Basalt v0.4 → v0.6 on Flash-Next UD-Q4_K_XL: no regression and no proven win — prefill 1437.5/1465.5/1456.5/1330 vs 1436.5/1470/1458/1332, decode 68.4/146.8/72.2 vs 67.1/145.4/72.5 (all ≤1.9%, `-r 1`); smoke `PONG v06`, load 192.6 s. |
| [021](entries/021.md) | 2026-11-28 | Lapilli/Basalt v0.6.0-v100.1 (`6f0a1e6bca-dirty`) | mixed / bench + engine + build | Inkling 2 Mini NVFP4 DQ8 on 1×V100 SXM2: decode **121/216/102** tok/s, prefill 1427→1218 (16k→64k) and 1019/680/467 (131k/262k/524k); **512k prefill without OOM**; sm_70 needs a local CMake patch. |
| [022](entries/022.md) | 2026-12-02 | — (scope note) | neutral / scope | **No. 019 is a 16 GB-card test**; its canonical copy is No. 013 in `ai-flight-log-v100-16gb`. Numbers unchanged, No. 019 stays in history, the 32 GB anchor is unaffected. |
