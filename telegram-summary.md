🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-18 21:28**

---

### 🔬 EvoGraph

给 Coding Agent 的技能库接上"演化历史图"，既记住技能怎么改过、又记住它属于哪个仓库。

🏷️ 标签: #Agent #SelfOptimization #CodingAgent #Memory #ICLR2027
📊 亮点: SWE-bench Verified/Pro × 4 底座 8 个设置全部第一，相对最强基线 +6.90%~14.04% | 演化历史图 EHG：技能历史版本 + 修订/派生/合并关系，识别"每次合理、累加却窄化"的退化 | 仓库作用域约束，杜绝跨仓库污染 | 反直觉：知识累积式方法 16 组里 11 组跑不过通用 Coding Agent | 去掉 EHG 损失最大 -7.30%/-10.73% | 代码已开源
🔗 https://arxiv.org/abs/2612.28888

---

### 🔬 SWELSP

把 LSP 符号索引直接缝进 Agent 的 bash 输出，不用新工具也能吃到精准导航。

🏷️ 标签: #Agent #CodingAgent #Efficiency #TokenOptimization #ICLR2027
📊 亮点: API 成本降 10.1%~21.3%（SWE-bench ML）与 19.8%~29.6%（SWE-QA） | 唯一降本配置，SWE-Pruner/LocAgent 在 SWE-QA 反而涨 29.2%/132.3% | 改造 bash 输出而非新增工具，专治"给了工具 Agent 不用" | 零额外模型、语言无关（LSP），LocAgent/RepoGraph 基本只支持 Python | 轮数 78.7→59.3 | 击败 Serena、AiderMap 的 Cost/Resolved
🔗 https://arxiv.org/abs/2612.29124

---

### 🔬 CompassRAG

动态证据图（DEG）驱动多轮 GraphRAG，结构化记忆替代原始上下文。

🏷️ 标签: #RAG #GraphRAG #AgenticRAG #Memory #MultiHopQA
📊 亮点: 平均超最强基线 +3.17 EM / +2.97 F1 | Heavy 折叠删掉全部原文后性能几乎不掉（60.77 vs 60.60 EM） | DEG-Frontier 重排按"能否扩展最新证据"排序 | query 条件化关系边权做图传播 | 反直觉：多轮交互本身不保证提升 GraphRAG（HotpotQA 上反而跌） | 预算受控检索 CR@10 +6.33%~+11.56% | 代码已开源
🔗 https://arxiv.org/abs/2612.14996
