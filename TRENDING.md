# AI 前沿技术追踪报告 - 2026-12-19 00:35 (Agent + RAG 专项)

## 本次发现

### 🔬 CLAREX - 多智能体 + 图式经验记忆，把法律检索从 53.8% 拉到 66.6%

**项目概述**: 波斯语法律条文检索框架。四个协作组件：Legal Terminology Expansion Agent（口语→法术语汇）、Query Representation and Reformulation Agent（多视角查询改写）、Graph-Based Experiential Memory（从历史咨询自动聚合的"法条共现图"）、Dual Graph-based Re-ranking（文本图+结构图双路证据聚合）。

**核心亮点**:
- **Recall@5 66.6%**（最强基线 CBR-RAG 53.8%，+12.8pp），**MAP@5 48.6%**（+10.0pp），五项指标全第一
- **双图重排是命门**：去掉后 Recall@5 66.6% → **30.8%**，连训练有素的纯语义重排器 BGE-M3 都打不过
- **经验记忆随复杂度升值**：三条文查询下移除后 Recall@5 44.7% → **17.0%**；纯案例检索替代只提升 ≤1pp
- **下游收益**：律考准确率 33.0%（无检索）→ 36.8%（传统 RAG）→ **40.0%**
- **低资源语言**：单卡 A6000 + Gemma-3-27B-it + Jina-v3

**标签**: #Agent #RAG #AgenticRAG #GraphRAG #MultiAgent #Memory
**链接**: https://arxiv.org/abs/2612.25402

---

### 🔬 MA-BPTT - 可微的团队世界模型，用"想象"训练 2000 个机器人

**项目概述**: 多智能体 RL 的两个规模瓶颈——模拟成本与信用噪声——用一个可微解法同时解决：只学**一个**智能体的可微世界模型，复制 N 份组成团队模型，在想象的 rollout 上做 BPTT，每个智能体拿到的信用 = 团队回报对自己动作的梯度（不含队友探索噪声）。

**核心亮点**:
- **Formation（2000 个 G1 人形拼文字）**：覆盖率 **93%** vs MAPPO **1%**
- **Counterflow（30v30 通过 1.6m 开口，全身接触）**：4h 训练 **93%** 世界全员通过，中位 34.0s；MAPPO 训 8h 仍为 **0%**。**2h 想象 > 8h 模拟**
- **Football（13 名独立策略防守员）**：每回合失球 **2.68m** vs MAPPO **8.19m**，角色分工完全涌现
- **消融极干净**：同模型内把"求导"换成"似然比估计"→ 性能归零（吞吐反而更高 1.5×）；切断智能体间梯度 → 策略直接消失
- **零样本泛化**：30v30 策略直接跑 50v50，75s 内通过率 **84%**
- **涌现协议**：奖励里没有"车道/队列/轮次"，却长出双向单列通道与分块让行，开口吞吐 1.95 agent/s 超过所有手写规则

**标签**: #Agent #MultiAgent #RL #Robotics #Embodied #WorldModel
**链接**: https://arxiv.org/abs/2612.29267

---

### 🔬 OpenAI Plugins - 65 个官方 Codex 插件，MCP+Skills+Agents 打包成生态

**项目概述**: OpenAI 官方插件精选集。每个插件统一结构：`plugin.json`（清单/能力面）+ `skills/`（指令知识）+ `agents/`（子智能体）+ `.mcp.json`（工具来源）+ `hooks.json`（生命周期）+ `commands/` + `assets/`。65 个插件覆盖生产力（Linear/Notion/Slack）、创意（Figma/Canva/Remotion）、开发部署（Vercel/Netlify/Expo/Shopify）、安全（Codex Security/Daybreak Red Team）、研究（Zotero/Life Science Research）。

**核心亮点**:
- **11,875 Stars / 1,397 Forks**，日榜热门；60+ SaaS 集成
- **能力面三档**：Interactive / Read / Write，为插件市场提供权限分级抽象
- **同点四层抽象**：以 Figma 为例，MCP 拉设计 → Skill（12 个）教怎么做 → Sub-agent（4 个）担角色 → Review Agent 做还原度审查
- **鉴权前置**：policy.authentication = ON_INSTALL，安装即授权；双市场（默认市场 / API key 市场）
- **社区技能被收编**：superpowers 也进了官方市场

**标签**: #Agent #MCP #Skills #ToolUse #Ecosystem
**链接**: https://github.com/openai/plugins

---

## 上一轮 (2026-12-19 00:05)
