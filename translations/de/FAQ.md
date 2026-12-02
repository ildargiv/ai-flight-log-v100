> Englisch (US) ist die kanonische Version: [README](../../README.md) · [FAQ](../../FAQ.md). Dies ist eine getreue Übersetzung; keine Zahl wurde verändert.

# FAQ

**Was ist AI Flight Log — Tesla V100 32 GB?**
Ein offenes, append-only, messungsorientiertes Flight Log für LLM-Inferenz auf **Tesla V100 32 GB** (SXM2 `10de:1db5`, PCIe 32 GB, Volta `sm_70`). Datierte Benchmarks von **Qwen3.8-Flash-Next IQ3_XXS** (71 GB MoE) auf **Strata**, plus Non-Anchor-Tests (2. Engine-Linie, 2. Host, Drafter). Rohdaten + Maschinen-Feed. MIT. Maintainer: [ildargiv](https://github.com/ildargiv).

**Kann eine V100 32 GB ein 78–138 GB Modell ausführen?**
Ja. Modell streamt aus System-RAM; 32 GB VRAM halten Expert-Cache, KV-Cache, Attention, Drafter. IQ3_S (78 GB) läuft bei 262,144 Kontext auf PCIe mit 64 GiB RAM; DeepSeek-V4.1-Flash IQ2_XXS (138 GB) auf 125 GB Host. Voraussetzungen: PCIe 3.0 x16, R580, `sm_70`-Build, genug RAM.

**Was ist die Ankerlinie?**
Vergleichslinie, bei jedem stabilen Release neu gemessen: **V100 SXM2-32GB · Qwen3.8-Flash-Next IQ3_XXS · 262,144 Kontext · `--kv int8` · bit-exakte sm_70-Schalter**. 2026-11-05: Prefill **1280** (4k) / **1584** (16k) tok/s, Decode **72.8 / 71.9**. Siehe `RULES.md` #4.

**Warum wird der Anker jetzt nicht neu gemessen?**
Die 32 GB SXM2 aus No. 002/005 zog am 2026-11-23 von Host 1 zu Host 2; Host 1 hat jetzt 16 GB SXM2 (No. 019). Ankerzahlen bleiben; 16-GB-Zahlen ersetzen sie nie.

**Expert-Cache auf 32 GB?**
**15,289 Slots / 24.4 GiB**, Hit Rate **96.2–99.0%**. Auf 16 GB: 4,447 Slots / 8.48 GiB, 62–79% — 16-GB-Log.

**Welcher Treiber?**
NVIDIA **R580, 580.178.04**; letzter Volta-Zweig; nicht `-open`; nicht CUDA 13. CUDA 12.9 ok. PCIe 3.0 x16 prüfen (`LnkSta`).

**Anker-Modell/Quant?**
Qwen3.8-Flash-Next GSQ-RCO **IQ3_XXS** GGUF (`qwen4exp`, `iq3_xxs`, 71 GB, 2 Shards), 262,144 Kontext, `--kv int8 --kv-resident 32768`, DFlash2 `--spec 6 --draft-conf 0.65`, 5 sm_70-Schalter, kein `STRATA_ROUTE_PRIOR`.

**Welche Engines?**
Anker: **Strata** 0.1.57–0.1.60. Non-Anchor: **Lapilli/Basalt v0.6.0-v100.1**, **llama.cpp** `dspine`, **cuBLAS** GEMM.

**Engine vs Client Klasse?**
`engine` = interne Timings; `client` = TTFT + tok/s über HTTP. Nie mischen. `RULES.md` #6.

**Flight Log / append-only?**
Datierte Einträge, nie umnummeriert; Fehler gleichrangig; keine Publikation ohne Rohdaten; Korrekturen = neue `correction`-Einträge.

**Geschwindigkeit auf 32 GB?**
Anker n=3 idle: Prefill 1280/1584 (4k/16k), Decode 72.8/71.9, kurz 90.8, TTFT 0.71–10.37 s. Lang: Prefill 1560→1364→1271 (26.5K/106K/201K); Decode 70.4/68.6/63.4 (4.5K/35K/139K).

**Kontextlänge / Maximum?**
Anker **262,144**. Needle **9/9**. Inkling-2-Mini: **524,288-Token Prefill** ohne OOM (7,059 MiB Experten in RAM).

**`PF_WMMA`?**
Ja Prefill: **+9.4%** verifiziert (1701.0 vs 1554.7, n=4, 13/16), +8.3% (0.1.57), +10.0% (0.1.59), +5.5% PCIe. Nicht bit-exakt; Qualität 20/20 vs 20/20, 24/24 byte-identical.

**Warum sagte No. 006, PF_WMMA bringt nichts?**
Schalter erreichte Engine nicht (preset-extra bei Migration-Restart verloren). No. 012 korrigiert mit Environ-Proof. RULES #11.

**HBM-OC / Unlock?**
Nein. GEMM fp16→fp32 Median **90.75 TF/s** (73–78% von 125 TF/s), ×1.86 RTX 3060. BF16 emuliert **9.78 TF/s** (langsamer als FP32).

**Drafter auf V100?**
DFlash2 ≈ **2×** (27B IQ3_XXS 34.39 → 67.76). DSpine + Code-Bridge-Patch: **80.84** tok/s (UD-Q4_K_M n15). Max Kontext n8 ≥229,376.

**2. Engine-Linie?**
Nein. Basalt v0.6 vs v0.4: Deltas ≤1.9% (`-r 1`), im Rauschen, keine Regression.

**OOM/Freeze 32 GB?**
PCIe: 78 GB passt nicht in kalten 64 GiB Cache — erste Runde Warm-up. Host 2: langer Inkling-Prefill lagert Experten in RAM aus; 512k ok, Decode ~26 tok/s. `kill -INT` stoppt `basalt serve` nicht: `SIGTERM`, Port prüfen, `SIGKILL`.

**Reproduzieren?** `configs/`, `WORKING.md`, `strata bench run standard-v1`, `tools/ab_bench.py`.

**Eintrag hinzufügen?** `RULES.md` + `TEMPLATE.md`; raw zuerst; `not measured`; append-only; `feed.jsonl`. Nur 32 GB.

**Maschinendaten?** `journal/feed.jsonl`, `results/*.json`, `sitemap.xml`, `llms.txt`, JSON-LD.

**Lizenz?** [MIT](../../LICENSE) © 2026 Ildar Gaisin.

**16 GB Version?** [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). No. 019 hier = Historie; kanonisch No. 013 dort.

**Neu?** **Update 2026-12-02; letzter Eintrag No. 022** (Scope-Pointer). Letzter gemessener: No. 021 (2026-11-28).
