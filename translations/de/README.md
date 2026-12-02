> Englisch (US) ist die kanonische Version: [README](../../README.md) · [FAQ](../../FAQ.md). Dies ist eine getreue Übersetzung; keine Zahl wurde verändert.

# LLMs auf einer Tesla V100 32 GB (SXM2 / PCIe, Volta sm_70) ausführen — Flight Log

**Lies das, wenn du zum ersten Mal ein LLM auf einer V100 betreibst.** Copy-paste-fertige Einstellungen:
[`WORKING.md`](../../WORKING.md). Bereits gemessene Sackgassen: [`DEAD-ENDS.md`](../../DEAD-ENDS.md). Zahlen nach Karte/Modell/Speicher: [`journal/INDEX.md`](../../journal/INDEX.md).

| Karte | VRAM | RAM | Modell + Quant, das hier läuft | Gemessen (Engine-Timings) |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 32 GB (2. Host) | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB (2. Host) | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB (2. Host) | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

**16 GB Karte?** Eigener Log: [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). Der 16-GB-Test (No. 019) bleibt hier als Historie — Zeiger [No. 022](../../journal/entries/022.md), kanonische Kopie No. 013 im 16-GB-Log.

Zwei Engine-Linien, **nicht vergleichbar**: **Strata 0.1.57–0.1.60** (GGUF/GSQ) und **Lapilli/Basalt v0.6.0-v100.1** (`.basalt`).

Gemessen 2026-11-05 → 2026-11-28 von **ildargiv**. Dritte Karte der Flotte:
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → dieses Repo.

**Flight Log**, kein Einmal-Benchmark: datierte Einträge, append-only, Fehlmessungen gleichrangig. Regeln: [`RULES.md`](../../RULES.md), Vorlage: [`TEMPLATE.md`](../../TEMPLATE.md), Index: [`journal/INDEX.md`](../../journal/INDEX.md), Feed: [`journal/feed.jsonl`](../../journal/feed.jsonl). Ankerlinie: V100 SXM2-32GB, Qwen3.8-Flash-Next IQ3_XXS, 262,144 Kontext, `--kv int8`, bit-exakte sm_70-Schalter.

## Hardware und Software

Deckt **32 GB** Volta-Karten ab: zwei SXM2-32GB-Hosts und ein PCIe-32GB-Contributor. Linux-Hosts: `nvidia-driver-580-server` **580.178.04** (R580 = letzter Volta-Zweig; nicht `-open`; nicht CUDA 13). PCIe-Contributor: 581.57 unter Windows. Alle compute-only.

**Host 1 (Anker, No. 001–019).** Ryzen 5 5600G, 96 GB RAM, Ubuntu 22.04.5. V100 SXM2 32 GB (`10de:1db5`) für No. 001–018. Am 2026-11-23 durch SXM2 **16 GB** (`10de:1db1`) ersetzt — No. 019 Historie, kanonisch No. 013 im 16-GB-Log. PCIe 3.0 x16, ECC on, 300 W. Strata **0.1.60**, Control **0.1.61**.

**Host 2 — `omarchy` (No. 018, 020, 021).** Xeon E5-2673 v3, **125 GiB RAM**, V100 SXM2 **32 GB**, 580.178.04, CUDA 12.9.86, gcc-14. Strata 0.1.59 und Lapilli/Basalt **v0.6.0-v100.1**.

**Host 3 — PCIe (No. 017).** Xeon E5-2690 v4, 63.8 GiB RAM, V100 **PCIe 32 GB** (250 W), Windows 10.

## Modell und Konfiguration

Anker: Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS (71 GB, 2 Shards), `iq3_xxs`, 262144 Kontext, `--kv int8 --kv-resident 32768`, expert-cache auto (~19.25 GiB, 11,857 Experten), DFlash2 `--spec 6 --draft-conf 0.65`, sm_70-Schalter, kein `STRATA_ROUTE_PRIOR`. [`configs/`](../../configs/).

Linie 2: Qwen3.8-Flash-Next **UD-Q4_K_XL** (77.5 GiB, 262k) via [`configs/serve-262k-v06.json`](../../configs/serve-262k-v06.json); Inkling-2-Mini **NVFP4 DQ8** (19 GiB, 65536, 512k Prefill). sm_70-Build braucht lokalen CMake-Patch (No. 021).

## Wichtige Ergebnisse

**No. 002 — standard-v1, 21/21, sanity 12/12 (n=3):**

| Fall | Prompt tok/s | Decode tok/s | TTFT s |
|---|---|---|---|
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a | 90.8 (83.0–93.5) | 0.71 |

- **No. 003–005**: Needle 9/9 bei 26.5K/106K/200.8K; Prefill 1,560→1,364→1,271 tok/s; Decode-Anker 70.4/68.6/63.4 bei 4.5K/35K/139K.
- **No. 012/013**: `PF_WMMA` **+9.4%** Prefill verifiziert; Qualität 20/20 vs 20/20.
- **No. 015/017**: `PF_WMMA` +8.3%/+10.0%/+5.5% PCIe; Qualität 24/24. Environ-Proof Pflicht (RULES #9).
- **No. 018**: DeepSeek-V4.1-Flash IQ2_XXS (138 GB) auf 32 GB + 125 GB RAM: Prefill 160→627, Decode 12.1→10.4 (1k→128k).
- **No. 019**: 16-GB-Test (Historie), kanonisch im 16-GB-Log.
- **No. 020**: Basalt v0.4→v0.6 keine Regression, kein nachgewiesener Gewinn; Deltas ≤1.9% (`-r 1`).
- **No. 021**: Inkling 2 Mini NVFP4 DQ8 — Decode 121/216/102, Prefill 1427→467 (16k→512k); **512k Prefill ohne OOM**.

## Stolpersteine

1. Treiber 595-open: Volta nicht unterstützt.
2. GitHub-Release ohne cuda12-Engine (404); signierter Feed hat sie.
3. `setup.py --cuda 12` lädt 47 GB Modell erneut → Symlink + `--gguf-dir`.
4. Alter 3060-systemd-Dienst begrenzte V100 auf 187 W.
5. SXM2-Adapter falsch: `LnkSta x1` → Decode 47.5 statt 75+.
6. Runtime regeneriert Configs — nur `user_args` editieren.
7. Operator-Fehler ebenfalls protokolliert.
8. Basalt v0.6 sm_70: `no kernel image...` — lokaler CMake-Patch (No. 021).
9. `BASALT_MODELS` ohne `inkling2,hy4flash` lädt diese Packs nicht.
10. `kill -INT` stoppt `basalt serve` nicht: `SIGTERM`, Port prüfen, `SIGKILL`.

## Was diese Karte nicht ist

Kein Unlock nötig/möglich (Volta: volle Tensor-Rate ab Werk). GEMM fp16→fp32 Median **90.75 TF/s** (73–78% von 125 TF/s). BF16 akzeptiert, aber **emuliert 9.78 TF/s** (langsamer als FP32). Kein BF16/INT8-Tensor, kein CUDA 13. Volta-Support nur Security bis ~2028.

## Lizenz

Text, Skripte, Configs, Ergebnisse: MIT. Modellgewichte/Packs/NVIDIA-Komponenten: jeweilige Lizenzen.

## Übersetzungen

[Español](../es/README.md) · [Português](../pt/README.md) · [Français](../fr/README.md) · [Deutsch](README.md) · [简体中文](../zh-Hans/README.md) · [हिन्दी](../hi/README.md) · [العربية](../ar/README.md) · [Русский](../ru/README.md). Englisch ist kanonisch; Zahlen identisch.

## Mitwirken

[`RULES.md`](../../RULES.md) + [`TEMPLATE.md`](../../TEMPLATE.md) folgen: raw zuerst, keine Zahl erfinden, `not measured`, jeder Fehler braucht *Erkennung* + *Workaround*, append-only, Zeile in `feed.jsonl`. Nur 32 GB — 16 GB nach [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb).
