🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-18 23:35**

---

### 🔬 WeLA

端侧个人 Agent 的"可验证证据瓶颈"：证据做成可寻址台账。

🏷️ 标签: #Agent #RAG #AgenticRAG #Memory #OnDevice #Provenance
📊 亮点: 证据角色分类器统一驱动准入/激活/回收/找回 | WeLA-R 结果门控奖励：答案质量封顶、引用与检索质量分配信用 | WeTrace：238 个人世界、78.5 万条记录、3.8 万闭证据任务（66% 需多来源）| 有界上下文下 Macro Evidence F1 最高，六项指标平均相对 **+26.8%**
🔗 https://arxiv.org/abs/2612.28175

---

### 🔬 LifeArcBench

中文生活服务生态的个人 Agent 长周期委托基准。

🏷️ 标签: #Agent #Benchmark #RAG #Retrieval #Memory
📊 亮点: 600 段连续情节 / 825 天，历史 9.2K→**166.8K token**，12 模型 7200 轨迹，最好 **78.00%** | 换 BM25+dense 检索器 **+11.7~15.0pp** | 全部历史入上下文 → 56.7~75.0% | 直接给 **1-2 条源记录**：13.3~35.0% → **61.7~86.7%** | 第一瓶颈是**主动跨域查询规划**
🔗 https://arxiv.org/abs/2612.26010

---

### 🔬 Query-Aware Truncation

长上下文评测该报"证据召回率"，中间截断在扭曲结论。

🏷️ 标签: #RAG #LongContext #Retrieval #Evaluation #Agent
📊 亮点: 32K–262K 窗口、输入最长 **1.06M tokens**，AA-LCR/MRCR/LongBench-v2 | query-aware 选块**保持原文顺序**，每个窗口显著优于删中间 | MRCR 上与"直接围绕目标段构造 prompt"打平 → 短板是证据召回不是阅读 | 18 个模型-窗口组合中 **12 个** thinking 增益被中间截断掩盖（MRCR 64K：截断 ≤2 分 vs 配方 **+9/+15**）| 代码已开源
🔗 https://arxiv.org/abs/2612.27807

---

### 🔬 DISC

Agentic RAG 把"检索"和"推理"拆成两个策略。

🏷️ 标签: #Agent #RAG #AgenticRAG #RL #Retrieval
📊 亮点: AAAI-27 主会 | 检索策略 π_θr 只看检索历史，知识策略 π_θk 只看证据 | Stage 1 prefix-anchored **步级 DPO** 冷启动，Stage 2 PPO + 置信度增益塑形 | HotpotQA **42.8/55.8**、2Wiki 43.2/52.5、MuSiQue 25.3/34.9、Bamboogle 53.5/64.2，超 Search-R1/StepSearch/GiGPO | 置信度直接当 PRM 奖励 → EM **43.2 崩到 12.6**（只能当塑形信号）| critic 兼做知识状态估计器，拒答门控 F1 47.3→**61.7**
🔗 https://arxiv.org/abs/2612.20834

---

### 🔬 TwinEnv-Bench

换个宿主环境，Agent 从 99% 掉到 48%。

🏷️ 标签: #Agent #Benchmark #AgentEvaluation #SWE
📊 亮点: 93 任务 × 孪生沙盒，只改**一个**经验证的系统属性（31 机制 × 3 任务）| 9 模型 5,022 轨迹，基线 **99.0%** → 目标 **48.3%**，三-run 可靠性 33.6% | **98.8%** 目标失败在基线能过，零反向迁移 | interactive-exposed 37 个 vs deployment-latent 56 个（后者 46.0%）| 勘察 ≥2 条命令 **57.7%** vs 不勘察 **1.7%**；但 57.0% 是"看见约束写不对代码" | pre-flight 提示 +29.5pp 却 token **+62~149%**、强模型 **−11.7pp** → 结论是提示只算诊断，环境探索须内化进策略
🔗 https://arxiv.org/abs/2612.28863

---

### 🔬 Hermes Agent Self-Evolution

Agent 自动改写自己的 SKILL.md，但只认统计显著的改进。

🏷️ 标签: #Agent #AgentSelfOptimization #GEPA #DSPy #PromptEvolution
📊 亮点: Nous Research，GitHub Python 周榜 **6,000★ / 737 fork** | DSPy + GEPA 反射式进化搜索，**无需 GPU**，单次运行 **$2-10** | 只有增益为正 + 配对置换检验 **p<0.05** + 全护栏过才算 improved（退出码 0/1/3/4），`--apply` 只在 improved 时落盘 | 护栏：保留基线 **≥80%** 命令/参数/片段，改 Warning/Never 行直接失败 | 关键词代理涨幅记 `proxy_gain` 退出码 3，不算改进 | 公开负结果：加 4 个 demo 在 Opus 5.5 / Astra 6.3 上 JSON 匹配 **11→11** 零提升，账单反涨 46~73%
🔗 https://github.com/NousResearch/hermes-agent-self-evolution

## 2026-12-19 00:35 — Agent + RAG 专项

### 🔬 CLAREX
多智能体 + 图式经验记忆，把波斯语法律检索从 53.8% 拉到 66.6%。Recall@5 66.6%（+12.8pp），去掉双图重排崩到 30.8%；三条文复杂查询下经验记忆 Recall 44.7%→17.0%；律考准确率 33.0%→40.0%。
https://arxiv.org/abs/2612.25402
`#Agent #RAG #AgenticRAG #GraphRAG #MultiAgent`

### 🔬 MA-BPTT
可微单体世界模型复制成团队模型 + BPTT 信用分配。2000 个 G1 人形拼字覆盖率 93% vs MAPPO 1%；30v30 对向通行 4h 达 93% 而 MAPPO 8h 仍 0%；同模型内"求导→似然比估计"性能归零。
https://arxiv.org/abs/2612.29267
`#Agent #MultiAgent #RL #Robotics #WorldModel`

### 🔬 OpenAI Plugins
65 个官方 Codex 插件，MCP + Skills + Sub-agents + Hooks 统一打包。11,875 Stars，60+ SaaS 集成，三档能力面。
https://github.com/openai/plugins
`#Agent #MCP #Skills #ToolUse`
