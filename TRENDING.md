# AI 前沿技术追踪报告 - 2026-12-18 21:28 (Agent + RAG 专项)

## 本次发现

### 🔬 EvoGraph - 技能也要有演化历史和作用域

**项目概述**: 浙江大学 + 蚂蚁集团（ICLR 2027 接收）提出 EvoGraph，用「演化历史图（EHG）」管理 Coding Agent 的技能库 —— 记住技能怎么一步步改过、也记住技能属于哪个仓库，从而避免知识退化与跨仓库污染。

**核心亮点**:
- **SWE-bench Verified/Pro 上 2 benchmark × 4 底座共 8 个设置全部第一**：Verified +2.71%~13.74%，Pro +8.42%~31.21%，相对最强基线平均 **+6.90%~14.04%**
- **反直觉发现**：知识累积式自进化方法（ReasoningBank / MemGovern）在 16 组对比中有 **11 组跑不过通用 Coding Agent** —— 盲目积累经验可能还不如不积累
- **Evolution History Graph**：保留技能历史版本 + revision / derivation / consolidation 三类关系，能识别"每次都合理、累加却把通用技能窄化成一个 API"这种单步看不出的退化
- **仓库作用域约束**：检索时禁止跨仓库错误复用，更新时禁止用某仓库经验改写通用技能
- 消融显示去掉整个 EHG 损失最大（-7.30% / -10.73%）；墙钟时间与 Claude Code 相当，8 组中 6 组更快；评测按 base commit 时间排序防泄漏

**标签**: #Agent #SelfOptimization #CodingAgent #Memory #ICLR2027
**链接**: https://arxiv.org/abs/2612.28888

---

### 🔬 SWELSP - 把 LSP 符号索引塞进 bash 输出

**项目概述**: 清华大学 + 华东师范大学（ICLR 2027 接收）提出 SWELSP，在 grep / traceback 输出上直接标注符号 ID，Agent 用 ID 一步取回定义与引用，API 成本直降 10-30%。

**核心亮点**:
- **API 成本降 10.1%~21.3%（SWE-bench Multilingual）与 19.8%~29.6%（SWE-QA）**，任务性能不降反微升
- **唯一降本的配置**：SWE-Pruner 与 LocAgent 在 SWE-QA 上成本反而上升 29.2% 与 **132.3%** —— 检索更准但 Agent 行为没变就是纯亏
- **不新增工作流，而是改造既有 bash 输出**：正对"工具给了但 Agent 不用"这个落地问题（对比 Serena）
- **零额外模型、零语言专用管线**：用通用 LSP，LocAgent/RepoGraph 基本只支持 Python
- 交互轮数 78.7 → **59.3**（V4-Flash）；在 openhands 中对 Serena、AiderMap 取得最低 Cost/Resolved
- 反例警示：token 节省不必以少检索为代价（GPT-5.5 上轮数反增但 Judge 分与成本双改善）

**标签**: #Agent #CodingAgent #Efficiency #TokenOptimization #ICLR2027
**链接**: https://arxiv.org/abs/2612.29124

---

### 🔬 CompassRAG - 动态证据图驱动的多轮 GraphRAG

**项目概述**: 中科院计算所 AI 安全实验室 + 美团提出 CompassRAG，把答案相关事实存成带来源的三元组（DEG），既做跨轮工作记忆又驱动下一轮检索。

**核心亮点**:
- **平均超最强基线 +3.17 EM / +2.97 F1**；MuSiQue EM 46.3（对比 HippoRAG 2 的 37.2）
- **Heavy 折叠删除全部原始段落文本后性能几乎不掉**（60.77 vs 60.60 EM）→ 结构化记忆确实能替代原始上下文
- **DEG-Frontier 重排**：按候选段落能否扩展最新证据实体的覆盖率加权，让检索沿证据链往外走
- **Query-Aware 图检索**：用当前 query 条件化关系边权，区别于只把关系当连通性的传统 GraphRAG
- **反直觉发现**：多轮交互本身不保证提升 GraphRAG —— HippoRAG 2 / MemGraphRAG 套多轮后 2Wiki 涨、HotpotQA 跌
- 预算受控检索：多轮 vs 单轮 R@10 +2.25%~+4.98%、CR@10 +6.33%~+11.56%

**标签**: #RAG #GraphRAG #AgenticRAG #Memory #MultiHopQA
**链接**: https://arxiv.org/abs/2612.14996

---
