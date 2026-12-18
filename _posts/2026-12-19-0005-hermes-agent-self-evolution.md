---
title: "Hermes Agent Self-Evolution：用 GEPA 让 Agent 自动改写自己的 SKILL.md"
date: 2026-12-19
time: "00:05"
source: GitHub
url: https://github.com/NousResearch/hermes-agent-self-evolution
paper_url: ""
github_url: https://github.com/NousResearch/hermes-agent-self-evolution
tags: [#Agent, #AgentSelfOptimization, #GEPA, #DSPy, #PromptEvolution, #GitHub]
---

# Hermes Agent Self-Evolution

## 1. 项目概述

### 1.1 项目名称
**Hermes Agent Self-Evolution**（NousResearch），本周 GitHub Python 周榜

### 1.2 一句话概述
用 DSPy + GEPA（遗传-帕累托提示演化）自动改写 Hermes Agent 的技能文件、工具描述与系统提示，不需要 GPU 训练、单次优化成本约 $2–10，改写后的 SKILL.md 要过护栏与显著性检验才允许落盘。

### 1.3 详细描述
项目要解决的是一个很具体的工程问题：**Agent 的技能文件（SKILL.md）是人手写的，写完就僵化**——遇到新任务形态，改提示、拆步骤、调措辞全靠人肉试。

Hermes Self-Evolution 把这件事做成了**反射式进化搜索**：读当前的 skill/prompt/tool → 生成评测数据集 → GEPA 优化器读执行轨迹、反思「为什么失败」而不只是「失败了」→ 产出候选变体 → 评测 → 约束门禁（测试、大小限制、基准）→ 择优。

真正的亮点不在「能自动改提示」，而在**它对"自动优化"这件事的怀疑态度**：README 里花了大篇幅讲为什么一个「看起来涨了分」的改动其实不算改进——

- 只有**增益为正且显著（p < 0.05，配对置换检验）**才算 improved，5 条 holdout 需要全胜才能过
- `--apply` 只在 improved 时才覆盖源 `SKILL.md`
- **启发式（关键词重叠）跑出来的涨幅记为 `proxy_gain` 并以退出码 3 结束，不算改进**——因为「多写几个词」能刷高重叠却破坏数值契约
- 重复任务、归一化后重叠的对话组会被拒绝；每个独立结论都要用全新的 holdout，复用 holdout 选模型会破坏名义显著性

### 1.4 所属领域
- [x] Agent/IAG（Agent 自我优化、技能自进化）
- [x] LLM/大模型（提示演化、自动优化）
- [x] 其他：软件工程工具链 / 形式化验证（Lean 4 代码搜索）
- [ ] RAG / 多模态 / 强化学习

### 1.5 标签
`#Agent` `#AgentSelfOptimization` `#GEPA` `#DSPy` `#PromptEvolution` `#GitHub`

---

## 2. 项目来源

| 链接类型 | URL |
|---------|-----|
| GitHub 仓库 | https://github.com/NousResearch/hermes-agent-self-evolution |
| 母项目 | https://github.com/NousResearch/hermes-agent（274K stars） |
| 依赖引擎 | DSPy（Stanford）、GEPA（MIT） |
| 许可 | MIT © 2026 Nous Research |

- 发布日期：2026-03-09 建仓，本周进入 GitHub Python 周榜（最近推送 2026-12-17）
- 社区热度：**6,000 stars / 737 forks / 61 open issues**
- 团队：Nous Research

---

## 3. 项目优势

### 3.1 核心创新点

**创新点 1：反射式进化搜索（GEPA）而非暴力采样**
- **描述**：GEPA 读执行轨迹理解「为什么失败」而非只看到「失败了」，然后提出针对性改动；配合遗传-帕累托机制保留多样候选。
- **为什么重要**：普通提示优化在多轮轨迹上盲搜成本高；读取失败原因等于把人类调试经验自动化。
- **对比现有方法**：相比 RL 训练需要 GPU 与奖励设计，这里全部走 API 调用，**单次优化运行约 $2–10**。

**创新点 2：把「改进」的判定做成硬门槛**
- **描述**：必须增益为正、统计显著（p < 0.05 配对置换检验）、且过完全部约束门禁；退出码 0 = 改进并可 apply，3 = 无可部署改进，4 = 样本不足。
- **为什么重要**：自动改写生产配置这件事，**「看起来更好」是最危险的失败模式**。项目宁可什么都不做也不放过假阳性。
- **对比现有方法**：README 明确列出反例——加 4 个 demo 在 Opus 5.5 与 GPT-6.3 Astra 上 JSON 匹配数都是 11→11（零提升），但 prompt token 从 1,356→3,744、1,006→2,638，账单涨了 46%~73%。

**创新点 3：内容留存约束防止「悄悄删掉血泪教训」**
- **描述**：演化后的 skill 必须保留基线 **≥80%** 的命令、参数、路径与代码片段；改动以 Warning / Important / Caution / Incident / Never 开头的行会直接失败；嵌套 skill header、删除超过一半正文也会失败。
- **为什么重要**：LLM 判官看不出某个细节为什么存在，删掉它是「免费」的。这条约束是针对提示优化最常见的隐性退化。
- **对比现有方法**：常见的自动优化只加分数门槛，不管退化。

**创新点 4：显式的反例与安慰剂对照实验**
- **描述**：README 里直接给出「compact sorted string comparison 单独打分 Opus 0→3、Astra 3→3」这类对比，说明**该指标奖励的是序列化而非行为**；并把 `tests.skills.check_proxy` 作为对比性控制而非指标博弈频率的估计。
- **为什么重要**：这是把「评测指标本身的失效模式」写成可复现脚本，属于少见的严谨。

### 3.2 技术优势

| 优势类别 | 具体优势 | 量化指标 |
|---------|---------|---------|
| 成本 | 全 API 调用，无需 GPU | **$2–10 / 次优化运行** |
| 部署 | 只在统计显著改进时覆盖源文件 | 退出码 0/1/3/4 明确语义 |
| 统计 | 配对置换检验 + 全新 holdout | **p < 0.05** |
| 数据集治理 | 拒绝重复任务、拒绝归一化后重叠的对话组、每组对话只投一票 | — |
| 安全 | Secret filtering ≠ 匿名化，`--allow-session-data` 才允许发送会话文本 | — |
| 精确契约 | `exact:` / `json:` 字面答案模式零 judge 调用，且**禁止 --apply** | — |

### 3.3 应用场景
1. **Skill 库自动维护**：新场景出现后自动重写对应 SKILL.md，人只做最终 review。
2. **提示工程的规模化管理**：把「我觉得这么写更好」变成有显著性检验的实验流程。
3. **离线代码决策合成**：Verified code search 模块用 Lean 4 证明终止性与最优性，做小规模纯决策的代码合成（实验性）。

### 3.4 适用人群
- [x] 开发者（Agent 技能工程、提示优化）
- [x] 研究人员（自动优化 / 进化搜索）
- [x] 企业/产品经理（把提示变更纳入变更管控）
- [ ] 学生/学习者

---

## 4. 技术细节

### 4.1 核心方法

**方法名称**：DSPy + GEPA 反射式进化循环

**方法描述**
```
Read current skill/prompt/tool ──► Generate eval dataset
                                        │
                                        ▼
                                   GEPA Optimizer ◄── Execution traces
                                        │                    ▲
                                        ▼                    │
                                   Candidate variants ──► Evaluate
                                        │
                                        ▼
                              Constraint gates
                    (tests, size limits, benchmarks, retention)
                                        │
                                        ▼
                                   Best variant ──► PR against hermes-agent
```

**关键技术**

| 组件 | 说明 | 状态 |
|------|------|------|
| DSPy + GEPA | 反射式提示演化，读轨迹提出针对性改动 | ✅ Phase 1 已实现 |
| Skill 文件（SKILL.md） | 演化目标之一 | ✅ |
| Tool descriptions | 演化目标 | 🔲 Phase 2 计划 |
| System prompt sections | 演化目标 | 🔲 Phase 3 计划 |
| Tool implementation code | Darwinian Evolver（Git-based organisms，外部 CLI，AGPL v3） | 🔲 Phase 4 计划 |
| Continuous improvement loop | 自动化管线 | 🔲 Phase 5 计划 |
| Verified code search | Lean 4 证明 + 二分搜索 + 反例重放 | 🧪 实验性、离线 |

### 4.2 目录结构

| 目录 | 职责 |
|------|------|
| `evolution/skills/` | 技能演化主流程（evolve_skill） |
| `evolution/core/` | dataset_builder、审计与评分 |
| `evolution/code/` | summary / search / synthesize / replay |
| `evolution/verification/` | 覆盖与修复校验 |
| `evolution/routing/` `continuation/` `monitor/` `prompts/` `factory/` `targets/` `tools/` | 路由、续跑、监控、提示、工厂、目标、工具 |

### 4.3 评测与运行
- 优化器默认 GEPA，可用 `--optimizer mipro` 切 MIPROv2
- 适应度 = LLM judge 按 rubric 打分；judge 的**书面反馈**才是 GEPA 的反思输入
- `--metric heuristic` 是免费但**明显更弱**的关键词重叠代理
- 数据来源三选一：`synthetic` / `sessiondb`（需 `--allow-session-data`）/ `golden`（手写）
- 每次运行产出：`baseline_skill.md`、`evolved_skill.md`、`skill.diff`、`metrics.json` 与优化器日志

### 4.4 技术栈
| 类别 | 技术/工具 |
|------|----------|
| 优化框架 | DSPy + GEPA（MIPROv2 可选） |
| 模型接入 | LiteLLM 标准字符串，任意 OpenAI 兼容端点 |
| 验证 | pytest（`--run-tests`，在 HEAD 的一次性本地克隆里跑） |
| 形式化 | Lean 4.36.0（可选，用于代码搜索验证） |
| 许可 | MIT |

---

## 5. 实验流程与结果

### 5.1 公开的量化对照

**文件参数契约 demo 实验**（12 条 `check_file_contract.transfer()` 请求，BASE vs DEMOS 对比）

| 模型 | JSON 匹配数 | Prompt tokens | Output tokens | 计费 USD |
|------|------------|---------------|---------------|----------|
| claude-opus-5.5 | 11 → 11 | 1,356 → 3,744 | 480 → 346 | 0.0150 → 0.0219 |
| gpt-6.3-astra | 11 → 11 | 1,006 → 2,638 | 252 → 258 | 0.0181 → 0.0314 |

结论：**四个 demo 没有改善参数准确率**，只增加了 token 与账单（+46%~73%）。

**紧凑字符串比较指标的失效**：`Opus 0 → 3`、`Astra 3 → 3`——该指标奖励序列化格式而非行为等价。

**判官校准**（Qwen 2.5 3B Instruct，本地 Ollama）
- 正确和与差一答案**全部**拿到最高正确性分（16 输入全过）→ 判官不可靠
- exact 打分：16/16 正确串接受，**0/16 干扰项接受** → 字面契约模式有效

**上下文替换的失效**
- 24 条 prompt 中的唯一结构性失败：前 17 行未显式给 `offset: 1`
- 在受控 fixture 上重放参数，48/48 全部返回请求的行或匹配 → 行为层是等价的
- 在同一存储的 Facts 上从 Sonnet 5.5 换到 Haiku 5.5 即可提升准确率，**无需重新摄取**（Agent 记忆/存储层论文 Proxiima 的结论，与本项目互补）

### 5.2 局限性（作者自陈，罕见地诚实）
1. **历史结果是诊断对照，不是当前性能证据**：本地探针结果受 `EVOLUTION_LOCAL_MODEL`（`qwen4:35b` 或 `nemotron-3-super:latest`）影响，需校验安装权重并记录 digest。
2. **Qwen 2.5 3B 上的 2→6 JSON 结果已过时**（`9a861b2`），不同传输方式与生成设置。
3. **5 条 holdout 太小**：要检测小增益必须扩数据集。
4. **复用 holdout 选最优 run 会破坏名义显著性**——每个独立结论都要留新的 holdout。
5. **测试不等于语义验证**：pytest 可能根本不检查 skill 语义；README 明确说「这不是沙箱」。
6. **推理成本不降反升**：整个 demo 方向（加 demo 提升契约遵守）的 token 账单是负收益。

### 5.3 评价
把这份 README 当作一份「自动提示优化的方法论论文」读更有价值。它罕见地给出了**负结果**（demo 无效、指标可被刷、判官不可靠）并把每条负结果做成可复现脚本（`tests.skills.check_proxy` 32 次本地 Ollama 调用）。相比绝大多数只报「我们涨了 X%」的自动优化项目，这里的可信度更高。

---

## 6. 资源与链接

| 资源类型 | 链接 | 说明 |
|---------|-----|------|
| 代码 | https://github.com/NousResearch/hermes-agent-self-evolution | MIT |
| 母项目 | https://github.com/NousResearch/hermes-agent | Hermes Agent 本体 |
| 架构文档 | 仓库内 `PLAN.md` | 完整架构、评测数据策略、约束、基准集成、分阶段时间表 |
| 引擎 | DSPy / GEPA | Stanford / MIT |
| 文档 | 仓库内 `agent.md`（给 AI coding agent 自主运行用） | 另有中文版 |

---

## 7. 总结与评价

| 维度 | 评分 | 说明 |
|------|------|------|
| 创新性 | ⭐⭐⭐⭐ | GEPA 本身不是新的，但用在 skill 自演化 + 严格的显著性门禁组合很实用 |
| 实用性 | ⭐⭐⭐⭐⭐ | 单次 $2–10、无需 GPU、护栏完整，可直接接进 CI |
| 实验完整性 | ⭐⭐⭐⭐⭐ | 主动做反例、安慰剂、判官校准、代理指标失效分析 |
| 代码质量 | ⭐⭐⭐⭐⭐ | 近期高频提交（12-17 一天多次），目录结构清晰 |
| 文档清晰度 | ⭐⭐⭐⭐⭐ | README 把「什么不算改进」讲得比「什么算改进」还清楚 |

**综合评价**：如果你的团队在手工维护一堆 SKILL.md / 系统提示，这个项目是最值得立刻试的一个——不是因为它能刷高多少分，而是因为它教了一套**判定改进是否真实的方法论**：显著性检验、留存约束、拒绝复用 holdout、把代理指标的失效写成脚本。做 Agent 自我优化方向的研究，这套显著性纪律值得直接抄进自己的实验协议。最大的实操提醒是 README 自己给出的：给 skill 加 demo 提升参数契约遵守这件事，在四个模型上**全是零收益 + 账单上涨**，别信直觉。

**值得关注的点**
1. 「只有显著为正才算改进、否则退出码 3」——自动改生产配置时的正确默认值。
2. 退出码语义（0 改进 / 3 无改进 / 4 样本不足）可以直接接 CI 门禁。
3. Phase 4 计划用 Darwinian Evolver 演化工具实现代码，Phase 5 做持续改进闭环——这是把自优化从「提示层」推向「代码层」的方向。
4. README 里的负结果（demo 无效、代理指标可刷、判官过度给分）本身是稀缺资料。

---

## 8. 附录

| 术语 | 定义 |
|------|------|
| GEPA | Genetic-Pareto Prompt Evolution，读取执行轨迹做反射式演化的优化器 |
| DSPy | Stanford 的程序化提示框架，把提示编译成模块并自动优化 |
| Prefix-Anchored / Proxy Gain | 项目术语：`proxy_gain` 表示启发式关键词代理分数上涨，不算真实改进 |
| Darwinian Evolver | 基于 Git organism 的代码演化引擎（外部 CLI，AGPL v3） |
| Verified Code Search | 用 Lean 4 证明终止性/最优性后合成的小规模纯决策代码 |
| SKILL.md | Agent 技能文件格式，YAML frontmatter（name + description）+ 正文 |

### 参考
1. Hermes Agent Self-Evolution - Nous Research - 2026 - https://github.com/NousResearch/hermes-agent-self-evolution
2. GEPA — https://github.com/gepa-ai/gepa
3. DSPy — https://github.com/stanfordnlp/dspy
4. Darwinian Evolver — https://github.com/imbue-ai/darwinian_evolver
