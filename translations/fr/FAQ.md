> L'anglais (US) est la version canonique : [README](../../README.md) · [FAQ](../../FAQ.md). Ceci est une traduction fidèle ; aucun chiffre n'a été modifié.

# FAQ

**Qu'est-ce que AI Flight Log — Tesla V100 32 GB ?**
Un journal de bord ouvert, append-only, orienté mesures, pour l'inférence LLM sur cartes **Tesla V100 32 GB** (SXM2 `10de:1db5`, PCIe 32 GB, Volta `sm_70`). Il enregistre des benchmarks datés de **Qwen3.8-Flash-Next IQ3_XXS** (71 GB MoE) sur **Strata**, plus des tests non-ancre (2e ligne moteur, 2e hôte, drafters), avec données brutes et flux machine. Licence MIT. Mainteneur : [ildargiv](https://github.com/ildargiv).

**Une V100 32 GB peut-elle faire tourner un modèle de 78–138 GB ?**
Oui. Le modèle est streamé depuis la RAM système ; les 32 GB de VRAM contiennent le cache d'experts, le cache KV, l'attention et le drafter. Qwen3.8-Flash-Next IQ3_S (78 GB) tourne à 262,144 de contexte sur la carte PCIe avec 64 GiB de RAM ; DeepSeek-V4.1-Flash IQ2_XXS (138 GB) tourne sur l'hôte 125 GB. Prérequis : PCIe 3.0 x16, driver R580, build moteur `sm_70`, RAM suffisante.

**Qu'est-ce que la ligne ancre ?**
Une ligne de comparaison remesurée à chaque release stable : **V100 SXM2-32GB · Qwen3.8-Flash-Next IQ3_XXS · 262,144 contexte · `--kv int8` · commutateurs sm_70 bit-exacts**. Mesuré 2026-11-05 : prefill **1280** (4k) / **1584** (16k) tok/s, decode **72.8 / 71.9**. Voir `RULES.md` #4.

**Pourquoi l'ancre n'est-elle pas remesurée maintenant ?**
La carte SXM2 32 GB de No. 002/005 a été déplacée de l'hôte 1 vers l'hôte 2 le 2026-11-23 ; l'hôte 1 a maintenant une SXM2 16 GB (No. 019). Les chiffres ancre restent tels quels ; un chiffre 16 GB ne les remplace jamais.

**Qu'est-ce que le cache d'experts et quelle est sa taille sur 32 GB ?**
Cache VRAM d'experts MoE (`--expert-cache auto`). Ligne ancre : **15,289 slots / 24.4 GiB**, hit rate **96.2–99.0%**. Sur 16 GB : 4,447 slots / 8.48 GiB, hit 62–79% — c'est l'histoire du log 16 GB.

**Quel driver GPU pour Tesla V100 (sm_70) ?**
NVIDIA **R580, 580.178.04** ; dernière branche avec Volta ; **pas** `-open` (Turing+) ; **pas** CUDA 13. CUDA 12.9 fonctionne. PCIe 3.0 x16 suffit ; vérifier `LnkSta`.

**Quel modèle et quelle quantisation pour l'ancre ?**
Qwen3.8-Flash-Next GSQ-RCO **IQ3_XXS** GGUF (`qwen4exp`, pack `iq3_xxs`, 71 GB, 2 shards), 262,144 contexte, `--kv int8 --kv-resident 32768`, DFlash2 (`--spec 6 --draft-conf 0.65`), 5 commutateurs sm_70, sans `STRATA_ROUTE_PRIOR`. API `qwen3.8-flash-next-iq3_xxs`.

**Quels moteurs sont testés ?**
Ancre : **Strata** 0.1.57–0.1.60 `sm_70`. Non-ancre : **Lapilli/Basalt v0.6.0-v100.1** (`.basalt` : Qwen3.8-Flash-Next UD-Q4_K_XL, Inkling-2-Mini NVFP4 DQ8) ; **llama.cpp** fork `dspine` ; harness **cuBLAS** GEMM.

**« engine » vs « client » ?**
`engine` = timings internes moteur. `client` = TTFT + tok/s via HTTP. Jamais mélangés. Voir `RULES.md` #6.

**Qu'est-ce qu'un « flight log » / « append-only » ?**
Entrées datées, jamais renumérotées ; un échec a le même rang ; rien sans données brutes ; corrections = nouvelles entrées `correction`. Voir `RULES.md`.

**Quelle vitesse pour Qwen3.8-Flash-Next sur 32 GB ?**
Ancre, n=3, idle : prefill 1280/1584 tok/s (4k/16k), decode 72.8/71.9, court 90.8, TTFT 0.71–10.37 s. Long contexte : prefill 1560→1364→1271 tok/s (26.5K/106K/201K) ; decode 70.4/68.6/63.4 (4.5K/35K/139K).

**Longueur de contexte / maximum ?**
Ancre **262,144**. Needle **9/9** à 26.5K/106K/200.8K × 10/50/90. Inkling-2-Mini a complété un prefill **524,288 tokens** sur une V100 sans OOM (7,059 MiB d'experts en RAM).

**Faut-il activer `PF_WMMA` ?**
Oui pour le prefill : **+9.4%** vérifié (1701.0 vs 1554.7, n=4, 13/16 paires), +8.3% (0.1.57), +10.0% (0.1.59), +5.5% PCIe. Non bit-exact ; qualité 20/20 vs 20/20 et 24/24 byte-identical. Adopté en profil agent ; ancre release reste stock.

**Pourquoi No. 006 disait que `PF_WMMA` ne faisait rien ?**
Le commutateur n'atteignait pas le moteur (preset-extra perdu au migration-restart). No. 012 corrige avec preuve environ. RULES #11 : clé env appliquée seulement après vérification `/proc/.../environ`.

**Overclock HBM / unlock sur V100 ?**
Non. GEMM fp16→fp32 médiane **90.75 TF/s** (73–78% des 125 TF/s), ×1.86 notre RTX 3060. BF16 accepté mais **émulé à 9.78 TF/s** — plus lent que FP32.

**Quels drafters sur V100 ?**
DFlash2 ≈ **2×** sur Qwen3.8-27B (34.39 → 67.76 tok/s). DSpine + patch code-bridge : **80.84** tok/s sur UD-Q4_K_M (n15). Max contexte DSpine n8 ≥229,376. DFlash2 `--draft-conf 0.65` : 85% acceptance.

**Une 2e ligne moteur change-t-elle la réponse ?**
Non. Basalt v0.6 vs v0.4 : toutes les deltas ≤1.9% (`-r 1`), bruit, pas de régression. Jamais comparées numériquement entre lignes.

**OOM / blocage sur 32 GB ?**
Host PCIe : 78 GB ne tient pas dans un cache froid 64 GiB — 1er round = warm-up. Host 2 : long prefill Inkling évacue des experts en RAM ; 512k OK mais decode ~26 tok/s. `kill -INT` n'arrête pas `basalt serve` : `SIGTERM`, vérifier port, `SIGKILL`.

**Reproduire ?** `configs/`, `WORKING.md`, `strata bench run standard-v1`, `tools/ab_bench.py`. Données brutes fournies.

**Ajouter une entrée ?** `RULES.md` + `TEMPLATE.md` ; raw d'abord ; jamais inventer ; `not measured` ; append-only ; ligne `feed.jsonl`. 32 GB uniquement.

**Données machine ?** `journal/feed.jsonl`, `results/*.json`, `sitemap.xml`, `llms.txt`, JSON-LD.

**Licence ?** [MIT](../../LICENSE) © 2026 Ildar Gaisin.

**Version 16 GB ?** [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). No. 019 ici = historique ; copie canonique No. 013 là-bas.

**Nouveautés ?** `journal/README.md`. **Dernière mise à jour 2026-12-02 ; dernière entrée No. 022** (pointeur). Dernière mesurée : No. 021 (2026-11-28).
