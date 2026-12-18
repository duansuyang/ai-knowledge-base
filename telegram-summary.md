🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-19 01:05**

---

### 🔬 LazySweep

Agent 删上下文这件事，被重构成"租金 vs 价格"的在线决策。

🏷️ 标签: #Agent #Inference #PrefixCache #ContextEngineering
📊 亮点: 首次算出事后最优调度，LazySweep 逼近 **6.8%** 以内（固定规则最坏 13.5%）| 12.5× 折扣下输入省 **42–66%** | 7,215 会话轨迹 + **5 组预注册** SWE-bench 在线实验 | eager masking 慢 32%、TTFT 3.66×
🔗 https://arxiv.org/abs/2612.28038

---

### 🔬 Cirrus-Search-35B

自造题 + 异步 RL，35B 搜索 Agent 站上 SOTA。

🏷️ 标签: #Agent #RAG #AgenticRAG #RL #SelfImprovement
📊 亮点: BrowseComp-Plus 固定语料 **95.5%**（榜一）| live BrowseComp **85.6%**、HLE 55.4%、DeepSearchQA 88.0% | 6.45 亿文档本地搜索环境，训练零 live API 费 | 曲线 17.5→46.8→**69.6**→**73.1** | 私有 checklist + outcome gating 防刷辅助分
🔗 https://arxiv.org/abs/2612.28290

---

### 🔬 DeepSeek Harness

DeepSeek 官方开源的 everything-is-a-plugin Agent 运行时。

🏷️ 标签: #Agent #Plugin #MCP #ToolUse #Harness
📊 亮点: **29.7k 星** / 37.4k fork / 4 个月 | **61 个包**、40+ 模型可见工具 | **无特权内核**，agent loop 本身可替换 | 工具 schema 白名单投影，内部字段绝不泄漏给模型 | 事件溯源会话日志为唯一真相源 | 官方自陈未经安全审计
🔗 https://github.com/deepseek-ai/deepseek-harness
