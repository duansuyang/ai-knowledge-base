# AI 前沿技术追踪报告 - 2026-12-19 01:05 (Agent + RAG 专项)

## 本次发现

### 🔬 LazySweep - 把 Agent 删上下文重构成"租 or 买"，逼近事后最优

**项目概述**: 前缀缓存下 harness 每次编辑上下文都要重算其后所有保留内容。作者把"标记（什么死了）"与"清扫（何时删）"分开，把清扫建模为租金（死 token 每次被缓存读取的代价）与价格（重算保留内容的代价）之间的在线决策，给出事后最优调度与 break-even 规则 LazySweep。

**核心亮点**:
- **逼近最优 6.8% 以内**（63 组设定，中位 2.6%）；hindsight 调优的固定规则最坏差 13.5%，CADOC 提交规则在乱序死亡场景最坏差 **19.4%**
- **12.5× 缓存折扣下比 eager masking 少花 42–66% 输入成本**；引擎重放显示 eager masking 慢 32%，TTFT 是未编辑运行的 **3.66×**
- **9 组真实轨迹 / 7,215 会话 / 311,690 次调用**（Codex CLI、SWE-agent、OpenHands、BrowseComp-Plus、GAIA）
- **5 组预注册在线实验**（SWE-bench Verified，Qwen3-Coder-30B-A3B）：解题率与 eager masking 差 −1.4 分（CI −3.4~+0.6），合并 5 组后差距被排除 >2 分
- 结论翻译成实践：**缓存折扣 ≥10× 就别每步编辑，几十轮以内的会话干脆别编辑**

**标签**: #Agent #Inference #PrefixCache #ContextEngineering #CostOptimization
**链接**: https://arxiv.org/abs/2612.28038

---

### 🔬 Cirrus-Search-35B - 自造题 + 异步 RL，35B 打穿搜索 Agent SOTA

**项目概述**: Google Cloud AI + Georgia Tech。搜索 Agent 训练三大痛点：live search 太贵（5 万条 200 步 rollout 就要 1 万美元）、好题难造、长 rollout 拖死 group 更新。解法是"策略引导的任务合成"：本地搜索环境提供廉价假 live web，证据图给线索，**当前策略的搜索表现反过来决定题目难度**，然后题目与策略交替迭代。

**核心亮点**:
- **BrowseComp-Plus 固定语料 95.5%**，公开榜单当前最高；BrowseComp（live）**85.6%**、HLE 带工具 55.4%、DeepSearchQA 88.0%、WideSearch 79.5%
- **多智能体 35B-M**（同 checkpoint 驱动 2 搜索 + 1 verifier）：89.1% / 59.4% / **90.9%**
- **6.45 亿文档本地环境**（FineWeb + Wikipedia，约 5TB，三套 BM25 + 加权 RRF + LLM 重排），search 中位延迟 2.5s，训练零 live API 费用
- **训练曲线 17.5% → 46.8%(SFT) → 69.6%(RL1) → 73.1%(RL2)**，题目难度始终贴着策略能力前沿
- **outcome-gated reward**：私有 checklist 只在答案正确时计分——作者自曝不加门控时模型会只刷辅助分不动正确率

**标签**: #Agent #RAG #AgenticRAG #Search #RL #SelfImprovement
**链接**: https://arxiv.org/abs/2612.28290

---

### 🔬 DeepSeek Harness - everything-is-a-plugin 的开源 Agent 运行时

**项目概述**: DeepSeek 官方开源的 Agent harness，构建在 Cordis 编程范式（arXiv:2608.25512）之上，核心主张"一切皆插件"：**没有任何特权内核**，连 agent loop 本身都是可替换插件（扩展只依赖 `agent` 契约，不依赖 `agent-loop` 实现）。

**核心亮点**:
- **297,151 stars / 37,397 forks**（4 个月从零起），TypeScript，MIT，Open Issues 0
- **61 个包**，40+ 模型可见工具（bash/pwsh/持久 PTY、apply_patch、glob+grep（内置 ripgrep）、terminal_*、lsp、web_search/fetch、stagehand 浏览器、run_code、ask_user、MCP resources、subagent/subagent_fork、team_task_*、schedule、goal、plugin_manager/market、worktree、exec host 切换…）
- **工具契约严格分离**：模型可见 `ToolSchema` 用显式白名单投影，`output`/`execute`/`timeoutMs` 等内部字段**绝不允许泄漏到模型请求**
- **事件溯源会话日志是唯一真相源**，Agent 创建失败全事务回滚，`AgentHandle.dispose()` 被设计成一项"能力"
- 工具目录**自动生成 + CI 完整性守卫**（glob `packages/*/tool-*`，缺一个就失败）；提供 Web UI / Desktop / Python SDK / CLI 四种前端
- 官方自陈**未经安全审计，不得视为生产就绪**

**标签**: #Agent #Plugin #MCP #ToolUse #MultiAgent #Harness #Ecosystem
**链接**: https://github.com/deepseek-ai/deepseek-harness

---

## 本轮方法论提醒

- LazySweep 与前缀缓存抖动那篇（Prefix-Cache Thrashing）是同一问题的两面：那篇讲 serving 侧抖动，这篇讲 harness 侧编辑时机，两篇一起读才完整
- 本轮 GitHub 候选中 `affaan-m/ECC`（324k 星）与 `DietrichGebert/ponytail`（215k 星）也很有价值，但与已报告的 DeepSeek Harness 同属 harness/技能类，本轮只取其一以控信息量
