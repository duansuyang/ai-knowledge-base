🔬 **AI 前沿追踪 (Agent + RAG) - 2026-12-18 20:18**

---

### 🔬 daVinci-Searcher

只用 2000 条精选轨迹做纯 SFT，把 35B 底座训成有竞争力的深度研究 Agent。

🏷️ 标签: #Agent #RAG #DeepResearch #SFT
📊 亮点: BrowseComp 66.4% / BrowseComp-zh 60.8%，六基准宏平均 62.8% | 同底座 + 大规模 S1-DR/Red-Searcher 数据反而更低 | Wikidata 实体混淆 + 跨实体约束控难度 | loop-aware 过滤用"单轮推理长度上限"筛掉原地打转，不依赖正确答案 | 2000 条即甜点，继续放量无一致增益 | 代码+权重+数据全开源
🔗 https://arxiv.org/abs/2612.29038

---

### 🔬 Prefix-Cache Thrashing

多轮 Agent 服务的 KV 前缀缓存在突发流量下会自我维持地崩溃，延迟放大 20-35 倍。

🏷️ 标签: #Agent #Inference #KVCache #Serving
📊 亮点: 1 分钟 200 会话突发即触发，30/30 复现 | 会话中位延迟 ×20.8–35.4，未缓存 prefill ×9.5–25.9 | 证明稳定性阈值 = all-miss 容量，与 hit 成本无关 | n* 池大小上限在任意负载率下消除崩溃 | 4 副本逃逸路由把 400 会话级联放大，延迟 ×13.7 | 模拟器+负载生成器+准入控制器全开源
🔗 https://arxiv.org/abs/2612.29390

---

### 🔬 Headroom

Agent 上下文压缩层：工具输出、日志、文件和 RAG chunk 进 LLM 前先压一遍。

🏷️ 标签: #Agent #RAG #MCP #ContextEngineering
📊 亮点: ⭐82k Star，当日 Trendshift 第一 | SRE 排查省 57%、代码库探索 42%、issue 分诊 30%、代码搜索 21% | 压缩开销 p50 0.21ms，全本机运行 | ContentRouter 分派 JSON/源码 AST/HF 文本三路压缩器 | CCR 可逆 + CacheAligner 保护前缀缓存 | 一条命令包装 Claude Code/Codex/OpenClaw 等 20+ Agent | 19-32% 压缩下 QA/工具调用准确率无下降
🔗 https://github.com/headroomlabs-ai/headroom
