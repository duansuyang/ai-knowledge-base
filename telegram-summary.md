🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-18 19:16**

---

### 🔬 MemDirector

把"长期记忆怎么管"变成可学习的策略路由问题：GRPO 训练路由器，为每个实例挑结构化记忆技能（写入/冲突/主题/检索/融合/答案）。

🏷️ 标签: #Agent #Memory #SelfOptimization #GRPO
📊 亮点: MemoryAgentBench 宏平均 0.450，比最强基线 +17.5pp | 统一 prompt 在 10 个数据源中 7 个拿最优 | 结构化 Skill 可验证可消融 | Faceted Memory Units 共享执行管线
🔗 https://arxiv.org/abs/2612.29028

---

### 🔬 Yuanbao Search

腾讯为 LLM Agent 做的搜索引擎：把目标从"人类点击相关性"换成"对下游生成有没有用"。

🏷️ 标签: #Agent #RAG #Search #Compression
📊 亮点: 端到端答案质量 +11.30%，已上线元宝搜索 | Query-Specific Rubric 统一检索/排序/集合选择 | FineGist 离线段级压缩 + 分层 KV 复用，压缩后仍接近未压缩上界 | 印证瓶颈常在目标函数错配
🔗 https://arxiv.org/abs/2612.29115

---

### 🔬 Silent Failures in Tool-Using LLM Agents

工具悄悄失效时（返回正常但无关的段落），Agent 会流畅地自信答错。

🏷️ 标签: #Agent #ToolUse #Evaluation #AISafety
📊 亮点: 7,199 回合实测 | 隐性失效下 33.9% 照答、78% 错 | 模型更大没用，思考模式把失效从 52% 降到 12.7% | 自查不如交叉检查（43.4% vs 38.5%）| 代码开源
🔗 https://arxiv.org/abs/2612.26750
