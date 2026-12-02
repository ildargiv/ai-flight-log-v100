> El inglés (US) es la versión canónica: [README](../../README.md) · [FAQ](../../FAQ.md). Esta es una traducción fiel; ninguna cifra se ha modificado.

# Ejecutar modelos de IA en una Tesla V100 32 GB (SXM2 / PCIe, Volta sm_70) — bitácora de vuelo

**Lee esto si vas a poner un LLM en una V100 por primera vez.** Ajustes listos para copiar:
[`WORKING.md`](../../WORKING.md). Lo que ya se midió y no funciona, para no repetirlo:
[`DEAD-ENDS.md`](../../DEAD-ENDS.md). Números por tarjeta / modelo / memoria:
[`journal/INDEX.md`](../../journal/INDEX.md).

Buscar por tarjeta, modelo o memoria:

| Tarjeta | VRAM | RAM | Modelo + cuantización que funciona aquí | Medido (tiempos del motor) |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 32 GB (2.º host) | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB (2.º host) | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB (2.º host) | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

**¿Tarjeta de 16 GB?** Esa línea es un diario separado:
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). Una prueba de 16 GB
(No. 019) se midió en el host 1 antes de la separación y se mantiene aquí por historial — ver el
puntero [No. 022](../../journal/entries/022.md). Su copia canónica es No. 013 en el log de 16 GB.

Aquí se miden dos líneas de motor, y los números **no son comparables entre líneas**:
**Strata 0.1.57–0.1.60** (paquetes GGUF/GSQ: Qwen3.8-Flash-Next, DeepSeek-V4.1-Flash) y
**Lapilli/Basalt v0.6.0-v100.1** (paquetes `.basalt`: Qwen3.8-Flash-Next, Inkling 2 Mini).

Medido 2026-11-05 → 2026-11-28 por **ildargiv**, en curso. Tercera tarjeta en la línea de la flota:
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → este repositorio.

Este repo es una **bitácora de vuelo (flight log)**, no un benchmark de una sola vez: entradas con fecha,
append-only, y una medición fallida es una entrada de primera clase con el mismo rango que una exitosa. Reglas:
[`RULES.md`](../../RULES.md), plantilla: [`TEMPLATE.md`](../../TEMPLATE.md),
índice + feed legible por máquina: [`journal/INDEX.md`](../../journal/INDEX.md) /
[`journal/README.md`](../../journal/README.md) / [`journal/feed.jsonl`](../../journal/feed.jsonl).
Línea ancla (comparable en el tiempo): una V100 SXM2-32GB, Qwen3.8-Flash-Next IQ3_XXS, 262,144 de contexto,
`--kv int8`, conmutadores sm_70 bit-exactos.

## Hardware y software

Este log cubre las tarjetas Volta de **32 GB**: dos hosts SXM2-32GB y un colaborador PCIe-32GB. Ambos hosts Linux
ejecutan `nvidia-driver-580-server` **580.178.04** — R580 es la última rama de NVIDIA con Volta; el módulo
`-open` es solo para Turing+. El host PCIe del colaborador ejecuta 581.57 en Windows. Todas las tarjetas son
solo cómputo (sin salidas de vídeo). La tarjeta actual del host 1 es una SXM2 16 GB; esa línea continúa en el
log hermano de 16 GB.

**Host 1 — host ancla original (entradas No. 001–No. 019).** Ryzen 5 5600G (6c/12t, iGPU Cezanne
para el escritorio), 96 GB RAM (16+32+16+32, 3200 MT/s), Ubuntu 22.04.5, kernel 6.8.0-138, Secure
Boot off. Tarjeta: **Tesla V100 SXM2 32 GB** (`10de:1db5`) para las entradas No. 001–No. 018. El 2026-11-23 fue
reemplazada por una SXM2 **16 GB** (`10de:1db1`) — es la entrada No. 019, una prueba de tarjeta 16 GB conservada
aquí por historial y mantenida en el log hermano como No. 013. La SXM2 32 GB ahora está en el host 2, por lo que
la línea ancla no se puede volver a medir actualmente en el host 1. Enlace PCIe 3.0 x16 (`LnkSta 8GT/s x16`; la
primera inserción dio **x1** — ver entrada No. 001), ECC on, 0 errores, 300 W. Motor Strata **0.1.60
linux-x86_64-cuda-cuda12**, Control **0.1.61**; RAM 96 GB (90.3 GiB por meminfo).

**Host 2 — `omarchy` (entradas No. 018, No. 020, No. 021).** Xeon E5-2673 v3 (24 hilos), **125 GiB RAM**,
Tesla V100 SXM2 **32 GB**, driver 580.178.04, CUDA 12.9.86, gcc-14. Sin AVX-512, así que Basalt usa
kernels de expertos en AVX-2. Ejecuta ambas líneas: Strata `strata-dsv41` 0.1.59 (sm_70) y Lapilli/Basalt
**v0.6.0-v100.1** (`6f0a1e6b`, CUDA 12.9 / gcc-14 / sm_70).

**Host 3 — colaborador PCIe (entrada No. 017).** Xeon E5-2690 v4, 63.8 GiB RAM, Tesla V100 **PCIe 32 GB**
(250 W, pico 237 W), Windows 10. La receta sm_70 se replicó; no es el ancla.

## Modelo y configuración

Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS (71 GB, 2 shards, native-experts), pack `iq3_xxs`, dflash2/MTP
drafting, contexto 262144, `--kv int8 --kv-resident 32768`, expert-cache auto (~19.25 GiB VRAM,
11,857 expertos), conversation cache 12 slots / 16 GiB (`user_args`), env:
`STRATA_SM70_TABLE=1 STRATA_FUSE_DECODE=1 STRATA_ARGMAX_ROWS_SM70=1 STRATA_GR_NORM_FAST=1`
(todos bit-exactos según `docs/NVIDIA_V100.md`). Sin `STRATA_ROUTE_PRIOR`. Snippets completos: [`configs/`](../../configs/).

**Segunda línea — Lapilli/Basalt v0.6.0-v100.1 (host 2).** Paquetes `.basalt`, `basalt-bench` para
números, `basalt serve` para la API. Qwen3.8-Flash-Next **UD-Q4_K_XL** (77.5 GiB colocados, ~108 GB archivo)
sirve 262144 de contexto vía [`configs/serve-262k-v06.json`](../../configs/serve-262k-v06.json);
Inkling-2-Mini **NVFP4 DQ8** (19 GiB) sirve 65536 con `spec=8` y soporta un prefill de 505469 tokens.
Compilar v0.6 para sm_70 requiere el parche local de CMake descrito en la [entrada No. 021](../../journal/entries/021.md).

## Método

Tiempos propios del motor; prompts con nonce fresco (`0 reused` en brazos frescos), calentamiento descartado;
protocolo estándar vía `strata bench run` (suite standard-v1). Detalles por entrada.

## Resultados

**No. 002 — standard-v1, completo, 21/21 solicitudes, sanity 12/12** (mediana, min–max, n=3; 2 min 25 s
tras cargar el modelo; servidor idle):

| Caso | Prompt tok/s | Decode tok/s | TTFT s |
| --- | --- | --- | --- |
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a por protocolo | 90.8 (83.0–93.5) | 0.71 |

Datos brutos: [`results/2026-11-05-standard-v100-sxm2-r1/`](../../results/2026-11-05-standard-v100-sxm2-r1/).
Corredor comunitario V100-32GB: prefill 1127–1633, decode 54–77 — estamos en su parte alta.

**Entradas clave:**

- **No. 001/003/004/005** — primera pasada, needle 9/9 en 26.5K/106K/200.8K × 10/50/90; curva fresh-read
  prefill **1,560 → 1,364 → 1,271 tok/s**; ancla de decode n=4: **70.4 / 68.6 / 63.4** tok/s en 4.5K/35K/139K.
- **No. 006→No. 012→No. 013** — `PF_WMMA`: primero un falso −0.1% (el conmutador no llegó al motor),
  luego **+9.4%** verificado en prefill (1701 vs 1555, n=4, 13/16 pares), luego quality A/B 20/20 vs 20/20.
  Adoptado en el perfil del agente; el ancla de release sigue en stock.
- **No. 014/No. 016** — DFlash2 ≈2× en Qwen3.8-27B; DSpine tras el parche code-bridge da **80.84** tok/s en UD-Q4_K_M (n15).
- **No. 015/No. 017** — `PF_WMMA` es real y se pierde constantemente: +8.3% (0.1.57), +10.0% (0.1.59), +5.5% en PCIe;
  calidad 24/24 byte-identical. Se requiere prueba de environ antes de cada medición (RULES #9).
- **No. 018** — DeepSeek-V4.1-Flash IQ2_XXS (138 GB) funciona en una sola tarjeta de 32 GB con 125 GB RAM:
  prefill 160→627 tok/s, decode 12.1→10.4 tok/s en 1k→128k.
- **No. 019** — prueba de tarjeta 16 GB, conservada por historial: la caché de expertos se reduce 3.4× (4447 slots / 8.48 GiB),
  hit rate 62–79%; copia canónica en [No. 013 del log 16 GB](https://github.com/ildargiv/ai-flight-log-v100-16gb/blob/main/journal/entries/013.md), puntero [No. 022](../../journal/entries/022.md).
- **No. 020** — Lapilli/Basalt v0.4 → v0.6 en Flash-Next UD-Q4_K_XL: sin regresión y sin ganancia probada;
  todas las deltas ≤1.9% (`-r 1`).
- **No. 021** — Inkling 2 Mini NVFP4 DQ8 en una V100: decode 121/216/102 tok/s, prefill 1427→467 (16k→512k);
  **un prefill de 512k tokens se completa sin OOM** (7059 MiB de expertos en RAM).

## Problemas conocidos (fallos, en orden)

1. Driver 595-open: Volta no soportada, `nvidia-smi` muerto.
2. El release de GitHub no tiene motor cuda12 (404); el feed firmado sí.
3. `setup.py --cuda 12` intenta volver a descargar 47 GB del modelo → symlink `engine-cuda12/` + `--gguf-dir`.
4. Un servicio systemd heredado de la 3060 limitó la V100 a 187 W.
5. Primera inserción del adaptador SXM2: `LnkSta x1 (downgraded)` → decode 47.5 en vez de 75+.
6. El runtime regenera configs desde presets: editar `args` a mano se borra — solo `user_args`.
7. Errores de operador también en el log (sudo -S vs heredoc; matar el pid equivocado; autostart compitiendo).
8. Lapilli/Basalt v0.6 en sm_70: `no kernel image is available for execution on the device` — requiere parche local de CMake (entrada No. 021).
9. Una build con `BASALT_MODELS=qwen4exp` no carga Inkling-2-Mini/Hy4-flash — recompilar con `BASALT_MODELS=qwen4exp,inkling2,hy4flash` (entrada No. 020).
10. `kill -INT` no detiene `basalt serve`: `SIGTERM`, comprobar puerto, luego `SIGKILL` (entrada No. 020).

## Lo que esta tarjeta no es

No se necesita ni es posible hacer unlock (Volta no tiene half-rate gate de GeForce; el tensor va a plena velocidad de serie).
Medido en No. 008-i: GEMM fp16→fp32 mediana **90.75 TF/s** (73–78% de los 125 TF/s de especificación; ×1.86 nuestra 3060 desbloqueada).
BF16 se acepta pero se **emula a 9.78 TF/s** — más lento que FP32 — por eso el motor convierte BF16→FP16 en Volta.
No hay BF16/INT8 tensor ni CUDA 13; DeepSeek-V4.1-Flash funciona, pero solo como IQ2_XXS (2.00 bpw) con expertos en RAM — entrada No. 018.
El soporte de Volta es solo de seguridad hasta ~2028.

## Licencia

Texto, scripts, configs, resultados: MIT. Los pesos de modelos, packs y componentes NVIDIA mantienen sus propias licencias.

## Traducciones

Traducciones completas de README + FAQ: [Español](README.md) ·
[Português](../pt/README.md) · [Français](../fr/README.md) ·
[Deutsch](../de/README.md) · [简体中文](../zh-Hans/README.md) ·
[हिन्दी](../hi/README.md) · [العربية](../ar/README.md) ·
[Русский](../ru/README.md). Los archivos en inglés son canónicos; las cifras son idénticas en todos los idiomas.

## Contribuir

Añade una entrada siguiendo [`RULES.md`](../../RULES.md) y [`TEMPLATE.md`](../../TEMPLATE.md): captura primero el raw,
nunca inventes un número, escribe `not measured`, cada fallo necesita *cómo reconocerlo* y *qué hacer en su lugar*,
mantén el orden append-only y añade una línea a `journal/feed.jsonl`. Solo tarjetas 32 GB — las pruebas 16 GB van a
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb).
