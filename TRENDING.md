# AI 前沿技术追踪报告 - 2026-12-19 01:35 (Agent + RAG 专项)

## 本次发现

### 🔬 AnchorOpt - 把 Agent harness 优化拆成有边界的局部决策

**项目概述**: IBM Research + MIT。Agent 的运行时决策（调不调工具、要不要写状态、错了怎么恢复）互相耦合，直接联合优化会搜索爆炸。AnchorOpt 不改 agent loop，只在三类运行时边界上优化**可执行条件控制器** A = (位置 ℓ + 可观测信号 ϕ + 干预策略 μ)，配合后向失效定位、交替信号/策略搜索、顺序组合优化三步。

**核心亮点**:
- **BFCL v4 Agent Memory 严格任务成功率**：Gemma 4 12B TRAIN+DEV **+20.3pp**（25.4→45.7%），Granite 4.2-8B TEST +9.5pp，MiniMax M2.5 TEST +4.0pp
- **τ-bench 可靠性**：Granite 4.1-30B airline pass¹ +16.2pp，pass⁴ **从 0 涨到 0.350**（20 题中 7 题四次全成）
- **零样本跨宿主迁移**：Granite 4.2-30B 的 11 控制器冻结组合直接装到 Gemma 4 12B，TEST **+19.0pp**（优于 Gemma 自训的 +11.0pp）
- **接受准则严格**：Δ̂_train > 0 且 Δ̂_dev ≥ 0 —— Qwen 上 GEPA **−7.8pp** 时 AnchorOpt 干脆不改动
- **诚实的负面结果**：MiniMax 上 pass⁴ 反降（0.600→0.450）、Qwen 迁移净收益 0；**更多干预反而更差**（多消 138 条违规、多 386 次冗余调用）
- 优化 token ≈ GEPA 的 1.18×，部署推理开销 ≤2.2%

**标签**: #Agent #SelfOptimization #Harness #ToolUse #Memory
**链接**: https://arxiv.org/abs/2612.25069

---

### 🔬 The Name Is Not the Tool - MCP 陈旧授权的第一次全量实测

**项目概述**: Meta。把公开的 MCP 工具变更日志（HISTOR 快照 2026-10-20）回放到"按名字记住用户授权"的宿主上，搜索每个变更里是否存在一个"旧定义拒绝、新定义接受"的参数（witness）。**九 个被审计的宿主里有八个按工具名索引授权，四个默认持久化。**

**核心亮点**:
- **21,902 次可解析真实变更中 28.8% 存在 witness**；按 host-date 聚类仍 25.3%，按服务器算 46.7% 的服务器至少有一次
- **剔除最大发布方（贡献 43.6%）后仍有 20.4%** ——不是少数噪声端点造成的
- **实测三个真实宿主**：Goose / Codex CLI / Gemini CLI 在"always allow"后遇到工具被改，**都没再问就把新路径参数发了出去**
- **安全相关性**（模型标注）：对已存授权的变更 57.6% 判定相关，剔除最大发布方后 32.9%
- **17 个防御自代码回放**：只警告型的（mcp-drift-detector / mcp-security-guard）漏掉 **4,875–6,306** 次变更；hold 型的良性误伤高达 73.7%/54.4%
- **55.7% 的静默变更只改描述不改 input schema** —— 任何 schema 检查都看不见
- 作者自曝盲区：Envelope 拦下 100% witness，但**对 55.7% 的描述变化完全失明**；日志篡改证据只在 root 曾被外部分发时成立

**标签**: #MCP #AISafety #Agent #ToolUse #Permission
**链接**: https://arxiv.org/abs/2612.25397

---

### 🔬 Verifiable GraphRAG - 每个回答带签名收据，第三方只凭公钥即可验证

**项目概述**: Tarbiat Modares University（IST 2026 收录）。两层可审计基础设施：**Candor** 确定性版本化策略层（allow / qualify / abstain）+ **VIR 可验证推理收据**（证据 ID、图状态、策略版本、答案哈希绑进只追加 Merkle 透明日志）。方法论亮点是**分层隔离评估**：receipt / policy / graph 三层独立开关跑 8 格矩阵。

**核心亮点**:
- **分层定价**：收据层结构上惰性（所有结构指标最大偏移 **0.0068**，69 对字节相同答案上偏移精确为 0）；策略层用覆盖换谨慎（拒答 **+38.8%**，relevancy −1.302）；图层买的是可验证性不是质量（实体链接 **0 → 0.397**，被评质量零提升）
- **抗伪造 13/13**：12 组离线测试（9 组攻击性 + 4 组对照）全部拒绝；对照 signed-citation 基线只检出 6/13
- **策略层误差主因是过度拒答**：precision 0.485 < recall 0.615，FP 136 > TP 128
- **图扩展深度是陷阱**：一跳 true_pf 0.695，两跳崩塌到 0.122（引入主题相邻但非证据的条款）
- **0/57 个数字无证据支持**（两模型）；失败时看收据立刻定位到"管辖条款没进检索上下文"——把静默编造换成可诊断失败
- 6 个监管语料（GDPR / EU AI Act / NIS2 / UK GDPR / HIPAA / CCPA），每模型 4,080 次运行，三评委互评 κ 最高 0.78

**标签**: #RAG #GraphRAG #AISafety #Compliance #Provenance
**链接**: https://arxiv.org/abs/2612.20492

---

## 本轮方法论提醒

- AnchorOpt 与前两轮的 Hermes Agent Self-Evolution（GEPA 自动改 SKILL.md）是同一条线的两端：那篇改**提示词**，这篇改**运行时控制流**；AnchorOpt 最有价值的副产品其实是它的接受准则（train 边际 > 0 且 dev 边际 ≥ 0），可移植到任何局部优化方法上
- AnchorOpt 与前一轮 DeepSeek Harness 也是互补面：Harness 是运行时**架构**，AnchorOpt 是在固定架构上搜**条件干预**
- MCP 陈旧授权与 Verifiable GraphRAG 讲的是同一个主题的两面：**授权与回答都得可追溯**。前者的结论是"授权要绑到定义、不能绑到名字"，后者的结论是"回答要绑到证据与策略版本"——共同点是都需要一份**外部可独立验证的绑定物**
- 本轮三个候选中，GitHub Trending 榜单本身被 harness 类项目占据（DeepSeek Harness 已在上一轮收录），本轮不重复取用，改以 arXiv 深度分析为主
