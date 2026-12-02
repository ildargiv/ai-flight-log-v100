> L'anglais (US) est la version canonique : [README](../../README.md) · [FAQ](../../FAQ.md). Ceci est une traduction fidèle ; aucun chiffre n'a été modifié.

# Faire tourner des modèles IA sur une Tesla V100 32 GB (SXM2 / PCIe, Volta sm_70) — journal de bord

**À lire si vous installez un LLM sur une V100 pour la première fois.** Réglages prêts à copier :
[`WORKING.md`](../../WORKING.md). Ce qui a déjà été mesuré et ne fonctionne pas :
[`DEAD-ENDS.md`](../../DEAD-ENDS.md). Chiffres par carte / modèle / mémoire :
[`journal/INDEX.md`](../../journal/INDEX.md).

| Carte | VRAM | RAM | Modèle + quant qui fonctionne ici | Mesuré (timings moteur) |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 32 GB (2e hôte) | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB (2e hôte) | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB (2e hôte) | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

**Carte 16 GB ?** Ligne séparée : [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb). Le test 16 GB (No. 019) reste ici pour l'historique — voir le pointeur [No. 022](../../journal/entries/022.md). Copie canonique : No. 013 dans le log 16 GB.

Deux lignes moteur, **non comparables entre elles** : **Strata 0.1.57–0.1.60** (GGUF/GSQ) et **Lapilli/Basalt v0.6.0-v100.1** (`.basalt`).

Mesuré 2026-11-05 → 2026-11-28 par **ildargiv**. Troisième carte de la flotte :
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → ce dépôt.

Ce dépôt est un **journal de bord (flight log)** append-only : une mesure en échec a le même rang qu'un succès. Règles : [`RULES.md`](../../RULES.md), modèle : [`TEMPLATE.md`](../../TEMPLATE.md), index : [`journal/INDEX.md`](../../journal/INDEX.md), flux machine : [`journal/feed.jsonl`](../../journal/feed.jsonl). Ligne ancre : V100 SXM2-32GB, Qwen3.8-Flash-Next IQ3_XXS, 262,144 contexte, `--kv int8`, commutateurs sm_70 bit-exacts.

## Matériel et logiciel

Ce log couvre les cartes Volta **32 GB** : deux hôtes SXM2-32GB et un contributeur PCIe-32GB. Les deux hôtes Linux utilisent `nvidia-driver-580-server` **580.178.04** — R580 est la dernière branche NVIDIA avec Volta ; le module `-open` est réservé à Turing+. Le contributeur PCIe utilise 581.57 sous Windows. Toutes les cartes sont compute-only.

**Hôte 1 (ancre, No. 001–019).** Ryzen 5 5600G, 96 GB RAM, Ubuntu 22.04.5, kernel 6.8.0-138. **Tesla V100 SXM2 32 GB** (`10de:1db5`) pour No. 001–018. Remplacée le 2026-11-23 par une SXM2 **16 GB** (`10de:1db1`) — entrée No. 019 (historique), copie canonique No. 013 dans le log 16 GB. PCIe 3.0 x16, ECC on, 300 W. Strata **0.1.60 linux-x86_64-cuda-cuda12**, Control **0.1.61**.

**Hôte 2 — `omarchy` (No. 018, 020, 021).** Xeon E5-2673 v3, **125 GiB RAM**, V100 SXM2 **32 GB**, driver 580.178.04, CUDA 12.9.86, gcc-14. Strata `strata-dsv41` 0.1.59 et Lapilli/Basalt **v0.6.0-v100.1** (`6f0a1e6b`).

**Hôte 3 — PCIe (No. 017).** Xeon E5-2690 v4, 63.8 GiB RAM, V100 **PCIe 32 GB** (250 W), Windows 10. Non-ancre.

## Modèle et configuration

Ancre : Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS (71 GB, 2 shards), pack `iq3_xxs`, contexte 262144, `--kv int8 --kv-resident 32768`, expert-cache auto (~19.25 GiB VRAM, 11,857 experts), DFlash2 `--spec 6 --draft-conf 0.65`, commutateurs sm_70 bit-exacts, sans `STRATA_ROUTE_PRIOR`. Configs : [`configs/`](../../configs/).

Ligne 2 (Lapilli/Basalt v0.6.0-v100.1) : Qwen3.8-Flash-Next **UD-Q4_K_XL** (77.5 GiB, 262k) via [`configs/serve-262k-v06.json`](../../configs/serve-262k-v06.json) ; Inkling-2-Mini **NVFP4 DQ8** (19 GiB, 65536, 512k prefill). Compilation sm_70 : patch CMake local (entrée No. 021).

## Résultats clés

**No. 002 — standard-v1, 21/21, sanity 12/12 (n=3, idle) :**

| Cas | Prompt tok/s | Decode tok/s | TTFT s |
|---|---|---|---|
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a | 90.8 (83.0–93.5) | 0.71 |

- **No. 003–005** : needle 9/9 à 26.5K/106K/200.8K ; prefill fresh-read 1,560 → 1,364 → 1,271 tok/s ; decode ancre 70.4 / 68.6 / 63.4 tok/s à 4.5K/35K/139K.
- **No. 012/013** : `PF_WMMA` = **+9.4%** prefill vérifié (1701 vs 1555, n=4) ; qualité 20/20 vs 20/20. Adopté profil agent ; ancre release reste stock.
- **No. 015/017** : `PF_WMMA` +8.3% (0.1.57), +10.0% (0.1.59), +5.5% PCIe ; qualité 24/24. Preuve environ obligatoire (RULES #9).
- **No. 018** : DeepSeek-V4.1-Flash IQ2_XXS (138 GB) sur une 32 GB + 125 GB RAM : prefill 160→627, decode 12.1→10.4 tok/s (1k→128k).
- **No. 019** : test carte 16 GB (historique) — cache experts 4,447 slots / 8.48 GiB, hit 62–79%. Copie canonique [No. 013 log 16 GB](https://github.com/ildargiv/ai-flight-log-v100-16gb/blob/main/journal/entries/013.md), pointeur [No. 022](../../journal/entries/022.md).
- **No. 020** : Basalt v0.4→v0.6, pas de régression, pas de gain prouvé ; deltas ≤1.9% (`-r 1`).
- **No. 021** : Inkling 2 Mini NVFP4 DQ8 — decode 121/216/102 tok/s, prefill 1427→467 (16k→512k) ; **512k prefill sans OOM**.

## Pièges (échecs)

1. Driver 595-open : Volta non supportée.
2. Release GitHub sans moteur cuda12 (404) ; le feed signé l'a.
3. `setup.py --cuda 12` retélécharge 47 GB → symlink `engine-cuda12/` + `--gguf-dir`.
4. Service systemd hérité a plafonné la V100 à 187 W.
5. Adaptateur SXM2 mal inséré : `LnkSta x1` → decode 47.5 au lieu de 75+.
6. Runtime régénère les configs : n'éditer que `user_args`.
7. Erreurs opérateur consignées.
8. Basalt v0.6 sm_70 : `no kernel image...` — patch CMake local (No. 021).
9. Build sans `inkling2,hy4flash` dans `BASALT_MODELS` ne charge pas ces packs.
10. `kill -INT` n'arrête pas `basalt serve` : `SIGTERM`, vérifier port, puis `SIGKILL`.

## Ce que cette carte n'est pas

Pas d'unlock (Volta = pleine vitesse tenseur native). GEMM fp16→fp32 médiane **90.75 TF/s** (73–78% des 125 TF/s). BF16 accepté mais **émulé à 9.78 TF/s** (plus lent que FP32). Pas de BF16/INT8 tensor, pas de CUDA 13. Support Volta sécurité uniquement jusqu'à ~2028.

## Licence

Texte, scripts, configs, résultats : MIT. Poids/modèles/composants NVIDIA : licences amont.

## Traductions

[Español](../es/README.md) · [Português](../pt/README.md) · [Français](README.md) · [Deutsch](../de/README.md) · [简体中文](../zh-Hans/README.md) · [हिन्दी](../hi/README.md) · [العربية](../ar/README.md) · [Русский](../ru/README.md). L'anglais est canonique ; les chiffres sont identiques.

## Contribuer

Suivre [`RULES.md`](../../RULES.md) et [`TEMPLATE.md`](../../TEMPLATE.md) : raw d'abord, jamais inventer un chiffre, `not measured`, chaque échec = *comment reconnaître* + *quoi faire*, append-only, une ligne dans `feed.jsonl`. Cartes 32 GB uniquement ; 16 GB → [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb).
