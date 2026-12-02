> अंग्रेज़ी (US) मानक संस्करण है: [README](../../README.md) · [FAQ](../../FAQ.md)। यह एक निष्ठावान अनुवाद है; कोई भी संख्या बदली नहीं गई है।

# Tesla V100 32 GB (SXM2 / PCIe, Volta sm_70) पर AI मॉडल चलाना — फ़्लाइट लॉग

**अगर आप पहली बार V100 पर LLM चला रहे हैं, तो इसे पढ़ें।** कॉपी-करने योग्य सेटिंग्स: [`WORKING.md`](../../WORKING.md)। जो मापा गया और काम नहीं किया: [`DEAD-ENDS.md`](../../DEAD-ENDS.md)। कार्ड/मॉडल/मेमोरी के अनुसार आंकड़े: [`journal/INDEX.md`](../../journal/INDEX.md)。

| कार्ड | VRAM | RAM | यहाँ चलने वाला मॉडल + क्वांट | मापा गया (इंजन टाइमिंग) |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 32 GB (दूसरा होस्ट) | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB (दूसरा होस्ट) | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB (दूसरा होस्ट) | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

**16 GB कार्ड?** अलग लॉग: [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb)। 16 GB टेस्ट (No. 019) इतिहास के लिए यहाँ रखा गया है — सूचक [No. 022](../../journal/entries/022.md), मानक प्रति 16 GB लॉग में No. 013।

दो इंजन लाइनें, **आपस में तुलनीय नहीं**: **Strata 0.1.57–0.1.60** (GGUF/GSQ) और **Lapilli/Basalt v0.6.0-v100.1** (`.basalt`)।

**ildargiv** द्वारा 2026-11-05 → 2026-11-28 मापा गया। फ़्लीट की तीसरी कार्ड:
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → यह रिपो।

यह **फ़्लाइट लॉग (flight log)** है, एक-बार का बेंचमार्क नहीं: दिनांकित प्रविष्टियाँ, append-only, असफल माप भी समान दर्जे का। नियम: [`RULES.md`](../../RULES.md), टेम्पलेट: [`TEMPLATE.md`](../../TEMPLATE.md), इंडेक्स: [`journal/INDEX.md`](../../journal/INDEX.md), मशीन फ़ीड: [`journal/feed.jsonl`](../../journal/feed.jsonl)। एंकर लाइन: V100 SXM2-32GB, Qwen3.8-Flash-Next IQ3_XXS, 262,144 संदर्भ, `--kv int8`, bit-exact sm_70 स्विच।

## हार्डवेयर और सॉफ़्टवेयर

**32 GB** Volta कार्ड: दो SXM2-32GB होस्ट + एक PCIe-32GB योगदानकर्ता। Linux होस्ट: `nvidia-driver-580-server` **580.178.04** (R580 Volta की आखिरी शाखा; `-open` नहीं; CUDA 13 नहीं)। सभी compute-only।

**होस्ट 1 (एंकर, No. 001–019).** Ryzen 5 5600G, 96 GB RAM, Ubuntu 22.04.5. No. 001–018: V100 SXM2 32 GB (`10de:1db5`)। 2026-11-23 को SXM2 **16 GB** (`10de:1db1`) से बदला गया — No. 019 इतिहास, मानक प्रति 16 GB लॉग No. 013। PCIe 3.0 x16, ECC on, 300 W।

**होस्ट 2 — `omarchy` (No. 018, 020, 021).** Xeon E5-2673 v3, **125 GiB RAM**, V100 SXM2 **32 GB**, 580.178.04, CUDA 12.9.86, gcc-14। Strata 0.1.59 और Lapilli/Basalt **v0.6.0-v100.1**।

**होस्ट 3 — PCIe (No. 017).** Xeon E5-2690 v4, 63.8 GiB RAM, V100 **PCIe 32 GB** (250 W), Windows 10।

## मॉडल और कॉन्फ़िगरेशन

एंकर: Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS (71 GB, 2 shards), `iq3_xxs`, 262144 संदर्भ, `--kv int8 --kv-resident 32768`, expert-cache auto (~19.25 GiB, 11,857 experts), DFlash2 `--spec 6 --draft-conf 0.65`। कॉन्फ़िग: [`configs/`](../../configs/)।

लाइन 2: Qwen3.8-Flash-Next **UD-Q4_K_XL** (77.5 GiB, 262k) [`configs/serve-262k-v06.json`](../../configs/serve-262k-v06.json); Inkling-2-Mini **NVFP4 DQ8** (19 GiB, 65536, 512k prefill)। sm_70 बिल्ड के लिए स्थानीय CMake पैच (No. 021)।

## मुख्य परिणाम

**No. 002 — standard-v1, 21/21, sanity 12/12 (n=3):**

| केस | Prompt tok/s | Decode tok/s | TTFT s |
|---|---|---|---|
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a | 90.8 (83.0–93.5) | 0.71 |

- **No. 003–005**: needle 9/9 (26.5K/106K/200.8K); prefill 1,560→1,364→1,271; decode एंकर 70.4/68.6/63.4 (4.5K/35K/139K)।
- **No. 012/013**: `PF_WMMA` prefill **+9.4%** (1701 vs 1555, n=4); गुणवत्ता 20/20 vs 20/20।
- **No. 015/017**: `PF_WMMA` +8.3%/+10.0%/+5.5% PCIe; गुणवत्ता 24/24। environ proof अनिवार्य (RULES #9)।
- **No. 018**: DeepSeek-V4.1-Flash IQ2_XXS (138 GB) 32 GB + 125 GB RAM पर: prefill 160→627, decode 12.1→10.4 (1k→128k)।
- **No. 019**: 16 GB कार्ड टेस्ट (इतिहास), मानक प्रति 16 GB लॉग में।
- **No. 020**: Basalt v0.4→v0.6 कोई regression नहीं, कोई सिद्ध लाभ नहीं; delta ≤1.9% (`-r 1`)।
- **No. 021**: Inkling 2 Mini NVFP4 DQ8 — decode 121/216/102, prefill 1427→467 (16k→512k); **512k prefill बिना OOM**।

## ज्ञात समस्याएँ

1. Driver 595-open Volta को सपोर्ट नहीं करता।
2. GitHub release में cuda12 engine नहीं (404); signed feed में है।
3. `setup.py --cuda 12` 47 GB मॉडल फिर डाउनलोड करता है → symlink + `--gguf-dir`।
4. पुरानी 3060 systemd सेवा ने V100 को 187 W पर सीमित किया।
5. SXM2 एडाप्टर पहली बार `LnkSta x1` → decode 47.5।
6. Runtime preset से config फिर बनाता है — केवल `user_args` संपादित करें।
7. ऑपरेटर त्रुटियाँ भी दर्ज हैं।
8. Basalt v0.6 sm_70: `no kernel image...` — स्थानीय CMake पैच (No. 021)।
9. `BASALT_MODELS` में `inkling2,hy4flash` न हो तो वे pack नहीं लोड होते।
10. `kill -INT` से `basalt serve` नहीं रुकता: `SIGTERM`, पोर्ट जाँचें, `SIGKILL`।

## यह कार्ड क्या नहीं है

कोई unlock नहीं (Volta में GeForce half-rate gate नहीं)। GEMM fp16→fp32 मध्यिका **90.75 TF/s** (125 TF/s का 73–78%)। BF16 स्वीकार्य लेकिन **9.78 TF/s पर एमुलेटेड** (FP32 से धीमा)। BF16/INT8 tensor नहीं, CUDA 13 नहीं। Volta सपोर्ट ~2028 तक केवल सुरक्षा।

## लाइसेंस

टेक्स्ट, स्क्रिप्ट, कॉन्फ़िग, परिणाम: MIT। मॉडल वेट/packs/NVIDIA घटक अपनी लाइसेंस रखते हैं।

## अनुवाद

[Español](../es/README.md) · [Português](../pt/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [简体中文](../zh-Hans/README.md) · [हिन्दी](README.md) · [العربية](../ar/README.md) · [Русский](../ru/README.md)। अंग्रेज़ी मानक है; संख्याएँ समान हैं।

## योगदान

[`RULES.md`](../../RULES.md) + [`TEMPLATE.md`](../../TEMPLATE.md) का पालन करें: पहले raw, कोई संख्या न गढ़ें, `not measured` लिखें, हर विफलता में *पहचान* और *विकल्प*, append-only, `feed.jsonl` में एक पंक्ति। केवल 32 GB — 16 GB परीक्षण [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb) में।
