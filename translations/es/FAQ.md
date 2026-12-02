> El inglés (US) es la versión canónica: [README](../../README.md) · [FAQ](../../FAQ.md). Esta es una traducción fiel; ninguna cifra se ha modificado.

# Preguntas frecuentes

**¿Qué es AI Flight Log — Tesla V100 32 GB?**
Una bitácora de vuelo abierta, append-only y basada en mediciones de inferencia LLM en tarjetas **Tesla V100 32 GB** —
SXM2 (`10de:1db5`) y PCIe 32 GB — en la arquitectura Volta `sm_70`. Registra benchmarks con fecha de
**Qwen3.8-Flash-Next IQ3_XXS** (71 GB MoE) en el motor **Strata**, además de pruebas non-anchor de segunda línea de motor,
segundo host y drafters, con evidencia en bruto y un feed legible por máquina. Licencia MIT.
Mantenedor: [ildargiv](https://github.com/ildargiv).

**¿Puede una V100 32 GB ejecutar un modelo de 78–138 GB?**
Sí. El modelo se transmite desde la RAM del sistema; los 32 GB de VRAM contienen la caché de expertos, la caché KV, la atención y
el drafter. Qwen3.8-Flash-Next IQ3_S (78 GB) funciona con contexto 262,144 en la tarjeta PCIe con 64 GiB de RAM;
DeepSeek-V4.1-Flash IQ2_XXS (138 GB) funciona en el host de 125 GB. Requisitos: PCIe 3.0 x16, driver R580,
una build del motor `sm_70` y suficiente RAM para paginar expertos.

**¿Qué es la línea ancla (anchor line)?**
Una línea de comparación, vuelta a medir en cada release estable del motor: **V100 SXM2-32GB · Qwen3.8-Flash-Next
IQ3_XXS · 262,144 de contexto · `--kv int8` · conmutadores sm_70 bit-exactos**. Medido 2026-11-05: prefill
**1280** (4k) / **1584** (16k) tok/s, decode **72.8 / 71.9**. Ver `RULES.md` #4.

**¿Por qué el ancla no se vuelve a medir ahora mismo?**
La tarjeta SXM2 32 GB que produjo No. 002/005 se movió del host 1 al host 2 el 2026-11-23; el host 1 ahora
tiene una SXM2 16 GB (entrada No. 019). Los números del ancla se mantienen tal como se registraron; un número de 16 GB nunca se sustituye por ellos.

**¿Qué es la caché de expertos y qué tamaño tiene en 32 GB?**
Una caché en VRAM de expertos MoE (`--expert-cache auto`). En la línea ancla: **15,289 slots / 24.4 GiB**,
hit rate **96.2–99.0%**. En 16 GB el mismo modelo obtiene 4,447 slots / 8.48 GiB y 62–79% de hit — esa es
la historia del log de 16 GB, no de este.

**¿Qué driver de GPU para Tesla V100 (sm_70)?**
NVIDIA **R580, 580.178.04**; la última rama con Volta; **no** el módulo `-open` (Turing+); **no**
CUDA 13. Las builds del motor con CUDA 12.9 funcionan. PCIe 3.0 x16 es suficiente; comprueba `LnkSta` antes de medir.

**¿Qué modelo y cuantización usa el ancla?**
Qwen3.8-Flash-Next GSQ-RCO **IQ3_XXS** GGUF (`qwen4exp`, pack `iq3_xxs`, 71 GB, 2 shards), 262,144
de contexto, `--kv int8 --kv-resident 32768`, DFlash2 drafting (`--spec 6 --draft-conf 0.65`), cinco
conmutadores sm_70, sin `STRATA_ROUTE_PRIOR`. Nombre API `qwen3.8-flash-next-iq3_xxs`.

**¿Qué motores de inferencia se prueban?**
Ancla: **Strata** 0.1.57–0.1.60 `sm_70` (packs GGUF/GSQ). Non-anchor: **Lapilli/Basalt
v0.6.0-v100.1** (packs `.basalt`: Qwen3.8-Flash-Next UD-Q4_K_XL, Inkling-2-Mini NVFP4 DQ8);
**llama.cpp** fork `dspine` para drafters 27B; harness **cuBLAS** GEMM para la tasa tensorial de la tarjeta.

**¿Qué significa clase «engine» vs «client»?**
`engine` = tiempos internos del motor (`strata bench run standard-v1`, `prompt … reused + … read`,
`basalt-bench`, contadores de llama.cpp). `client` = TTFT + tok/s por HTTP (`tools/ab_bench.py`).
Nunca se mezclan; el prefill cliente es menor porque incluye TTFT y overhead de red/cola. Ver
`RULES.md` #6 y `GLOSSARY.md`.

**¿Qué es un «flight log» / «append-only»?**
Entradas con fecha, nunca renumeradas; una medición fallida tiene el mismo rango; nada se publica sin
datos brutos; las correcciones son **nuevas** entradas `correction`, nunca ediciones silenciosas. `journal/feed.jsonl`
refleja las entradas para máquinas. Ver `RULES.md`.

**¿Qué tan rápido es Qwen3.8-Flash-Next en 32 GB?**
Ancla, tiempos del motor, n=3, idle: prefill 1280/1584 tok/s en 4k/16k, decode 72.8/71.9, corrida corta
90.8, TTFT 0.71–10.37 s. Contexto largo: fresh-read prefill 1560 → 1364 → 1271 tok/s en 26.5K/106K/201K;
decode 70.4/68.6/63.4 en 4.5K/35K/139K. Es la parte alta del corredor comunitario V100-32GB
(1127–1633 / 54–77).

**¿Cuál es la longitud de contexto? ¿El máximo?**
Ancla **262,144** (máximo nativo del modelo). Needle recall: **9/9** en 26.5K/106K/200.8K × profundidades
10/50/90. En la segunda línea de motor, Inkling-2-Mini completó un **prefill de 524,288 tokens** en una V100
sin OOM (7,059 MiB de expertos desbordados a RAM).

**¿Merece la pena activar `PF_WMMA`?**
Sí en prefill: **+9.4%** verificado (1701.0 vs 1554.7 tok/s, n=4, 13/16 pares), luego **+8.3%** en
0.1.57 y **+10.0%** en 0.1.59 en A/B fresh en vivo, y **+5.5%** en la tarjeta PCIe. No es
bit-exacto; las baterías de calidad fueron 20/20 vs 20/20 y 24/24 byte-identical, así que se adopta en
el perfil del agente mientras el ancla de release sigue en stock.

**¿Por qué la entrada No. 006 decía que `PF_WMMA` no hace nada?**
Porque el conmutador nunca llegó al motor: preset-extra se pierde en un migration-restart. La entrada
No. 012 lo corrige con una prueba de environ. Lección (RULES #11): una clave env cuenta como aplicada solo
después de que `tr '\0' '\n' < /proc/$(pgrep -x strata-host)/environ` la muestre, antes de la primera medición.

**¿Hace falta overclock de HBM o unlock en V100?**
No, y no hay nada que desbloquear: Volta no tiene half-rate gate de GeForce. GEMM fp16→fp32 medido:
mediana **90.75 TF/s** (73–78% de los 125 TF/s nominales), ×1.86 nuestra RTX 3060 desbloqueada. BF16
se acepta pero se **emula a 9.78 TF/s** — más lento que FP32 — por eso el motor convierte BF16→FP16.

**¿Qué drafters funcionan en una V100?**
DFlash2 ≈ **2×** en Qwen3.8-27B (IQ3_XXS 34.39 → 67.76 tok/s). DSpine necesita un parche code-bridge en
el fork `dspine` de llama.cpp y luego alcanza **80.84** tok/s en UD-Q4_K_M (n15). Contexto máximo con
DSpine: n15 ≥131,072, n8 ≥229,376. En el modelo ancla, DFlash2 con `--draft-conf 0.65` da 85%
de acceptance.

**¿Cambia la respuesta una segunda línea de motor?**
No. Lapilli/Basalt v0.6 vs v0.4 en Flash-Next UD-Q4_K_XL: todas las deltas de velocidad ≤1.9% (`-r 1`), es decir,
dentro del ruido, y sin regresión. Las dos líneas de motor nunca se comparan numéricamente entre sí.

**¿Qué causa OOM o un bloqueo en 32 GB?**
En el host PCIe, 78 GB no caben en una caché fría de 64 GiB — la primera ronda tras el idle pierde
todo (trátala como calentamiento). En el segundo host, el prefill largo de Inkling desaloja expertos a RAM por
diseño; 512k funciona pero el decode cae a ~26 tok/s. `kill -INT` no detiene `basalt serve`; usa
`SIGTERM`, comprueba el puerto, luego `SIGKILL`.

**¿Puedo reproducirlo?**
Usa `configs/`, los ajustes ancla en `WORKING.md`, `strata bench run standard-v1` o
`tools/ab_bench.py`. Se proporcionan `results/`, `logs/`, `configs/` en bruto; sin secretos; pueden quedar rutas originales del host;
los números medidos son autoritativos.

**¿Cómo añado una entrada?**
Sigue `RULES.md` + `TEMPLATE.md`; captura raw primero; nunca inventes; escribe `not measured`; un fallo
necesita *cómo reconocerlo* + *qué hacer en su lugar* + una clase; append-only; añade una línea a `feed.jsonl`;
inglés. Solo tarjetas 32 GB — las pruebas 16 GB van al repo hermano.

**¿Hay datos legibles por máquina?**
`journal/feed.jsonl`; `results/*.json`; sitio `data/feed.jsonl`; `sitemap.xml`; `llms.txt`; JSON-LD.
Ver `SEO.md`.

**¿Qué licencia?**
[MIT](../../LICENSE) © 2026 Ildar Gaisin.

**¿Dónde está la versión de 16 GB?**
Hermano [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb); misma familia de modelo
y motor, menor caché de expertos. La entrada No. 019 aquí es una prueba 16 GB conservada por historial; su
copia canónica es No. 013 allí.

**¿Qué hay de nuevo / última actualización?**
Ver `journal/README.md` y `journal/feed.jsonl`. **Última actualización 2026-12-02; última entrada No. 022**
(un puntero de alcance). La última entrada medida es No. 021 (2026-11-28).
