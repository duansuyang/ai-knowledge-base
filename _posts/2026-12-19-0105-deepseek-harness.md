---
title: "DeepSeek Harness：everything-is-a-plugin 的开源 Agent 运行时，29.7k 星与 61 个包"
date: 2026-12-19
time: "01:05"
source: GitHub
url: https://github.com/deepseek-ai/deepseek-harness
paper_url: https://arxiv.org/abs/2608.25512
github_url: https://github.com/deepseek-ai/deepseek-harness
tags: [#Agent, #Plugin, #MCP, #ToolUse, #MultiAgent, #Harness, #Ecosystem]
---

# DeepSeek Harness — Everything is a Plugin

## 1. 项目概述

### 1.1 项目名称
**DeepSeek Harness**（命令行 `dsh`）— DeepSeek AI 官方开源的 Agent 运行时 / harness

### 1.2 一句话概述
基于 Cordis 的"一切皆插件"架构，把会话日志、工具注册、子智能体、团队协作、MCP、Skills 全部做成可插拔包的开源 Agent 运行时。

### 1.3 详细描述
DeepSeek Harness 是 DeepSeek 官方开源的 Agent harness，运行在一个叫 **Cordis** 的编程范式之上（论文《A Programming Paradigm for Spatiotemporal Composability》，arXiv:2608.25512）。它的核心主张是"**Everything is a Plugin**"：整个运行时没有任何特权内核，所有能力——包括 agent 循环本身——都以插件包形式装载、卸载、组合。

它不只是 CLI：`npx @deepseek-ai/dsh web` 直接拉起 Web UI（默认 127.0.0.1:3080），另有 Desktop 形态、Python SDK、CLI 客户端三种前端，共用同一运行时。

### 1.4 所属领域
- [x] Agent/IAG（harness、插件化工具、MCP、子智能体、团队协作）
- [x] 其他：开发者生态 / 运行时架构
- [ ] RAG / LLM 预训练 / 多模态 / RL

### 1.5 标签
`#Agent` `#Plugin` `#MCP` `#ToolUse` `#MultiAgent` `#Harness` `#Ecosystem`

---

## 2. 项目来源

| 链接类型 | URL |
|---------|-----|
| 仓库 | https://github.com/deepseek-ai/deepseek-harness |
| 文档站 | https://deepseek-harness.github.io/deepseek-harness/ |
| Cordis 论文 | https://arxiv.org/abs/2608.25512 |
| Cordis 仓库 | https://github.com/cordiverse/cordis |

- 创建时间：2026-08-13；最近推送：2026-12-17
- 发现日期：2026-12-19（GitHub Trending）
- Stars：**297,151** | Forks：37,397 | Watchers：1,206 | Open Issues：0
- 语言：TypeScript | 许可：MIT
- Topics：`ai-agents`、`cordis`、`dsh`、`dsh-plugin`
- 最新版本：`v0.3.0-rc.4`（2026-12-17），此前已发布 rc.1 / rc.2 / rc.3 与 alpha.1
- 组织：DeepSeek AI

---

## 3. 项目优势

### 3.1 核心创新点

#### 创新点 1: Everything is a Plugin — 无特权内核
- **描述**：运行时没有"核心代码"。`packages/core/agent-loop` 只是 `Agent` 契约的**一种默认实现**；扩展插件只依赖 `agent` 包，永远不直接依赖 `agent-loop`，因此循环本身可替换。文档明确写死了这条依赖规则。
- **为什么重要**：绝大多数 Agent harness 的功能是硬编码在主循环里的（Claude Code、Codex CLI 都是如此），加一个工具要改主干。dsh 把"加能力"降级成"装一个包"。
- **对比现有方法**：Claude Code / Codex CLI / Aider 都是巨型单仓主干；dsh 的能力以 `packages/*` 形式独立演进。

#### 创新点 2: 事件溯源的会话日志是唯一真相源
- **描述**：一个 turn 的完整流程是：driver 领 prompt → 在 session log 上开 turn → 通过 system-prompt 装配请求前缀、从 log 派生历史 → 流式返回模型响应 → 经工具注册表分发工具调用 → 把每个模型可见的事实追加回 log，下一步再从 log 派生。日志是 append-only 的事件流。
- **为什么重要**：Agent 的"上下文"因此天然可审计、可查询、可分叉（fork 出一个子 Agent 并带上父的前 N 条事件）。
- **对比现有方法**：多数 harness 的上下文是一段拼接的 prompt 字符串，无法结构化回溯。

#### 创新点 3: 工具的"投影契约"——模型看到的 schema 与执行契约严格分离
- **描述**：`ToolDefinition` 强制包含一个 canonical output 契约（`ToolOutputDefinition`：JSON Schema + 纯投影函数 `render` + 可重放的 `presentationMeta`）。`projectToolSchema()` 用显式白名单构造模型可见的 `ToolSchema`，`output`/`execute`/`finalizeContent`/`timeoutMs`/`isConcurrencySafe` 等**绝不允许泄漏到模型请求里**。
- **为什么重要**：这是"工具输出可被模型安全消费"的形式化保证，也是做 MCP / 远程工具 / 嵌套调用时最容易出错的地方。
- **对比现有方法**：多数 harness 直接把工具返回的原始 JSON 塞给模型，模型看到内部字段甚至内部错误信息。

#### 创新点 4: 覆盖面极广的内置工具目录
- **描述**：仓库内 `packages/*/tool-*` 有 40+ 个模型可见工具，官方维护一份**自动生成的工具目录**（`docs/tool-catalog.md`）。生成器会**真实启动每个工具插件**读 `ctx.tools.getAll()`（因为 schema 有运行时展开的枚举、拼接的描述、配置驱动的名字），并有一个完整性守卫 glob `packages/*/tool-*`，任何新工具缺失就 CI 失败。

工具覆盖：bash / pwsh（Windows）/ 持久 PTY 版本、`apply_patch`+`edit`+`read`+`write`+`read_image`、`glob`+`grep`（内置打包 ripgrep）、六个 `terminal_*`、`lsp`、`web_search`+`web_fetch`、`stagehand_*`（浏览器）、`run_code`（PTC 程序化工具调用）、`ask_user_question`、`todo_write`、`schedule_*`、`goal` 工具、MCP resources 工具、`subagent` / `subagent_fork` / `interrupt_agent` / `wait_agent` / `send_message`、`team_task_*`、IM 工具（飞书/Slack 类）、`document_convert/render`、`present`、`plugin_manager` / `plugin_market`、`cordis_inspect`、worktree 切换（`enter_worktree`/`exit_worktree`）、执行主机切换（`change_host`/`list_host`）。

### 3.2 技术优势

| 优势类别 | 具体优势 | 量化指标 |
|---------|---------|---------|
| 社区热度 | 开源 Agent harness 中罕见的体量 | **297,151 stars** / 37,397 forks |
| 模块化 | 独立包数量（packages/ 一级目录） | **61 个** |
| 可组合性 | Cordis 插件式组合，无需改内核 | 61 包全部可插拔 |
| 文档质量 | 架构文档 + 每个子系统的专门页面 + 自动生成工具目录 | 100+ 文档页，含中英双语 |
| 前端形态 | 一套运行时，三种前端 | Web UI / Desktop（Electron）/ Python SDK + CLI |
| 生态 | 插件发现机制 | `dsh-plugin` topic + `plugin_manager` / `plugin_market` 工具 |

### 3.3 应用场景
1. **自建 Agent 运行时**：想要"自己的 Claude Code"但不想从主干改起 → 装包组合
2. **企业内部 Agent 平台**：用 plugin market 管理内部工具，统一走 `ToolDefinition` 契约
3. **多 Agent / 团队协作**：内置 subagent 树、共享 task board（`team_task_*`）、跨会话消息

### 3.4 适用人群
- [x] 开发者（想搭 Agent harness / 接 MCP / 写插件）
- [x] 研究人员（Agent 运行时架构、上下文与工具契约）
- [x] 企业/产品经理（Agent 平台化）
- [ ] 学生/学习者

---

## 4. 技术细节

### 4.1 核心架构

#### 4.1.1 架构名称
**Cordis 插件式时空可组合运行时**（Everything is a Plugin）

#### 4.1.2 架构描述

整个运行时是一棵插件树，每个插件通过 `ctx.<service>` 拿到它依赖的能力服务，而不是直接 import 别的包的实现。核心包：

| 包 | 职责 |
|----|------|
| `scope/` | 无依赖的基础库（`createScope`/`scopeOf`/`scopeTarget`），位于模块图最底层以避免循环依赖 |
| `session/` | 事件溯源的会话日志，唯一真相源 |
| `system-prompt/` | 系统提示装配 |
| `tool-registry` / `tools` | 工具注册表与工具管道 |
| `agent/` | `Agent` 公共契约（handle、生命周期、路由） |
| `agent-loop` | `Agent` 契约的默认实现（可替换） |
| `llm/` | `Message`/`ContentBlock`/`StreamChunk`/模型请求等对话词汇 |
| `bundle/` | 产品组合：`dsh-base` 是默认产品组合，`dsh-sdk-minimal` 是更小的独立树 |

**Agent 生命周期与所有权**：`ctx.agents.create()` 建会话+Agent，返回一个 `AgentHandle`——`dispose()` 本身被设计为**一项能力（CAPABILITY）**：只有持有 handle 的消费者能拆掉这个 Agent；注册的 factory provider 是结构性 owner。创建失败（setup 抛错、commit 抛错、owner 提前 dispose）会完整回滚事务：移除 Session、保留已恢复的 pending input 与已存事件。

**Agent 句柄**：`Agent` 是所有插件（UI、hooks、编排器）对齐的编程面。统一的 `send` 方法直接暴露目标路由与唤醒路由；`followup`、`steer`、`inject` 是固定预设别名。

**工具管道**：`ToolDefinition` = 模型可见 `ToolSchema` + 强制的 canonical output 声明 + `execute` + 仅宿主可见的调度元数据 + 可选的 final-content 回调 + 可选 UI 呈现器。执行必须遵守 `exec.signal`（取消信号）与上下文延迟；异步工作需在其拥有的工作静止后才 settle。

**PTC（Programmatic Tool Calling）**：`run_code` 只向模型暴露一个工具，PTC 根注册表里声明该作用域提供的其他工具并生成 TypeScript SDK。程序绑定按提交顺序进入受保护的工具管道，并发安全的调用体最多重叠 `maxParallelSubCalls`，嵌套结果与外层程序保持链接；超时会终止程序。

**插件市场与运行时自省**：`plugin_manager` / `plugin_market` 工具让模型可以自己装插件；`cordis_inspect` 是只读的运行时自省工具，可查 provider 目录或已声明方法。文档明确写着"把持久化改动写成 bundle 并用 plugin_manager 安装"。

### 4.2 技术栈

| 类别 | 技术/工具 |
|------|----------|
| 语言/运行时 | TypeScript / Node.js |
| 插件框架 | Cordis（arXiv:2608.25512） |
| 构建 | pnpm（monorepo, `packages/*`） |
| 工具打包 | 内置 `@vscode/ripgrep` |
| 浏览器 | Stagehand（`stagehand_*` 工具） |
| 前端 | Web UI、Electron Desktop、Python SDK、CLI 客户端 |
| 许可 | MIT |

### 4.3 开源相关
- 开源代码：✅ 完整 MIT 开源
- 开源模型：不适用（运行时）
- 数据集：不适用
- API：本地服务 + SDK，无托管 API

### 4.4 安全声明（官方 SAFETY.md）
项目明确声明：**未经安全审计，不得视为安全或生产就绪**。它能执行模型生成的代码与命令、加载第三方插件、访问网络/进程/凭据/文件；沙箱、审批提示与权限控制只能降低风险，**不保证隔离**。建议以最小权限运行、优先使用一次性虚拟机/容器、保留备份、审阅插件与命令。

---

## 5. 实验与生态观察

这个项目没有论文式的 benchmark，它的数据是**生态与工程指标**：

| 指标 | 数值 | 说明 |
|------|------|------|
| Stars / Forks | 297,151 / 37,397 | 4 个月内从零到近 30 万星 |
| 创建 → 最新推送 | 2026-08-13 → 2026-12-17 | 约 4 个月 |
| 版本节奏 | alpha.1 → rc.1 → rc.2 → rc.3 → rc.4 | 12 天内 4 个 rc，迭代极快 |
| 包数量 | 61 | 覆盖 session/agent/tools/mcp/skills/subagent/team/worktree/schedule/... |
| 模型可见工具 | 40+ | 目录自动生成 + CI 完整性守卫 |
| 文档子系统页 | 100+ | 中英双语 |
| Open Issues | 0 | 用 Discussions 承接反馈 |

值得注意的生态信号：官方用 `dsh-plugin` topic 做插件发现，仓库里内置 `plugin_market` 与 `plugin_manager` 工具——**Agent 自己能装插件**这条线，与同期 Codex 插件生态（65 个官方插件）是同一波趋势。

---

## 6. 资源与链接

| 资源类型 | 链接 | 说明 |
|---------|------|------|
| 仓库 | https://github.com/deepseek-ai/deepseek-harness | MIT 开源 |
| 文档 | https://deepseek-harness.github.io/deepseek-harness/ | 官方文档站 |
| Cordis 论文 | https://arxiv.org/abs/2608.25512 | 底层编程范式 |
| Cordis 仓库 | https://github.com/cordiverse/cordis | 插件框架本体 |
| Discord | https://discord.gg/4MrtZUhpxg | 社区 |
| Discussions | https://github.com/deepseek-ai/deepseek-harness/discussions | 反馈渠道 |

### 相关项目

| 项目 | 相关性 |
|------|--------|
| Claude Code | 闭源对照，架构路线相反（主干式） |
| OpenAI Codex 插件生态（65 个官方插件） | 生态层面对照 |
| OpenCode | 开源 harness 对照 |

---

## 7. 总结与评价

### 7.1 项目评分

| 维度 | 评分 | 说明 |
|------|------|------|
| 创新性 | ⭐⭐⭐⭐⭐ | "无特权内核 + 一切皆插件"的 Agent 运行时范式 |
| 实用性 | ⭐⭐⭐⭐☆ | 功能面极广，但仍是 developer preview |
| 实验完整性 | ⭐⭐⭐☆☆ | 无 benchmark，靠工程与生态指标 |
| 代码质量 | ⭐⭐⭐⭐⭐ | 61 个包、类型化契约、自动生成并 CI 校验的工具目录 |
| 文档清晰度 | ⭐⭐⭐⭐⭐ | 架构文档 + 逐子系统文档 + 中文版 |

### 7.2 综合评价
DeepSeek Harness 是目前开源 Agent harness 里**架构野心最大**的一个。它的赌注是：Agent 运行时的能力面会持续膨胀（工具、浏览器、终端、子智能体、团队、IM、文档、定时任务……），而每加一项就改一次主干的模式必然崩溃——所以把内核本身也做成可替换插件，扩展只依赖 `agent` 契约而非 `agent-loop` 实现。

它的工程亮点集中在"契约"上：工具的模型可见 schema 与 canonical output 声明严格分离、事件溯源会话日志作为唯一真相源、Agent 创建失败的全事务回滚、权限预设与审批作为独立子系统。这些是"造过 harness 的人才知道痛在哪"的细节。

风险也很明确：项目自己写明**未经安全审计**，而它具备执行任意代码、加载第三方插件、访问凭据的能力；同时 12 天内连发 4 个 rc 意味着**破坏性变更频繁**。社区热度惊人（近 30 万星、0 open issue），但 star 数与生产可用性之间没有必然联系。

### 7.3 值得关注的点
1. **插件契约即接口**：想接 dsh 生态，写一个实现 `ToolDefinition` 的插件就够了，且模型可见 schema 有 CI 保证不泄漏内部字段
2. **PTC（run_code）是新的工具范式**：不再逐个调工具，而是让模型写程序调用一组工具，嵌套结果自动关联
3. **Agent 自装插件**：plugin_manager + plugin_market 让"能力自举"成为 harness 的一等公民，与 Agentic RAG 的思路同源

### 7.4 下一步建议
- **如果你是开发者**：从 `dsh-sdk-minimal` 起手（比默认产品组合小），先写一个最小 `ToolDefinition` 插件熟悉契约
- **如果你是研究者**：对照 Cordis 论文（arXiv:2608.25512）与本文的"无特权内核"，看这套组合语义是否真的支撑了 61 个包的共存
- **如果你是企业**：可以借鉴其工具输出契约与审批/沙箱子系统设计，但**不要**直接把它当生产组件上生产——先看 SAFETY.md

---

## 8. 附录

### 8.1 术语表

| 术语 | 定义 |
|------|------|
| dsh | DeepSeek Harness 命令行 |
| Cordis | 支撑 dsh 的插件式时空可组合编程框架 |
| Everything is a Plugin | 无特权内核，所有能力（含 agent loop）皆为可插拔包 |
| ToolDefinition | 模型可见 schema + canonical output 契约 + 执行函数的工具三元组 |
| ToolOutputDefinition | 工具输出的强类型契约：JSON Schema + 纯投影 render |
| PTC | Programmatic Tool Calling，向模型只暴露 run_code 的程序化工具调用 |
| AgentHandle | 含 dispose() 能力的 Agent 所有权句柄 |
| bundle | 一组插件的组合，即一份可安装的产品形态 |
| session log | 事件溯源的追加式会话日志，运行时唯一真相源 |

### 8.2 参考文献
1. DeepSeek AI — *DeepSeek Harness: Everything is a Plugin* — 2026
2. Cordis — *A Programming Paradigm for Spatiotemporal Composability* — arXiv:2608.25512

### 8.3 更新日志

| 日期 | 更新内容 |
|------|---------|
| 2026-12-19 | 首次创建 |
