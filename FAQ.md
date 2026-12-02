# Frequently asked questions

**What is AI Flight Log — Tesla V100 32 GB?**
An open, append-only, measurement-first flight log of LLM inference on **Tesla V100 32 GB** cards —
SXM2 (`10de:1db5`) and PCIe 32 GB — on the Volta `sm_70` architecture. It records dated benchmarks of
**Qwen3.8-Flash-Next IQ3_XXS** (71 GB MoE) on the **Strata** engine, plus non-anchor second-engine,
second-host and drafter tests, with raw evidence and a machine-readable feed. MIT licensed.
Maintainer: [ildargiv](https://github.com/ildargiv).

**Can a 32 GB V100 run a 78–138 GB model?**
Yes. The model streams from system RAM; 32 GB VRAM holds the expert cache, KV cache, attention and
drafter. Qwen3.8-Flash-Next IQ3_S (78 GB) runs at 262,144 context on the PCIe card with 64 GiB RAM;
DeepSeek-V4.1-Flash IQ2_XXS (138 GB) runs on the 125 GB host. Requirements: PCIe 3.0 x16, R580
driver, an `sm_70` engine build, and enough RAM to page experts.

**What is the anchor line?**
One comparison line, re-measured at every stable engine release: **V100 SXM2-32GB · Qwen3.8-Flash-Next
IQ3_XXS · 262,144 context · `--kv int8` · bit-exact sm_70 switches**. Measured 2026-11-05: prefill
**1280** (4k) / **1584** (16k) tok/s, decode **72.8 / 71.9**. See `RULES.md` #4.

**Why is the anchor not re-measured right now?**
The 32 GB SXM2 card that produced No. 002/005 moved from host 1 to host 2 on 2026-11-23; host 1 now
has a 16 GB SXM2 (entry No. 019). The anchor numbers stand as recorded; a 16 GB number is never
substituted for them.

**What is the expert cache, and how big is it on 32 GB?**
A VRAM cache of MoE experts (`--expert-cache auto`). On the anchor line: **15,289 slots / 24.4 GiB**,
hit rate **96.2–99.0%**. On 16 GB the same model gets 4,447 slots / 8.48 GiB and 62–79% hit — that is
the 16 GB log's story, not this one.

**Which GPU driver for Tesla V100 (sm_70)?**
NVIDIA **R580, 580.178.04**; the last branch with Volta; **not** the `-open` module (Turing+); **not**
CUDA 13. CUDA 12.9 engine builds work. PCIe 3.0 x16 is enough; check `LnkSta` before measuring.

**Which model and quantization does the anchor use?**
Qwen3.8-Flash-Next GSQ-RCO **IQ3_XXS** GGUF (`qwen4exp`, pack `iq3_xxs`, 71 GB, 2 shards), 262,144
context, `--kv int8 --kv-resident 32768`, DFlash2 drafting (`--spec 6 --draft-conf 0.65`), the five
sm_70 switches, no `STRATA_ROUTE_PRIOR`. API name `qwen3.8-flash-next-iq3_xxs`.

**What inference engines are tested?**
Anchor: **Strata** 0.1.57–0.1.60 `sm_70` (GGUF/GSQ packs). Non-anchor: **Lapilli/Basalt
v0.6.0-v100.1** (`.basalt` packs: Qwen3.8-Flash-Next UD-Q4_K_XL, Inkling-2-Mini NVFP4 DQ8);
**llama.cpp** `dspine` fork for 27B drafters; **cuBLAS** GEMM harness for the card's tensor rate.

**What does "engine class" vs "client class" mean?**
`engine` = engine-internal timings (`strata bench run standard-v1`, `prompt … reused + … read`,
`basalt-bench`, llama.cpp perf counters). `client` = TTFT + tok/s over HTTP (`tools/ab_bench.py`).
Never mixed; client prefill is lower because it includes TTFT and network/queue overhead. See
`RULES.md` #6 and `GLOSSARY.md`.

**What is a "flight log" / "append-only"?**
Dated entries, never renumbered; a failed measurement has equal rank; nothing is published without
raw data; corrections are **new** `correction` entries, never silent edits. `journal/feed.jsonl`
mirrors entries for machines. See `RULES.md`.

**How fast is Qwen3.8-Flash-Next on 32 GB?**
Anchor, engine timings, n=3, idle: prefill 1280/1584 tok/s at 4k/16k, decode 72.8/71.9, short run
90.8, TTFT 0.71–10.37 s. Long context: fresh-read prefill 1560 → 1364 → 1271 tok/s at 26.5K/106K/201K;
decode 70.4/68.6/63.4 at 4.5K/35K/139K. That is the top of the community V100-32GB corridor
(1127–1633 / 54–77).

**How long is the context? What's the maximum?**
Anchor **262,144** (the model's native maximum). Needle recall: **9/9** at 26.5K/106K/200.8K × depths
10/50/90. On the second engine line, Inkling-2-Mini completed a **524,288-token prefill** on one V100
without OOM (7,059 MiB of experts spilled to RAM).

**Is `PF_WMMA` worth enabling?**
Yes on prefill: **+9.4%** verified (1701.0 vs 1554.7 tok/s, n=4, 13/16 pairs), later **+8.3%** on
0.1.57 and **+10.0%** on 0.1.59 in live fresh A/B, and **+5.5%** on the PCIe card. It is not
bit-exact; quality batteries were 20/20 vs 20/20 and 24/24 byte-identical, so it is adopted in the
agent profile while the release anchor stays stock.

**Why did entry No. 006 say `PF_WMMA` does nothing?**
Because the toggle never reached the engine: preset-extra is lost on a migration-restart. Entry
No. 012 corrects it with an environ proof. Lesson (RULES #11): an env key counts as applied only
after `tr '\0' '\n' < /proc/$(pgrep -x strata-host)/environ` shows it, before the first measurement.

**Is HBM overclocking or an unlock needed on V100?**
No, and there is nothing to unlock: Volta has no GeForce half-rate gate. Measured fp16→fp32 GEMM
median **90.75 TF/s** (73–78% of the 125 TF/s nameplate), ×1.86 our unlocked RTX 3060. BF16 is
accepted but **emulated at 9.78 TF/s** — slower than FP32 — which is why the engine converts BF16→FP16.

**Which drafters work on a V100?**
DFlash2 ≈ **2×** on Qwen3.8-27B (IQ3_XXS 34.39 → 67.76 tok/s). DSpine needs a code-bridge patch in
the `dspine` llama.cpp fork and then reaches **80.84** tok/s on UD-Q4_K_M (n15). Max context with
DSpine: n15 ≥131,072, n8 ≥229,376. On the anchor model, DFlash2 with `--draft-conf 0.65` gives 85%
acceptance.

**Does a second engine line change the answer?**
No. Lapilli/Basalt v0.6 vs v0.4 on Flash-Next UD-Q4_K_XL: all speed deltas ≤1.9% (`-r 1`), i.e.
within noise, and no regression. The two engine lines are never compared numerically with each
other.

**What causes OOM or a stall on 32 GB?**
On the PCIe host, 78 GB do not fit a 64 GiB cold cache — the first round after idle loses
everything (treat it as warm-up). On the second host, long Inkling prefill evicts experts to RAM by
design; 512k works but decode falls to ~26 tok/s. `kill -INT` does not stop `basalt serve`; use
`SIGTERM`, check the port, then `SIGKILL`.

**Can I reproduce it?**
Use `configs/`, the anchor settings in `WORKING.md`, `strata bench run standard-v1`, or
`tools/ab_bench.py`. Raw `results/`, `logs/`, `configs/` are provided; no secrets; original host
paths may remain; measured numbers are authoritative.

**How do I add an entry?**
Follow `RULES.md` + `TEMPLATE.md`; capture raw first; never invent; write `not measured`; a failure
needs *how to recognize* + *what to do instead* + a class; append-only; add a `feed.jsonl` line;
English. 32 GB cards only — 16 GB tests go to the sibling repo.

**Is there machine-readable data?**
`journal/feed.jsonl`; `results/*.json`; site `data/feed.jsonl`; `sitemap.xml`; `llms.txt`; JSON-LD.
See `SEO.md`.

**What license?**
[MIT](LICENSE) © 2026 Ildar Gaisin.

**Where's the 16 GB version?**
Sibling [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb); same model
family and engine, smaller expert cache. Entry No. 019 here is a 16 GB test kept for history; its
canonical copy is No. 013 there.

**What's new / last updated?**
See `journal/README.md` and `journal/feed.jsonl`. **Last updated 2026-12-02; last entry No. 022**
(a scope pointer). The last measured entry is No. 021 (2026-11-28).
