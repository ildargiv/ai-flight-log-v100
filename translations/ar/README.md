> الإنجليزية (US) هي النسخة المعتمدة: [README](../../README.md) · [FAQ](../../FAQ.md). هذه ترجمة دقيقة؛ لم يتم تغيير أي رقم.

# تشغيل نماذج الذكاء الاصطناعي على Tesla V100 32 GB (SXM2 / PCIe، Volta sm_70) — سجل الطيران

**اقرأ هذا إذا كنت تشغّل LLM على V100 لأول مرة.** إعدادات جاهزة للنسخ: [`WORKING.md`](../../WORKING.md). ما تم قياسه ولم ينجح: [`DEAD-ENDS.md`](../../DEAD-ENDS.md). الأرقام حسب البطاقة/النموذج/الذاكرة: [`journal/INDEX.md`](../../journal/INDEX.md).

| البطاقة | VRAM | RAM | النموذج + التكميم الذي يعمل هنا | مُقاس (توقيتات المحرك) |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 32 GB (المضيف 2) | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB (المضيف 2) | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB (المضيف 2) | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

**بطاقة 16 GB؟** سجل منفصل: [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). اختبار 16 GB (No. 019) محفوظ هنا للتاريخ — المؤشر [No. 022](../../journal/entries/022.md)، النسخة المعتمدة No. 013 في سجل 16 GB.

خطّا محرك، **غير قابلين للمقارنة**: **Strata 0.1.57–0.1.60** (GGUF/GSQ) و **Lapilli/Basalt v0.6.0-v100.1** (`.basalt`).

قياس 2026-11-05 → 2026-11-28 بواسطة **ildargiv**. البطاقة الثالثة في الأسطول:
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → هذا المستودع.

هذا **سجل طيران (flight log)**، وليس معيارًا لمرة واحدة: مدخلات مؤرخة، append-only، والقياس الفاشل له نفس المكانة. القواعد: [`RULES.md`](../../RULES.md)، القالب: [`TEMPLATE.md`](../../TEMPLATE.md)، الفهرس: [`journal/INDEX.md`](../../journal/INDEX.md)، تغذية الآلة: [`journal/feed.jsonl`](../../journal/feed.jsonl). خط المرجع (anchor): V100 SXM2-32GB، Qwen3.8-Flash-Next IQ3_XXS، سياق 262,144، `--kv int8`، مفاتيح sm_70 bit-exact.

## العتاد والبرمجيات

يغطي بطاقات Volta **32 GB**: مضيفان SXM2-32GB + مساهم PCIe-32GB. مضيفا Linux: `nvidia-driver-580-server` **580.178.04** (R580 آخر فرع يدعم Volta؛ ليس `-open`؛ ليس CUDA 13). جميعها compute-only.

**المضيف 1 (المرجع، No. 001–019).** Ryzen 5 5600G، 96 GB RAM، Ubuntu 22.04.5. No. 001–018: V100 SXM2 32 GB (`10de:1db5`). في 2026-11-23 استُبدلت بـ SXM2 **16 GB** (`10de:1db1`) — No. 019 للتاريخ، النسخة المعتمدة No. 013 في سجل 16 GB. PCIe 3.0 x16، ECC on، 300 W.

**المضيف 2 — `omarchy` (No. 018, 020, 021).** Xeon E5-2673 v3، **125 GiB RAM**، V100 SXM2 **32 GB**، 580.178.04، CUDA 12.9.86، gcc-14. Strata 0.1.59 و Lapilli/Basalt **v0.6.0-v100.1**.

**المضيف 3 — PCIe (No. 017).** Xeon E5-2690 v4، 63.8 GiB RAM، V100 **PCIe 32 GB** (250 W)، Windows 10.

## النموذج والإعداد

المرجع: Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS (71 GB، 2 shards)، `iq3_xxs`، سياق 262144، `--kv int8 --kv-resident 32768`، expert-cache auto (~19.25 GiB، 11,857 experts)، DFlash2 `--spec 6 --draft-conf 0.65`. الإعدادات: [`configs/`](../../configs/).

الخط 2: Qwen3.8-Flash-Next **UD-Q4_K_XL** (77.5 GiB، 262k) عبر [`configs/serve-262k-v06.json`](../../configs/serve-262k-v06.json)؛ Inkling-2-Mini **NVFP4 DQ8** (19 GiB، 65536، 512k prefill). بناء sm_70 يحتاج رقعة CMake محلية (No. 021).

## النتائج الرئيسية

**No. 002 — standard-v1، 21/21، sanity 12/12 (n=3):**

| الحالة | Prompt tok/s | Decode tok/s | TTFT s |
|---|---|---|---|
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a | 90.8 (83.0–93.5) | 0.71 |

- **No. 003–005**: needle 9/9 عند 26.5K/106K/200.8K؛ prefill 1,560→1,364→1,271؛ decode مرجعي 70.4/68.6/63.4 عند 4.5K/35K/139K.
- **No. 012/013**: `PF_WMMA` prefill **+9.4%** (1701 vs 1555، n=4)؛ الجودة 20/20 vs 20/20.
- **No. 015/017**: `PF_WMMA` +8.3%/+10.0%/+5.5% PCIe؛ الجودة 24/24. إثبات environ إلزامي (RULES #9).
- **No. 018**: DeepSeek-V4.1-Flash IQ2_XXS (138 GB) على 32 GB + 125 GB RAM: prefill 160→627، decode 12.1→10.4 (1k→128k).
- **No. 019**: اختبار بطاقة 16 GB (تاريخ)، النسخة المعتمدة في سجل 16 GB.
- **No. 020**: Basalt v0.4→v0.6 بلا تراجع، بلا مكسب مثبت؛ delta ≤1.9% (`-r 1`).
- **No. 021**: Inkling 2 Mini NVFP4 DQ8 — decode 121/216/102، prefill 1427→467 (16k→512k)؛ **512k prefill بدون OOM**.

## المشاكل المعروفة

1. برنامج 595-open لا يدعم Volta.
2. إصدار GitHub بلا محرك cuda12 (404)؛ التغذية الموقعة تحتويه.
3. `setup.py --cuda 12` يعيد تنزيل 47 GB → symlink + `--gguf-dir`.
4. خدمة systemd قديمة حدّت V100 عند 187 W.
5. محول SXM2 أول تركيب `LnkSta x1` → decode 47.5.
6. Runtime يعيد توليد الإعدادات — عدّل `user_args` فقط.
7. أخطاء المشغل مسجلة أيضًا.
8. Basalt v0.6 sm_70: `no kernel image...` — رقعة CMake محلية (No. 021).
9. `BASALT_MODELS` بدون `inkling2,hy4flash` لا يحمّل تلك الحزم.
10. `kill -INT` لا يوقف `basalt serve`: `SIGTERM`، تحقق من المنفذ، `SIGKILL`.

## ما هذه البطاقة ليست

لا يلزم ولا يمكن “فتح” (Volta تعمل بكامل سرعة tensor). GEMM fp16→fp32 وسيط **90.75 TF/s** (73–78% من 125 TF/s). BF16 مقبول لكن **محاكى 9.78 TF/s** (أبطأ من FP32). لا BF16/INT8 tensor، لا CUDA 13. دعم Volta أمني فقط حتى ~2028.

## الترخيص

النصوص، السكربتات، الإعدادات، النتائج: MIT. أوزان النماذج/الحزم/MVIDIA تحت تراخيصها.

## الترجمات

[Español](../es/README.md) · [Português](../pt/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [简体中文](../zh-Hans/README.md) · [हिन्दी](../hi/README.md) · [العربية](README.md) · [Русский](../ru/README.md). الإنجليزية هي المعتمدة؛ الأرقام متطابقة.

## المساهمة

اتبع [`RULES.md`](../../RULES.md) و [`TEMPLATE.md`](../../TEMPLATE.md): raw أولاً، لا تخترع رقمًا، اكتب `not measured`، كل فشل يحتاج *كيف تتعرف عليه* و *ماذا تفعل بدلًا منه*، append-only، سطر في `feed.jsonl`. بطاقات 32 GB فقط — اختبارات 16 GB إلى [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb).
