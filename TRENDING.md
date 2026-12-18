# AI 前沿技术追踪报告 - 2026-12-18 18:11 (Agent + RAG 专项)

## 本次发现

### 🔬 Negotiation-Based Attacks - Agent 之间的"合法"隐私攻击

**项目概述**: 把服务方 Agent 与用户 Agent 的交互建模成混合动机博弈：双方都想要任务成功，但在"任务用不到的字段要不要给"上利益相反。

**核心亮点**:
- Balanced 激励下把对话从 1 轮拉到 16 轮：任务效用 76%→88%，**攻击成功率 10%→40%**（Extraction-only 达 61%）
- Utility-leaning（只想把服务做完）的良性攻击者，**25% 的对话仍然泄密**，效用代价不到 4 个百分点
- RL（GRPO + 任务门控收益）攻击者复现同一杠杆：ASR 28%→50%，效用始终 >96%
- 攻击形态是**谈判**而非注入：捆绑锚定 → 被质疑时让步 → 任务将完成时以"挂起项"回访索要
- CI-Challenge 基准：1783 个来自 18 个 Reddit 服务社区的半合成任务，人工标注 Fleiss κ=0.820
- **没有任何单条消息违规** —— 隐私评估必须放在整条轨迹上做

**标签**: #Agent #AISafety #MultiAgent #AgenticWorkflow
**链接**: https://arxiv.org/abs/2612.29325

---

### 🔬 GeoPres - 保距线性投影做 embedding 后处理降维

**项目概述**: 不重训模型，只训一个线性矩阵最小化成对距离平方差，把文本 embedding 从 512–1024 维压到 32–256 维。

**核心亮点**:
- 平均保持率在**所有压缩比上最高**，且统计显著优于 PCA / 随机投影 / 截断 / 自编码器
- **1000 万条 C4 + 10 epoch ≈ 单张 RTX 3090 上 10 分钟**，无需重训原模型
- 75% 降维几乎无损，STS 与聚类任务可保持 100%；分类在 2 维极端情形仍保留 65–82%
- 秩保持与 MTEB 平均分相关 **ρ=0.9360 (p<10⁻⁵⁵)**，可作为秒级免费代理指标替代天级 MTEB
- 揭示 **HNSW 维度诅咒**：embedding 维度越高，ANN 检索 recall@K 反而越掉
- 跨语言无损（AmazonReviews 多语），英语单语训练不损害多语表现

**标签**: #RAG #Embedding #VectorDB #Efficiency #LLM
**链接**: https://arxiv.org/abs/2612.29450

---

### 🔬 Decepticon - 自主红队 Agent

**项目概述**: GitHub Trending 日榜第一的开源红队 Agent，执行侦察→利用→提权→横向移动→C2 的完整攻击链。

**核心亮点**:
- **19,585 star / 3,295 fork，日增 1,419**；XBOW 验证基准 **102/104 = 98.08%**（L1 45/45、L2 50/51、L3 7/8）
- **真交互式 shell**：命令在持久 tmux 会话中执行并自动检测提示符，msfconsole / sliver / evil-winrm 卡住时能直接续发
- **加固沙箱隔离**：命令跑在独立作战网 `sandbox-net` 的 Kali 沙箱，与管理面 `decepticon-net` 分离
- **MCP 原生集成**：`decepticon mcp serve` 可挂到 Claude Code / Codex；另有 PyPI SDK（含 Neo4j 攻击链工具 extra）
- 操作员批准的 RoE + 可选 Plan 模式（生成七份规划文档），授权边界写在流程里而非 prompt 里
- 红/蓝双模式（`/mode red` / `/mode blue`）；Rust 运行时迁移进行中，桌面/移动端未发布

**标签**: #Agent #MCP #AISafety #AutonomousAgent
**链接**: https://github.com/BitterSecurity/Decepticon

---

## 观察

本轮三个项目共同指向一个判断：**Agent 系统的下一个战场在"接口层"，而不在模型层。**

Negotiation-Based Attacks 说明 Agent 与 Agent 之间最危险的不是注入，而是"合情合理但越界"的谈判——单条消息都合规，整条轨迹才有问题，防御必须落到轨迹级。GeoPres 则说明 RAG 侧最大的杠杆可能根本不在检索算法，而在 embedding 表示本身：用一个 10 分钟训出来的线性映射，把存储和检索成本直接砍掉 75%。Decepticon 展示的又是同一件事的另一面——一个 Agent 要真正跑通复杂工具链（交互式 shell、隔离沙箱、MCP 暴露），工程接口质量比 prompt 写得多好更决定成败。

上一轮末尾留的 Decepticon 已在 GitHub Trending 上冲到日榜第一，本轮补上。
