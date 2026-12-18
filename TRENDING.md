# AI 前沿技术追踪报告 - 2026-12-18 22:35 (Agent + RAG 专项)

## 本次发现

### 🔬 What Do Additional Agents Buy? - 单 Agent 也能打赢多 Agent

**项目概述**: 剑桥大学 + Google Cloud AI Research 做了严格受控的对照实验：给单 Agent（SAS）和多 Agent（MAS）同样的优化预算、同一初始 Agent、同一评测 split，结果新底座上 SAS 全面打平甚至反超 MAS。

**核心亮点**:
- **Sonnet 5 / Gemini 3.8 Flash 上 SAS 在所有基准打平或胜过 MAS**，最多便宜 **3×**、中位延迟低最多 3×
- **优化器自己会选 SAS**：允许自由构建时它探索 MAS 候选，但 24 次搜索只有 1 次最终返回 MAS（BBEH），BrowseComp-Plus 上 28 次只有 1 次
- **MAS 增益随模型能力单调收缩**：4× MAS vs 单 Agent → Qwen3-235B **+15.8** → Sonnet 4.6 +5.4 → Sonnet 5 +1.6 → Gemini 3.8 Flash **−0.3**
- **反超已发表 SOTA MAS**：SWE-bench Lite SAS **66.2%** vs HyperAgent 60.0%（成本 $0.87 vs $1.29）；WideSearch Row F1 49.5 vs A-MapReduce 43.9，成本 1/3
- **单上下文检验**：把 MAS 角色串行塞进一个上下文，除 BrowseComp-Plus 外打平或超过原 MAS；对齐计算预算后差距也消失
- **并行仍是真收益**：MAS p90 延迟为 SAS 的 0.68–0.88×

**标签**: #Agent #MultiAgent #AgentEvaluation #TestTimeCompute #CostEfficiency
**链接**: https://arxiv.org/abs/2612.28759

---

### 🔬 FOLIA - Agentic RL 的早期轮次信用失效修复

**项目概述**: 达特茅斯学院 + Amazon 提出 FOLIA，用「反事实局部影响 + 终局后见」两路信号融合做 rollout-free 的轮次信用重分配，解决长程 Agentic RL 里早期关键动作拿不到学习信号的问题。

**核心亮点**:
- **理论刻画 early-turn credit failure**：MC 估计早期误差被采样噪声主导，可靠估计所需 rollout 随 horizon 指数增长；IGPO 首轮误差 0.49 vs 末轮 0.33
- **零额外 rollout**：只从已采样轨迹榨信息——反事实消融环境响应测下一步偏移，终局后见定方向，置信门融合后重分配 advantage
- **多跳 QA 平均 F1 一致提升**：3B 上 GRPO 0.429→0.453、IGPO 0.435→0.457、GiGPO 0.442→0.456；7B 上 GiGPO 0.518→0.527
- **WebShop 成功率大幅提升**：3B GiGPO 0.573→**0.648**，7B GiGPO 0.701→**0.721**
- **开销极低**：每步训练时间仅 +3.5%~5.2%，峰值显存 +0.3~0.6 GB
- **训练动力学发现**：基础方法约 100 步进入平台期后不再提升，FOLIA 在平台期之后仍持续爬升

**标签**: #Agent #RL #AgenticRL #CreditAssignment #LongHorizon
**链接**: https://arxiv.org/abs/2612.28717

---

### 🔬 SciHelix - 角色感知的证据路由

**项目概述**: 浙江科技大学 + Pryos 智能科技提出 SciHelix，用「资源A的输出 ↔ 资源B的输入」的角色匹配，找出能补上科学 Agent 计划缺口的跨学科工具（如 GIS 算降雨面积）。

**核心亮点**:
- **5 个基准、21,840 次配对运行**，准确率提升 **+0.88~3.63 pp**；50 个 selector×基准组合中 **43 个**提升
- **净收益 +392 个正确答案**（511 次修复 − 119 次退化），511 次修复中 **391 次**涉及异质证据
- **保留率 ≥96.3%**，**59.3% 的运行不多花一个 token**（总 token 上升 46.4%）
- **"该不该加"比"加哪个"更省**：Sufficiency 头拦下 481 次潜在尝试中的 152 次，省 14.2% token 仍保留 21/25 的修复；Always Try 反而多花 11.0% token
- **结构映射理论表示资源角色**：ρ(k) = (x_k, I_k, O_k, h_k)，输入/输出角色 + 来源/领域/知识类型标签
- **自监督信号**：同一 solver 的配对试验当标签，无需人工标注；扩展失败可回退原答案
- MedCalc 上把字符上限恢复到原始 4,200，仍 +2.96 pp

**标签**: #RAG #AgenticRAG #Retrieval #Agent #ToolUse
**链接**: https://arxiv.org/abs/2612.24405

---
