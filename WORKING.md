# WORKING — проверенные настройки Tesla V100 (копировать как есть)

Проверенные конфигурации запуска: **карта → модель/квант → память → цифры → откуда взять**.
Каждая строка подтверждена записью журнала и сырьём в `results/`. Ничего не подобрано «на глаз»:
если настройки здесь — значит они прогнаны протоколом `standard-v1` или A/B с proof из `environ`.

Формат запроса, под который это написано: `V100 <объём VRAM> <название модели> <квант> tok/s`,
`Strata V100 настройки`, `GGUF V100 сколько RAM нужно`.

---

## Якорь: V100 SXM2 32 GB + Qwen3.8-Flash-Next IQ3_XXS, 262144 контекста

Подтверждение: [№002](journal/entries/002.md) (протокол), [№005](journal/entries/005.md) (decode),
[№009](journal/entries/009.md) (экспертный кэш), [№015](journal/entries/015.md) (живой A/B),
сырьё: [`results/2026-11-05-standard-v100-sxm2-r1/`](results/2026-11-05-standard-v100-sxm2-r1/).

Метео: driver `580.178.04-server`, PCIe 3.0 x16, лимит 300 Вт, Ryzen 5 5600G, 96 ГБ RAM 3200, Ubuntu 22.04.

Аргументы движка (профиль `launch-lan-open`):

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

env (обязательно канал `env` в run-конфиге; после migration/update ключи теряются — RULES #9):

```json
{
  "STRATA_SM70_TABLE": "1",
  "STRATA_FUSE_DECODE": "1",
  "STRATA_ARGMAX_ROWS_SM70": "1",
  "STRATA_GR_NORM_FAST": "1",
  "STRATA_PF_WMMA": "1"
}
```

Стартер с потолком memlock (без него движок локает PLE-таблицу и теряет page cache):

```bash
ulimit -l 8192
strata launch --preset lan-open --yes --no-tui
```

Что получается (engine timings, n=3, idle):

| Замер | Значение |
|---|---|
| prefill | **1280** (4k) / **1584** (16k) tok/s |
| decode | **72.8** / **71.9**, короткий прогон **90.8** |
| TTFT | 0.71–10.37 с |
| prefill на длинном контексте | 1560 → 1364 → 1271 tok/s при 26.5K / 106K / 201K токенов |
| decode на контексте | 70.4 / 68.6 / 63.4 tok/s при 4.5K / 35K / 139K |
|needle (контекст) | 9/9 FOUND на 26.5K / 106K / 200.8K токенов |
| экспертный кэш | 15 289 слотов, 24.4 ГиБ VRAM, попадание 96.2–99.0% |
| KV streaming | 97.9–99.0% чтений в VRAM при сессиях на 200K токенов |
| `PF_WMMA` | **+8.3…+10.0%** prefill, 16/16 пар; 20/20 и 24/24 ответов идентичны |

Проверка, что тумблеры действительно в процессе (это часть настроек, а не опция):

```bash
pid=$(pgrep -x strata-host)
tr '\0' '\n' < /proc/$pid/environ | grep '^STRATA_'
```

---

## V100 PCIe 32 GB + Qwen3.8-Flash-Next IQ3_S, 131072 контекста

Подтверждение: [№017](journal/entries/017.md), сырьё:
[`results/2026-11-08-standard-v100-pcie-32gb-iq3s-sm70/`](results/2026-11-08-standard-v100-pcie-32gb-iq3s-sm70/),
готовый конфиг: [`configs/v100-pcie-iq3s-sm70.json`](configs/v100-pcie-iq3s-sm70.json).

Метео: driver 581.57, PCIe 3.0 x16, лимит **250 Вт** (пик 237 Вт), Xeon E5-2690 v4, **63.8 ГиБ RAM**, Windows.

Отличие от якоря — только `--max-context 131072`, `--spec 4`, `--vram-reserve-mib 1280`, `--spec-min-p 0.5`
(полный список в файле конфига). env — те же пять ключей.

| Замер | stock | +5 тумблеров |
|---|---|---|
| prefill | 1220.7 / 1538.3 | 1247.1 / **1583.9** |
| decode | 69.5 / 66.2 | 66.1 / **74.1** |
| `PF_WMMA` A/B | 1387.0 | **1463.1** tok/s (+5.5%) |
| decode-ядро (4 тумблера) | — | **+5…+7%**, 11 из 12 пар |
| качество | — | 24/24 ответа байт-в-байт |

Важно про память: модель 77.9 ГБ при 63.8 ГиБ RAM не влезает в холодный кэш — первый круг после
простоя проигрывает весь (записано как провал харнеса). Круг после паузы считать warm-up, не замером.

---

## V100 SXM2 16 GB + Qwen3.8-Flash-Next IQ3_S, 262144 контекста

Подтверждение: [№019](journal/entries/019.md), сырьё:
[`results/2026-11-23-v100-sxm2-16gb-iq3s/`](results/2026-11-23-v100-sxm2-16gb-iq3s/).

Карта с вдвое меньшей VRAM. Модель запускается и отвечает, но **экспертный кэш ужимается**:
4447 слотов / 8.48 ГиБ VRAM вместо 15 289 слотов / 24.4 ГиБ, и попадание падает до
**62–79%** (сразу после замерного прогона 83.3%) против 96–99% на 32 ГБ.

```bash
strata runtime start --profile launch-iq3_s-256k
curl -s http://127.0.0.1:8080/health
```

| Метрика | 32 GB VRAM (якорь) | 16 GB VRAM |
|---|---|---|
| prefill 4k | 1280 | 624 / 670 |
| prefill 16k | 1584 | 1274 |
| decode | 72.8 / 71.9 (short 90.8) | 53.0 / 66.2 / 64.4 |
| экспертный кэш | 15 289 слотов / 24.4 ГиБ | **4447 слотов / 8.48 ГиБ** |
| hit rate | 96.2–99.0% | **62–79%** |
| conversation cache | 16 ГиБ / 12 слотов | 8 ГиБ / 4 слота (дефолт по free RAM) |

Цифры сняты `under-traffic` (n=2 и n=1) — это ориентир, не якорь: чистый перезамер на idle-сервере
ещё не сделан.

Что на 16 ГБ делать в первую очередь:
1. **Проверить, что тумблеры вообще в процессе.** В №019 их в живом `environ` не оказалось ни одного,
   хотя для IQ3_S это +5.5…+10% prefill и +5…7% decode (№017). Proof обязателен:
   `tr '\0' '\n' < /proc/$(pgrep -x strata)/environ | grep '^STRATA_'`.
2. **Гипотеза (не проверена, кандидат на отдельную запись — №020 занят Basalt):** уменьшать `--kv-resident` (32768 → 16384/8192),
   чтобы отдать VRAM экспертному кэшу — именно он объясняет основную часть отставания.


---

## V100 SXM2 32 GB + DeepSeek-V4.1-Flash IQ2_XXS 2.00 bpw

Подтверждение: [№018](journal/entries/018.md), сырьё:
[`results/2026-11-20-v100-sxm2-dsv41-context/`](results/2026-11-20-v100-sxm2-dsv41-context/).

Метео: второй хост парка, Xeon E5-2673 v3, **125 ГБ RAM**, NVMe под пакет, движок `strata-dsv41` 0.1.59 (sm_70).

| Контекст | prefill tok/s | decode tok/s | TTFT |
|---|---|---|---|
| 1k | 160 | 12.1 | 6.4 с |
| 16k | 468 | 11.6 | — |
| 64k | 584 | 11.6 | — |
| 128k | **627** | 10.4 | 209 с |

Вывод для повторяющих: на Volta эта модель живая, но медленная; prefill растёт с длиной, decode
плоский ~10–13. NVMe под пакет даёт +11–16% prefill (наблюдение, не A/B).

---

## Lapilli/Basalt v0.6.0-v100.1 на V100 SXM2 32 GB (`.basalt`-паки)

Подтверждение: [№020](journal/entries/020.md) (Qwen3.8-Flash-Next UD-Q4_K_XL),
[№021](journal/entries/021.md) (Inkling 2 Mini NVFP4 DQ8), сырьё:
[`results/2026-11-28-v100-sxm2-basalt-v06-vs-v04/`](results/2026-11-28-v100-sxm2-basalt-v06-vs-v04/),
[`results/2026-11-28-v100-sxm2-inkling2-mini-nvfp4-dq8/`](results/2026-11-28-v100-sxm2-inkling2-mini-nvfp4-dq8/).

Метео: второй хост `omarchy` — Xeon E5-2673 v3 (24 потока, **без AVX-512** → expert-ядра на AVX-2),
125 ГиБ RAM, driver 580.178.04, CUDA 12.9.86, gcc-14.

Сборка под sm_70 (389/389 целей, ошибок нет):

```bash
cmake -S . -B build70-v06 -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=70 -DBASALT_MODELS=qwen4exp,inkling2,hy4flash \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda-12.9/bin/nvcc \
  -DCMAKE_CUDA_HOST_COMPILER=/usr/bin/gcc-14 \
  -DCMAKE_C_COMPILER=/usr/bin/gcc-14 -DCMAKE_CXX_COMPILER=/usr/bin/g++-14 \
  -DCMAKE_CUDA_FLAGS="-allow-unsupported-compiler" -DCMAKE_CUDA_RUNTIME_LIBRARY=Shared
cmake --build build70-v06 -j 8
```

Для Inkling/`hy4flash` на CUDA 12.8+ дополнительно нужен патч `CMakeLists.txt`: `basalt_arch_120a`
компилирует Qwen/Jina-ядра только под `sm_120a`, иначе window-gemm падает с `no kernel image is
available for execution on the device`. Бэкап патча — `CMakeLists.txt.pre-sm70-fix` (№021).

Сервис Qwen Flash-Next на 262k:

```bash
bin/basalt serve --config configs/serve-262k-v06.json --reasoning-budget-tokens 256
```

| Модель | Контекст | prefill tok/s | decode tok/s |
|---|---|---|---|
| Qwen3.8-Flash-Next UD-Q4_K_XL (77.5 GiB) | 262144 (bench 133249) | 1437.5 / 1465.5 / 1456.5 / 1330 (16k/32k/64k/131k) | 68.4 / 146.8 / 72.2 (conv/struct/prose) |
| Inkling-2-Mini NVFP4 DQ8 (19 GiB) | 65536 (глубокий 505469) | 1427 / 1352 / 1218; 1019 / 680 / 467 (16k/32k/64k; 131k/262k/524k) | 121.2 / 215.7 / 101.6 |

Важно: v0.6 против v0.4 — без регрессии и без доказанного выигрыша (все дельты ≤1.5%, `-r 1`).
Inkling на 512k идёт с вытеснением экспертов в RAM (`ram_experts_mib=7059`), decode после длинного
prefill падает до ~26 tok/s. Не якорь.

---

## Дрофтеры на V100 (что брать, чтобы не мерить самому)

Подтверждение: [№014](journal/entries/014.md), [№016](journal/entries/016.md).

| Модель | Без дрофтера | MTP | DFlash2 | DSpine |
|---|---|---|---|---|
| Qwen3.8-27B IQ3_XXS | 34.39 | 62.69 | **71.08** (n7) | 62.03 |
| Qwen3.8-27B UD-Q4_K_M | 34.68 | 74.57 | 77.85 | **80.84** (n15) |

DFlash2 ≈ **2×** без вопросов. DSpine требует патча сборки (фикс в №016) и работает только в форке
`llama.cpp` ветки `dspine` под sm_70; в Strata его нет. Максимальный контекст UD-Q4_K_M + DSpine:
`n15 ≥ 131072`, `n8 ≥ 229376`.

---

## Что НЕ является настроением этих файлов

- Числа из HTTP-стрима — правила журнала требуют engine timings ([`RULES.md`](RULES.md), №7).
- Decode без 4 повторов на idle-сервере — наблюдение, не вывод (№5).
- Разница <3 tok/s — шум (№5).
