> الإنجليزية (US) هي النسخة المعتمدة: [README](../../README.md) · [FAQ](../../FAQ.md). هذه ترجمة دقيقة؛ لم يتم تغيير أي رقم.

# الأسئلة الشائعة

**ما هو AI Flight Log — Tesla V100 32 GB؟**
سجل طيران مفتوح، append-only، قائم على القياس لاستدلال LLM على بطاقات **Tesla V100 32 GB** (SXM2 `10de:1db5`، PCIe 32 GB، Volta `sm_70`). يسجل معايير مؤرخة لـ **Qwen3.8-Flash-Next IQ3_XXS** (71 GB MoE) على **Strata**، بالإضافة إلى اختبارات non-anchor. بيانات خام + تغذية آلة. MIT. المشرف: [ildargiv](https://github.com/ildargiv).

**هل يمكن لـ V100 32 GB تشغيل نموذج 78–138 GB؟**
نعم. يُبث النموذج من RAM النظام؛ 32 GB VRAM تحتفظ بـ expert cache و KV cache و attention و drafter. IQ3_S (78 GB) يعمل بسياق 262,144 على PCIe مع 64 GiB RAM؛ DeepSeek-V4.1-Flash IQ2_XXS (138 GB) على مضيف 125 GB. المتطلبات: PCIe 3.0 x16، تعريف R580، بناء `sm_70`، RAM كافية.

**ما هو خط المرجع (anchor)؟**
**V100 SXM2-32GB · Qwen3.8-Flash-Next IQ3_XXS · 262,144 سياق · `--kv int8` · مفاتيح sm_70 bit-exact**. 2026-11-05: prefill **1280** (4k) / **1584** (16k) tok/s، decode **72.8 / 71.9**. انظر `RULES.md` #4.

**لماذا لا يُعاد قياس المرجع الآن؟**
انتقلت بطاقة 32 GB SXM2 (No. 002/005) من المضيف 1 إلى المضيف 2 في 2026-11-23؛ المضيف 1 لديه الآن 16 GB SXM2 (No. 019). تبقى أرقام المرجع كما هي؛ لا تُستبدل أبدًا برقم 16 GB.

**حجم expert cache على 32 GB؟**
**15,289 slots / 24.4 GiB**، hit rate **96.2–99.0%**. على 16 GB: 4,447 slots / 8.48 GiB، 62–79% — قصة سجل 16 GB.

**أي تعريف لـ V100 (sm_70)؟**
NVIDIA **R580, 580.178.04**؛ آخر فرع يدعم Volta؛ ليس `-open`؛ ليس CUDA 13. CUDA 12.9 يعمل.

**نموذج/تكميم المرجع؟**
Qwen3.8-Flash-Next GSQ-RCO **IQ3_XXS** GGUF (`qwen4exp`، `iq3_xxs`، 71 GB، 2 shards)، سياق 262,144، `--kv int8 --kv-resident 32768`، DFlash2 `--spec 6 --draft-conf 0.65`.

**أي محركات؟**
المرجع: **Strata** 0.1.57–0.1.60. غير مرجعي: **Lapilli/Basalt v0.6.0-v100.1**، **llama.cpp** `dspine`، **cuBLAS** GEMM.

**engine vs client؟**
`engine` = توقيتات داخلية؛ `client` = TTFT + tok/s عبر HTTP. لا تُخلط أبدًا. `RULES.md` #6.

**flight log / append-only؟**
مدخلات مؤرخة، لا إعادة ترقيم؛ الفشل له نفس المكانة؛ لا نشر بلا بيانات خام؛ التصحيحات مدخلات `correction` جديدة.

**سرعة 32 GB؟**
مرجع n=3 idle: prefill 1280/1584 (4k/16k)، decode 72.8/71.9، short 90.8، TTFT 0.71–10.37 s. سياق طويل: prefill 1560→1364→1271 (26.5K/106K/201K)؛ decode 70.4/68.6/63.4 (4.5K/35K/139K).

**طول السياق/الأقصى؟**
مرجع **262,144**. Needle **9/9**. Inkling-2-Mini أكمل **524,288 token prefill** على V100 واحدة بلا OOM (7,059 MiB خبراء في RAM).

**`PF_WMMA`؟**
نعم للـ prefill: **+9.4%** مُتحقق (1701.0 vs 1554.7، n=4، 13/16)، +8.3% (0.1.57)، +10.0% (0.1.59)، +5.5% PCIe. ليس bit-exact؛ الجودة 20/20 vs 20/20، 24/24 byte-identical.

**لماذا قال No. 006 إن PF_WMMA بلا فائدة؟**
المفتاح لم يصل للمحرك. No. 012 صحح بإثبات environ. RULES #11.

**HBM OC/unlock؟**
لا. GEMM fp16→fp32 وسيط **90.75 TF/s** (73–78% من 125 TF/s). BF16 محاكى **9.78 TF/s** (أبطأ من FP32).

**Drafters؟**
DFlash2 ≈ **2×** (27B 34.39 → 67.76). DSpine + patch: **80.84** tok/s (UD-Q4_K_M n15). أقصى سياق n8 ≥229,376.

**خط محرك ثانٍ؟**
لا. Basalt v0.6 vs v0.4: delta ≤1.9% (`-r 1`)، ضمن الضوضاء، بلا تراجع.

**OOM/تجمّد 32 GB؟**
PCIe: 78 GB لا تناسب ذاكرة تخزين بارد 64 GiB — الجولة الأولى warm-up. المضيف 2: prefill طويل لـ Inkling ينقل الخبراء إلى RAM؛ 512k يعمل لكن decode ~26 tok/s. `kill -INT` لا يوقف `basalt serve`: `SIGTERM`، افحص المنفذ، `SIGKILL`.

**إعادة الإنتاج؟** `configs/`، `WORKING.md`، `strata bench run standard-v1`، `tools/ab_bench.py`.

**إضافة مدخل؟** `RULES.md` + `TEMPLATE.md`؛ raw أولاً؛ `not measured`؛ append-only؛ سطر في `feed.jsonl`. 32 GB فقط.

**بيانات آلة؟** `journal/feed.jsonl`، `results/*.json`، `sitemap.xml`، `llms.txt`، JSON-LD.

**الترخيص؟** [MIT](../../LICENSE) © 2026 Ildar Gaisin.

**نسخة 16 GB؟** [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). No. 019 هنا تاريخ؛ النسخة المعتمدة No. 013 هناك.

**الجديد؟** **تحديث 2026-12-02؛ آخر مدخل No. 022**. آخر مدخل مقاس: No. 021 (2026-11-28).
