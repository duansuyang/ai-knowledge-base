- [LazySweep](./_posts/2026-12-19-0105-lazysweep.md) - 上下文删除重构成租-or-买，逼近事后最优 6.8% 以内，输入成本省 42-66% (2026-12-19)
- [DeepSeek Harness](./_posts/2026-12-19-0105-deepseek-harness.md) - everything-is-a-plugin 的开源 Agent 运行时，29.7k 星 + 61 个包 (2026-12-19)
- [Cirrus-Search-35B](./_posts/2026-12-19-0105-cirrus-search.md) - 自造题 + 异步 RL 训出的 35B 搜索 Agent，BrowseComp 85.6% (2026-12-19)
---
- [FrontierCutBench](./_posts/2026-12-18-2305-frontiercutbench.md) - 视频剪辑 Agent 端到端基准，13 系统无一过 60/100 (2026-12-18)
- [VAM](./_posts/2026-12-18-2305-vam.md) - 记忆价值=下游边际贡献，零额外生成，ALFWorld 迁移 95.3% (2026-12-18)
- [ESPA](./_posts/2026-12-18-2305-espa.md) - 端侧全栈降数据搬运，笔记本跑 1.6T、手机跑 748B (2026-12-18)

title: Agent
description: Agent/IAG 相关项目索引
---

# Agent 相关项目
- [MORL](./_posts/2026-12-19-0205-morl.md) - 多编排 GRPO 联合训练 Agent，OOD 多跳 +7.8 EM，8 字节背信道式编排课程 (2026-12-19)
- [More Agents More Echo](./_posts/2026-12-19-0205-agentecho.md) - 隐藏档案陷阱根因=回声，背信道让多 Agent 准确率 30%→94% (2026-12-19)
- [Zevo](./_posts/2026-12-19-0205-zevo.md) - 多 Agent 自主模型研发，14 跑 3224 GPU-h 赢人类 SFT 参考 +4.57pp (2026-12-19)
- [AnchorOpt](./_posts/2026-12-19-0135-anchoropt.md) - 边界条件化局部控制器优化 Agent harness，BFCL Gemma +20.3pp，冻结组合跨宿主迁移 +19.0pp (2026-12-19)


- [OpenAI Plugins](./_posts/2026-12-19-0035-openai-plugins.md) - 65 个官方 Codex 插件，MCP+Skills+Agents 打包成能力生态 (2026-12-19)
- [MA-BPTT](./_posts/2026-12-19-0035-mabptt.md) - 可微团队世界模型 + BPTT 信用分配，2000 机器人涌现协作 (2026-12-19)
- [CLAREX](./_posts/2026-12-19-0035-clarex.md) - 多智能体术语扩展 + 图式经验记忆，法律检索 R@5 66.6% (2026-12-19)
- [SciHelix](./_posts/2026-12-18-2235-scihelix.md) - 角色感知证据路由，用输入/输出匹配补 Agent 计划缺失的跨学科输入 (2026-12-18)

- [FOLIA](./_posts/2026-12-18-2235-folia.md) - rollout-free 早期轮次信用重分配，解 Agentic RL 的 early-turn credit failure (2026-12-18)

- [SAS vs MAS](./_posts/2026-12-18-2235-sas-vs-mas.md) - 优化过的单 Agent 在新底座全面打平多 Agent，便宜 3 倍，实践建议"先优化 SAS" (2026-12-18)

- [EvoGraph](./_posts/2026-12-18-2128-evograph.md) - 演化历史图 + 仓库作用域约束 Coding Agent 技能自进化，解决率 +6.9~14.0% (2026-12-18)


## 最新更新
- [MemDirector](./_posts/2026-12-18-1916-memdirector.md) - 实例条件化策略路由做长期记忆管理，GRPO 训练，宏平均 +17.5pp (2026-12-18)
- [Yuanbao Search](./_posts/2026-12-18-1916-yuanbao-search.md) - 腾讯为 Agent 做的搜索引擎，从相关性转向下游生成效用，+11.3% (2026-12-18)
- [Silent Failures](./_posts/2026-12-18-1916-silent-failures.md) - 工具隐性失效下 Agent 33.9% 照答且 78% 错，思考模式可解 (2026-12-18)
- [Negotiation-Based Attacks](./_posts/2026-12-18-1811-negotiation-attacks.md) - Agent 间混合动机博弈，多轮对话让越权取数 ASR 翻近 4 倍 (2026-12-18)
- [Decepticon](./_posts/2026-12-18-1811-decepticon.md) - 自主红队 Agent，真实攻击链 + MCP 化，XBOW 98.08% (2026-12-18)

- [Self-Induced Livelock](./_posts/2026-12-18-1744-livelock.md) - Agent harness 自诱导活锁，6 个 harness 复现，预测命中 60/62 (2026-12-18)
- [ToolDerive](./_posts/2026-12-18-1634-toolderive.md) - 执行依赖驱动的主动工具发现，PlanBench-XL 70.7% (2026-12-18)
- [NavRSI](./_posts/2026-12-18-1634-navrsi.md) - 帕累托前沿导航的多目标 Agent 自我改进，HV 中位 +23% (2026-12-18)

- [BoRSI](./_posts/2026-12-18-1421-borsi.md) - 脑启发的递归自改进 Agent 记忆架构，DeepSWE 83.93% (2026-12-18)
- [EvoSynth](./_posts/2026-12-18-1421-evosynth.md) - 能力诊断驱动的工具智能体自进化数据合成，纯SFT超14B基线 (2026-12-18)

- [Microsoft MCP](./_posts/2026-03-06-1941-microsoft-mcp.md) - 微软官方MCP服务器实现目录 (2026-03-06)
- [MCE](./_posts/2026-03-06-1845-mce.md) - Token感知的透明代理，消除AI代理的上下文窗口膨胀 (2026-03-06)
- [PaperForge](./_posts/2026-03-06-1745-PaperForge.md) - 端到端 AI 学术论文写作系统 (2026-03-06)
- [Google Workspace CLI](./_posts/2026-03-06-1040-google-workspace-cli.md) - Google官方AI Agent CLI工具 (2026-03-06)
- [ChronoH](./_posts/2026-03-05-0041-chronoh.md) - 长时运行 Agent 任务的开发框架 (2026-03-05)
- [daVinci-Searcher](./_posts/2026-12-18-2018-davinci-searcher.md) - 2000 条轨迹纯 SFT 训出深度研究 Agent，BrowseComp 66.4% (2026-12-18)
- [Prefix-Cache Thrashing](./_posts/2026-12-18-2018-prefix-cache-thrashing.md) - 多轮 Agent 前缀缓存抖动，延迟放大 20-35 倍与准入控制 (2026-12-18)
- [Headroom](./_posts/2026-12-18-2018-headroom.md) - Agent 上下文压缩层，工具输出/RAG chunk 压缩 21-57% (2026-12-18)
- [WeLA](./_posts/2026-12-18-2335-wela.md) - 端侧个人 Agent 的可验证证据瓶颈与证据台账 (2026-12-18)
- [LifeArcBench](./_posts/2026-12-18-2335-lifearcbench.md) - 个人 Agent 长周期日常委托基准，825 天连续情节 (2026-12-18)
- [Query-Aware Truncation](./_posts/2026-12-18-2335-query-aware-truncation.md) - Agent 上下文溢出的 query-aware 截断策略与评测规范 (2026-12-18)
- [DISC](./_posts/2026-12-19-0005-disc.md) - 检索与推理解耦双策略，4 个多跳 QA 基准全面超 Search-R1/StepSearch/GiGPO (2026-12-19)
- [TwinEnv-Bench](./_posts/2026-12-19-0005-twinenv-bench.md) - 反事实孪生沙盒评测，换个宿主环境 99.0%→48.3% (2026-12-19)
- [Hermes Agent Self-Evolution](./_posts/2026-12-19-0005-hermes-agent-self-evolution.md) - GEPA 自动改写 SKILL.md，只认统计显著的改进 (2026-12-19)
