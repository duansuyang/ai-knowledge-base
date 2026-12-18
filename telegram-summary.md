🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-18 18:11**

---

### 🔬 Negotiation-Based Attacks

服务方 Agent 与用户 Agent 的混合动机博弈：双方都想完成任务，却在"任务用不到的字段"上利益相反。多轮对话让越权取数攻击成功率翻近 4 倍。

🏷️ 标签: #Agent #AISafety #MultiAgent #AgenticWorkflow
📊 亮点: H=1→16 任务效用 76%→88%、ASR 10%→40% | 良性攻击者 25% 对话泄密、效用代价 <4pp | 攻击形态是"谈判"不是注入，单条消息都合法
🔗 https://arxiv.org/abs/2612.29325

---

### 🔬 GeoPres

不重训模型，只训一个线性矩阵最小化成对距离平方差，把文本 embedding 从 512–1024 维压到 32–256 维。

🏷️ 标签: #RAG #Embedding #VectorDB #Efficiency
📊 亮点: 所有压缩比上平均保持率最高，显著优于 PCA/随机投影 | 1000 万条 C4 + 单卡 3090 十分钟训完 | 秩保持与 MTEB 相关 ρ=0.936，可当秒级代理指标 | 揭示 HNSW 维度诅咒
🔗 https://arxiv.org/abs/2612.29450

---

### 🔬 Decepticon

GitHub Trending 日榜第一的开源自主红队 Agent，执行侦察→利用→提权→横向移动→C2 完整攻击链。

🏷️ 标签: #Agent #MCP #AISafety #AutonomousAgent
📊 亮点: 19.6k star，日增 1,419 | XBOW 基准 102/104 = 98.08% | 持久 tmux 会话跑真交互式工具 | 作战网与管理面隔离的 Kali 沙箱 | 可作 MCP Server 挂 Claude Code/Codex
🔗 https://github.com/BitterSecurity/Decepticon

---

💡 **本轮观察**: 三个项目都指向"接口层"而非"模型层"——Agent 间的越权只有轨迹级才看得见，RAG 的最大杠杆可能只在 embedding 表示上，红队 Agent 的成败也由工程接口而非 prompt 决定。

✅ 已同步至 GitHub 知识库
