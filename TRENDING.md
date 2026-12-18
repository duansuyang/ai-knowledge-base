# AI 前沿技术追踪报告 - 2026-12-19 00:05 (Agent + RAG 专项)

## 本次发现

### 🔬 DISC - 把「检索」和「推理」拆成两个策略（AAAI-27 主会）

**项目概述**: Agentic RAG 的「知识最优 ≠ 检索最优」命题。DISC 把子查询生成与基于证据的推理拆成两个独立策略（检索策略 π_θr 只看检索交互历史，知识策略 π_θk 只看累积证据），用 DPO 冷启动 + PPO 置信度塑形联合训练，在 HotpotQA / 2Wiki / MuSiQue / Bamboogle 四个多跳 QA 基准上全面超过 Search-R1 / StepSearch / GiGPO。

**核心亮点**:
- **双策略解耦**：终止决策与拒答交给知识策略，子查询多样性交给检索策略；仅靠提示就能在 HotpotQA 拿 33.6 EM，顶上不少训练型基线
- **两阶段训练**：Stage 1 用 **prefix-anchored DPO**（同前缀分叉构造步级偏好对）解决冷启动；Stage 2 用 PPO + **置信度增益塑形**
- **置信度只能当塑形信号**：直接当 PRM 奖励 → 2Wiki EM 从 43.2 崩到 **12.6**
- **主结果**：HotpotQA **42.8/55.8**、2Wiki **43.2/52.5**、MuSiQue **25.3/34.9**、Bamboogle **53.5/64.2**
- **副产品**：知识策略 critic 当知识状态估计器做拒答门控，F1 47.3→**61.7**，拒答率 44.4%→30.3%
- **消融**：拆开优于统一（+4~5 EM）；步级 DPO 38.1 vs 轨迹级 31.3 EM

**标签**: #Agent #RAG #AgenticRAG #RL #Retrieval #Reasoning
**链接**: https://arxiv.org/abs/2612.20834

---

### 🔬 TwinEnv-Bench - 打破「温室沙盒」的 Agent 环境错配

**项目概述**: 93 个真实软件/数据工程任务各配一对「只差一个经验证系统属性」的 Linux 沙盒（31 种机制 × 3 任务），9 个前沿模型、5,022 条配对轨迹。核心概念是 **Greenhouse Illusion（温室幻觉）**：训练与评测都在同质容器里做，把环境脆弱性完全藏了起来。

**核心亮点**:
- **崩塌幅度**：基线容器 Base Pass@1 **99.0%** → 只换一个属性 Target Pass@1 **48.3%**，严格三-run 可靠性 33.6%
- **归因干净**：目标失败中 **98.8%** 发生在同一模型基线能过的任务上，**零反向迁移**
- **暴露 vs 潜伏**：37 个 interactive-exposed（错误立刻抛）vs 56 个 deployment-latent（只在生产上下文炸），后者平均通过率仅 46.0%
- **主动探查**：执行 ≥2 条勘察命令 57.7% vs 完全不勘察 **1.7%**；但已探查失败中 **57.0%** 是「看见约束却写不出边界安全代码」
- **提示是诊断不是解法**：pre-flight 提示 +29.5pp，但 token **+62%~149%**、强模型 exposed shift **−11.7pp**、外部 harness 下失效
- **建议**：把环境探索内化进策略（OS-level domain randomization），别外包给系统提示

**标签**: #Agent #Benchmark #AgentEvaluation #SWE
**链接**: https://arxiv.org/abs/2612.28863

---

### 🔬 Hermes Agent Self-Evolution - GEPA 自动改写 Agent 的 SKILL.md

**项目概述**: Nous Research 開源项目（本周 GitHub Python 周榜，**6,000 stars / 737 forks**）。用 DSPy + GEPA 反射式进化搜索自动优化 Hermes Agent 的技能文件、工具描述与系统提示，**无需 GPU**，单次优化运行约 **$2–10**。

**核心亮点**:
- **反思式搜索**：GEPA 读执行轨迹理解「为什么失败」而非只看到「失败了」，再提出针对性改动
- **只认统计显著的改进**：增益为正 + 配对置换检验 **p < 0.05** + 全护栏通过才算 improved，退出码 0/1/3/4 语义明确；`--apply` 只在 improved 时覆盖源文件
- **内容留存护栏**：必须保留基线 ≥80% 的命令/参数/路径/片段；改 Warning/Caution/Never 行直接失败
- **拒绝代理指标刷分**：启发式关键词涨幅记 `proxy_gain` 并以退出码 3 结束，不算改进
- **公开负结果**：加 4 个 demo 在 Opus 5.5 与 GPT-6.3 Astra 上 JSON 匹配 **11→11** 零提升，账单反涨 46%~73%；紧凑字符串指标奖励序列化而非行为
- **路线图**：Phase 1 技能文件 ✅ → 工具描述 / 系统提示 / 工具代码（Darwinian Evolver）→ 持续改进闭环

**标签**: #Agent #AgentSelfOptimization #GEPA #DSPy #PromptEvolution
**链接**: https://github.com/NousResearch/hermes-agent-self-evolution
