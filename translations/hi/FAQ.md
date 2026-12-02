> अंग्रेज़ी (US) मानक संस्करण है: [README](../../README.md) · [FAQ](../../FAQ.md)। यह एक निष्ठावान अनुवाद है; कोई भी संख्या बदली नहीं गई है।

# अक्सर पूछे जाने वाले प्रश्न

**AI Flight Log — Tesla V100 32 GB क्या है?**
**Tesla V100 32 GB** कार्डों (SXM2 `10de:1db5`, PCIe 32 GB, Volta `sm_70`) पर LLM इन्फ़रेंस का खुला, append-only, मापन-प्रथम फ़्लाइट लॉग। **Qwen3.8-Flash-Next IQ3_XXS** (71 GB MoE) के **Strata** पर दिनांकित बेंचमार्क, साथ ही non-anchor परीक्षण। कच्चा डेटा + मशीन फ़ीड। MIT। मेंटेनर: [ildargiv](https://github.com/ildargiv).

**क्या 32 GB V100 78–138 GB मॉडल चला सकती है?**
हाँ। मॉडल सिस्टम RAM से स्ट्रीम होता है; 32 GB VRAM में expert cache, KV cache, attention, drafter रहते हैं। IQ3_S (78 GB) 64 GiB RAM वाले PCIe पर 262,144 संदर्भ पर चलता है; DeepSeek-V4.1-Flash IQ2_XXS (138 GB) 125 GB होस्ट पर। आवश्यकता: PCIe 3.0 x16, R580, `sm_70` बिल्ड, पर्याप्त RAM।

**एंकर लाइन क्या है?**
**V100 SXM2-32GB · Qwen3.8-Flash-Next IQ3_XXS · 262,144 संदर्भ · `--kv int8` · bit-exact sm_70 स्विच**। 2026-11-05: prefill **1280** (4k) / **1584** (16k) tok/s, decode **72.8 / 71.9**। `RULES.md` #4 देखें।

**एंकर अभी क्यों नहीं मापा जा रहा?**
32 GB SXM2 (No. 002/005) 2026-11-23 को होस्ट 1 से होस्ट 2 गया; होस्ट 1 में अब 16 GB SXM2 (No. 019) है। एंकर संख्याएँ वही रहती हैं; 16 GB संख्या कभी प्रतिस्थापित नहीं होती।

**32 GB पर expert cache कितना है?**
**15,289 slots / 24.4 GiB**, hit rate **96.2–99.0%**। 16 GB पर 4,447 slots / 8.48 GiB, 62–79% — 16 GB लॉग की कहानी।

**V100 (sm_70) के लिए कौन सा ड्राइवर?**
NVIDIA **R580, 580.178.04**; Volta की आखिरी शाखा; `-open` नहीं; CUDA 13 नहीं। CUDA 12.9 ठीक है।

**एंकर मॉडल/क्वांट?**
Qwen3.8-Flash-Next GSQ-RCO **IQ3_XXS** GGUF (`qwen4exp`, `iq3_xxs`, 71 GB, 2 shards), 262,144 संदर्भ, `--kv int8 --kv-resident 32768`, DFlash2 `--spec 6 --draft-conf 0.65`।

**कौन से इंजन टेस्ट हुए?**
एंकर: **Strata** 0.1.57–0.1.60। Non-anchor: **Lapilli/Basalt v0.6.0-v100.1**, **llama.cpp** `dspine`, **cuBLAS** GEMM।

**engine vs client?**
`engine` = आंतरिक टाइमिंग; `client` = HTTP TTFT + tok/s। कभी न मिलाएँ। `RULES.md` #6।

**flight log / append-only?**
दिनांकित प्रविष्टियाँ, कभी पुनः क्रमांकित नहीं; विफलता समान दर्जा; कच्चे डेटा बिना कुछ नहीं; सुधार = नई `correction` प्रविष्टि।

**32 GB पर गति?**
एंकर n=3 idle: prefill 1280/1584 (4k/16k), decode 72.8/71.9, short 90.8, TTFT 0.71–10.37 s। लंबा संदर्भ: prefill 1560→1364→1271 (26.5K/106K/201K); decode 70.4/68.6/63.4 (4.5K/35K/139K)।

**संदर्भ लंबाई/अधिकतम?**
एंकर **262,144**। Needle **9/9**। Inkling-2-Mini ने एक V100 पर **524,288 token prefill** बिना OOM पूरा किया (7,059 MiB experts RAM में)।

**`PF_WMMA`?**
हाँ prefill: **+9.4%** सत्यापित (1701.0 vs 1554.7, n=4, 13/16), +8.3% (0.1.57), +10.0% (0.1.59), +5.5% PCIe। bit-exact नहीं; गुणवत्ता 20/20 vs 20/20, 24/24 byte-identical।

**No. 006 ने क्यों कहा PF_WMMA बेकार?**
स्विच इंजन तक नहीं पहुँचा। No. 012 ने environ proof से सुधारा। RULES #11।

**HBM OC/unlock?**
नहीं। GEMM fp16→fp32 मध्यिका **90.75 TF/s** (125 का 73–78%)। BF16 **9.78 TF/s** पर एमुलेटेड (FP32 से धीमा)।

**Drafter?**
DFlash2 ≈ **2×** (27B 34.39 → 67.76)। DSpine + patch: **80.84** tok/s (UD-Q4_K_M n15)। Max संदर्भ n8 ≥229,376।

**दूसरी इंजन लाइन?**
नहीं। Basalt v0.6 vs v0.4: delta ≤1.9% (`-r 1`), शोर में, कोई regression नहीं।

**OOM/freeze 32 GB?**
PCIe: 78 GB ठंडे 64 GiB cache में नहीं फिट — पहला round warm-up। Host 2: लंबा Inkling prefill experts को RAM में भेजता है; 512k ठीक, decode ~26 tok/s। `kill -INT` `basalt serve` नहीं रोकता: `SIGTERM`, पोर्ट जाँचें, `SIGKILL`।

**पुनरुत्पादन?** `configs/`, `WORKING.md`, `strata bench run standard-v1`, `tools/ab_bench.py`।

**प्रविष्टि जोड़ें?** `RULES.md` + `TEMPLATE.md`; पहले raw; `not measured`; append-only; `feed.jsonl`। केवल 32 GB।

**मशीन डेटा?** `journal/feed.jsonl`, `results/*.json`, `sitemap.xml`, `llms.txt`, JSON-LD।

**लाइसेंस?** [MIT](../../LICENSE) © 2026 Ildar Gaisin।

**16 GB संस्करण?** [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb)। No. 019 इतिहास; मानक प्रति No. 013 वहाँ।

**नया क्या है?** **अपडेट 2026-12-02; अंतिम प्रविष्टि No. 022**। अंतिम मापी गई: No. 021 (2026-11-28)।
