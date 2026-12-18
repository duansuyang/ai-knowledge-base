🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-19 01:35**

---

### 🔬 AnchorOpt

把 Agent harness 优化拆成"有边界的局部控制器"，而不是让 LLM 自由改代码。

🏷️ 标签: #Agent #SelfOptimization #Harness #ToolUse
📊 亮点: 控制器 A=(边界 ℓ + 信号 ϕ + 策略 μ)，**边界条件化**先剔非法组合 | BFCL Gemma 4 12B **+20.3pp**、Granite 4.2-8B TEST +9.5pp | τ-bench pass⁴ 从 **0 → 0.350** | 冻结 11 控制器组合跨宿主迁移 Gemma **+19.0pp** | 严格接受准则 Δ̂_train>0 且 Δ̂_dev≥0，Qwen 上 GEPA −7.8pp 时它干脆不改 | 诚实负面：更多干预反而多 **386 次**冗余调用
🔗 https://arxiv.org/abs/2612.25069

---

### 🔬 The Name Is Not the Tool

MCP 里"名字不是工具"——这是第一次被全量实测。

🏷️ 标签: #MCP #AISafety #Agent #ToolUse
📊 亮点: **21,902** 次真实工具变更中 **28.8%** 存在"旧定义拒绝、新定义接受"的 witness | 剔除最大发布方后仍有 **20.4%** | 实测 Goose / Codex CLI / Gemini CLI 遇到工具被改**都不再询问**直接发送新路径参数 | 九个宿主里八个按名字索引授权 | 只警告型防御漏掉 **4,875–6,306** 次变更 | **55.7%** 的静默变更只改描述不改 schema | 作者自曝：Envelope 拦下 100% witness 但对描述变化完全失明
🔗 https://arxiv.org/abs/2612.25397

---

### 🔬 Verifiable GraphRAG

每个 RAG 回答带一张 Merkle 签名收据，第三方只凭公钥就能验证它当时看了什么。

🏷️ 标签: #RAG #GraphRAG #AISafety #Compliance
📊 亮点: Candor 版本化策略层（allow/qualify/abstain）+ VIR 收据（证据 ID + 图状态 + 策略版本 + 答案哈希进只追加 Merkle 日志）| **分层隔离评估**：收据层结构上惰性，最大偏移 **0.0068**；策略层拒答 **+38.8%**、relevancy −1.302；图层实体链接 **0 → 0.397** 但质量零提升 | 抗伪造 **13/13**，基线只 6/13 | **0/57** 个数字无证据支持 | 图扩展一跳 0.695、**两跳崩塌到 0.122**
🔗 https://arxiv.org/abs/2612.20492
