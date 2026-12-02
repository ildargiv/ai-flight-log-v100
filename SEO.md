# SEO & GEO optimization

How this repo and its website are optimized for **classic search engines** (SEO) and **generative
answer engines** (GEO — being found, understood, and cited by AI). Site source: `site/`, generated
by `tools/build_site.py`. Base URL (canonical): `https://ildargiv.github.io/ai-flight-log-v100`
(override `SITE_BASE_URL`). **Original data only; no invented facts or images.**

## SEO (search)

- **Unique titles** (< ~60 chars) + **meta description** (~150–160 chars) per page; keyword-rich, natural.
- **Canonical URLs**; `lang="en"`; semantic HTML5 (`header/nav/main/article/section/footer`, `h1`→`h4`, tables, `code`, `blockquote`).
- **Open Graph** + **Twitter Card** metadata; `theme-color`; `viewport`; `robots`; `author`.
- **`robots.txt`** allows all crawlers (incl. AI) + `sitemap`; **`sitemap.xml`** with `lastmod`.
- **Internal linking**: TOC, cross-links README↔RULES↔TEMPLATE↔GLOSSARY↔FAQ↔journal↔entries↔raw↔siblings.
- **Performance**: static, no JS required, minimal CSS, no external fonts/images, no trackers.
- **Accessibility**: skip link, `aria`, `scope`, `caption`, sufficient contrast, `prefers-reduced-motion`, responsive.
- **Content**: answer-first; `TL;DR`; FAQ; consistent terminology (`GLOSSARY.md`); original data; dated.
- **Structured data** (`application/ld+json`, schema.org): `Organization`, `WebSite`, `Dataset`,
  `SoftwareSourceCode`, `Article`, `BreadcrumbList`, `FAQPage`, `ItemList`.

## GEO (generative engines)

- **Answer capsules**: concise, self-contained facts; stable entity names; explicit units; dates.
- **Entity clarity**: one canonical name per thing (see `GLOSSARY.md`); aliases noted; no ambiguity
  (`Tesla V100 SXM2 32 GB`, `V100 PCIe 32 GB`, `Volta sm_70`, `Qwen3.8-Flash-Next IQ3_XXS`, `Strata`,
  `Lapilli/Basalt`, `DeepSeek-V4.1-Flash IQ2_XXS`, `Inkling-2-Mini NVFP4 DQ8`, `anchor`, `non-anchor`).
- **Citable facts + raw sources**: every number links to `results/`, `logs/`, `configs/`, entry; license; author; canonical.
- **Machine-readable**: `journal/feed.jsonl` (schema in `RULES.md`), `results/*.json`, JSON-LD, sitemap.
- **`llms.txt`** + **`llms-full.txt`**: curated map + full text for LLMs (llmstxt.org style).
- **AI-crawler friendly `robots.txt`**: explicitly allow `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`,
  `Google-Extended`, `Googlebot`, `Bingbot`, `ClaudeBot`, `Claude-Web`, `PerplexityBot`, `CCBot`, `Applebot`, etc.
- **Freshness**: `dateModified`, "Last updated", append-only dated entries; corrections are new entries.
- **Honesty/calibration**: `engine` vs `client`, `n=4`, `within noise <3 tok/s`, `not measured`,
  `non-anchor`, uncontrolled-comparison warnings, `under-traffic`, no fabricated data.
- **FAQ + glossary** mirror likely questions; consistent keywords; no keyword stuffing.

## Keywords (natural; includes model + engine names)

Tesla V100 32GB LLM inference · NVIDIA V100 SXM2 32GB · Tesla V100 32GB · V100 PCIe 32GB · Volta sm_70 ·
CUDA sm_70 · Qwen3.8-Flash-Next IQ3_XXS · Qwen3.8-Flash-Next IQ3_S · qwen4exp · GGUF · GSQ-RCO ·
Mixture-of-Experts · MoE · 512 experts · expert cache · 15,289 slots · Strata engine · Strata 0.1.60 ·
Lapilli · Lapilli/Basalt v0.6.0-v100.1 · Basalt · Inkling-2-Mini NVFP4 DQ8 · DeepSeek-V4.1-Flash IQ2_XXS ·
138GB MoE model on 32GB VRAM · llama.cpp sm_70 V100 · llama-dspine · DFlash2 · DSpine · speculative decoding ·
V100 32GB benchmark · LLM flight log · append-only benchmark · KV cache int8 · kv-resident ·
STRATA_PF_WMMA · sm_70 switches · 262144 context · 512k prefill · needle-in-a-haystack long context ·
standard-v1 · n=4 · engine class · client class · V100 driver 580.178.04 R580 · CUDA 12.9 · HBM2 ·
V100 unlock not needed · GEMM 90.75 TF/s · BF16 emulation Volta · GPU inference 32GB VRAM ·
multi-engine multi-model tested on V100 32GB · 16GB sibling log.

## Build

```bash
pip install markdown
python tools/build_site.py            # outputs site/
SITE_BASE_URL=https://example.com python tools/build_site.py
```

Deploy `site/` to any static host / GitHub Pages. No build step is needed to *read* `site/`.
