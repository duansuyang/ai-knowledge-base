# AI 前沿技术追踪报告 - 2026-12-18 17:44 (Agent + RAG 专项)

## 本次发现

### 🔬 Self-Induced Livelock - Agent harness 的"自诱导活锁"

**项目概述**: 把 LLM 换成脚本后，Agent 卡死的元凶浮出水面：上下文压缩挤掉刚读的文件 → 重读 → 再次触发压缩，无限循环且预算烧光。

**核心亮点**:
- 在 6 个真实 harness（pi / Hermes / OpenHands / opencode / Codex CLI / **OpenClaw**）复现活锁
- Hermes 一次跑掉 **1.32 亿** prompt token，pi 5198 万，Codex CLI 2926 万
- 事前注册预测命中 **60/62**；开发扫描 538 次运行匹配 526 次
- 所有护栏败在同一模式：检测到问题后重置计数，而循环里的下一次"成功回复"把计数清零
- Governor 监控器：48/48 活锁拦下、48/48 对照放行，token −86.8%~−99.8%
- 工业影响：20 个 harness 的 6011 份 issue 中 2452 份与循环相关，2025Q1→2026Q3 占比翻倍

**标签**: #Agent #AgentSelfOptimization #ContextCompaction #AgentHarness #Reliability #AISafety
**链接**: https://arxiv.org/abs/2612.29384

---

### 🔬 RAG 因果建模 - 用 SCM 做 RAG 配置反事实寻优

**项目概述**: 把 RAG 配置空间建成 regime-dependent 结构因果模型，用 315 次实验拟合响应函数，再反事实推演"该换哪个组件"。

**核心亮点**:
- 拟合质量 R²=0.9318 / RMSE=0.0078 / MAE=0.0062，abduction 步骤可精确重建观测结果
- **切块策略 100% 覆盖**、90.48% 配置为正效应，均值 +1.67pp —— 普适性最强
- **重排器选型均值增益仅 +0.11pp**（保留备选的平均效应≈0）—— 反直觉
- LLM 选型收益最大（+2.12pp）但只覆盖 52% 配置、std 2.48pp，极不稳定
- 明确警告：不存在全局最优组件配置，效果强依赖当前 regime

**标签**: #RAG #RAGSelfOptimization #CausalInference #Chunking #Reranking #AutoTuning
**链接**: https://arxiv.org/abs/2612.26285

---

### 🔬 Alambic - CPU 跑得动的开源生物医学重排器

**项目概述**: 把 4B 生物医学重排器蒸馏成 68M/120M/310M 三档纯 CPU 小模型，Apache-2.0 发布权重。

**核心亮点**:
- 120M 的 M 档 HAKARI **43.6**，反超 Qwen3-Reranker-0.6B（41.5）等 5–12 倍大的对手
- 68M 的 S 档 39.3 分，**高于所有 ≤568M 的开源重排器**
- 310M 的 L 档保留 4B 教师 93% 质量、参数少 13 倍，临床试验检索持平
- 合成对比查询 +0.025 nDCG@10，而多加 9.6 万条 QA 列表**增益不显著**
- 双教师集成增益可预测（R²=0.80–0.89）；**对学生模型，强教师单独 ≥ 任意组合，弱老师有害**
- 早退出让 M/L 比同档 Ettin 快 22%–39%

**标签**: #RAG #Reranking #Embedding #HuggingFace #BioMedical #Inference
**链接**: https://arxiv.org/abs/2612.26959

---

## 观察

本轮三个项目从三个角度指向同一件事：**系统的失败往往不在模型，而在组件之间的接口。**
活锁是 harness 的压缩策略与任务结构打架；RAG 因果论文说配置效应高度依赖 regime，"抄别人的配置"注定时灵时不灵；Alambic 说难负例的构造方式比堆数据重要得多。三者都指向"接口/上下文/数据构造"这个层面，而不是"换个更大的模型"。

另注：GitHub Trending 上 [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)（19.6k stars，自主红队 Agent，LangGraph + MCP + Neo4j）热度很高，因本轮额度已满未单独成篇，留待下一轮。
