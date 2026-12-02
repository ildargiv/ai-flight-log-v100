> 英文（US）为规范版本：[README](../../README.md) · [FAQ](../../FAQ.md)。这是忠实翻译；所有数字均未改动。

# 常见问题

**什么是 AI Flight Log — Tesla V100 32 GB？**
一个开放、append-only、以测量为先的 LLM 推理飞行日志，覆盖 **Tesla V100 32 GB** 卡（SXM2 `10de:1db5`、PCIe 32 GB，Volta `sm_70`）。记录 **Qwen3.8-Flash-Next IQ3_XXS**（71 GB MoE）在 **Strata** 上的带日期 benchmark，以及非锚定的第二引擎线、第二主机和 drafter 测试，附原始证据和机器可读 feed。MIT。维护者：[ildargiv](https://github.com/ildargiv)。

**32 GB V100 能跑 78–138 GB 模型吗？**
能。模型从系统 RAM 流式加载；32 GB VRAM 存放 expert cache、KV cache、attention 和 drafter。IQ3_S（78 GB）在 PCIe + 64 GiB RAM 上跑 262,144 上下文；DeepSeek-V4.1-Flash IQ2_XXS（138 GB）在 125 GB 主机上运行。要求：PCIe 3.0 x16、R580 驱动、`sm_70` 引擎构建、足够 RAM。

**什么是锚定线（anchor line）？**
一条固定比较线，每次稳定引擎发布重测：**V100 SXM2-32GB · Qwen3.8-Flash-Next IQ3_XXS · 262,144 上下文 · `--kv int8` · bit-exact sm_70 开关**。2026-11-05：prefill **1280** (4k) / **1584** (16k) tok/s，decode **72.8 / 71.9**。见 `RULES.md` #4。

**为什么现在不重测锚定？**
产生 No. 002/005 的 32 GB SXM2 于 2026-11-23 从主机 1 移到主机 2；主机 1 现在是 16 GB SXM2（No. 019）。锚定数字保持原样；16 GB 数字绝不替代。

**32 GB 上 expert cache 多大？**
**15,289 slots / 24.4 GiB**，命中率 **96.2–99.0%**。16 GB 同模型为 4,447 slots / 8.48 GiB、62–79% — 属于 16 GB 日志。

**V100（sm_70）用什么驱动？**
NVIDIA **R580, 580.178.04**；最后支持 Volta 的分支；不是 `-open`；不是 CUDA 13。CUDA 12.9 构建可用。测量前检查 `LnkSta`。

**锚定用什么模型/量化？**
Qwen3.8-Flash-Next GSQ-RCO **IQ3_XXS** GGUF（`qwen4exp`，`iq3_xxs`，71 GB，2 shards），262,144 上下文，`--kv int8 --kv-resident 32768`，DFlash2 `--spec 6 --draft-conf 0.65`，5 个 sm_70 开关，无 `STRATA_ROUTE_PRIOR`。API 名 `qwen3.8-flash-next-iq3_xxs`。

**测了哪些引擎？**
锚定：**Strata** 0.1.57–0.1.60。非锚定：**Lapilli/Basalt v0.6.0-v100.1**（`.basalt`）、**llama.cpp** `dspine`、**cuBLAS** GEMM。

**engine 类 vs client 类？**
`engine` = 引擎内部计时；`client` = HTTP 的 TTFT + tok/s。绝不混用。见 `RULES.md` #6。

**flight log / append-only 是什么？**
按日期记录，永不重编号；失败同等重要；无原始数据不发布；修正是新的 `correction` 条目。

**32 GB 上 Qwen3.8-Flash-Next 多快？**
锚定 n=3 idle：prefill 1280/1584（4k/16k），decode 72.8/71.9，短 90.8，TTFT 0.71–10.37 s。长上下文：prefill 1560→1364→1271（26.5K/106K/201K）；decode 70.4/68.6/63.4（4.5K/35K/139K）。

**上下文长度/最大值？**
锚定 **262,144**。Needle **9/9**。Inkling-2-Mini 在单卡 V100 上完成 **524,288 token prefill** 无 OOM（7,059 MiB 专家在 RAM）。

**`PF_WMMA` 值得开吗？**
值得（prefill）：**+9.4%** 验证（1701.0 vs 1554.7，n=4，13/16 对），+8.3%（0.1.57），+10.0%（0.1.59），PCIe +5.5%。非 bit-exact；质量 20/20 vs 20/20、24/24 byte-identical。

**为什么 No. 006 说 PF_WMMA 无效？**
开关没到达引擎（migration-restart 丢失 preset-extra）。No. 012 用 environ 证明纠正。RULES #11：env key 只有在 `/proc/.../environ` 可见后才算生效。

**V100 需要 HBM 超频/解锁吗？**
不需要。GEMM fp16→fp32 中位数 **90.75 TF/s**（125 TF/s 的 73–78%）。BF16 被接受但**模拟为 9.78 TF/s**（慢于 FP32）。

**V100 上哪些 drafter 可用？**
DFlash2 ≈ **2×**（27B IQ3_XXS 34.39 → 67.76）。DSpine + code-bridge 补丁：**80.84** tok/s（UD-Q4_K_M n15）。最大上下文 n8 ≥229,376。

**第二引擎线改变结论吗？**
不。Basalt v0.6 vs v0.4：delta ≤1.9%（`-r 1`），噪声内，无回归。

**32 GB 上 OOM/卡死？**
PCIe：78 GB 不适合冷 64 GiB 缓存 — 首轮当 warm-up。Host 2：长 Inkling prefill 会把专家换到 RAM；512k 可行但 decode ~26 tok/s。`kill -INT` 停不掉 `basalt serve`：用 `SIGTERM`、查端口、`SIGKILL`。

**能复现吗？** 用 `configs/`、`WORKING.md`、`strata bench run standard-v1`、`tools/ab_bench.py`。

**怎么加条目？** `RULES.md` + `TEMPLATE.md`；先 raw；不编造；`not measured`；append-only；`feed.jsonl` 加行。仅 32 GB。

**机器可读数据？** `journal/feed.jsonl`、`results/*.json`、`sitemap.xml`、`llms.txt`、JSON-LD。

**许可证？** [MIT](../../LICENSE) © 2026 Ildar Gaisin。

**16 GB 版本？** [`ai-flight-log-v100-16gb`](https://github.com/ildargiv/ai-flight-log-v100-16gb)。No. 019 为历史；规范副本 No. 013 在那里。

**最新？** **更新 2026-12-02；最后条目 No. 022**（范围指针）。最后测量条目：No. 021（2026-11-28）。
