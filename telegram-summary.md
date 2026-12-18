🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-18 23:05**

---

### 🔬 ESPA

端侧 Agent 的全栈"少搬数据"：把权重铺满整条内存层级。

🏷️ 标签: #Agent #Inference #OnDevice #MoE #AgentHarness #Privacy
📊 亮点: 24GB 显卡笔记本跑 **1.6T** 参数、12GB 手机跑 **748B**，比此前本地系统大 2.1×/16× | MacBook Pro 上 748B 原生 FP8 超显存时 decode 比 oMLX 快 **15.1×**、prefill 9.7× | LUMI 分层专家缓存**比特级精确**无损推理 | Log-Structured Context 只折最旧 0.4B、保留最近 0.6B 并**迁移 KV state**，续问 TTFT 3s→0.05–0.08s | FusedSearch 4 次工具调用压成 1 次、返回文本少 **6.3×** | 出站网络逐条需用户授权
🔗 https://arxiv.org/abs/2612.29160

---

### 🔬 VAM

把"记忆的价值"从相关性改写成对下游任务的边际贡献。

🏷️ 标签: #Agent #Memory #RAG #AgenticRAG #Retrieval #CostEfficiency
📊 亮点: 零训练、零额外生成、零逐候选 rollout，HotpotQA 选择 token 占比 **0%** 而 F1 0.485（LLM Selector 0.497 要 4.1–14× token）| 缺席信息也有价值：比只用出现侧均值的 PMR 高 +0.070 F1 / +4.0pp / +7.0pp | 仅用训练轨迹估值，183 个 held-out ALFWorld 游戏 **95.3%**（No Memory 43.5%）| VRA 用 Fisher 检验量化证据支持度：102 例"高估值低支持"分歧中 **101 例**只出现 1–2 次，低支持≠低效用，硬过滤反而掉分 | Exact@2 **66.0%**、最优对率 84.0% 优于全部 LLM 系基线 | 受控干预：高分非终局记忆 **+33.3pp**，低分 −1.1pp
🔗 https://arxiv.org/abs/2612.29081

---

### 🔬 FrontierCutBench

专业视频剪辑 Agent 端到端基准：13 个系统无一过 60 分。

🏷️ 标签: #Agent #AgentEvaluation #Benchmark #Multimodal #ToolUse
📊 亮点: 225 个真实任务 / 9 大类 / 3 层确定性，要求闭环交付可编辑工程 | **无一过 60**：Manus 2.0 **56.82** 第一，GPT-6.3-astra 56.79、Gemini 4 Neon 55.87 紧随，领先第二梯队 7.5 分 | 三种强项画像：Manus 创意叙事、GPT-6.3-astra 精确程序化（P03 修复 73.47 领先 11.89）、Gemini 均衡但 12 次超时 | L1 纯程序化判分是硬瓶颈（跨系统均值 23.50/35.49/34.96）| 判分可审计：L1 不用 VLM，裁判盲化+自偏好自查 | 花钱≠剪得好，任务内标准差 15.09–28.00 区分度良好
🔗 https://arxiv.org/abs/2612.29424
