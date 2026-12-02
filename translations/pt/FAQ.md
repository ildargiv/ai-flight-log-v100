> O inglês (US) é a versão canônica: [README](../../README.md) · [FAQ](../../FAQ.md). Esta é uma tradução fiel; nenhum número foi alterado.

# Perguntas frequentes

**O que é AI Flight Log — Tesla V100 32 GB?**
Um diário de voo aberto, append-only e orientado a medições de inferência LLM em placas **Tesla V100 32 GB** —
SXM2 (`10de:1db5`) e PCIe 32 GB — na arquitetura Volta `sm_70`. Registra benchmarks datados de
**Qwen3.8-Flash-Next IQ3_XXS** (71 GB MoE) no motor **Strata**, além de testes non-anchor de segunda linha de motor,
segundo host e drafters, com evidência bruta e feed legível por máquina. Licença MIT.
Mantenedor: [ildargiv](https://github.com/ildargiv).

**Uma V100 32 GB pode rodar um modelo de 78–138 GB?**
Sim. O modelo é transmitido da RAM do sistema; os 32 GB de VRAM armazenam o cache de experts, o cache KV, a atenção e
o drafter. Qwen3.8-Flash-Next IQ3_S (78 GB) roda com contexto 262,144 na placa PCIe com 64 GiB de RAM;
DeepSeek-V4.1-Flash IQ2_XXS (138 GB) roda no host de 125 GB. Requisitos: PCIe 3.0 x16, driver R580,
uma build do motor `sm_70` e RAM suficiente para paginar experts.

**O que é a linha âncora (anchor line)?**
Uma linha de comparação, remedição em cada release estável do motor: **V100 SXM2-32GB · Qwen3.8-Flash-Next
IQ3_XXS · 262,144 de contexto · `--kv int8` · chaves sm_70 bit-exatas**. Medido 2026-11-05: prefill
**1280** (4k) / **1584** (16k) tok/s, decode **72.8 / 71.9**. Veja `RULES.md` #4.

**Por que a âncora não é remedição agora?**
A placa SXM2 32 GB que produziu No. 002/005 foi movida do host 1 para o host 2 em 2026-11-23; o host 1 agora
tem uma SXM2 16 GB (entrada No. 019). Os números da âncora permanecem como registrados; um número de 16 GB nunca é substituído por eles.

**O que é o cache de experts e qual seu tamanho em 32 GB?**
Um cache em VRAM de experts MoE (`--expert-cache auto`). Na linha âncora: **15,289 slots / 24.4 GiB**,
hit rate **96.2–99.0%**. Em 16 GB o mesmo modelo obtém 4,447 slots / 8.48 GiB e 62–79% de hit — essa é
a história do log de 16 GB, não deste.

**Qual driver de GPU para Tesla V100 (sm_70)?**
NVIDIA **R580, 580.178.04**; o último ramo com Volta; **não** o módulo `-open` (Turing+); **não**
CUDA 13. Builds do motor com CUDA 12.9 funcionam. PCIe 3.0 x16 é suficiente; verifique `LnkSta` antes de medir.

**Qual modelo e quantização a âncora usa?**
Qwen3.8-Flash-Next GSQ-RCO **IQ3_XXS** GGUF (`qwen4exp`, pack `iq3_xxs`, 71 GB, 2 shards), 262,144
de contexto, `--kv int8 --kv-resident 32768`, DFlash2 drafting (`--spec 6 --draft-conf 0.65`), cinco
chaves sm_70, sem `STRATA_ROUTE_PRIOR`. Nome da API `qwen3.8-flash-next-iq3_xxs`.

**Quais motores de inferência são testados?**
Âncora: **Strata** 0.1.57–0.1.60 `sm_70` (packs GGUF/GSQ). Non-anchor: **Lapilli/Basalt
v0.6.0-v100.1** (packs `.basalt`: Qwen3.8-Flash-Next UD-Q4_K_XL, Inkling-2-Mini NVFP4 DQ8);
**llama.cpp** fork `dspine` para drafters 27B; harness **cuBLAS** GEMM para a taxa tensorial da placa.

**O que significa classe «engine» vs «client»?**
`engine` = tempos internos do motor. `client` = TTFT + tok/s via HTTP. Nunca misturados; prefill client é menor porque inclui TTFT e overhead de rede/fila. Veja `RULES.md` #6 e `GLOSSARY.md`.

**O que é um «flight log» / «append-only»?**
Entradas datadas, nunca renumeradas; uma medição com falha tem o mesmo peso; nada é publicado sem
dados brutos; correções são **novas** entradas `correction`, nunca edições silenciosas. Veja `RULES.md`.

**Quão rápido é o Qwen3.8-Flash-Next em 32 GB?**
Âncora, tempos do motor, n=3, idle: prefill 1280/1584 tok/s em 4k/16k, decode 72.8/71.9, corrida curta
90.8, TTFT 0.71–10.37 s. Contexto longo: fresh-read prefill 1560 → 1364 → 1271 tok/s em 26.5K/106K/201K;
decode 70.4/68.6/63.4 em 4.5K/35K/139K.

**Qual é o comprimento de contexto? O máximo?**
Âncora **262,144**. Needle recall: **9/9** em 26.5K/106K/200.8K × profundidades 10/50/90. Na segunda linha de motor, Inkling-2-Mini completou um **prefill de 524,288 tokens** em uma V100 sem OOM (7,059 MiB de experts em RAM).

**Vale a pena ativar `PF_WMMA`?**
Sim no prefill: **+9.4%** verificado (1701.0 vs 1554.7 tok/s, n=4, 13/16 pares), depois **+8.3%** em
0.1.57 e **+10.0%** em 0.1.59 em A/B fresh ao vivo, e **+5.5%** na placa PCIe. Não é bit-exato; baterias de qualidade foram 20/20 vs 20/20 e 24/24 byte-identical.

**Por que a entrada No. 006 dizia que `PF_WMMA` não faz nada?**
Porque a chave nunca chegou ao motor (preset-extra perdido em migration-restart). A entrada No. 012 corrige com prova de environ. Lição (RULES #11): uma chave env só conta como aplicada após `tr '\0' '\n' < /proc/$(pgrep -x strata-host)/environ`.

**Precisa de overclock de HBM ou unlock na V100?**
Não. GEMM fp16→fp32 mediana **90.75 TF/s** (73–78% dos 125 TF/s nominais), ×1.86 nossa RTX 3060 desbloqueada. BF16 é aceito mas **emulado a 9.78 TF/s** — mais lento que FP32.

**Quais drafters funcionam na V100?**
DFlash2 ≈ **2×** no Qwen3.8-27B (IQ3_XXS 34.39 → 67.76 tok/s). DSpine precisa de um patch code-bridge no fork `dspine` do llama.cpp e então atinge **80.84** tok/s em UD-Q4_K_M (n15). Contexto máximo com DSpine: n15 ≥131,072, n8 ≥229,376.

**Uma segunda linha de motor muda a resposta?**
Não. Lapilli/Basalt v0.6 vs v0.4 no Flash-Next UD-Q4_K_XL: todas as deltas ≤1.9% (`-r 1`), dentro do ruído, sem regressão.

**O que causa OOM ou travamento em 32 GB?**
No host PCIe, 78 GB não cabem em um cache frio de 64 GiB — a primeira rodada após idle perde tudo (trate como warm-up). No segundo host, prefill longo do Inkling despeja experts na RAM por design; 512k funciona mas decode cai para ~26 tok/s. `kill -INT` não para `basalt serve`; use `SIGTERM`, verifique a porta, depois `SIGKILL`.

**Posso reproduzir?**
Use `configs/`, os ajustes âncora em `WORKING.md`, `strata bench run standard-v1` ou `tools/ab_bench.py`.

**Como adiciono uma entrada?**
Siga `RULES.md` + `TEMPLATE.md`; capture raw primeiro; nunca invente; escreva `not measured`; append-only; adicione uma linha em `feed.jsonl`. Apenas placas 32 GB.

**Há dados legíveis por máquina?**
`journal/feed.jsonl`; `results/*.json`; site `data/feed.jsonl`; `sitemap.xml`; `llms.txt`; JSON-LD.

**Qual licença?** [MIT](../../LICENSE) © 2026 Ildar Gaisin.

**Onde está a versão de 16 GB?**
Irmão [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb); entrada No. 019 aqui é um teste 16 GB mantido por histórico; cópia canônica No. 013 lá.

**O que há de novo?** Veja `journal/README.md`. **Última atualização 2026-12-02; última entrada No. 022** (ponteiro de escopo). Última entrada medida: No. 021 (2026-11-28).
