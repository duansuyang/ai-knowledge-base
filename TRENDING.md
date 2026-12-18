# AI 前沿技术追踪报告 - 2026-12-18 20:18 (Agent + RAG 专项)

## 本次发现

### 🔬 daVinci-Searcher - 2000 条轨迹撬动深度研究型 Agent

**项目概述**: GAIR-NLP 提出 daVinci-Searcher：仅用 2000 条精选轨迹做纯 SFT（无 RL），把 Qwen3.5-35B-A3B 底座训成有竞争力的深度研究 Agent。

**核心亮点**:
- **BrowseComp 66.4% / BrowseComp-zh 60.8%，六项研究基准宏平均 62.8%**，超过同底座用规模大得多的 S1-DR、Red-Searcher 数据集微调的结果
- Wikidata 合成管线：构造**可验证的多实体问题**，用**实体混淆 + 跨实体约束**控制难度，迫使模型持续搜索
- **loop-aware 轨迹过滤**：发现教师轨迹存在"原地打转"（反复重访同一假设），用**单轮推理长度上限**作代理指标筛除 —— **不需要教师答案正确也能提升性能**
- **数据规模甜点在 2000 条**：4B/35B 两个尺度上继续放量均无一致增益 → 瓶颈是轨迹行为质量而非数据量
- 全套开源：代码（Apache-2.0）+ 权重（LibraTree/davinciSearcher-35B）+ 轨迹数据集（2K），SGLang + SandboxFusion + Serper + BrowseComp-Plus 一条龙可端到端复现

**标签**: #Agent #RAG #DeepResearch #Search #SFT
**链接**: https://arxiv.org/abs/2612.29038

---

### 🔬 Prefix-Cache Thrashing - 多轮 Agent 服务下的 KV 缓存崩溃真相

**项目概述**: Iowa State 的系统论文揭示：多轮 Agent 每回合重发增长前缀，突发流量超过 KV 池工作集预算时会形成自我维持的"前缀缓存抖动"，把会话延迟放大 20-35 倍。

**核心亮点**:
- 1 分钟 200 会话突发即触发：**30/30 次 7B/8B 运行、8/8 次 48GB A40 出现持续抖动**；摊平到 10/30 分钟仍崩塌；4 卡 TP4 32B 8/8 丢失命中
- 代价：会话中位延迟 **×20.8–35.4**，未缓存 prefill token **×9.5–25.9**
- **理论结论：稳定性阈值 = all-miss 容量，与 hit 成本无关**；低于阈值 follow-up 命中，高于阈值命中归零、队列线性增长
- 精确标定 SGLang 恢复边界 = **1.0055× all-miss 速率**（CI [0.9709, 1.0371]），与深队列测得 1.019 吻合
- 三种准入控制：**池大小非暂停上限 n\***（任意负载率消除崩溃）、中途过载暂停上限（跨 A100/A40/TP4 全部恢复命中）、按时限 goodput 更高的丢弃/停放
- 4 副本集群：负载感知逃逸路由把 400 会话**级联放大到全部 4 副本**（延迟 ×13.7），改为每副本 n\* 门控则集群级保命中
- 附离散事件模拟器（对齐 SGLang/vLLM LRU 叶子驱逐）、负载生成器、准入控制器与图表复现脚本

**标签**: #Agent #Inference #KVCache #Serving
**链接**: https://arxiv.org/abs/2612.29390

---

### 🔬 Headroom - Agent 上下文压缩层（工具输出 / 日志 / RAG chunk）

**项目概述**: ⭐82k Star、Trendshift 当日第一的开源项目：在 Agent 读到的一切内容进入 LLM 之前做压缩，实测四个真实 MCP 场景省 21%–57% 输入 token。

**核心亮点**:
- **SRE 故障排查 -57%、代码库探索 -42%、GitHub issue 分诊 -30%、代码搜索（100 条结果）-21%**；重复 JSON 数组/日志行场景 >90%；散文几乎无收益
- 压缩开销 **p50 0.21ms**（10K token JSON）、1.4ms（100K token），**全本机运行，数据不出机器**
- 四段流水线：**CacheAligner**（标记会破坏 KV 前缀缓存的易变内容，且**从不改写 prompt**）→ **ContentRouter**（按类型分派）→ **SmartCrusher / CodeCompressor(AST) / Kompress-v2-base(HF)** → **CCR 可逆存储**
- 接入成本极低：Python/TS 库、`headroom proxy` 零改动代理、**`headroom wrap` 一键包装 20+ 种 Agent（含 Claude Code/Codex/Cursor/OpenClaw）**、MCP server 暴露 compress/retrieve/stats
- 准确率诚实：**19%–32% 压缩下 SQuAD v2 与 BFCL 均 97%，GSM8K 零变化**；项目方主动声明 N=100 时 TruthfulQA 的 +0.03 落在置信区间内、输出侧节省为带 CI 的估计值
- 额外能力：跨 Agent 共享去重记忆库、`headroom learn` 从历史会话**推断**用户啰嗦容忍度、输出 token 削减

**标签**: #Agent #RAG #MCP #ContextEngineering #TokenOptimization
**链接**: https://github.com/headroomlabs-ai/headroom

---

## 本轮观察

1. **Agent 后训练的主战场在"轨迹质量"而不是"数据规模"**：daVinci-Searcher 用 2000 条干净轨迹超过大规模数据集，另一侧 Cirrus-Search（arXiv 2612.28290）则用策略引导的合成 + 异步 RL 把 BrowseComp 推到 85.6%，两条路线指向同一个判断——数据来源的"可验证性"比数量重要。
2. **Agent 基础设施开始被当作稳定性系统研究**：prefix-cache 抖动的证明性工作说明，多轮 Agent 的服务形态已经和传统请求-响应 LLM 完全不同，容量模型必须重写。
3. **上下文压缩正在成为独立品类**：Headroom ⭐82k 说明市场痛点真实存在——RAG chunk 与工具输出的冗余比想象中大得多。
