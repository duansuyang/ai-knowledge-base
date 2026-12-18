# AI 前沿技术追踪报告 - 2026-12-18 23:05 (Agent + RAG 专项)

## 本次发现

### 🔬 ESPA - 端侧 Agent 的全栈"少搬数据"

**项目概述**: 北大 DAGroup + Monash + UCSB 的 ESPA 指出，端侧跑不动大模型的瓶颈不是算力而是**数据搬运**；把权重铺满 SSD→host→GPU 整条内存层级，再把上下文 KV 复用与检索融合一起做掉，24GB 显卡笔记本跑 **1.6T** 参数、12GB 内存手机跑 **748B**。

**核心亮点**:
- **LUMI 分层专家缓存**：比特级精确（无损）推理，比之前本地系统能跑的最大模型大 **2.1×**（笔记本）/ **16×**（手机）
- **同硬件配对对比**：MacBook Pro 上 748B 原生 FP8 超出 128GiB 统一内存时，decode 比 oMLX 快 **15.1×**、prefill **9.7×**；iPhone 比 LES decode +26%
- **Log-Structured Context**：只摘要最旧 0.4B、最近 0.6B 逐字保留并**迁移 KV state**，续问 TTFT 从 ~3s 降到 **0.05–0.08s**，输出完全一致；288K token 输入折成 1.66K prefill 仍答对
- **FusedSearch**：4 次工具调用压成 **1 次**，返回文本 **6.3×** 更少（18,779→3,087 字符），墙钟 12.4s→6.8s 且有 9.8s 硬上界
- **安全内建**：出站网络动作逐条需用户授权、凭证带外、来源类型化上下文

**标签**: #Agent #Inference #OnDevice #MoE #AgentHarness #Privacy
**链接**: https://arxiv.org/abs/2612.29160

---

### 🔬 VAM - 把"记忆的价值"从相关性改写成边际贡献

**项目概述**: 三星研究院（Samsung Research America）提出 VAM：不再用 BM25/embedding 衡量记忆"像不像"，而是把记忆价值定义成它**对下游任务成功的边际贡献**，用已记录轨迹做处理组-对照组均值差直接 Top-K 选择，**零训练、零额外生成、零逐候选 rollout**。

**核心亮点**:
- **成本几乎为零**：HotpotQA 上选择阶段 token 占比 **0%**（LLM Selector 75.6%、Reflection 92.9%），Joint F1 0.485 与 LLM Selector 0.497 只差 1.2%
- **"缺席信息"也有价值**：相比只用出现侧均值的 PMR，HotpotQA +0.070 F1、ALFWorld +4.0pp、ToolBench +7.0pp
- **跨任务迁移**：仅用训练轨迹估值，在 183 个 held-out ALFWorld 游戏 **95.3%**（No Memory 43.5%、PMR 65.6%、Reflection 94.9%），且 token 最少
- **VRA 可靠性评估**：Fisher 精确检验给出证据支持度；102 例"高估值低支持"分歧中 **101 例**只出现 1–2 次且全为成功——**低支持 ≠ 低效用，硬过滤反而掉分**
- **选择质量**：HotpotQA Exact@2 **66.0%**、最优对率 **84.0%**，优于全部 LLM 系基线
- **受控干预验证**：高分非终局记忆带来 **+33.3pp**，低分记忆 −1.1pp（30 游戏 / 6,000 次配对执行）
- 诚实披露失效模式：终局动作记忆打分最高（0.859）但增益最小（+8.1pp）

**标签**: #Agent #Memory #RAG #AgenticRAG #Retrieval #CostEfficiency
**链接**: https://arxiv.org/abs/2612.29081

---

### 🔬 FrontierCutBench - 专业视频剪辑 Agent 端到端基准

**项目概述**: 清华+北大+上交+浙大+南科大+港中文+UIUC+NTU+Einsia.AI 的 FrontierCutBench 用 **225 个真实任务 / 9 大类 / 3 层确定性**测 Agent 能否闭环完成专业视频后期，结果 **13 个参评系统无一过 60/100**。

**核心亮点**:
- **头部断层**：Manus 2.0 **56.82** 第一，GPT-6.3-astra 56.79、Gemini 4 Neon 55.87 紧随；领先第二梯队（46.92–48.41）**7.5 分**
- **三种强项画像**：Manus 2.0 创意叙事（L2 65.26 / L3 56.48，9 类中 5 类第一）；GPT-6.3-astra 精确程序化（L1 51.94 第一、P03 修复 73.47 领先 11.89、P04 动作复刻 94.61）；Gemini 4 Neon 跨层均衡（6 类第二，但固定预算下 **12 次超时**）
- **L1 是硬瓶颈**：纯程序化判分（不用任何 VLM），跨系统均值 P01 23.50 / P02 35.49 / P03 34.96；P01 峰值仅 37.51——事件召回中位 0.884 尚可，掉分在相位完整性 0.679 与焦点精度 0.555
- **判分协议可审计**：L1 无 VLM、L2 参考+缺陷扣分、L3 证据锚定 rubric；裁判盲化 + 自偏好自查（Gemini 在无裁判的 L1 也排第二）
- **花钱≠剪得好**：成本-质量帕累托显示更高支出不保证更优编辑质量；任务内标准差 15.09–28.00，区分度良好

**标签**: #Agent #AgentEvaluation #Benchmark #Multimodal #ToolUse
**链接**: https://arxiv.org/abs/2612.29424

---
