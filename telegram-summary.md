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
