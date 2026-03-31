<div align="center">

<sup>[English](README.md) · **[中文](README.zh-CN.md)**</sup>

# Claude Code — 泄露源码

**Anthropic Claude Code CLI 完整 TypeScript 源码 · 架构深度解析**

<br>

[![TypeScript](https://img.shields.io/badge/TypeScript-512K%2B_行代码-3178C6?style=flat-square&logo=typescript&logoColor=white)](#-技术栈)
[![Bun](https://img.shields.io/badge/运行时-Bun-f472b6?style=flat-square&logo=bun&logoColor=white)](#-技术栈)
[![React + Ink](https://img.shields.io/badge/UI-React_19_%2B_Ink-61DAFB?style=flat-square&logo=react&logoColor=black)](#-技术栈)
[![Files](https://img.shields.io/badge/~1,900_文件-仅源码-555?style=flat-square)](#-目录结构)
[![Tools](https://img.shields.io/badge/44%2B-Agent_工具-e8b98a?style=flat-square)](#-工具系统)
[![Commands](https://img.shields.io/badge/85%2B-斜杠命令-a78bdb?style=flat-square)](#-命令系统)
[![Services](https://img.shields.io/badge/23-子系统-7cc9a0?style=flat-square)](#-服务层)
[![MCP](https://img.shields.io/badge/MCP-Explorer_Server-blueviolet?style=flat-square)](#-mcp-探索服务器)
[![npm](https://img.shields.io/npm/v/claude-code-explorer-mcp?label=npm&color=cb3837&style=flat-square&logo=npm)](https://www.npmjs.com/package/claude-code-explorer-mcp)

<br>

> 原始未修改的泄露源码保存在 [`backup` 分支](https://github.com/nirholas/claude-code/tree/backup)。

<br>

| | |
|:---|:---|
| **泄露日期** | 2026-03-31 |
| **语言** | TypeScript (strict 模式) |
| **运行时** | [Bun](https://bun.sh) |
| **终端 UI** | [React 19](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) (自定义 Reconciler) |
| **规模** | ~1,900 文件 · 512,000+ 行代码 |

</div>

<br>

---

<br>

## 目录

- [泄露始末](#泄露始末)
- [架构总览](#-架构总览)
  - [系统架构](#系统架构)
  - [查询管线](#-查询管线)
  - [权限系统](#-权限系统)
  - [Agent 协调](#-agent-协调)
  - [渲染管线](#-渲染管线)
- [工具系统](#-工具系统)
- [命令系统](#-命令系统)
- [服务层](#-服务层)
- [核心文件](#-核心文件)
- [技术栈](#-技术栈)
- [设计模式](#-设计模式)
- [目录结构](#-目录结构)
- [详细文档](#-详细文档)
- [MCP 探索服务器](#-mcp-探索服务器)
- [参与贡献](#参与贡献)

<br>

---

<br>

## 泄露始末

[Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice) 发现 Claude Code 发布的 npm 包中包含一个 `.map` 文件，该文件引用了完整的、未混淆的 TypeScript 源码 —— 可从 Anthropic 的 R2 存储桶下载 zip 压缩包获取。

> **"Claude Code 源码通过 npm registry 中的 map 文件泄露了！"**
>
> — [@Fried_rice, 2026 年 3 月 31 日](https://x.com/Fried_rice/status/2038894956459290963)

<br>

---

<br>

## 🏗 架构总览

### 系统架构

> 从 CLI 入口到外部接口的六层架构 —— Agent 协调、渲染管线和 Zustand 状态管理作为横切面侧车。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-overview.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-overview.svg">
    <img alt="系统架构" src="docs/assets/architecture-overview.svg" width="100%">
  </picture>
</p>

<table>
<tr>
<td width="120"><strong>L0 入口</strong></td>
<td><code>cli.tsx</code> — 快速路径检测：<code>--version</code>、<code>daemon</code>、<code>bridge</code>、CCR 模式。快速路径零模块加载。</td>
</tr>
<tr>
<td><strong>L1 编排</strong></td>
<td><code>main.tsx</code>（4,684 行）— Commander.js CLI → 认证/设置初始化 → 工具/命令组装 → MCP/Agent 初始化 → REPL 或无头分发。</td>
</tr>
<tr>
<td><strong>L2 模式</strong></td>
<td><strong>REPL/TUI</strong>（React + Ink 交互式终端）或 <strong>QueryEngine</strong>（SDK/无头异步生成器，用于非交互式场景）。</td>
</tr>
<tr>
<td><strong>L3 查询循环</strong></td>
<td><code>query.ts</code> — 四阶段状态机：API 调用 → 流式响应 → 工具调度 → 继续/终止状态转换。</td>
</tr>
<tr>
<td><strong>L4 调度</strong></td>
<td><strong>工具</strong>（44+ 内建 + MCP，权限过滤）· <strong>权限</strong>（五层级联）· <strong>命令</strong>（85+ 斜杠命令）。</td>
</tr>
<tr>
<td><strong>L5 服务</strong></td>
<td>23 个子系统：API · MCP · LSP · OAuth · 分析 · 压缩 · 插件 · 记忆 · Bridge · 状态 · 等 13 个。</td>
</tr>
<tr>
<td><strong>L6 外部</strong></td>
<td>Anthropic API · MCP 服务器 · LSP 服务器 · 文件系统 · IDE Bridge · Web/OAuth。</td>
</tr>
</table>

<br>

### 🔄 查询管线

> 异步生成器驱动的四阶段状态机 —— 从上下文准备到工具执行，`tool_use` 时循环回溯，`completed` 时终止。

<p align="center">
  <picture>
    <img alt="查询管线" src="docs/assets/query-pipeline.svg" width="100%">
  </picture>
</p>

<table>
<tr><td width="160"><strong>阶段 1 — 准备</strong></td><td>构建不可变 <code>QueryConfig</code>，初始化可变 <code>State</code>，并行预取 Memory 和 Skills。</td></tr>
<tr><td><strong>阶段 2 — API 调用</strong></td><td>消息归一化，应用 token 预算，从 Claude API 流式获取响应，支持 <code>max_output_tokens</code> 恢复。</td></tr>
<tr><td><strong>阶段 3 — 工具执行</strong></td><td>工具调用分批：只读工具并行（最多 10 个），写操作串行。每批完成后应用上下文修改器。</td></tr>
<tr><td><strong>阶段 4 — 状态转换</strong></td><td><strong>继续</strong>（<code>tool_use</code> · <code>compact_retry</code> · <code>token_budget</code>）或 <strong>终止</strong>（<code>completed</code> · <code>max_turns</code> · <code>model_error</code>）。</td></tr>
</table>

<br>

### 🛡 权限系统

> 五层渐进式级联 —— 每一层都可以通过 allow/deny 决策短路。

<p align="center">
  <picture>
    <img alt="权限系统" src="docs/assets/permission-cascade.svg" width="100%">
  </picture>
</p>

| 层级 | 名称 | 说明 |
|:----:|:-----|:-----|
| **L1** | `validateInput()` | 输入 Schema 验证 — 拒绝格式错误的请求 |
| **L2** | `checkPermissions()` | 工具级权限逻辑 — 工具特定规则 |
| **L3** | Hooks | `settings.json` 预配置的 allow/deny 规则 |
| **L4** | ML 分类器 | 仅限 Bash 的安全分类器，自动审批 |
| **L5** | 用户对话框 | 交互式确认 — 最终的人工审核 |

<details>
<summary><strong>权限模式</strong></summary>

| 模式 | 行为 |
|:-----|:-----|
| `default` | 标准 — 每次工具调用都询问 |
| `auto` | ML 分类器自动审批安全操作 |
| `plan` | 只读模式 — 不允许写操作 |
| `bypassPermissions` | 跳过所有权限检查 |
| `acceptEdits` | 自动接受文件编辑操作 |
| `bubble` | 向父级 Agent 冒泡 |

**处理器**：`interactiveHandler`（REPL）· `coordinatorHandler`（Worker）· `swarmWorkerHandler`（异步 Agent）

</details>

<br>

### 🤖 Agent 协调

> 五种 Agent 类型 + 递归查询隔离 — Coordinator 通过 `AgentTool` 派发 Worker，通过 `<task-notification>` 收集结果。

<p align="center">
  <picture>
    <img alt="Agent 协调" src="docs/assets/agent-coordination.svg" width="100%">
  </picture>
</p>

| 类型 | 说明 | 关键参数 |
|:-----|:-----|:---------|
| **同步** | 内联执行，立即返回 | `run_in_background: false` |
| **异步** | 后台执行，完成时通知 | `run_in_background: true` |
| **Fork** | Git Worktree 隔离，支持并行编辑 | `isolation: 'worktree'` |
| **队友** | 共享 tmux 会话的多 Agent 团队 | `team_name` + `name` |
| **远程** | CCR 云环境执行 | `isolation: 'remote'` |

<details>
<summary><strong>上下文继承</strong></summary>

Worker 继承：`fileReadingLimits` · `toolPermissionContext` · `contentReplacementState`

每个 Worker 获得：递归 `query()` 调用 · 克隆上下文 · 过滤后的工具集 · 隔离的消息窗口 · 独立的 token 追踪。

</details>

<br>

### 🖥 渲染管线

> 自定义 React Reconciler → Yoga WASM 布局 → Screen Buffer 帧差异 → ANSI 输出，含 6 层性能优化。

<p align="center">
  <picture>
    <img alt="渲染管线" src="docs/assets/rendering-pipeline.svg" width="100%">
  </picture>
</p>

<details>
<summary><strong>REPL 组件层级</strong></summary>

```
App（上下文 Providers：AppState · StatsProvider · FpsMetrics）
└── REPL（主循环 + 状态管理）
    ├── AlternateScreen
    │   └── Box（Flex 布局）
    │       ├── VirtualMessageList（虚拟滚动 · 100+ 组件）
    │       │   ├── AssistantContent
    │       │   ├── ToolUseLoader
    │       │   └── ToolOutput
    │       └── PromptInput（模式：bash · prompt · task-notification）
    ├── PermissionRequest（覆盖层对话框）
    ├── Spinner（动画处理指示器）
    └── Notifications（通知栈）
```

</details>

<br>

---

<br>

## 🔧 工具系统

> `src/tools/` — 44+ 工具，统一 `Tool<Input, Output, Progress>` 接口，通过 `buildTool()` 工厂构建。

<table>
<tr>
<th>类别</th><th>工具</th>
</tr>
<tr>
<td><strong>文件 I/O</strong></td>
<td><code>FileReadTool</code> · <code>FileWriteTool</code> · <code>FileEditTool</code> · <code>NotebookEditTool</code></td>
</tr>
<tr>
<td><strong>搜索</strong></td>
<td><code>GlobTool</code> · <code>GrepTool</code>（ripgrep）· <code>WebSearchTool</code> · <code>WebFetchTool</code></td>
</tr>
<tr>
<td><strong>执行</strong></td>
<td><code>BashTool</code> · <code>SkillTool</code> · <code>MCPTool</code> · <code>LSPTool</code></td>
</tr>
<tr>
<td><strong>Agent</strong></td>
<td><code>AgentTool</code> · <code>SendMessageTool</code> · <code>TeamCreateTool</code> · <code>TeamDeleteTool</code></td>
</tr>
<tr>
<td><strong>任务</strong></td>
<td><code>TaskCreateTool</code> · <code>TaskGetTool</code> · <code>TaskUpdateTool</code> · <code>TaskListTool</code></td>
</tr>
<tr>
<td><strong>模式</strong></td>
<td><code>EnterPlanModeTool</code> · <code>ExitPlanModeTool</code> · <code>EnterWorktreeTool</code> · <code>ExitWorktreeTool</code></td>
</tr>
<tr>
<td><strong>特殊</strong></td>
<td><code>ToolSearchTool</code> · <code>SleepTool</code> · <code>CronCreateTool</code> · <code>SyntheticOutputTool</code> · <code>AskUserQuestionTool</code></td>
</tr>
</table>

<details>
<summary><strong>工具注册流程</strong></summary>

```
getAllBaseTools()          ← 环境 + Feature Flag 过滤
        ↓
   getTools()             ← 权限 Deny 规则过滤
        ↓
 assembleToolPool()       ← 内建 + MCP 合并去重（内建优先）
```

**并发控制**：工具声明 `isConcurrencySafe()` → 编排器将只读工具并行分批（最多 10 个），写操作串行。上下文修改器在每批完成后应用。

</details>

<br>

---

<br>

## ⚡ 命令系统

> `src/commands/` — 85+ 斜杠命令，来自多个来源，按可用性和 Feature Flag 过滤。

| 命令 | 说明 | | 命令 | 说明 |
|:-----|:-----|:--|:-----|:-----|
| `/commit` | Git 提交 | | `/memory` | 持久化记忆 |
| `/review` | 代码审查 | | `/skills` | 技能管理 |
| `/compact` | 上下文压缩 | | `/tasks` | 任务管理 |
| `/mcp` | MCP 服务器管理 | | `/vim` | Vim 模式切换 |
| `/config` | 设置 | | `/diff` | 查看变更 |
| `/doctor` | 环境诊断 | | `/cost` | 查看使用费用 |
| `/login` | 认证 | | `/theme` | 更换主题 |
| `/context` | 上下文可视化 | | `/share` | 分享会话 |
| `/pr_comments` | PR 评论 | | `/resume` | 恢复会话 |
| `/desktop` | 桌面切换 | | `/plan` | 计划模式 |

<details>
<summary><strong>命令来源（优先级顺序）</strong></summary>

1. **内建技能** — 始终可用，最快
2. **内建插件技能** — 已启用的插件
3. **技能目录** — `.claude/skills/*.md`
4. **工作流命令** — `.claude/workflows/*.toml`
5. **插件命令** — 已安装的第三方插件
6. **内建命令** — `COMMANDS()` 注册表

</details>

<br>

---

<br>

## 🌐 服务层

> `src/services/` — 23 个子系统提供横切面基础设施。

| 服务 | 核心文件 | 说明 |
|:-----|:---------|:-----|
| **API** | `claude.ts`（125KB） | Anthropic API 客户端 — Direct / Bedrock / Vertex / Foundry 多供应商 |
| **MCP** | `client.ts`（119KB） | Model Context Protocol — Stdio / SSE / HTTP / WebSocket 传输 |
| **OAuth** | `oauth/client.ts` | PKCE 流程 — Claude.ai / Console / 组织登录 |
| **LSP** | `LSPClient.ts` | Language Server Protocol — 多服务器管理 |
| **分析** | `growthbook.ts` | GrowthBook Feature Flag + Datadog + 1P 事件 |
| **压缩** | `compact.ts`（60KB） | 上下文压缩 — Auto / Reactive / Micro 三种模式 |
| **Bridge** | `bridgeMain.ts`（115KB） | IDE 双向通信 — VS Code / JetBrains |
| **记忆** | `memdir/` | 结构化持久记忆 — MEMORY.md 索引（200 行上限） |
| **技能** | `loadSkillsDir.ts` | 五级优先级加载：Bundled → Managed → Project → User → MCP |
| **插件** | `plugins/` | 发现 → 安装 → 激活 → 工具注册 |
| **状态** | `AppStateStore.ts` | Zustand 响应式存储 — 会话、远程、Bridge、权限 |
| **任务** | `tasks/` | 后台任务协调 — Shell / Agent / Remote / Workflow 类型 |

<br>

---

<br>

## 📄 核心文件

| 文件 | 规模 | 职责 |
|:-----|-----:|:-----|
| `src/entrypoints/cli.tsx` | 303 行 | CLI 入口 — 快速路径优化，`--version` 零加载 |
| `src/main.tsx` | 4,684 行 | 主编排器 — Commander.js + 认证 + 设置级联 + REPL |
| `src/QueryEngine.ts` | 1,297 行 | 会话引擎 — 异步生成器，消息历史，使用量追踪 |
| `src/query.ts` | 大型 | 查询循环 — 四阶段状态机，Continue/Terminal 转换 |
| `src/Tool.ts` | 800+ 行 | 工具接口 — 统一 `Tool<I,O,P>` 泛型，`buildTool()` 工厂 |
| `src/tools.ts` | 391 行 | 工具注册表 — 三级过滤，MCP 合并，Prompt Cache 排序 |
| `src/commands.ts` | 759 行 | 命令注册表 — 多源加载，Feature Flag 门控 |
| `src/context.ts` | 190 行 | 上下文收集 — Git 状态 + CLAUDE.md，会话级 memoize |
| `services/api/claude.ts` | 125KB | API 核心 — 多供应商，Prompt 缓存，高级重试（529） |
| `services/mcp/client.ts` | 119KB | MCP 实现 — 4 种传输，资源/工具/提示枚举 |
| `bridge/bridgeMain.ts` | 115KB | Bridge 事件循环 — 多会话，自动重连，睡眠检测 |
| `services/compact/compact.ts` | 60KB | 压缩算法 — Auto/Reactive/Micro 三种模式 |

<br>

---

<br>

## 🧰 技术栈

| 类别 | 技术 |
|:-----|:-----|
| **运行时** | [Bun](https://bun.sh) |
| **语言** | TypeScript（strict 模式） |
| **终端 UI** | [React 19](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink)（自定义 Reconciler + Yoga WASM） |
| **CLI 解析** | [Commander.js](https://github.com/tj/commander.js)（extra-typings） |
| **Schema** | [Zod v4](https://zod.dev) |
| **代码搜索** | [ripgrep](https://github.com/BurntSushi/ripgrep) |
| **协议** | [MCP SDK](https://modelcontextprotocol.io) · LSP |
| **API** | [Anthropic SDK](https://docs.anthropic.com) |
| **状态管理** | Zustand |
| **遥测** | OpenTelemetry + gRPC |
| **Feature Flag** | GrowthBook |
| **认证** | OAuth 2.0（PKCE）· JWT · macOS Keychain |

<br>

---

<br>

## 💡 设计模式

<table>
<tr>
<td width="220"><strong>⚡ 并行预取</strong></td>
<td>MDM 配置、Keychain 读取、API 预连接作为副作用并行触发，在重模块求值之前完成 — 最小化启动延迟。</td>
</tr>
<tr>
<td><strong>💤 惰性加载</strong></td>
<td>OpenTelemetry（~400KB）、gRPC（~700KB）通过动态 <code>import()</code> 按需加载。循环依赖通过 <code>require()</code> 打破。</td>
</tr>
<tr>
<td><strong>🏗 Feature Flag 死代码消除</strong></td>
<td><code>feature('FLAG')</code> + Bun bundler 在构建时物理删除禁用的代码路径 — 内部/公开/简单模式产生不同构建产物。</td>
</tr>
<tr>
<td><strong>🔄 异步生成器</strong></td>
<td><code>async *submitMessage()</code> 增量流式输出结果 — 支持 REPL、SDK 和远程三种消费模式。</td>
</tr>
<tr>
<td><strong>⚙️ 并发批处理</strong></td>
<td>只读工具声明 <code>isConcurrencySafe()</code> → 并行批处理（最多 10 个）。写操作串行。上下文修改器在批次后应用。</td>
</tr>
<tr>
<td><strong>🛡 五层级联权限</strong></td>
<td>验证 → 工具权限 → Hook → ML 分类器 → 用户对话框。每层可短路。渐进式降级到人工审核。</td>
</tr>
<tr>
<td><strong>🤖 递归 Agent 隔离</strong></td>
<td><code>runAgent()</code> 递归调用 <code>query()</code>，使用克隆上下文、过滤工具集、隔离消息和独立 token 追踪。</td>
</tr>
<tr>
<td><strong>📌 Prompt 缓存稳定性</strong></td>
<td>工具和命令排序固定不变，保持 API prompt 前缀稳定 — 最大化 Prompt Cache 命中率，降低成本。</td>
</tr>
<tr>
<td><strong>🎨 帧差异渲染</strong></td>
<td>React → Yoga → Screen Buffer → 帧差异 → Patch[]。多级优化：Dirty 标记、视口裁剪、内存池、16ms 节流。</td>
</tr>
</table>

<br>

---

<br>

## 📁 目录结构

```
src/
├── main.tsx                 # 入口 — Commander.js CLI 解析器 + React/Ink 渲染器
├── QueryEngine.ts           # 核心会话引擎 — 异步生成器
├── Tool.ts                  # 工具类型定义 & buildTool() 工厂
├── commands.ts              # 命令注册表 — 多源加载
├── tools.ts                 # 工具注册表 — 三级过滤
├── context.ts               # 系统/用户上下文收集
├── cost-tracker.ts          # Token 费用追踪
│
├── tools/                   # Agent 工具实现（44+）
├── commands/                # 斜杠命令实现（85+）
├── components/              # Ink UI 组件（~140）
├── services/                # 外部服务集成（23 个子系统）
├── hooks/                   # React Hooks（90+，含权限检查）
├── types/                   # TypeScript 类型定义
├── utils/                   # 工具函数
├── screens/                 # 全屏 UI（Doctor、REPL、Resume）
│
├── bridge/                  # IDE 集成（VS Code、JetBrains）
├── coordinator/             # 多 Agent 编排
├── plugins/                 # 插件系统
├── skills/                  # 技能系统（五级优先级）
├── server/                  # 服务器模式
├── remote/                  # 远程会话（CCR）
├── memdir/                  # 持久化记忆目录
├── tasks/                   # 任务管理
├── state/                   # Zustand 状态管理
│
├── voice/                   # 语音输入
├── vim/                     # Vim 模式（完整状态机）
├── keybindings/             # 快捷键配置
├── schemas/                 # 配置 Schema（Zod）
├── migrations/              # 配置迁移
├── entrypoints/             # 初始化逻辑
├── query/                   # 查询管线（状态机）
├── ink/                     # 自定义 Ink 渲染器（Reconciler + Yoga）
├── buddy/                   # 伴侣精灵（彩蛋）
├── native-ts/               # 原生 TypeScript 工具
├── outputStyles/            # 输出样式
└── upstreamproxy/           # 代理配置
```

<br>

---

<br>

## 📚 详细文档

深入指南请查看 [`docs/`](docs/) 目录：

| 指南 | 说明 |
|:-----|:-----|
| **[架构](docs/architecture.md)** | 核心管线、启动流程、状态管理、渲染、数据流 |
| **[工具参考](docs/tools.md)** | 全部 ~44 个 Agent 工具的完整目录，含分类和权限模型 |
| **[命令参考](docs/commands.md)** | 全部 ~85 个斜杠命令，按类别组织 |
| **[子系统指南](docs/subsystems.md)** | Bridge、MCP、权限、插件、技能、任务、记忆、语音的深入解析 |
| **[探索指南](docs/exploration-guide.md)** | 如何浏览代码库 — 学习路径、grep 模式、关键文件 |

<br>

---

<br>

## 🔍 MCP 探索服务器

本仓库自带一个 [MCP 服务器](https://modelcontextprotocol.io/)，让任何 MCP 兼容客户端（Claude Code、Claude Desktop、VS Code Copilot、Cursor）都能交互式探索完整源码。

### 从 npm 安装

```bash
claude mcp add claude-code-explorer -- npx -y claude-code-explorer-mcp
```

<details>
<summary><strong>从源码安装 / VS Code / Cursor / Claude Desktop 配置</strong></summary>

**一行命令（从源码）：**
```bash
git clone https://github.com/nirholas/claude-code.git ~/claude-code \
  && cd ~/claude-code/mcp-server \
  && npm install && npm run build \
  && claude mcp add claude-code-explorer -- node ~/claude-code/mcp-server/dist/index.js
```

**VS Code** — 添加到 `.vscode/mcp.json`：
```json
{
  "servers": {
    "claude-code-explorer": {
      "type": "stdio",
      "command": "node",
      "args": ["${workspaceFolder}/mcp-server/dist/index.js"],
      "env": { "CLAUDE_CODE_SRC_ROOT": "${workspaceFolder}/src" }
    }
  }
}
```

**Claude Desktop / Cursor** — 添加到配置文件：
```json
{
  "mcpServers": {
    "claude-code-explorer": {
      "command": "node",
      "args": ["/path/to/claude-code/mcp-server/dist/index.js"],
      "env": { "CLAUDE_CODE_SRC_ROOT": "/path/to/claude-code/src" }
    }
  }
}
```

</details>

### 可用工具

| 工具 | 说明 |
|:-----|:-----|
| `list_tools` | 列出全部 ~44 个 Agent 工具及源文件 |
| `list_commands` | 列出全部 ~85 个斜杠命令及源文件 |
| `get_tool_source` | 读取任意工具的完整源码 |
| `get_command_source` | 读取任意斜杠命令的源码 |
| `read_source_file` | 读取 `src/` 中的任意文件 |
| `search_source` | 在整个源码树中 grep 搜索 |
| `get_architecture` | 获取高层架构概览 |

<br>

---

<br>

## 参与贡献

欢迎为文档、MCP 服务器和探索工具贡献代码。请查阅 [CONTRIBUTING.md](CONTRIBUTING.md) 了解指南。

> **注意：**`src/` 目录是原始泄露源码，不应被修改。

<br>

---

<br>

<div align="center">

**免责声明** — 本仓库归档了 **2026-03-31** 从 Anthropic npm registry 泄露的源码。所有原始源码均为 [Anthropic](https://www.anthropic.com) 的财产。这不是官方发布版本，不授权再分发。

</div>
