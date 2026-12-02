> O inglês (US) é a versão canônica: [README](../../README.md) · [FAQ](../../FAQ.md). Esta é uma tradução fiel; nenhum número foi alterado.

# Executar modelos de IA em uma Tesla V100 32 GB (SXM2 / PCIe, Volta sm_70) — diário de voo

**Leia isto se for colocar um LLM em uma V100 pela primeira vez.** Configurações prontas para copiar:
[`WORKING.md`](../../WORKING.md). O que já foi medido e não funciona, para você não repetir:
[`DEAD-ENDS.md`](../../DEAD-ENDS.md). Números por placa / modelo / memória:
[`journal/INDEX.md`](../../journal/INDEX.md).

Encontre por placa, modelo ou memória:

| Placa | VRAM | RAM | Modelo + quantização que roda aqui | Medido (tempos do motor) |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 32 GB (2.º host) | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB (2.º host) | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB (2.º host) | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

**Placa de 16 GB?** Essa linha é um diário separado:
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). Um teste de 16 GB
(No. 019) foi medido no host 1 antes da divisão e permanece aqui para histórico — veja o
ponteiro [No. 022](../../journal/entries/022.md). Sua cópia canônica é No. 013 no log de 16 GB.

Duas linhas de motor são medidas aqui, e os números **não são comparáveis entre linhas**:
**Strata 0.1.57–0.1.60** (packs GGUF/GSQ: Qwen3.8-Flash-Next, DeepSeek-V4.1-Flash) e
**Lapilli/Basalt v0.6.0-v100.1** (packs `.basalt`: Qwen3.8-Flash-Next, Inkling 2 Mini).

Medido 2026-11-05 → 2026-11-28 por **ildargiv**, em andamento. Terceira placa na linha da frota:
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → este repositório.

Este repo é um **diário de voo (flight log)**, não um benchmark pontual: entradas datadas,
append-only, e uma medição com falha é uma entrada de primeira classe com o mesmo peso de uma bem-sucedida. Regras:
[`RULES.md`](../../RULES.md), modelo: [`TEMPLATE.md`](../../TEMPLATE.md),
índice + feed legível por máquina: [`journal/INDEX.md`](../../journal/INDEX.md) /
[`journal/README.md`](../../journal/README.md) / [`journal/feed.jsonl`](../../journal/feed.jsonl).
Linha âncora (comparável ao longo do tempo): uma V100 SXM2-32GB, Qwen3.8-Flash-Next IQ3_XXS, 262,144 de contexto,
`--kv int8`, chaves sm_70 bit-exatas.

## Hardware e software

Este log cobre as placas Volta de **32 GB**: dois hosts SXM2-32GB e um colaborador PCIe-32GB. Ambos os hosts Linux
executam `nvidia-driver-580-server` **580.178.04** — R580 é o último ramo NVIDIA com Volta; o módulo
`-open` é apenas para Turing+. O host PCIe do colaborador executa 581.57 no Windows. Todas as placas são
somente computação (sem saídas de vídeo). A placa atual do host 1 é uma SXM2 16 GB; essa linha continua no
log irmão de 16 GB.

**Host 1 — host âncora original (entradas No. 001–No. 019).** Ryzen 5 5600G (6c/12t, iGPU Cezanne
para o desktop), 96 GB RAM (16+32+16+32, 3200 MT/s), Ubuntu 22.04.5, kernel 6.8.0-138, Secure
Boot off. Placa: **Tesla V100 SXM2 32 GB** (`10de:1db5`) para as entradas No. 001–No. 018. Em 2026-11-23 foi
substituída por uma SXM2 **16 GB** (`10de:1db1`) — é a entrada No. 019, um teste de placa 16 GB mantido
aqui por histórico e mantido no log irmão como No. 013. A SXM2 32 GB agora está no host 2, então a
linha âncora não pode ser remedição no host 1 no momento. Link PCIe 3.0 x16 (`LnkSta 8GT/s x16`; a
primeira instalação deu **x1** — veja entrada No. 001), ECC on, 0 erros, 300 W. Motor Strata **0.1.60
linux-x86_64-cuda-cuda12**, Control **0.1.61**; RAM 96 GB (90.3 GiB por meminfo).

**Host 2 — `omarchy` (entradas No. 018, No. 020, No. 021).** Xeon E5-2673 v3 (24 threads), **125 GiB RAM**,
Tesla V100 SXM2 **32 GB**, driver 580.178.04, CUDA 12.9.86, gcc-14. Sem AVX-512, então o Basalt usa
kernels de experts em AVX-2. Executa ambas as linhas: Strata `strata-dsv41` 0.1.59 (sm_70) e Lapilli/Basalt
**v0.6.0-v100.1** (`6f0a1e6b`, CUDA 12.9 / gcc-14 / sm_70).

**Host 3 — colaborador PCIe (entrada No. 017).** Xeon E5-2690 v4, 63.8 GiB RAM, Tesla V100 **PCIe 32 GB**
(250 W, pico 237 W), Windows 10. A receita sm_70 foi replicada; não é a âncora.

## Modelo e configuração

Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS (71 GB, 2 shards, native-experts), pack `iq3_xxs`, dflash2/MTP
drafting, contexto 262144, `--kv int8 --kv-resident 32768`, expert-cache auto (~19.25 GiB VRAM,
11,857 experts), conversation cache 12 slots / 16 GiB (`user_args`), env:
`STRATA_SM70_TABLE=1 STRATA_FUSE_DECODE=1 STRATA_ARGMAX_ROWS_SM70=1 STRATA_GR_NORM_FAST=1`
(todos bit-exatos conforme `docs/NVIDIA_V100.md`). Sem `STRATA_ROUTE_PRIOR`. Snippets completos: [`configs/`](../../configs/).

**Segunda linha — Lapilli/Basalt v0.6.0-v100.1 (host 2).** Packs `.basalt`, `basalt-bench` para
números, `basalt serve` para a API. Qwen3.8-Flash-Next **UD-Q4_K_XL** (77.5 GiB alocados, ~108 GB arquivo)
serve 262144 de contexto via [`configs/serve-262k-v06.json`](../../configs/serve-262k-v06.json);
Inkling-2-Mini **NVFP4 DQ8** (19 GiB) serve 65536 com `spec=8` e suporta um prefill de 505469 tokens.
Compilar v0.6 para sm_70 requer o patch local de CMake descrito na [entrada No. 021](../../journal/entries/021.md).

## Resultados

**No. 002 — standard-v1, completo, 21/21 requisições, sanity 12/12** (mediana, min–max, n=3):

| Caso | Prompt tok/s | Decode tok/s | TTFT s |
| --- | --- | --- | --- |
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a pelo protocolo | 90.8 (83.0–93.5) | 0.71 |

Dados brutos: [`results/2026-11-05-standard-v100-sxm2-r1/`](../../results/2026-11-05-standard-v100-sxm2-r1/).

**Entradas-chave:**

- **No. 001/003/004/005** — primeira passagem, needle 9/9 em 26.5K/106K/200.8K × 10/50/90; curva fresh-read
  prefill **1,560 → 1,364 → 1,271 tok/s**; âncora de decode n=4: **70.4 / 68.6 / 63.4** tok/s em 4.5K/35K/139K.
- **No. 006→No. 012→No. 013** — `PF_WMMA`: primeiro um falso −0.1%, depois **+9.4%** verificado em prefill, depois quality A/B 20/20 vs 20/20.
- **No. 015/No. 017** — `PF_WMMA` real e frequentemente perdido: +8.3% (0.1.57), +10.0% (0.1.59), +5.5% em PCIe.
- **No. 018** — DeepSeek-V4.1-Flash IQ2_XXS (138 GB) roda em uma única placa 32 GB com 125 GB RAM: prefill 160→627, decode 12.1→10.4 em 1k→128k.
- **No. 019** — teste de placa 16 GB, mantido por histórico; cópia canônica em [No. 013 do log 16 GB](https://github.com/ildargiv/ai-flight-log-v100-16gb/blob/main/journal/entries/013.md), ponteiro [No. 022](../../journal/entries/022.md).
- **No. 020** — Lapilli/Basalt v0.4 → v0.6: sem regressão e sem ganho comprovado; todas as deltas ≤1.9% (`-r 1`).
- **No. 021** — Inkling 2 Mini NVFP4 DQ8: decode 121/216/102 tok/s, prefill 1427→467 (16k→512k); **prefill de 512k tokens sem OOM**.

## Problemas conhecidos

1. Driver 595-open: Volta não suportada.
2. Release do GitHub sem motor cuda12 (404); o feed assinado tem.
3. `setup.py --cuda 12` tenta baixar novamente 47 GB do modelo → symlink `engine-cuda12/` + `--gguf-dir`.
4. Serviço systemd herdado da 3060 limitou a V100 a 187 W.
5. Primeira instalação do adaptador SXM2: `LnkSta x1 (downgraded)` → decode 47.5 em vez de 75+.
6. Runtime regenera configs de presets: edite apenas `user_args`.
7. Erros de operador também registrados.
8. Lapilli/Basalt v0.6 em sm_70: `no kernel image is available` — patch local de CMake (entrada No. 021).
9. Build com `BASALT_MODELS=qwen4exp` não carrega Inkling-2-Mini/Hy4-flash — recompilar com `BASALT_MODELS=qwen4exp,inkling2,hy4flash`.
10. `kill -INT` não para `basalt serve`: `SIGTERM`, verificar porta, depois `SIGKILL`.

## O que esta placa não é

Não precisa nem é possível fazer unlock (Volta não tem half-rate gate). GEMM fp16→fp32 mediana **90.75 TF/s** (73–78% dos 125 TF/s de especificação). BF16 é aceito mas **emulado a 9.78 TF/s** — mais lento que FP32. Sem BF16/INT8 tensor e sem CUDA 13. Suporte Volta somente segurança até ~2028.

## Licença

Texto, scripts, configs, resultados: MIT. Pesos de modelos, packs e componentes NVIDIA mantêm suas próprias licenças.

## Traduções

Traduções completas de README + FAQ: [Español](../es/README.md) ·
[Português](README.md) · [Français](../fr/README.md) ·
[Deutsch](../de/README.md) · [简体中文](../zh-Hans/README.md) ·
[हिन्दी](../hi/README.md) · [العربية](../ar/README.md) ·
[Русский](../ru/README.md). Os arquivos em inglês são canônicos; os números são idênticos em todos os idiomas.

## Contribuindo

Adicione uma entrada seguindo [`RULES.md`](../../RULES.md) e [`TEMPLATE.md`](../../TEMPLATE.md): capture o raw primeiro,
nunca invente um número, escreva `not measured`, cada falha precisa de *como reconhecer* e *o que fazer em vez disso*,
mantenha a ordem append-only e adicione uma linha ao `journal/feed.jsonl`. Apenas placas 32 GB — testes 16 GB vão para
[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb).
