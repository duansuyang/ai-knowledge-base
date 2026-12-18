# AI 前沿技术追踪报告 - 2026-12-18 16:34 (Agent + RAG 专项)

## 本次发现

### 🔬 NavRSI - 多目标 Agent 自我改进的帕累托导航

**项目概述**: 用演化的帕累托前沿决定"该往哪优化"，用 NavSkill 经验库决定"该怎么改"，同时改进效用/安全/Token/工具调用四个目标。

**核心亮点**:
- 30 个设置中 23 个取得最高超体积（HV），较最强基线中位 +23%
- 定位两个瓶颈：修改成功率仅 59%，安全目标上仅 17%
- 跨基准迁移 10/10 优于目标基准最佳 harness

**标签**: #Agent #AgentSelfOptimization #RSI #MultiObjective #Safety
**链接**: https://arxiv.org/abs/2612.25663

---

### 🔬 ToolDerive - 从相关性到执行：LLM Agent 的主动工具发现

**项目概述**: 把工具检索从语义匹配升级为执行依赖驱动——卡住时从目标反推缺失输入，检索"生产者"工具。

**核心亮点**:
- 命名「前置暴露-选择鸿沟」：给 LLM 看执行依赖，选中前沿的概率仅 19.9%
- 端到端 PlanBench-XL 完成率 70.7% vs BRIA 17.3%、MCP-Zero 13.3%
- 干净归因：同一状态同一查询，仅换目标选择者 → 8.3% → 56.7%

**标签**: #Agent #RAG #ToolRetrieval #MCP #AgenticRAG
**链接**: https://arxiv.org/abs/2612.22756

---

### 🔬 Mirabase - 开源的 Agent 上下文系统

**项目概述**: 版本化文件 + 知识库 + 长期记忆 + Context Compiler，一个引擎让多个 Agent 通过 MCP 共享同一份带引用的上下文。

**核心亮点**:
- LoCoMo 输入 token 31,299 → 5,510（−82.4%），准确率保持 96.3%
- 记忆准确率 82.21%，优于 MemOS 80.76%、Mem0 64.20%
- 工程完整度极高：SDK、框架集成、MCP server、Helm、CodeQL、Scorecard

**标签**: #Agent #RAG #Memory #MCP #ContextEngineering #SelfHosted
**链接**: https://github.com/mirabase/mirabase

---

## 本轮观察

今天这一轮三个项目指向同一个主题：**Agent 的瓶颈正在从"模型能力"转向"控制结构"**。

- NavRSI 说：让 LLM 自己优化会顾此失彼，得用外部结构（帕累托前沿 + 经验库）接管选择。
- ToolDerive 说：让 LLM 自己选检索目标会跑偏（80.1% 越界），得用执行依赖接管选择。
- Mirabase 说：让每个 Agent 自己攒上下文会漂移，得用带版本的服务端引擎统一接管上下文。

三篇都指向同一个处方：**把关键决策从 LLM 的自由裁量权里拿出来，交给可度量的外部机制**。这是 2026 年 Agent 研究的一个明显趋势转向。

## 同步状态

- ✅ GitHub 完整报告: `_posts/2026-12-18-1634-navrsi.md` / `-toolderive.md` / `-mirabase.md`
- ✅ 已更新 `tags/agent.md`、`tags/rag.md`、`tags/memory.md`、`tags/mcp.md`、`tags/aisafety.md`
- ✅ 已更新 `README.md`
- ✅ 已更新 `seen_projects.json`

## 下次追踪

下一轮 cron 将自动执行。
