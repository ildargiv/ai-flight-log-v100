> 英文（US）为规范版本：[README](../../README.md) · [FAQ](../../FAQ.md)。这是忠实翻译；所有数字均未改动。

# 在 Tesla V100 32 GB（SXM2 / PCIe，Volta sm_70）上运行 AI 模型 —— 飞行日志

**如果你第一次在 V100 上跑 LLM，请先读这里。** 可直接复制的配置：[`WORKING.md`](../../WORKING.md)。已测过且不可行的做法：[`DEAD-ENDS.md`](../../DEAD-ENDS.md)。按卡/模型/内存查数字：[`journal/INDEX.md`](../../journal/INDEX.md)。

| 显卡 | VRAM | RAM | 可运行的模型 + 量化 | 实测（引擎计时） |
|---|---|---|---|---|
| V100 SXM2 32 GB (`10de:1db5`) | 32 GB | 96 GB | Qwen3.8-Flash-Next IQ3_XXS 71 GB, 262k | prefill 1280/1584, decode 72.8/71.9 |
| V100 PCIe 32 GB | 32 GB | 64 GB | Qwen3.8-Flash-Next IQ3_S 78 GB, 131k | prefill 1220/1538, decode 69.5/66.2 |
| V100 SXM2 32 GB（第 2 台主机） | 32 GB | 125 GB | DeepSeek-V4.1-Flash IQ2_XXS 138 GB | prefill 160→627, decode 10–13 |
| V100 SXM2 32 GB（第 2 台主机） | 32 GB | 125 GB | Qwen3.8-Flash-Next UD-Q4_K_XL `.basalt` 77.5 GiB, 262k | prefill 1434–1466 → 1330 (131k), decode 68/147/72 |
| V100 SXM2 32 GB（第 2 台主机） | 32 GB | 125 GB | Inkling-2-Mini NVFP4 DQ8 19 GiB, 64k (512k prefill) | prefill 1427→467 (16k→512k), decode 121/216/102 |

**16 GB 卡？** 独立日志：[`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb)。16 GB 测试（No. 019）保留在此仓库作为历史 — 见指针 [No. 022](../../journal/entries/022.md)，规范副本为 16 GB 日志中的 No. 013。

这里测了两条引擎线，**数字不可跨线比较**：**Strata 0.1.57–0.1.60**（GGUF/GSQ）与 **Lapilli/Basalt v0.6.0-v100.1**（`.basalt`）。

由 **ildargiv** 于 2026-11-05 → 2026-11-28 测量，持续更新。舰队第三张卡：
[rtx3060-strata-tuning](https://github.com/ildargiv/rtx3060-strata-tuning) →
[cmp90hx-strata-tuning](https://github.com/ildargiv/cmp90hx-strata-tuning) → 本仓库。

本仓库是 **飞行日志（flight log）**，不是一次性 benchmark：按日期追加（append-only），失败测量与成功同等重要。规则：[`RULES.md`](../../RULES.md)，模板：[`TEMPLATE.md`](../../TEMPLATE.md)，索引：[`journal/INDEX.md`](../../journal/INDEX.md)，机器 feed：[`journal/feed.jsonl`](../../journal/feed.jsonl)。锚定线：V100 SXM2-32GB、Qwen3.8-Flash-Next IQ3_XXS、262,144 上下文、`--kv int8`、bit-exact sm_70 开关。

## 硬件与软件

覆盖 **32 GB** Volta 卡：两台 SXM2-32GB 主机 + 一台 PCIe-32GB 贡献者主机。Linux 主机使用 `nvidia-driver-580-server` **580.178.04**（R580 是最后支持 Volta 的分支；不是 `-open`；不是 CUDA 13）。PCIe 主机 Windows 581.57。均为 compute-only。

**主机 1（锚定，No. 001–019）。** Ryzen 5 5600G，96 GB RAM，Ubuntu 22.04.5。No. 001–018 为 V100 SXM2 32 GB (`10de:1db5`)。2026-11-23 换为 SXM2 **16 GB** (`10de:1db1`) — No. 019 为历史记录，规范副本在 16 GB 日志 No. 013。PCIe 3.0 x16，ECC on，300 W。Strata **0.1.60**，Control **0.1.61**。

**主机 2 — `omarchy`（No. 018, 020, 021）。** Xeon E5-2673 v3，**125 GiB RAM**，V100 SXM2 **32 GB**，580.178.04，CUDA 12.9.86，gcc-14。运行 Strata 0.1.59 与 Lapilli/Basalt **v0.6.0-v100.1**。

**主机 3 — PCIe（No. 017）。** Xeon E5-2690 v4，63.8 GiB RAM，V100 **PCIe 32 GB**（250 W），Windows 10。

## 模型与配置

锚定：Qwen3.8-Flash-Next GSQ-RCO IQ3_XXS（71 GB，2 shards），`iq3_xxs`，262144 上下文，`--kv int8 --kv-resident 32768`，expert-cache auto（~19.25 GiB，11,857 experts），DFlash2 `--spec 6 --draft-conf 0.65`，sm_70 bit-exact 开关，无 `STRATA_ROUTE_PRIOR`。配置见 [`configs/`](../../configs/)。

第二线：Qwen3.8-Flash-Next **UD-Q4_K_XL**（77.5 GiB，262k）通过 [`configs/serve-262k-v06.json`](../../configs/serve-262k-v06.json)；Inkling-2-Mini **NVFP4 DQ8**（19 GiB，65536，512k prefill）。sm_70 构建需本地 CMake 补丁（No. 021）。

## 关键结果

**No. 002 — standard-v1，21/21，sanity 12/12（n=3）：**

| 用例 | Prompt tok/s | Decode tok/s | TTFT s |
|---|---|---|---|
| prompt-4k | 1,280 (1238–1288) | 72.8 (72.3–80.4) | 3.22 |
| prompt-16k | 1,584 (1558–1656) | 71.9 (71.7–75.1) | 10.37 |
| short | n/a | 90.8 (83.0–93.5) | 0.71 |

- **No. 003–005**：needle 9/9（26.5K/106K/200.8K）；prefill 1,560→1,364→1,271 tok/s；decode 锚定 70.4/68.6/63.4（4.5K/35K/139K）。
- **No. 012/013**：`PF_WMMA` 预填充 **+9.4%**（1701 vs 1555，n=4）；质量 20/20 vs 20/20。
- **No. 015/017**：`PF_WMMA` +8.3%/+10.0%/+5.5% PCIe；质量 24/24。每次测量前必须 environ 证明（RULES #9）。
- **No. 018**：DeepSeek-V4.1-Flash IQ2_XXS（138 GB）在 32 GB + 125 GB RAM：prefill 160→627，decode 12.1→10.4（1k→128k）。
- **No. 019**：16 GB 卡测试（历史），规范副本在 16 GB 日志。
- **No. 020**：Basalt v0.4→v0.6 无回归、无已证实收益；delta ≤1.9%（`-r 1`）。
- **No. 021**：Inkling 2 Mini NVFP4 DQ8 — decode 121/216/102，prefill 1427→467（16k→512k）；**512k prefill 无 OOM**。

## 坑（失败记录）

1. 驱动 595-open 不支持 Volta。
2. GitHub release 无 cuda12 引擎（404）；签名 feed 有。
3. `setup.py --cuda 12` 重下 47 GB 模型 → symlink + `--gguf-dir`。
4. 旧 3060 systemd 服务把 V100 限到 187 W。
5. SXM2 适配器首次插入 `LnkSta x1` → decode 47.5。
6. Runtime 从 preset 重生成配置 — 只改 `user_args`。
7. 操作失误也记录。
8. Basalt v0.6 sm_70：`no kernel image...` — 本地 CMake 补丁（No. 021）。
9. `BASALT_MODELS` 缺少 `inkling2,hy4flash` 时无法加载对应 pack。
10. `kill -INT` 停不掉 `basalt serve`：`SIGTERM`、查端口、`SIGKILL`。

## 这张卡不是什么

不需要也无法“解锁”（Volta 无 GeForce 半速门）。GEMM fp16→fp32 中位数 **90.75 TF/s**（125 TF/s 的 73–78%）。BF16 被接受但**模拟为 9.78 TF/s**（慢于 FP32）。无 BF16/INT8 tensor，无 CUDA 13。Volta 仅安全支持至 ~2028。

## 许可证

文本、脚本、配置、结果：MIT。模型权重/packs/NVIDIA 组件保留各自许可。

## 翻译

[Español](../es/README.md) · [Português](../pt/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [简体中文](README.md) · [हिन्दी](../hi/README.md) · [العربية](../ar/README.md) · [Русский](../ru/README.md)。英文为规范；数字一致。

## 贡献

遵循 [`RULES.md`](../../RULES.md) + [`TEMPLATE.md`](../../TEMPLATE.md)：先保存 raw，不编造数字，写 `not measured`，每个失败要有*识别方法*和*替代做法*，append-only，在 `feed.jsonl` 加一行。仅 32 GB 卡 — 16 GB 测试去 [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb)。
