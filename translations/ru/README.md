> Английский (US) — каноническая версия: [README](../../README.md) · [FAQ](../../FAQ.md). Это точный перевод; ни одна цифра не изменена.

# Запуск LLM на Tesla V100 32 GB (SXM2 / PCIe, Volta sm_70) — бортовой журнал

**Читайте это, если впервые ставите LLM на V100.** Готовые настройки для копирования:
[`WORKING.md`](../../WORKING.md). То, что уже измерено и не работает — чтобы не повторять:
[`DEAD-ENDS.md`](../../DEAD-ENDS.md). Цифры по карте / модели / памяти:
[`journal/INDEX.md`](../../journal/INDEX.md).

Поиск по карте, модели или памяти:

| Карта | VRAM | RAM | Модель + квант, которая здесь работает | Измерено (тайминги движка) |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 32 GB (2-й хост) | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB (2-й хост) | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB (2-й хост) | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

**16 GB карта?** Это отдельный журнал:
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). Один тест на 16 GB
(No. 019) был сделан на хосте 1 до разделения и остаётся здесь для истории — см. указатель
[No. 022](../../journal/entries/022.md). Его каноническая копия — No. 013 в логе 16 GB.

Здесь измерены две линейки движков, и числа **не сравнимы между линейками**:
**Strata 0.1.57–0.1.60** (GGUF/GSQ-паки: Qwen3.8-Flash-Next, DeepSeek-V4.1-Flash) и
**Lapilli/Basalt v0.6.0-v100.1** (`.basalt`-паки: Qwen3.8-Flash-Next, Inkling 2 Mini).

Измерено 2026-11-05 → 2026-11-28, **ildargiv**, продолжается. Третья карта в линии флота:
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → этот репозиторий.

**Тестирование сообщества:** мы публикуем точные правила измерения DeepSeek-V4.1-Flash
(IQ2_XXS, 2.00 bpw) на Strata и приглашаем ваши числа — см. [`TESTING_RULES.md`](../../TESTING_RULES.md)
и [`outreach/call-for-testers.md`](../../outreach/call-for-testers.md). Ваша GPU не обязательно V100;
достаточно одной длины контекста, а неудачный прогон — тоже валидная запись.

Этот репозиторий — **бортовой журнал (flight log)**, а не разовый бенчмарк: датированные записи,
append-only, и неудачное измерение — полноправная запись того же ранга, что и успешная. Правила:
[`RULES.md`](../../RULES.md), шаблон: [`TEMPLATE.md`](../../TEMPLATE.md),
индекс + машиночитаемая лента: [`journal/INDEX.md`](../../journal/INDEX.md) /
[`journal/README.md`](../../journal/README.md) / [`journal/feed.jsonl`](../../journal/feed.jsonl).
Якорная линия (сравнимая во времени): одна V100
SXM2-32GB, Qwen3.8-Flash-Next IQ3_XXS, 262,144 контекста, `--kv int8`, бит-точные sm_70-переключатели.

## Железо и ПО

Этот лог покрывает карты Volta **32 GB**: два хоста SXM2-32GB и один PCIe-32GB от контрибьютора. Оба Linux
хоста работают на `nvidia-driver-580-server` **580.178.04** — R580 последняя ветка NVIDIA с Volta; модуль
`-open` только для Turing+. PCIe-хост контрибьютора работает на 581.57 под Windows. Все карты
compute-only (без видеовыходов). Сейчас в хосте 1 стоит SXM2 16 GB; эта линия продолжается в соседнем
логе 16 GB.

**Хост 1 — исходный якорный хост (записи No. 001–No. 019).** Ryzen 5 5600G (6c/12t, iGPU Cezanne
для десктопа), 96 GB RAM (16+32+16+32, 3200 MT/s), Ubuntu 22.04.5, kernel 6.8.0-138, Secure
Boot off. Карта: **Tesla V100 SXM2 32 GB** (`10de:1db5`) для записей No. 001–No. 018. 2026-11-23 её
заменила SXM2 **16 GB** (`10de:1db1`) — это запись No. 019, тест 16 GB-карты, сохранённый здесь
для истории и поддерживаемый в соседнем логе как No. 013. 32 GB SXM2 теперь в хосте 2, поэтому
якорная линия сейчас не переизмеряема на хосте 1. Линк PCIe 3.0 x16 (`LnkSta 8GT/s x16`; первая
посадка дала **x1** — см. запись No. 001), ECC on, 0 ошибок, 300 W. Движок Strata **0.1.60
linux-x86_64-cuda-cuda12**, Control **0.1.61**; RAM 96 GB (90.3 GiB по meminfo).

**Хост 2 — `omarchy` (записи No. 018, No. 020, No. 021).** Xeon E5-2673 v3 (24 threads), **125 GiB RAM**,
Tesla V100 SXM2 **32 GB**, driver 580.178.04, CUDA 12.9.86, gcc-14. Нет AVX-512, поэтому Basalt использует
экспертные ядра на AVX-2. Работают обе линейки: Strata `strata-dsv41` 0.1.59 (sm_70) и Lapilli/Basalt
**v0.6.0-v100.1** (`6f0a1e6b`, CUDA 12.9 / gcc-14 / sm_70).

**Хост 3 — PCIe от контрибьютора (запись No. 017).** Xeon E5-2690 v4, 63.8 GiB RAM, Tesla V100 **PCIe 32 GB**
(250 W, пик 237 W), Windows 10. Рецепт sm_70 воспроизвёлся; не якорь.

> **Состояние на 2026-11-28.** Якорные числа по-прежнему от SXM2-32GB на хосте 1 (записи
> No. 002/No. 005, 2026-11-05); эта карта теперь в хосте 2. Записи No. 020–No. 021 — вторая линейка
> (Lapilli/Basalt) и якорь не двигают.

## Модель и конфигурация

Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS (71 GB, 2 шарда, native-experts), пак `iq3_xxs`, dflash2/MTP
drafting, контекст 262144, `--kv int8 --kv-resident 32768`, expert-cache auto (~19.25 GiB VRAM,
11,857 экспертов), conversation cache 12 слотов / 16 GiB (`user_args`), env:
`STRATA_SM70_TABLE=1 STRATA_FUSE_DECODE=1 STRATA_ARGMAX_ROWS_SM70=1 STRATA_GR_NORM_FAST=1`
(все бит-точные по `docs/NVIDIA_V100.md`). Без `STRATA_ROUTE_PRIOR` (компенсация эпохи 12 GB).
Полные сниппеты: [`configs/`](../../configs/).

**Вторая линейка — Lapilli/Basalt v0.6.0-v100.1 (хост 2).** `.basalt`-паки, `basalt-bench` для
чисел, `basalt serve` для API. Qwen3.8-Flash-Next **UD-Q4_K_XL** (77.5 GiB размещено, ~108 GB файл)
обслуживает 262144 контекста через [`configs/serve-262k-v06.json`](../../configs/serve-262k-v06.json);
Inkling-2-Mini **NVFP4 DQ8** (19 GiB) обслуживает 65536 с `spec=8` и выдерживает prefill на 505469 токенов.
Сборка v0.6 для sm_70 требует локального патча CMake, описанного в [записи No. 021](../../journal/entries/021.md)
(иначе window-gemm компилируется только для `sm_120a`).

## Метод

Собственные тайминги движка; промпты со свежим nonce (`0 reused` на свежих рукавах), разогрев отброшен;
стандартный протокол через `strata bench run` (suite standard-v1). Подробности — в записях.

## Результаты

**No. 002 — standard-v1, завершён, 21/21 запросов, sanity 12/12** (медиана, min–max, n=3; через 2 мин 25 с
после загрузки модели; idle-сервер):

| Кейс | Prompt tok/s | Decode tok/s | TTFT s |
| --- | --- | --- | --- |
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a по протоколу | 90.8 (83.0–93.5) | 0.71 |

Сырые данные: [`results/2026-11-05-standard-v100-sxm2-r1/`](../../results/2026-11-05-standard-v100-sxm2-r1/).
Коридор сообщества V100-32GB (другие хосты): prefill 1127–1633, decode 54–77 — мы у верхней границы.
Наша RTX 3060 (разблокированный быстрый конфиг): prefill 684–745 → ~1.9–2.3×, decode 61 → 1.18–1.48× без
качественно-сомнительного prior.

**Ключевые записи:**

- **No. 001/003/004/005** — первый прогон, needle 9/9 на 26.5K/106K/200.8K × 10/50/90; кривая fresh-read
  prefill **1,560 → 1,364 → 1,271 tok/s**; decode-якорь n=4: **70.4 / 68.6 / 63.4** tok/s на 4.5K/35K/139K.
- **No. 006→No. 012→No. 013** — `PF_WMMA`: сначала ложный −0.1% (переключатель не дошёл до движка),
  затем проверенный **+9.4%** prefill (1701 vs 1555, n=4, 13/16 пар), затем quality A/B 20/20 vs 20/20,
  19/20 sha-identical. Принят в профиль агента; release-якорь остаётся stock.
- **No. 014/No. 016** — DFlash2 ≈2× на Qwen3.8-27B; DSpine после патча code-bridge даёт **80.84** tok/s на UD-Q4_K_M (n15).
- **No. 015/No. 017** — `PF_WMMA` реален и постоянно теряется: +8.3% (0.1.57), +10.0% (0.1.59), +5.5% на PCIe;
  quality 24/24 byte-identical. Перед каждым замером нужна проверка environ (RULES #9).
- **No. 018** — DeepSeek-V4.1-Flash IQ2_XXS (138 GB) работает на одной 32 GB карте с 125 GB RAM:
  prefill 160→627 tok/s, decode 12.1→10.4 tok/s на 1k→128k.
- **No. 019** — тест 16 GB-карты, сохранён для истории: кэш экспертов сжимается 3.4× (4447 слотов / 8.48 GiB),
  hit rate 62–79%; каноническая копия — [No. 013 в логе 16 GB](https://github.com/ildargiv/ai-flight-log-v100-16gb/blob/main/journal/entries/013.md), указатель [No. 022](../../journal/entries/022.md).
- **No. 020** — Lapilli/Basalt v0.4 → v0.6 на Flash-Next UD-Q4_K_XL: нет регрессии и нет доказанного выигрыша;
  все дельты ≤1.9% (`-r 1`).
- **No. 021** — Inkling 2 Mini NVFP4 DQ8 на одной V100: decode 121/216/102 tok/s, prefill 1427→467 (16k→512k);
  **prefill на 512k токенов завершается без OOM** (7059 MiB экспертов в RAM).

## Структура памяти: практики DeepInfer, измеренные здесь

Мы не запускаем сам DeepInfer — он нацелен на SM100/Ascend 950 и CUDA 13, чего Volta не может выполнить.
Но его список функций — хороший чеклист того, из чего реально состоит память инференса. У каждого пункта
есть аналог в Strata, который мы настроили и измерили (см. записи No. 002–No. 004):

| Практика DeepInfer | Аналог в Strata на этой машине | Что измерено |
| --- | --- | --- |
| Внешняя система KV-кэша | трёхуровневый кэш движка: `--prompt-cache 12` VRAM → conversation-cache 12 слотов / 16 GiB RAM → `SAVE/RESTORE` на диск | продолжение диалога перечитало **47 из 47,265** токенов (TTFT 2 s) |
| Управление KV (resident window + streaming) | `--kv int8 --kv-resident 32768`, KV streaming | 97.9–99.0% чтений KV-блоков из VRAM при 200K-сессиях |
| Размещение экспертов MoE (EP + EPLB) | `--expert-cache auto` (11,857 экспертов, ~19.25 GiB), без `ROUTE_PRIOR` | hit rate на чистом одиночном инстансе: 93–98% (No. 009) |
| Confidence-scheduled verification | dflash2 drafting, `--spec 6 --draft-conf 0.8` | drafts accepted, напр. 98/122; decode 72–91 tok/s |
| Асинхронное планирование / batch-invariance | sm_70-пути: #540 attention, `prompt_attn_v70`, бит-точные переключатели | fresh-read prefill 1,560→1,364→1,271 tok/s; ответы бит-стабильны |
| Детерминированное измерение | greedy, тайминги движка, nonce-промпты, `0 reused` на свежих рукавах | sanity 12/12, 21/21 запросов |

Контрпример в том же логе: на 16 GB карте та же модель 78 GB на 262k продолжает работать, но кэш экспертов
сжимается в 3.4×, а hit rate падает до 62–79% (запись No. 019, каноническая в
[логе 16 GB](https://github.com/ildargiv/ai-flight-log-v100-16gb)) — потолок на Volta задаёт структура памяти,
а не голые FLOPs.

## Грабли (неудачи по порядку — у каждой есть запись с воспроизведением)

1. Драйвер 595-open: Volta не поддерживается (ветка + open-модуль), `nvidia-smi` мёртв.
2. В GitHub release нет cuda12-движка (404); в подписном фиде — есть.
3. `setup.py --cuda 12` не видит components manager и пытается заново скачать 47 GB модели → symlink `engine-cuda12/` + `--gguf-dir`.
4. Наследный systemd-сервис от 3060 тихо ограничил V100 до 187 W при первом рестарте теста.
5. Первая посадка адаптера SXM2: `LnkSta x1 (downgraded)` → decode 47.5 вместо 75+.
6. Runtime пересоздаёт launch configs из пресетов: ручная правка `args` стирается — только `user_args`; миграция профиля требует `--allow-source-migration --if-source-sha256`.
7. Ошибки оператора тоже в логе (sudo -S vs heredoc stdin; убийство не того pid; autostart гоняется с ручным стартом).
8. Lapilli/Basalt v0.6 на sm_70: `no kernel image is available for execution on the device` из window-gemm — нужен локальный патч CMake (запись No. 021).
9. Сборка с `BASALT_MODELS=qwen4exp` не грузит `Inkling-2-Mini-NVFP4-DQ8.basalt` или `Hy4-flash-NVFP4.basalt` — пересобрать с `BASALT_MODELS=qwen4exp,inkling2,hy4flash` (запись No. 020).
10. `kill -INT` не останавливает `basalt serve`: `SIGTERM`, проверить `ss -ltnp | grep :8080`, затем `SIGKILL` (запись No. 020).

## Чем эта карта не является

Разблокировки не нужно и не возможно (у Volta нет half-rate gate GeForce — тензорная часть работает на полной скорости из коробки;
измерено в No. 008-i: fp16→fp32 медиана **90.75 TF/s**, 73–78% от 125 spec; ×1.86 нашей разблокированной 3060).
`COMPUTE_16F` принят на Volta. FP32/BF16: FP32 13.69 TF/s (87% spec); BF16 принят на sm_70, но **эмулируется 9.78 TF/s** —
медленнее FP32, нативного тензорного пути нет — поэтому движок конвертирует BF16→FP16 на Volta.
Нет BF16/INT8 tensor и нет CUDA 13; DeepSeek-V4.1-Flash работает, но только как IQ2_XXS (2.00 bpw) с экспертами в RAM — запись No. 018.
Поддержка Volta только security до ~2028, и этот лог честно документирует хвост эпохи.

## Лицензия

Текст, скрипты, конфиги, результаты: MIT. Веса моделей, паки и компоненты NVIDIA сохраняют свои лицензии.

## Переводы

Полные переводы README + FAQ: [Español](../es/README.md) ·
[Português](../pt/README.md) · [Français](../fr/README.md) ·
[Deutsch](../de/README.md) · [简体中文](../zh-Hans/README.md) ·
[हिन्दी](../hi/README.md) · [العربية](../ar/README.md) ·
[Русский](README.md). Английские файлы каноничны; цифры одинаковы во всех языках.

## Участие

Добавляйте запись по [`RULES.md`](../../RULES.md) и [`TEMPLATE.md`](../../TEMPLATE.md): сначала сохраните raw,
никогда не выдумывайте число, пишите `not measured`, у каждой неудачи — *как распознать* и *что делать вместо этого*,
сохраняйте append-only порядок, добавьте строку в `journal/feed.jsonl`. Только карты 32 GB — тесты 16 GB идут в
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb).

**Подписка:** Watch → Releases; каждый релиз получает запись в журнале. Короткие посты для шеринга:
[`outreach/`](../../outreach/). Сайт: <https://ildargiv.github.io/ai-flight-log-v100/>.
