---
title: "OpenAI Plugins：65 个官方 Codex 插件，把 MCP + Skills + Agents 打包成生态"
date: 2026-12-19
time: "00:35"
source: GitHub
url: https://github.com/openai/plugins
paper_url: ""
github_url: https://github.com/openai/plugins
tags: [#Agent, #MCP, #Skills, #ToolUse, #Ecosystem]
---

# OpenAI Plugins — Codex 官方插件生态

## 1. 项目概述

### 1.1 项目名称
**openai/plugins** — OpenAI 官方 Codex 插件精选集

### 1.2 一句话概述
一个仓库里放 65 个官方 Codex 插件，把 MCP 服务器、Skills、Sub-agents、Hooks、UI 资产统一打包成一套可安装的 Agent 能力生态。

### 1.3 详细描述
这个仓库不是某个单点技术，而是 OpenAI 把"**Agent 能力如何被生态化**"这件事公开化的一次完整实践。每个插件是一个自包含目录，标准结构包括：`.codex-plugin/plugin.json`（清单）、`skills/`（技能说明）、`.mcp.json`（MCP 服务器）、`agents/`（子智能体定义）、`commands/`（斜杠命令）、`hooks.json`（生命周期钩子）、`assets/`（图标与素材）、`.app.json`（应用型界面）。

覆盖范围从生产力到创意生产到安全：Linear、Notion、Slack、GitHub、Gmail、Calendar、Drive、Dropbox、Box 类的协作面；Figma、Canva、Remotion、Chatcut、Hyperframes、Creative Production 类的设计/视频面；Vercel、Netlify、Cloudflare、Expo、Shopify、Stripe 类的开发部署面；Codex Security、Daybreak Red Team、Defense Factory 类的安全面；以及 Zotero、Life Science Research、Public Equity Investing 类专业研究面。

### 1.4 所属领域
- [x] Agent/IAG（MCP、Skills、Sub-agents、Hooks、插件化能力）
- [x] 其他：开发者生态 / 工具链
- [ ] RAG / LLM / 多模态 / RL

### 1.5 标签
`#Agent` `#MCP` `#Skills` `#ToolUse` `#Ecosystem`

---

## 2. 项目来源

| 链接类型 | URL |
|---------|-----|
| 仓库 | https://github.com/openai/plugins |
| 默认市场清单 | `.agents/plugins/marketplace.json` |

- 创建时间：2026-03-04；最近推送：2026-12-18
- 发现日期：2026-12-19（GitHub Trending 日榜，JavaScript）
- Stars：11,875 | Forks：1,397 | Open Issues：10
- 组织：OpenAI

---

## 3. 项目优势

### 3.1 核心创新点

#### 创新点 1: 一套统一的插件契约
- **描述**：所有第三方能力用同一套目录约定暴露——`plugin.json` 声明身份与能力（`capabilities: Interactive/Read/Write`）、`skills` 声明指令、`agents` 声明子智能体、`.mcp.json` 声明工具来源、`hooks.json` 声明生命周期介入点。
- **为什么重要**：MCP 只解决"工具怎么连"，Skills 只解决"怎么教"，插件契约把**教学 + 工具 + 角色 + 生命周期**打成一个可安装单元。
- **对比现有方法**：Claude Code 的 skills/marketplace 生态与 Codex 的 plugin 生态此前各自为政，这套 manifest 把边界定清楚（何时用 skill、何时开 sub-agent、何时走 MCP 何时用 hook）。

#### 创新点 2: 一个插件内多层次的能力面
- **描述**：以 Figma 插件为例，`skills/` 下有 12 个技能（design-to-code、code-connect、generate-design、generate-diagram、generate-library、implement-motion、use-figjam、use-motion、use-slides 等），`agents/` 下有 4 个专职子智能体（design-parity-review-agent、design-system-rules-agent、figma-code-connect-agent、figma-implementation-agent），`.mcp.json` 指向官方 Figma MCP 端点。
- **为什么重要**：**技能是知识，子智能体是角色，MCP 是手**。同一个 SaaS 接入点可以承载"读设计稿"（MCP）、"知道怎么做对"（skill）、"专门做设计一致性审查"（sub-agent）三种不同粒度的抽象。
- **对比现有方法**：多数 MCP 接入只给工具不给知识，结果模型会调用工具但不知道工具输出该如何解读。

#### 创新点 3: 官方审核 + 双市场分发
- **描述**：仓库即默认市场（`.agents/plugins/marketplace.json`），API key 登录用户有独立市场 `api_marketplace.json`；每个插件带 `policy.installation` 与 `policy.authentication`（ON_INSTALL 时安装即触发鉴权）。
- **为什么重要**：鉴权在安装时完成而非运行时临时弹窗，插件的可执行面与授权面被前置对齐；双市场让企业版与开发者版可以分发不同的插件集合。

### 3.2 技术优势

| 优势类别 | 具体优势 | 量化指标 |
|---------|---------|---------|
| 规模 | 官方精选插件数 | **65 个** |
| 热度 | Stars / Forks | **11,875 / 1,397** |
| 覆盖 | 集成 SaaS 数 | 60+ 个（Slack/Notion/Figma/GitHub/Vercel/Stripe/Shopify 等） |
| 规范 | 每插件可声明的能力面 | Interactive / Read / Write 三档 |
| 可维护性 | 独立版本号 | 如 figma v2.0.20，plugin.lock.json 锁定依赖 |

### 3.3 应用场景

1. **企业内部能力封装**：把内部 API / 脚本 / 规范写成插件，让全员 Agent 统一接入
2. **设计到代码流水线**：Figma → Code Connect → design system rules 一条链
3. **安全能力即插即用**：Codex Security、Daybreak Red Team 作为标准插件接入

### 3.4 适用人群

- [x] 开发者（Codex 用户、插件作者）
- [x] 企业/产品经理（能力标准化分发）
- [ ] 研究人员

---

## 4. 技术细节

### 4.1 核心方法/架构

#### 4.1.1 插件目录结构

```
plugins/<name>/
├── .codex-plugin/plugin.json   # 身份清单: name/version/description/skills/apps/interface
├── .app.json                   # 应用型界面（可选）
├── .mcp.json                   # MCP 服务器声明
├── skills/<skill-name>/        # 技能说明（SKILL.md + 引用资料）
├── agents/<agent>.md           # 子智能体定义
├── commands/                   # 斜杠命令
├── hooks.json                  # 生命周期钩子
├── scripts/                    # 可执行脚本
├── assets/                     # 图标与素材
└── plugin.lock.json            # 依赖锁定
```

#### 4.1.2 方法描述
`.codex-plugin/plugin.json` 是整个生态的契约核心。它声明插件名与版本、作者与主页、许可证、关键词，以及 `skills`（指向技能目录）、`apps`（指向应用界面）、`interface`（展示名、分类、能力面、品牌色、图标、默认提示词）。`interface.defaultPrompt` 是个很有意思的设计——它直接给出了用户可以一键触发的三条指令，等于把"这个插件能干嘛"直接嵌进 UI。

`marketplace.json` 则定义分发层：每个条目给出 `name`、本地 `path`、`policy.installation`（AVAILABLE 等）、`policy.authentication`（ON_INSTALL 表示安装即鉴权）以及 `category`（Productivity / Creativity 等）。

#### 4.1.3 关键技术

| 技术组件 | 说明 | 来源/参考 |
|---------|-----|----------|
| plugin.json | 插件身份与能力声明 | 仓库规范 |
| .mcp.json | MCP 服务器（http 类型 + oauth_resource） | MCP 规范 |
| skills/ | 指令型知识（SKILL.md） | Agent Skills |
| agents/ | 子智能体角色定义 | 多智能体 |
| hooks.json | 生命周期钩子 | 扩展点 |
| marketplace.json | 分发与策略 | 仓库 |

### 4.2 技术栈

| 类别 | 技术/工具 |
|------|----------|
| 仓库语言 | JavaScript / TypeScript |
| 插件结构 | JSON manifest + Markdown 指令 |
| 工具协议 | MCP（http + OAuth） |
| 承载 Agent | Codex（支持 /plugin marketplace add） |

### 4.3 开源相关

| 项目 | 状态 |
|------|------|
| 开源代码 | [x] 已开源（部分插件为 LicenseRef-* 专有许可） |
| 插件数量 | 65 |
| 生态 | Codex + Claude Code 均有对应安装路径 |

---

## 5. 实验与生态观察

### 5.1 插件全景（部分）

| 类别 | 代表插件 |
|------|---------|
| 生产力 | linear, notion, slack, gmail, google-calendar, google-drive, dropbox, microsoft-teams, zoom, clickup, monday-com, asana 类 |
| 创意 | figma, canva, remotion, chatcut, hyperframes, creative-production, higgsfield, product-design, magicpath |
| 开发 | build-web-apps, build-ios-apps, build-macos-apps, expo, vercel, netlify, cloudflare, shopify, stripe, github, sentry, coderabbit, temporal |
| 数据 | datadog, mixpanel-panel, posthog, airtable, analytics 类 |
| 安全 | codex-security, daybreak-red-team, defense-factory |
| 研究 | zotero, life-science-research, public-equity-investing, consensus, ngs-analysis, boltz-api-cli |

### 5.2 案例分析：Figma 插件的"四层抽象"

- 输入："Inspect a Figma design and implement it in code"
- 执行路径：MCP（Figma 官方 MCP 端点）拉取设计 → Skill（`figma-design-to-code`）提供设计到代码的规则 → Sub-agent（`figma-implementation-agent` / `figma-code-connect-agent`）承担专门角色 → Review（`design-parity-review-agent`）做还原度审查
- 评价：同一条流水线同时具备"能连的接口""知道怎么做的知识""专职角色""审查关卡"，这正是单接一个 MCP 做不到的

### 5.3 局限性分析

1. **平台绑定**：manifest 是 Codex 专有格式，跨 Agent 平台迁移需人工适配
2. **质量不均**：65 个插件由不同厂商维护，深度与稳定性差异大（部分仅是薄封装）
3. **鉴权前置的代价**：ON_INSTALL 触发鉴权，对企业批量部署需要额外的凭据管理方案
4. **安全面扩大**：一次安装即引入外部 MCP 端点 + hooks 钩子 + 可执行脚本，供应链风险需单独评估

---

## 6. 资源与链接

| 资源类型 | 链接 | 说明 |
|---------|------|------|
| 仓库 | https://github.com/openai/plugins | 65 个官方插件 |
| 安装 | `codex plugin marketplace add Leonxlnx/cinetic` 等（示例） | 插件安装命令 |

### 相关项目

| 项目 | 相关性 |
|------|--------|
| Anthropic Skills | 同源的 Skill 生态实践 |
| obra/superpowers | 社区技能包（已收录） |

---

## 7. 总结与评价

### 7.1 项目评分

| 维度 | 评分 | 说明 |
|------|------|-----|
| 创新性 | ⭐⭐⭐⭐ | 契约设计有想法，但把多个既有抽象打包本身不新 |
| 实用性 | ⭐⭐⭐⭐⭐ | 直接可用，65 个集成开箱即用 |
| 实验完整性 | ⭐⭐ | 无实验，生态项目 |
| 代码质量 | ⭐⭐⭐⭐ | 结构规范，CI 有 plugin-eval |
| 文档清晰度 | ⭐⭐⭐⭐ | README 简明，细节在每个插件内 |

### 7.2 综合评价
openai/plugins 本身不是一个算法创新，但它作为**行业信号**值得关注：它等于官方宣布"Agent 能力的最小可分发单元是插件，而不是 MCP server 或 prompt"。manifest 里同时容纳 skills、agents、mcp、hooks、commands、apps 六种面，说明厂商认定这些抽象需要被打包共存才能形成完整工作流——这与此前开源社区"MCP 是万能接口"的叙事形成对比。

技术含量最集中的地方是 `interface` 段：能力面三档（Interactive/Read/Write）、品牌色、图标、默认提示词，这套东西让插件能在产品界面里被当作"能力"而不是"脚本"来呈现。三种能力面的划分尤其有价值——Write 类插件（Notion、Shopify、Stripe）应当被区别对待地做权限与审计。

风险点也很实际：`hooks.json` 加可执行脚本加外部 MCP 端点，等于每个插件都是一条供应链入口，而仓库没有把安全审查放在显要位置（虽然存在 codex-security 插件，但那是给 Agent 用的工具，不是给插件市场用的准入机制）。对企业批量接入，建议先在沙箱里过一遍。

### 7.3 值得关注的点

1. **plugin.json 同时容纳六种能力面**：说明 Agent 生态正在收敛到"复合能力包"形态
2. **能力面三档划分**：为插件市场提供了权限分级的基础抽象
3. **superpowers 也进了官方市场**：社区技能包被官方收编，技能标准化进程加速

### 7.4 下一步建议

- **如果你是开发者**：照着 `plugin.json` + `skills/` + `.mcp.json` 三件套写一个内部插件，接口成本比接裸 MCP 低得多
- **如果你是企业**：把内部 API 按这套契约封成插件，配合 ON_INSTALL 鉴权做统一权限管理
- **如果你是研究者**：跟踪 OpenAI/Claude 的技能与插件标准是否趋同——趋同意味着"Agent 能力包"会成为一个独立于模型层的标准层

---

## 8. 附录

### 8.1 术语表

| 术语 | 定义 |
|------|------|
| Codex Plugin | 以 `.codex-plugin/plugin.json` 为清单的可安装 Agent 能力包 |
| marketplace.json | 插件分发清单，声明插件路径、策略与分类 |
| capability face | Interactive/Read/Write 三档能力声明 |
| ON_INSTALL policy | 安装时触发鉴权而非运行时弹窗 |

### 8.2 参考资料

1. openai/plugins - OpenAI - 2026 - https://github.com/openai/plugins
2. Model Context Protocol 规范 - Anthropic / MCP - 2024-

### 8.3 更新日志

| 日期 | 更新内容 |
|------|---------|
| 2026-12-19 | 首次创建 |
