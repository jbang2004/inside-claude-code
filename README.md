<div align="center">

<sup>**[English](README.md)** · [中文](README.zh-CN.md)</sup>

# Claude Code — Leaked Source

**The complete TypeScript source of Anthropic's Claude Code CLI · Architecture Deep Dive**

<br>

[![TypeScript](https://img.shields.io/badge/TypeScript-512K%2B_lines-3178C6?style=flat-square&logo=typescript&logoColor=white)](#-tech-stack)
[![Bun](https://img.shields.io/badge/Runtime-Bun-f472b6?style=flat-square&logo=bun&logoColor=white)](#-tech-stack)
[![React + Ink](https://img.shields.io/badge/UI-React_19_%2B_Ink-61DAFB?style=flat-square&logo=react&logoColor=black)](#-tech-stack)
[![Files](https://img.shields.io/badge/~1,900_files-source_only-555?style=flat-square)](#-directory-structure)
[![Tools](https://img.shields.io/badge/44%2B-Agent_Tools-e8b98a?style=flat-square)](#-tool-system)
[![Commands](https://img.shields.io/badge/85%2B-Slash_Commands-a78bdb?style=flat-square)](#-command-system)
[![Services](https://img.shields.io/badge/23-Subsystems-7cc9a0?style=flat-square)](#-service-layer)
[![MCP](https://img.shields.io/badge/MCP-Explorer_Server-blueviolet?style=flat-square)](#-explore-with-mcp-server)
[![npm](https://img.shields.io/npm/v/claude-code-explorer-mcp?label=npm&color=cb3837&style=flat-square&logo=npm)](https://www.npmjs.com/package/claude-code-explorer-mcp)

<br>

> The original unmodified leaked source is preserved in the [`backup` branch](https://github.com/nirholas/claude-code/tree/backup).

<br>

| | |
|:---|:---|
| **Leaked** | 2026-03-31 |
| **Language** | TypeScript (strict) |
| **Runtime** | [Bun](https://bun.sh) |
| **Terminal UI** | [React 19](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) (Custom Reconciler) |
| **Scale** | ~1,900 files · 512,000+ lines of code |

</div>

<br>

---

<br>

## Table of Contents

- [How It Leaked](#how-it-leaked)
- [Architecture Overview](#-architecture-overview)
  - [System Architecture](#system-architecture)
  - [Query Pipeline](#-query-pipeline)
  - [Permission System](#-permission-system)
  - [Agent Coordination](#-agent-coordination)
  - [Rendering Pipeline](#-rendering-pipeline)
- [Tool System](#-tool-system)
- [Command System](#-command-system)
- [Service Layer](#-service-layer)
- [Key Files](#-key-files)
- [Tech Stack](#-tech-stack)
- [Design Patterns](#-design-patterns)
- [Directory Structure](#-directory-structure)
- [Documentation](#-documentation)
- [Explore with MCP Server](#-explore-with-mcp-server)
- [Contributing](#contributing)

<br>

---

<br>

## How It Leaked

[Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice) discovered that the published npm package for Claude Code included a `.map` file referencing the full, unobfuscated TypeScript source — downloadable as a zip from Anthropic's R2 storage bucket.

> **"Claude code source code has been leaked via a map file in their npm registry!"**
>
> — [@Fried_rice, March 31, 2026](https://x.com/Fried_rice/status/2038894956459290963)

<br>

---

<br>

## 🏗 Architecture Overview

### System Architecture

> Six-layer architecture from CLI entry to external interfaces — with Agent Coordination, Rendering Pipeline, and Zustand State as cross-cutting sidecars.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-overview.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-overview.svg">
    <img alt="System Architecture" src="docs/assets/architecture-overview.svg" width="100%">
  </picture>
</p>

<table>
<tr>
<td width="120"><strong>L0 Entry</strong></td>
<td><code>cli.tsx</code> — Fast-path detection for <code>--version</code>, <code>daemon</code>, <code>bridge</code>, CCR modes. Zero module loading on fast paths.</td>
</tr>
<tr>
<td><strong>L1 Orchestration</strong></td>
<td><code>main.tsx</code> (4,684 lines) — Commander.js CLI → Auth/Settings init → Tool/Command assembly → MCP/Agent setup → REPL or headless dispatch.</td>
</tr>
<tr>
<td><strong>L2 Mode</strong></td>
<td><strong>REPL/TUI</strong> (React + Ink interactive terminal) or <strong>QueryEngine</strong> (SDK/Headless async generator for non-interactive use).</td>
</tr>
<tr>
<td><strong>L3 Query Loop</strong></td>
<td><code>query.ts</code> — 4-stage state machine: API Call → Stream Response → Tool Dispatch → Continue/Terminal transition.</td>
</tr>
<tr>
<td><strong>L4 Dispatch</strong></td>
<td><strong>Tools</strong> (44+ built-in + MCP, permission-filtered) · <strong>Permissions</strong> (5-layer cascade) · <strong>Commands</strong> (85+ slash commands).</td>
</tr>
<tr>
<td><strong>L5 Services</strong></td>
<td>23 subsystems: API · MCP · LSP · OAuth · Analytics · Compact · Plugin · Memory · Bridge · State · and 13 more.</td>
</tr>
<tr>
<td><strong>L6 External</strong></td>
<td>Anthropic API · MCP Servers · LSP Servers · File System · IDE Bridge · Web/OAuth.</td>
</tr>
</table>

<br>

### 🔄 Query Pipeline

> 4-stage state machine driven by async generators — from context setup to tool execution, with loop-back on `tool_use` and terminal on `completed`.

<p align="center">
  <picture>
    <img alt="Query Pipeline" src="docs/assets/query-pipeline.svg" width="100%">
  </picture>
</p>

<table>
<tr><td width="160"><strong>Stage 1 — Setup</strong></td><td>Build immutable <code>QueryConfig</code>, initialize mutable <code>State</code>, prefetch Memory and Skills in parallel.</td></tr>
<tr><td><strong>Stage 2 — API Call</strong></td><td>Normalize messages, apply token budgets, stream response from Claude API with <code>max_output_tokens</code> recovery.</td></tr>
<tr><td><strong>Stage 3 — Tool Exec</strong></td><td>Partition tool calls: read-only tools run in parallel (max 10), writes run serially. Apply context modifiers after each batch.</td></tr>
<tr><td><strong>Stage 4 — Transition</strong></td><td><strong>Continue</strong> (<code>tool_use</code> · <code>compact_retry</code> · <code>token_budget</code>) or <strong>Terminal</strong> (<code>completed</code> · <code>max_turns</code> · <code>model_error</code>).</td></tr>
</table>

<br>

### 🛡 Permission System

> 5-layer progressive cascade — each layer can short-circuit with an allow/deny decision.

<p align="center">
  <picture>
    <img alt="Permission System" src="docs/assets/permission-cascade.svg" width="100%">
  </picture>
</p>

| Layer | Name | Description |
|:-----:|:-----|:------------|
| **L1** | `validateInput()` | Input schema validation — reject malformed requests |
| **L2** | `checkPermissions()` | Per-tool permission logic — tool-specific rules |
| **L3** | Hooks | `settings.json` pre-configured allow/deny rules |
| **L4** | ML Classifier | Bash-only security classifier for auto-approve |
| **L5** | User Dialog | Interactive confirmation — final human-in-the-loop |

<details>
<summary><strong>Permission Modes</strong></summary>

| Mode | Behavior |
|:-----|:---------|
| `default` | Standard — ask for each tool invocation |
| `auto` | ML classifier auto-approves safe operations |
| `plan` | Read-only mode — no write operations allowed |
| `bypassPermissions` | Skip all permission checks |
| `acceptEdits` | Auto-accept file edit operations |
| `bubble` | Propagate to parent agent |

**Handlers**: `interactiveHandler` (REPL) · `coordinatorHandler` (workers) · `swarmWorkerHandler` (async agents)

</details>

<br>

### 🤖 Agent Coordination

> Five agent types with recursive query isolation — Coordinator dispatches workers via `AgentTool` and collects results through `<task-notification>`.

<p align="center">
  <picture>
    <img alt="Agent Coordination" src="docs/assets/agent-coordination.svg" width="100%">
  </picture>
</p>

| Type | Description | Key Parameter |
|:-----|:------------|:--------------|
| **Sync** | Inline execution, immediate return | `run_in_background: false` |
| **Async** | Background execution, completion notification | `run_in_background: true` |
| **Fork** | Git worktree isolation for parallel edits | `isolation: 'worktree'` |
| **Teammate** | Multi-agent team in shared tmux session | `team_name` + `name` |
| **Remote** | CCR cloud environment execution | `isolation: 'remote'` |

<details>
<summary><strong>Context Inheritance</strong></summary>

Workers inherit: `fileReadingLimits` · `toolPermissionContext` · `contentReplacementState`

Each worker gets: recursive `query()` call · cloned context · filtered tool set · isolated message window · independent token tracking.

</details>

<br>

### 🖥 Rendering Pipeline

> Custom React Reconciler → Yoga WASM layout → Screen buffer diff → ANSI output, with 6 optimization layers.

<p align="center">
  <picture>
    <img alt="Rendering Pipeline" src="docs/assets/rendering-pipeline.svg" width="100%">
  </picture>
</p>

<details>
<summary><strong>REPL Component Hierarchy</strong></summary>

```
App (Context Providers: AppState · StatsProvider · FpsMetrics)
└── REPL (main loop + state management)
    ├── AlternateScreen
    │   └── Box (Flex layout)
    │       ├── VirtualMessageList (virtual scroll · 100+ components)
    │       │   ├── AssistantContent
    │       │   ├── ToolUseLoader
    │       │   └── ToolOutput
    │       └── PromptInput (modes: bash · prompt · task-notification)
    ├── PermissionRequest (overlay dialog)
    ├── Spinner (animated processing indicator)
    └── Notifications (stacked)
```

</details>

<br>

---

<br>

## 🔧 Tool System

> `src/tools/` — 44+ tools with unified `Tool<Input, Output, Progress>` interface. Built via `buildTool()` factory.

<table>
<tr>
<th>Category</th><th>Tools</th>
</tr>
<tr>
<td><strong>File I/O</strong></td>
<td><code>FileReadTool</code> · <code>FileWriteTool</code> · <code>FileEditTool</code> · <code>NotebookEditTool</code></td>
</tr>
<tr>
<td><strong>Search</strong></td>
<td><code>GlobTool</code> · <code>GrepTool</code> (ripgrep) · <code>WebSearchTool</code> · <code>WebFetchTool</code></td>
</tr>
<tr>
<td><strong>Execution</strong></td>
<td><code>BashTool</code> · <code>SkillTool</code> · <code>MCPTool</code> · <code>LSPTool</code></td>
</tr>
<tr>
<td><strong>Agents</strong></td>
<td><code>AgentTool</code> · <code>SendMessageTool</code> · <code>TeamCreateTool</code> · <code>TeamDeleteTool</code></td>
</tr>
<tr>
<td><strong>Tasks</strong></td>
<td><code>TaskCreateTool</code> · <code>TaskGetTool</code> · <code>TaskUpdateTool</code> · <code>TaskListTool</code></td>
</tr>
<tr>
<td><strong>Mode</strong></td>
<td><code>EnterPlanModeTool</code> · <code>ExitPlanModeTool</code> · <code>EnterWorktreeTool</code> · <code>ExitWorktreeTool</code></td>
</tr>
<tr>
<td><strong>Special</strong></td>
<td><code>ToolSearchTool</code> · <code>SleepTool</code> · <code>CronCreateTool</code> · <code>SyntheticOutputTool</code> · <code>AskUserQuestionTool</code></td>
</tr>
</table>

<details>
<summary><strong>Tool Registration Flow</strong></summary>

```
getAllBaseTools()          ← Environment + Feature Flag filtering
        ↓
   getTools()             ← Permission deny rules filtering
        ↓
 assembleToolPool()       ← Built-in + MCP merge & dedup (built-ins win)
```

**Concurrency**: Tools declare `isConcurrencySafe()` → orchestrator batches read-only tools in parallel (max 10), writes run serially. Context modifiers applied after each batch.

</details>

<br>

---

<br>

## ⚡ Command System

> `src/commands/` — 85+ slash commands from multiple sources, filtered by availability and feature flags.

| Command | Description | | Command | Description |
|:--------|:------------|:--|:--------|:------------|
| `/commit` | Git commit | | `/memory` | Persistent memory |
| `/review` | Code review | | `/skills` | Skill management |
| `/compact` | Context compression | | `/tasks` | Task management |
| `/mcp` | MCP server management | | `/vim` | Vim mode toggle |
| `/config` | Settings | | `/diff` | View changes |
| `/doctor` | Environment diagnostics | | `/cost` | Check usage cost |
| `/login` | Auth | | `/theme` | Change theme |
| `/context` | Context visualization | | `/share` | Share session |
| `/pr_comments` | PR comments | | `/resume` | Restore session |
| `/desktop` | Desktop handoff | | `/plan` | Plan mode |

<details>
<summary><strong>Command Sources (priority order)</strong></summary>

1. **Bundled Skills** — always available, fastest
2. **Built-in Plugin Skills** — enabled plugins
3. **Skill Directory** — `.claude/skills/*.md`
4. **Workflow Commands** — `.claude/workflows/*.toml`
5. **Plugin Commands** — installed third-party plugins
6. **Built-in Commands** — `COMMANDS()` registry

</details>

<br>

---

<br>

## 🌐 Service Layer

> `src/services/` — 23 subsystems providing cross-cutting infrastructure.

| Service | Key File | Description |
|:--------|:---------|:------------|
| **API** | `claude.ts` (125KB) | Anthropic API client — Direct / Bedrock / Vertex / Foundry multi-provider |
| **MCP** | `client.ts` (119KB) | Model Context Protocol — Stdio / SSE / HTTP / WebSocket transports |
| **OAuth** | `oauth/client.ts` | PKCE flow — Claude.ai / Console / org login |
| **LSP** | `LSPClient.ts` | Language Server Protocol — multi-server management |
| **Analytics** | `growthbook.ts` | GrowthBook feature flags + Datadog + 1P events |
| **Compact** | `compact.ts` (60KB) | Context compression — Auto / Reactive / Micro modes |
| **Bridge** | `bridgeMain.ts` (115KB) | IDE bidirectional communication — VS Code / JetBrains |
| **Memory** | `memdir/` | Structured persistent memory — MEMORY.md index (200 line cap) |
| **Skills** | `loadSkillsDir.ts` | 5-level priority: Bundled → Managed → Project → User → MCP |
| **Plugins** | `plugins/` | Discovery → install → activate → tool registration |
| **State** | `AppStateStore.ts` | Zustand reactive store — session, remote, bridge, permissions |
| **Tasks** | `tasks/` | Background task coordination — Shell / Agent / Remote / Workflow types |

<br>

---

<br>

## 📄 Key Files

| File | Size | Purpose |
|:-----|-----:|:--------|
| `src/entrypoints/cli.tsx` | 303 | CLI entry — fast-path optimization, zero-load `--version` |
| `src/main.tsx` | 4,684 | Main orchestrator — Commander.js + auth + settings cascade + REPL |
| `src/QueryEngine.ts` | 1,297 | Session engine — async generator, message history, usage tracking |
| `src/query.ts` | large | Query loop — 4-stage FSM, Continue/Terminal transitions |
| `src/Tool.ts` | 800+ | Tool interface — unified `Tool<I,O,P>` generic, `buildTool()` factory |
| `src/tools.ts` | 391 | Tool registry — 3-level filtering, MCP merge, prompt cache ordering |
| `src/commands.ts` | 759 | Command registry — multi-source loading, feature flag gating |
| `src/context.ts` | 190 | Context collection — Git status + CLAUDE.md, session-level memoize |
| `services/api/claude.ts` | 125KB | API core — multi-provider, prompt cache, advanced retry (529) |
| `services/mcp/client.ts` | 119KB | MCP implementation — 4 transports, resource/tool/prompt enumeration |
| `bridge/bridgeMain.ts` | 115KB | Bridge event loop — multi-session, auto-reconnect, sleep detection |
| `services/compact/compact.ts` | 60KB | Compaction algorithm — Auto/Reactive/Micro modes |

<br>

---

<br>

## 🧰 Tech Stack

| Category | Technology |
|:---------|:-----------|
| **Runtime** | [Bun](https://bun.sh) |
| **Language** | TypeScript (strict) |
| **Terminal UI** | [React 19](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) (Custom Reconciler + Yoga WASM) |
| **CLI Parsing** | [Commander.js](https://github.com/tj/commander.js) (extra-typings) |
| **Schema** | [Zod v4](https://zod.dev) |
| **Code Search** | [ripgrep](https://github.com/BurntSushi/ripgrep) |
| **Protocols** | [MCP SDK](https://modelcontextprotocol.io) · LSP |
| **API** | [Anthropic SDK](https://docs.anthropic.com) |
| **State** | Zustand |
| **Telemetry** | OpenTelemetry + gRPC |
| **Feature Flags** | GrowthBook |
| **Auth** | OAuth 2.0 (PKCE) · JWT · macOS Keychain |

<br>

---

<br>

## 💡 Design Patterns

<table>
<tr>
<td width="220"><strong>⚡ Parallel Prefetch</strong></td>
<td>MDM config, Keychain reads, API preconnect fire in parallel as side-effects before heavy module evaluation — minimizes startup latency.</td>
</tr>
<tr>
<td><strong>💤 Lazy Loading</strong></td>
<td>OpenTelemetry (~400KB), gRPC (~700KB) loaded via dynamic <code>import()</code> only when needed. Circular deps broken with <code>require()</code>.</td>
</tr>
<tr>
<td><strong>🏗 Feature Flag DCE</strong></td>
<td><code>feature('FLAG')</code> + Bun bundler physically removes disabled code paths at build time — different builds for internal/public/simple modes.</td>
</tr>
<tr>
<td><strong>🔄 Async Generator</strong></td>
<td><code>async *submitMessage()</code> streams results incrementally — supports REPL, SDK, and remote consumption modes.</td>
</tr>
<tr>
<td><strong>⚙️ Concurrency Batching</strong></td>
<td>Read-only tools declare <code>isConcurrencySafe()</code> → parallel batch (max 10). Writes run serially. Context modifiers applied after batch.</td>
</tr>
<tr>
<td><strong>🛡 5-Layer Permissions</strong></td>
<td>Validate → Tool Perm → Hook → ML Classifier → User Dialog. Each layer can short-circuit. Progressive fallback to human-in-the-loop.</td>
</tr>
<tr>
<td><strong>🤖 Recursive Agent Isolation</strong></td>
<td><code>runAgent()</code> recursively calls <code>query()</code> with cloned context, filtered tools, isolated messages, and independent token tracking.</td>
</tr>
<tr>
<td><strong>📌 Prompt Cache Stability</strong></td>
<td>Tool and command ordering is fixed to keep API prompt prefix stable — maximizes prompt cache hit rate and reduces cost.</td>
</tr>
<tr>
<td><strong>🎨 Frame Diff Rendering</strong></td>
<td>React → Yoga → Screen Buffer → Frame Diff → Patch[]. Multi-level: dirty marking, viewport culling, memory pools, 16ms throttle.</td>
</tr>
</table>

<br>

---

<br>

## 📁 Directory Structure

```
src/
├── main.tsx                 # Entrypoint — Commander.js CLI parser + React/Ink renderer
├── QueryEngine.ts           # Core session engine — async generator
├── Tool.ts                  # Tool type definitions & buildTool() factory
├── commands.ts              # Command registry — multi-source loading
├── tools.ts                 # Tool registry — 3-level filtering
├── context.ts               # System/user context collection
├── cost-tracker.ts          # Token cost tracking
│
├── tools/                   # Agent tool implementations (44+)
├── commands/                # Slash command implementations (85+)
├── components/              # Ink UI components (~140)
├── services/                # External service integrations (23 subsystems)
├── hooks/                   # React hooks (90+, incl. permission checks)
├── types/                   # TypeScript type definitions
├── utils/                   # Utility functions
├── screens/                 # Full-screen UIs (Doctor, REPL, Resume)
│
├── bridge/                  # IDE integration (VS Code, JetBrains)
├── coordinator/             # Multi-agent orchestration
├── plugins/                 # Plugin system
├── skills/                  # Skill system (5-level priority)
├── server/                  # Server mode
├── remote/                  # Remote sessions (CCR)
├── memdir/                  # Persistent memory directory
├── tasks/                   # Task management
├── state/                   # Zustand state management
│
├── voice/                   # Voice input
├── vim/                     # Vim mode (full state machine)
├── keybindings/             # Keybinding configuration
├── schemas/                 # Config schemas (Zod)
├── migrations/              # Config migrations
├── entrypoints/             # Initialization logic
├── query/                   # Query pipeline (FSM)
├── ink/                     # Custom Ink renderer (Reconciler + Yoga)
├── buddy/                   # Companion sprite (Easter egg)
├── native-ts/               # Native TypeScript utils
├── outputStyles/            # Output styling
└── upstreamproxy/           # Proxy configuration
```

<br>

---

<br>

## 📚 Documentation

For in-depth guides, see the [`docs/`](docs/) directory:

| Guide | Description |
|:------|:------------|
| **[Architecture](docs/architecture.md)** | Core pipeline, startup sequence, state management, rendering, data flow |
| **[Tools Reference](docs/tools.md)** | Complete catalog of all ~44 agent tools with categories and permission model |
| **[Commands Reference](docs/commands.md)** | All ~85 slash commands organized by category |
| **[Subsystems Guide](docs/subsystems.md)** | Deep dives into Bridge, MCP, Permissions, Plugins, Skills, Tasks, Memory, Voice |
| **[Exploration Guide](docs/exploration-guide.md)** | How to navigate the codebase — study paths, grep patterns, key files |

<br>

---

<br>

## 🔍 Explore with MCP Server

This repo ships an [MCP server](https://modelcontextprotocol.io/) that lets any MCP-compatible client (Claude Code, Claude Desktop, VS Code Copilot, Cursor) explore the full source interactively.

### Install from npm

```bash
claude mcp add claude-code-explorer -- npx -y claude-code-explorer-mcp
```

<details>
<summary><strong>From source / VS Code / Cursor / Claude Desktop config</strong></summary>

**One-liner (from source):**
```bash
git clone https://github.com/nirholas/claude-code.git ~/claude-code \
  && cd ~/claude-code/mcp-server \
  && npm install && npm run build \
  && claude mcp add claude-code-explorer -- node ~/claude-code/mcp-server/dist/index.js
```

**VS Code** — add to `.vscode/mcp.json`:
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

**Claude Desktop / Cursor** — add to config:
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

### Available Tools

| Tool | Description |
|:-----|:------------|
| `list_tools` | List all ~44 agent tools with source files |
| `list_commands` | List all ~85 slash commands with source files |
| `get_tool_source` | Read full source of any tool |
| `get_command_source` | Read source of any slash command |
| `read_source_file` | Read any file from `src/` |
| `search_source` | Grep across the entire source tree |
| `get_architecture` | High-level architecture overview |

<br>

---

<br>

## Contributing

Contributions to documentation, the MCP server, and exploration tooling are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

> **Note:** The `src/` directory is the original leaked source and should not be modified.

<br>

---

<br>

<div align="center">

**Disclaimer** — This repository archives source code leaked from Anthropic's npm registry on **2026-03-31**. All original source code is the property of [Anthropic](https://www.anthropic.com). This is not an official release and is not licensed for redistribution.

</div>
