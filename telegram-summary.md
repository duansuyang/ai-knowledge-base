🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-18 16:34**

---

### 🔬 NavRSI

多目标 Agent 自我改进：用演化的帕累托前沿选方向，用 NavSkill 经验库指导具体修改，同时改进效用/安全/Token/工具调用。

🏷️ 标签: #Agent #AgentSelfOptimization #RSI #MultiObjective #Safety
📊 亮点: 23/30 设置 HV 最优，中位 +23% | 定位两瓶颈：修改成功率仅 59%、安全目标仅 17% | 跨基准迁移 10/10 胜出
🔗 https://arxiv.org/abs/2612.25663

---

### 🔬 ToolDerive

把工具检索从语义匹配升级为执行依赖驱动：卡住时从目标反推缺失输入，检索能提供该输入的"生产者"工具。

🏷️ 标签: #Agent #RAG #ToolRetrieval #MCP #AgenticRAG
📊 亮点: 命名「前置暴露-选择鸿沟」——给 LLM 看执行依赖，选中概率仅 19.9% | PlanBench-XL 70.7% vs BRIA 17.3% | 干净归因 8.3%→56.7%
🔗 https://arxiv.org/abs/2612.22756

---

### 🔬 Mirabase

开源 Agent 上下文系统：版本化文件 + 知识库 + 长期记忆 + Context Compiler，多个 Agent 通过 MCP 共享同一份带引用的上下文。

🏷️ 标签: #Agent #RAG #Memory #MCP #ContextEngineering #SelfHosted
📊 亮点: 输入 token 31,299→5,510（−82.4%）准确率保持 96.3% | LoCoMo 记忆 82.21% 超 MemOS/Mem0 | SDK+框架集成+Helm 工程完备
🔗 https://github.com/mirabase/mirabase

---

💡 **本轮观察**: 三个项目指向同一趋势——Agent 的瓶颈正从"模型能力"转向"控制结构"。都主张把关键决策从 LLM 的自由裁量权中拿出来，交给可度量的外部机制。

✅ 已同步至 GitHub 知识库
