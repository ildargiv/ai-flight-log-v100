# Run AI models on a Tesla V100 (SXM2 32 GB / PCIe 32 GB / SXM2 16 GB, Volta sm_70) — flight log

**Run this if you are putting an LLM on a V100 for the first time.** Working settings to copy:
[`WORKING.md`](WORKING.md). Things already measured that do not work, so you skip them:
[`DEAD-ENDS.md`](DEAD-ENDS.md). Numbers by card / model / memory:
[`journal/INDEX.md`](journal/INDEX.md).

Find by card, model or memory:

| Card | VRAM | RAM | Model + quant that runs here | Measured (engine timings) |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 16 GB (`10de:1db1`) | 16 GB | 96 GB (90.3 GiB meminfo) | Qwen3.8-Flash-Next IQ3_S 78 GB, 262k | prefill 624/1274, decode 53–66; expert cache 4447 slots, hit 62–79% |
| V100 SXM2 32 GB (2nd host) | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB (2nd host) | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB (2nd host) | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

Two engine lines are measured here, and numbers are **not comparable across lines**:
**Strata 0.1.57–0.1.60** (GGUF/GSQ packs: Qwen3.8-Flash-Next, DeepSeek-V4.1-Flash) and
**Lapilli/Basalt v0.6.0-v100.1** (`.basalt` packs: Qwen3.8-Flash-Next, Inkling 2 Mini).

Measured 2026-11-05 → 2026-11-28 by **ildargiv**, ongoing. Third card in the fleet line:
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → this one.

**Community testing:** we publish the exact rules for measuring DeepSeek-V4.1-Flash
(IQ2_XXS, 2.00 bpw) on Strata and invite your numbers — see [`TESTING_RULES.md`](TESTING_RULES.md)
and [`outreach/call-for-testers.md`](outreach/call-for-testers.md). Your GPU does not have to be a
V100; one context length is enough, and a failed run is a valid entry.

This repo is a **flight log**, not a one-shot benchmark: dated entries, append-only, and a failed
measurement is a first-class entry with the same rank as a passing one. Rules:
[`RULES.md`](RULES.md), template: [`TEMPLATE.md`](TEMPLATE.md),
index + machine-readable feed: [`journal/INDEX.md`](journal/INDEX.md) /
[`journal/README.md`](journal/README.md) / [`journal/feed.jsonl`](journal/feed.jsonl).
Anchor line (comparable over time): one V100
SXM2-32GB, Qwen3.8-Flash-Next IQ3_XXS, 262,144 context, `--kv int8`, bit-exact sm_70 switches on.

## Hardware and software

Three Volta hosts. Both Linux hosts run `nvidia-driver-580-server` **580.178.04** — R580 is the last
NVIDIA branch with Volta; the `-open` module is Turing+ only. The PCIe contributor host runs 581.57 on
Windows. All cards are compute-only (no outputs).

**Host 1 — anchor host (entries №001–№019).** Ryzen 5 5600G (6c/12t, Cezanne iGPU drives the
desktop), 96 GB RAM (16+32+16+32, 3200 MT/s), Ubuntu 22.04.5, kernel 6.8.0-138, Secure Boot off.
Card: **Tesla V100 SXM2 16 GB** (`10de:1db1`, subsystem `10de:1db1`) as of 2026-11-23 — the SXM2-32GB
(`10de:1db5`) that entries №001–№018 were measured on now sits in host 2, so the anchor line
(V100 SXM2-**32GB**) cannot be measured on this host until the card goes back (entry №019). Link PCIe
3.0 x16 (`LnkSta 8GT/s x16`; first seating read **x1** — see entry №001), ECC on, 0 errors, 300 W.
Strata engine **0.1.60 linux-x86_64-cuda-cuda12**, Control **0.1.61**; RAM 96 GB (90.3 GiB by meminfo).

**Host 2 — `omarchy` (entries №018, №020, №021).** Xeon E5-2673 v3 (24 threads), **125 GiB RAM**,
Tesla V100 SXM2 **32 GB**, driver 580.178.04, CUDA 12.9.86, gcc-14. No AVX-512, so Basalt runs its
expert kernels on AVX-2. Runs both engine lines: Strata `strata-dsv41` 0.1.59 (sm_70) and Lapilli/Basalt
**v0.6.0-v100.1** (`6f0a1e6b`, CUDA 12.9 / gcc-14 / sm_70).

**Host 3 — PCIe contributor (entry №017).** Xeon E5-2690 v4, 63.8 GiB RAM, Tesla V100 **PCIe 32 GB**
(250 W, peak 237 W), Windows 10. The sm_70 recipe replicated there; not the anchor.

> **State as of 2026-11-28.** The anchor numbers still come from the SXM2-32GB on host 1 (entries
> №002/№005, 2026-11-05); that card now lives in host 2. Entries №020–№021 are the second engine line
> (Lapilli/Basalt) and do not move the anchor.

## Model and configuration

Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS (71 GB, 2 shards, native-experts), pack `iq3_xxs`, dflash2/MTP
drafting, context 262144, `--kv int8 --kv-resident 32768`, expert-cache auto (~19.25 GiB VRAM,
11,857 experts), conversation cache 12 slots / 16 GiB (`user_args`), env:
`STRATA_SM70_TABLE=1 STRATA_FUSE_DECODE=1 STRATA_ARGMAX_ROWS_SM70=1 STRATA_GR_NORM_FAST=1`
(all bit-exact per `docs/NVIDIA_V100.md`). No `STRATA_ROUTE_PRIOR` (3060-era compensation).
Full snippets: [`configs/`](configs/).

**Second engine line — Lapilli/Basalt v0.6.0-v100.1 (host 2).** `.basalt` packs, `basalt-bench` for
numbers, `basalt serve` for the API. Qwen3.8-Flash-Next **UD-Q4_K_XL** (77.5 GiB placed, ~108 GB file)
serves 262144 context via [`configs/serve-262k-v06.json`](configs/serve-262k-v06.json); Inkling-2-Mini
**NVFP4 DQ8** (19 GiB) serves 65536 with `spec=8` and survives a 505469-token prefill. Building v0.6
for sm_70 needs the local CMake patch described in [entry №021](journal/entries/021.md) (window-gemm
otherwise compiles only for `sm_120a`).

## Method

Engine's own timings; fresh-nonce prompts (`0 reused` on fresh arms), warm-up discarded; standard
protocol via `strata bench run` (suite standard-v1). Details per entry.

## Results

**№002 — standard-v1, complete, 21/21 requests, sanity 12/12** (median, min–max, n=3; 2 min 25 s
after model load; idle server):

| Case | Prompt tok/s | Decode tok/s | TTFT s |
| --- | --- | --- | --- |
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a per protocol | 90.8 (83.0–93.5) | 0.71 |

Raw: [`results/2026-11-05-standard-v100-sxm2-r1/`](results/2026-11-05-standard-v100-sxm2-r1/).
Community V100-32GB corridor (other hosts): prefill 1127–1633, decode 54–77 — we sit at its top.
Our RTX 3060 (unlocked fast config): prefill 684–745 → ~1.9–2.3×, decode 61 → 1.18–1.48× without
the quality-suspect prior.

**№001 first pass (n=1, nonce):** prefill 998/1535/1633 tok/s at 1.7K/8.4K/25K tokens, decode
75.5–81.1; dialogue continuation reused 47,218/47,265 prompt tokens (TTFT 2 s at 47K). Needle
(`tools/needle_bench.py`): **9/9 found** across 26.5K/106K/200.8K actual prompt tokens × depths
10/50/90 (entries №003–№004; the 200K arm closed the model's full 262,144 context). Anchor fresh-read
prefill curve: **1,560 → 1,364 → 1,271 tok/s** at 26.5K/106K/201K — flat tail, no cliff.
**№005 decode anchor (n=4, idle):** decode **70.4 / 68.6 / 63.4** tok/s at 4.5K/35K/139K prompt
tokens; prefill plateau 1,417–1,554 re-confirmed on independent nonces; the ~1.2K short arm
(105.5 ±20) is spec-acceptance noise and is explicitly *not* anchorable. Vs our unlocked 3060:
+10% decode at 139K without ROUTE_PRIOR, prefill ×2.3 at 35K.
**№006→№012: a published verdict, overturned by its own method.** №006 measured `PF_WMMA`
at −0.1% — but the switch had never reached the engine (preset-extra is lost on migration-restart).
Verified retest (direct launch, environ proof): **PF_WMMA = +9.4% prefill** (1701 vs 1555, n=4,
13/16 pairs), matching community's +10%. It is not bit-exact, so adoption waits for a quality A/B;
the anchor stays stock. `GDN_REC_WARP` (+0.3%, №011, properly verified) is genuinely below noise.

**№013 quality A/B of `PF_WMMA`** (fresh-load batteries, environ-proofed arms): 20/20 × 20/20 on an
auto-checked task battery; answers sha-identical 19/20, the single diff being JSON whitespace that
also appears within the stock arm itself — zero substantive divergences. Direction of the speed gain
reproduced (+6–24% fresh long-task prefill). Adopted for the agent profile; the release anchor stays
stock until a long-agentic quality diff (still open — the number №014 was later taken by the 27B
drafter entry).

### Entries №014–№021 (2026-11-08 → 2026-11-28)

- **№014/№016 — 27B drafters.** DFlash2 ≈2× on Qwen3.8-27B: IQ3_XXS 34.39 → **67.76** tok/s (accept
  54.1%, acc_len 4.78); UD-Q4_K_M MTP 74.57 → DFlash2 76.26. DSpine needed a code-bridge patch in the
  `dspine` llama.cpp fork and then gave **80.84** tok/s on UD-Q4_K_M (n15); max context n8 ≥229376.
  The 27B is wired to OpenCode.
- **№015/№017 — `PF_WMMA` is real, and it keeps getting lost.** Live fresh A/B: +8.3% (0.1.57) and
  +10.0% (0.1.59); replicated on a V100 PCIe 32 GB at +5.5% prefill and +5–7% decode (11/12 pairs),
  quality 24/24 byte-identical. Every engine update or migration can drop the env keys — environ proof
  before each measurement (RULES #9).
- **№018 — DeepSeek-V4.1-Flash IQ2_XXS (138 GB) runs on one 32 GB card** with 125 GB RAM: prefill
  160→627 tok/s over 1k→128k, decode 12.1→10.4 tok/s, TTFT 6.4→209 s. NVMe under the pack: +11–16%
  prefill (observation, not a controlled A/B).
- **№019 — 16 GB card, same host.** IQ3_S 78 GB at 262144 still serves, but the expert cache shrinks
  3.4× (4447 slots / 8.48 GiB) and hit rate falls to 62–79% (96–99% on 32 GB); prefill 624/670 at 4k
  and 1274 at 17k, decode 53.0/66.2/64.4. Under traffic, not the anchor; the five sm_70 switches were
  again absent from the live environ. (Sibling 16 GB repo `ai-flight-log-v100-16gb`, own host,
  reports **4,497** slots / 8.58 GiB on Strata 0.1.60 — same model+engine, different machine; not
  a controlled cross-repo A/B.)
- **№020 — Lapilli/Basalt v0.4 → v0.6 on Flash-Next UD-Q4_K_XL.** No regression and no proven win:
  prefill 1437.5/1465.5/1456.5/1330 vs 1436.5/1470/1458/1332, decode 68.4/146.8/72.2 vs
  67.1/145.4/72.5; all deltas ≤1.9% (`-r 1`, needs n≥4). Smoke `PONG v06`, load 192.6 s.
- **№021 — Inkling 2 Mini NVFP4 DQ8 on one V100.** Decode 121/216/102 tok/s (conv/struct/prose; README
  121/214), prefill 1427→1218 (16k→64k) and 1019/680/467 (131k/262k/524k). **A 512k-token prefill
  completes on a single 32 GB card without OOM** (7059 MiB of experts spill to RAM).

## Memory structure: the DeepInfer practices, measured here

We do not run DeepInfer itself — it targets SM100/Ascend 950 and CUDA 13, none of which Volta can
even execute. But its feature list is a good checklist of what inference memory really consists
of, and every item it names has a Strata counterpart we configured and measured on this card
(entries №002–№004 cite the raw data):

| DeepInfer practice | Strata counterpart on this machine | What we actually measured |
| --- | --- | --- |
| External KV-cache system (not in their release) | three-tier engine-side cache: `--prompt-cache 12` VRAM checkpoints → conversation-cache 12 slots / 16 GiB RAM parking → `SAVE/RESTORE` disk sessions (`--session-save-reclaim`) | dialogue continuation re-read **47 of 47,265** tokens (TTFT 2 s); evictions after tuning: 19→0 |
| KV management (resident window + streaming) | `--kv int8 --kv-resident 32768`, KV streaming | engine reports **97.9–99.0%** of KV block reads hit VRAM while holding 200K-token sessions in RAM |
| MoE expert placement (EP + EPLB) | `--expert-cache auto` (11,857 experts resident, ~19.25 GiB), no `ROUTE_PRIOR` (that was the 12 GB card's compensation) | hit on a clean single instance: 93–98% (№009; the early 66–75% readings were the documented double-launch race, no squeeze from the conversation cache) |
| Confidence-scheduled verification | dflash2 drafting, `--spec 6 --draft-conf 0.8` | drafts accepted, e.g. 98/122; decode 72–91 tok/s in standard-v1 |
| Asynchronous scheduling / batch-invariance | sm_70 build paths: #540 attention, `prompt_attn_v70` (`mma.m8n8k4`), bit-exact `SM70_TABLE`+`FUSE_DECODE`+`ARGMAX_ROWS`+`GR_NORM` | fresh-read prefill curve 1,560→1,364→1,271 tok/s (26.5K/106K/201K), answers bit-stable at defaults |
| Deterministic measurement | greedy, engine-own timings, nonce prompts, `0 reused` on fresh arms | sanity 12/12, 21/21 protocol requests |

The counter-example is in the same log: on the 16 GB card the identical 78 GB model at 262k keeps
working, but the expert cache shrinks 3.4× and hit rate falls to 62–79% (entry №019) — memory
structure, not raw FLOPs, sets the ceiling on Volta.

What has no single-GPU desktop equivalent: prefill/decode disaggregation and DP load balancing —
the analogy deliberately stops there, same as in our [RTX 3060 log](https://github.com/ildargiv/rtx3060-strata-tuning).

## Gotchas (the failures, in order — each one is an entry with repro steps)

1. Driver 595-open: Volta simply not supported (branch + open-module), `nvidia-smi` dead on arrival.
2. GitHub release has no cuda12 engine (404); the signed feed does.
3. `setup.py --cuda 12` doesn't see the components manager and tries to re-download the 47 GB
   model → symlink `engine-cuda12/` + `--gguf-dir`.
4. A 3060-era systemd service silently capped the V100 at 187 W on first test restart.
5. SXM2 adapter first seating: `LnkSta x1 (downgraded)` → decode 47.5 instead of 75+.
6. Runtime regenerates launch configs from presets: hand-edit `args` gets wiped — `user_args`
   only; profile migration needs `--allow-source-migration --if-source-sha256` from `--plan`.
7. Operator mistakes kept in the log too (sudo -S vs heredoc stdin collision; wrong pid kill;
   autostart racing a manual server start).
8. Lapilli/Basalt v0.6 on sm_70: `no kernel image is available for execution on the device` from
   window-gemm — `basalt_arch_120a` compiles Qwen/Jina kernels only for `sm_120a`; needs a local
   CMake patch (`CUDA_ARCHITECTURES=70`, entry №021).
9. A build with `BASALT_MODELS=qwen4exp` cannot load `Inkling-2-Mini-NVFP4-DQ8.basalt` or
   `Hy4-flash-NVFP4.basalt` — rebuild with `BASALT_MODELS=qwen4exp,inkling2,hy4flash` (entry №020).
10. `kill -INT` does not stop `basalt serve` (the `serve.server` process ignores it): `SIGTERM`, then
    check `ss -ltnp | grep :8080`, then `SIGKILL` (entry №020).

## What this card is not

No unlock needed or possible (Volta has no GeForce half-rate gate — tensor is full rate stock;
measured in №008-И after №008 had to be corrected (published before the run finished):
fp16→fp32 median **90.75 TF/s** (73–78% of the 125 spec; ×1.86 our unlocked 3060). `COMPUTE_16F`
accepted on Volta, closing the rc-15 gap the 3060 runbook left open. FP32/BF16 completed after the harness fix
(№010): FP32 pedantic 13.69 TF/s (87% of spec); BF16 accepted on sm_70 but **emulated at 9.78
TF/s** — slower than FP32, no native tensor path — which numbers-out why the engine converts
BF16→FP16 on Volta (`STRATA_BF16_TC`). No BF16/INT8 tensor and no CUDA 13; DeepSeek-V4.1-Flash does
run, but only as IQ2_XXS (2.00 bpw) with experts spilling to RAM — entry №018, 10–13 tok/s decode.
Volta support is security-only to ~2028, and this log documents the tail end honestly.

## License

Text, scripts, configs, results: MIT. Model weights, packs and NVIDIA components keep their own licenses.

---

# Русская версия (кратко)

Живой бортовой журнал карт Tesla V100 (Volta, sm_70) в парке из трёх хостов: якорный (Ryzen 5600G,
96 ГБ, сейчас SXM2 **16 ГБ** — 32-гиговая карта уехала во второй хост), `omarchy` (Xeon E5-2673 v3,
125 ГБ, SXM2 32 ГБ) и PCIe-карта контрибьютора (64 ГБ, Windows, драйвер 581.57). На Linux-хостах
580.178.04-server — последняя ветка с Volta. Две линейки движка: **Strata 0.1.57–0.1.60** (GGUF/GSQ-паки) и
**Lapilli/Basalt v0.6.0-v100.1** (`.basalt`-паки); цифры между линейками не сравниваются. Правила
журнала: append-only; неудачная запись = равноценная запись с признаком и обходом; якорная линия —
IQ3_XXS/262K/`--kv int8`/бит-в-бит sm_70-тумблеры.

**standard-v1 (протокол): complete, 21/21, sanity 12/12, n=3:** prefill **1280** (4k) / **1584**
(16k) tok/s, decode **72.8** / **71.9**, короткий прогон 90.8, TTFT 0.7–10.4 с — верх community-
коридора V100 (1127–1633 / 54–77). Против нашей разблокированной 3060: prefill ×1.9–2.3, decode
×1.18–1.48, и без подозрительного prior. Первый диалоговый тест: из 47265 токенов продолжения
движок дочитал **47** — кэш разговоров работает.

Неудачи, вошедшие в журнал: 595 не знает Volta; cuda12-движка нет на GitHub-релизах (есть в фиде);
setup перекачивает модель (лечится `--gguf-dir`); сервис-наследие резал карту до 187 Вт; первое
посаживание адаптера — линк ×1 (decode падал до 47.5); ручные правки конфигов затираются runtime'ом
(канал `user_args`); плюс операторские ошибки без купюр. Иглы 26.5K/106K/200.8K × глубины 10/50/90 — **9/9** (№003–№004), полный контекст 262,144 закрыт; кривая fresh-read prefill 1560→1364→1271 tok/s. Якорь декода (№005, n=4, idle): **70.4/68.6/63.4 tok/s** на 4.5K/35K/139K; короткий рукав — шум спекуляции, не якорится. A/B `PF_WMMA` (№006→№012): первый тест был невалиден (тумблер не попадал в движок); верифицированный перезамер даёт **+9.4%** prefill — обещание community подтвердилось; adoption на паузе до quality-A/B, якорь остаётся stock. `GDN_REC_WARP` (№011): +0.3% — действительно под шумом. Quality-A/B `PF_WMMA` (№013): батареи 20/20 против 20/20, ответы совпадают (единственная разница — пробел в JSON, тот же класс флуктуации живёт и внутри stock), скорость подтвердила направление; тумблер включён в агентский профиль, якорь релизов остаётся stock. GEMM (№008-И, корректировка к поспешной №008): **90.75 TF/s** медиана fp16→fp32 (×1.86 против нашей разблокированной 3060); COMPUTE_16F принят — зазор runbook закрыт реальным прогоном; FP32/BF16 домерены после ремонта харнеса (№010): FP32 13.69, BF16 принят, но эмуляция 9.78 TF/s — медленнее FP32; нативного BF16 нет, обоснован конверт движка в FP16.

**Записи 014–021 (08–28.11).** 27B-драфтеры: DFlash2 ≈2× (IQ3_XXS 34.39 → **67.76** tok/s), DSpine после патча сборки — **80.84** на UD-Q4_K_M; 27B подключён к OpenCode. `PF_WMMA` подтверждён живым A/B (**+8.3…+10%** prefill) и повторён на PCIe (**+5.5%**, decode +5–7%, качество 24/24), но env-ключи снова и снова теряются при апдейтах — proof по `environ` обязателен. DeepSeek-V4.1-Flash **IQ2_XXS 138 ГБ** живёт на одной 32-гиговой карте: prefill **160→627**, decode **10–13**; NVMe под пак +11–16% (наблюдение). На **16 ГБ** IQ3_S 78 ГБ с 262k работает, но expert cache ужимается в 3.4 раза (4447 слотов, hit **62–79%**), prefill 624/1274, decode 53–66. Basalt **v0.6 против v0.4** на Flash-Next UD-Q4_K_XL — без регрессии и без доказанного выигрыша (все дельты ≤1.9%, нужно n≥4). **Inkling 2 Mini NVFP4 DQ8** на одной V100: decode **121/216/102** tok/s, prefill 1427→467 от 16k до 512k, **512k без OOM**; для sm_70 нужен локальный CMake-патч.

Память настроена по мотивам DeepInfer (сам он на Volta не запускается — SM100/CUDA13): трёхслойный кэш разговоров (чекпойнты в VRAM → парковка 12 слотов/16 ГиБ в RAM → дисковые сессии SAVE/RESTORE), KV int8-стриминг с 97.9–99% попаданий в VRAM, детерминированные замеры. Маппинг «практика DeepInfer → наша настройка → цифра» — в разделе «Memory structure: the DeepInfer practices» выше.

Подписка: Watch → Releases, каждый выпуск = запись журнала. Мини-статьи для постов:
[`outreach/`](outreach/).
