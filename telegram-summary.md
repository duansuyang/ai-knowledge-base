🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-18 22:35**

---

### 🔬 What Do Additional Agents Buy?

严格受控对比：优化过的单 Agent 在新底座上全面打平甚至反超多 Agent。

🏷️ 标签: #Agent #MultiAgent #AgentEvaluation #TestTimeCompute
📊 亮点: Sonnet 5 / Gemini 3.8 Flash 上 SAS 打平或胜过 MAS，便宜最多 3× | 优化器自由构建时 24 次搜索只有 1 次返回 MAS | MAS 增益随模型能力单调收缩 +15.8→+5.4→+1.6→−0.3 | SWE-bench Lite SAS 66.2% vs HyperAgent 60.0%，成本 $0.87 vs $1.29 | WideSearch Row F1 49.5 vs A-MapReduce 43.9，成本 1/3 | 实践建议：先优化 SAS，再考虑加 Agent
🔗 https://arxiv.org/abs/2612.28759

---

### 🔬 FOLIA

rollout-free 修复 Agentic RL 的早期轮次信用失效。

🏷️ 标签: #Agent #RL #AgenticRL #CreditAssignment
📊 亮点: 理论证明早期轮次信用被采样噪声主导，IGPO 首轮误差 0.49 vs 末轮 0.33 | 反事实局部影响 + 终局后见 + 置信门融合，零额外 rollout | 多跳 QA F1：3B GRPO 0.429→0.453、GiGPO 0.442→0.456 | WebShop 成功率 3B GiGPO 0.573→0.648、7B 0.701→0.721 | 开销仅 +3.5~5.2% 时间、+0.6GB 显存 | 基础方法 100 步平台期后 FOLIA 仍持续爬升
🔗 https://arxiv.org/abs/2612.28717

---

### 🔬 SciHelix

角色感知证据路由，给科学 Agent 补上跨学科工具缺失的输入。

🏷️ 标签: #RAG #AgenticRAG #Retrieval #Agent
📊 亮点: 5 基准 21,840 次配对运行，准确率 +0.88~3.63pp，43/50 组合提升 | 净 +392 个正确答案，511 次修复中 391 次涉及异质证据 | 保留率 ≥96.3%，59.3% 运行零额外 token | Sufficiency 头拦下 152 次无效尝试省 14.2% token | 用「输出↔输入」角色匹配找能补缺口的工具（GIS 算降雨面积） | 配对 solver 试验当自监督标签，代码已开源
🔗 https://arxiv.org/abs/2612.24405
