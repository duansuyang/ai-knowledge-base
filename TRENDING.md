# AI 前沿技术追踪报告 - 2026-12-18 19:16 (Agent + RAG 专项)

## 本次发现

### 🔬 MemDirector - 把"记忆管理策略"变成可学习、可路由的东西

**项目概述**: 阿里通义团队提出 MemDirector：把长期记忆管理形式化为"实例条件化的策略特化"，用 GRPO 训练一个小路由器为每个实例挑选结构化记忆技能。

**核心亮点**:
- 结构化 Skill 六段式：写入偏好 / 冲突策略 / 主题策略 / 检索模式 / 融合策略 / 答案策略，每段直接派发到共享执行管线对应阶段
- **统一且与数据源无关的 prompt**，在 MemoryAgentBench 120 题、10 个数据源上 **7/10 拿最优**
- 宏平均分 **0.450，比最强复现的系统级基线高 17.5 个百分点**
- 底座是 Faceted Memory Units + 持久 main/secondary topic 链接，让不同策略跑在同一共同基质上
- 最优 skill 无标注 → teacher 效用排序示范冷启动 → GRPO 以端到端 QA 效用 + 格式合规为奖励优化

**标签**: #Agent #Memory #SelfOptimization #GRPO
**链接**: https://arxiv.org/abs/2612.29028

---

### 🔬 Yuanbao Search - 腾讯为 LLM Agent 做的搜索引擎

**项目概述**: 把搜索目标从"人类点击相关性"重定义为"对下游 LLM 生成有没有用"，用一条 Query-Specific Rubric 统一检索、排序与文档集合选择。

**核心亮点**:
- **端到端答案质量提升 11.30%**（对比线上生产基线），已部署于元宝搜索
- 四段式：Labeler（单文档效用）→ 固定评估器 + selection teacher（离线集合选择）→ Gist Selector（在线蒸馏选择）
- FineGist：离线把长文档压成段级 Gist 记忆，多任务预训练后冻结、跨查询复用，配合分层 KV 复用降低文档侧存储
- 两阶段都在生产延迟预算内，**压缩后的 ranker 仍接近未压缩上界**
- 启示：很多 RAG/搜索的瓶颈不在召回，而在**目标函数错配**

**标签**: #Agent #RAG #Search #Compression
**链接**: https://arxiv.org/abs/2612.29115

---

### 🔬 Silent Failures in Tool-Using LLM Agents - 工具坏了但不报错时，Agent 会自信地答错

**项目概述**: 150 道 HotpotQA × 6 种工具返回条件 × 8 种模型配置 = 7,199 个回合，专门测量工具型 Agent 在检索失效时的行为。

**核心亮点**:
- 显性失败会停：工具报错后仅 **1.2%** 继续作答，空结果后仅 **1.8%**
- 隐性失败（证据被删但返回正常段落）会照答：**33.9% 作答，其中 78% 是错的**（宽松标签 61%）
- **模型更大没用**：Qwen 3.5 从 2B 到 9B 无单调改善
- **思考模式有效**：C1 静默失效 **52.0% → 12.7%**，且带思考时 96.9% 的回合用满 3 次搜索预算（不带思考 2.4%）
- **自查不如交叉检查**：43.4% vs 38.5%（p<0.001）；开思考后自检只抓 8.5%，交叉检查 27.7%
- 坑：字符串匹配式证据检查会放过 **42.0%** 的静默失效（答案逐字出现在干扰段里）
- 代码开源（MIT）：https://github.com/adnanmalkani/agent-silent-failures

**标签**: #Agent #ToolUse #Evaluation #AISafety
**链接**: https://arxiv.org/abs/2612.26750

---

## 相关既有条目
- [RAG 因果建模](./_posts/2026-12-18-1744-rag-causal.md) - regime-dependent SCM 做 RAG 配置反事实寻优
- [GeoPres](./_posts/2026-12-18-1811-geopres.md) - 保距线性投影做 embedding 降维
- [ToolDerive](./_posts/2026-12-18-1634-toolderive.md) - 执行依赖驱动的主动工具发现
