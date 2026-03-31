# Claude Code — Leaked Source (2026-03-31)

> **On March 31, 2026, the full source code of Anthropic's Claude Code CLI was leaked** via a `.map` file exposed in their npm registry.

---

## How It Leaked

[Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice) discovered the leak and posted it publicly:

> **"Claude code source code has been leaked via a map file in their npm registry!"**
>
> — [@Fried_rice, March 31, 2026](https://x.com/Fried_rice/status/2038894956459290963)

The published npm package included a source map file (`.map`) that referenced the complete, unobfuscated TypeScript source tree. The source itself was served as a downloadable zip archive from Anthropic's R2 storage bucket — meaning anyone who inspected the source map URL had access to the full codebase.

---

## What Is Claude Code?

Claude Code is Anthropic's official CLI tool for interacting with Claude directly from the terminal. It functions as an agentic coding assistant capable of editing files, running shell commands, searching codebases, managing git workflows, browsing the web, coordinating multi-agent swarms, and more — all driven by natural language.

It ships as a single CLI binary built on Bun, using React and [Ink](https://github.com/vadimdemedes/ink) to render rich terminal UIs. Internally it operates as a tool-use loop: the user provides a prompt, Claude selects and invokes tools, and the cycle repeats until the task is complete.

- **Leaked on**: 2026-03-31
- **Language**: TypeScript (strict mode)
- **Runtime**: [Bun](https://bun.sh)
- **Terminal UI**: React + [Ink](https://github.com/vadimdemedes/ink)
- **Scale**: ~1,900 files, 512,000+ lines of code

---

## Repository Contents

This repository contains the leaked `src/` directory — the entire application source tree. No build artifacts, tests outside `src/`, or CI configuration were included in the leak.

---

## Directory Structure

```
src/
├── main.tsx                    # Entrypoint — Commander.js CLI parser + React/Ink renderer init
├── commands.ts                 # Slash command registry and conditional loading
├── tools.ts                    # Tool registry with feature-flag gating
├── Tool.ts                     # Tool type definitions, schemas, and permission interfaces
├── QueryEngine.ts              # Core LLM query engine — streaming, tool-call loop, retries
├── context.ts                  # System and user context collection (git status, CLAUDE.md)
├── cost-tracker.ts             # Per-model token cost tracking
├── query.ts                    # Query pipeline configuration
├── Task.ts                     # Task type definitions
├── history.ts                  # Conversation history persistence
│
├── commands/                   # ~90 slash command implementations
│   ├── commit.ts               #   /commit — git commit creation
│   ├── review.ts               #   /review — code review
│   ├── compact/                #   /compact — context window compression
│   ├── doctor/                 #   /doctor — environment diagnostics
│   ├── mcp/                    #   /mcp — MCP server management
│   ├── memory/                 #   /memory — persistent memory management
│   ├── vim/                    #   /vim — vim mode toggle
│   ├── voice/                  #   /voice — voice input toggle
│   ├── resume/                 #   /resume — session restoration
│   ├── skills/                 #   /skills — skill management
│   ├── tasks/                  #   /tasks — background task management
│   ├── teleport/               #   /teleport — remote environment handoff
│   ├── agents/                 #   /agents — custom agent management
│   ├── diff/                   #   /diff — view uncommitted changes
│   ├── share/                  #   /share — session sharing
│   ├── desktop/                #   /desktop — desktop app handoff
│   ├── mobile/                 #   /mobile — mobile app handoff
│   ├── bughunter/              #   /bughunter — automated bug hunting
│   ├── stickers/               #   /stickers — companion sticker collection
│   └── ...                     #   ~70 more commands
│
├── tools/                      # ~40 agent tool implementations
│   ├── BashTool/               #   Shell command execution
│   ├── FileReadTool/           #   File reading (text, images, PDFs, notebooks)
│   ├── FileWriteTool/          #   File creation / overwrite
│   ├── FileEditTool/           #   Partial file modification (string replacement)
│   ├── GlobTool/               #   File pattern matching
│   ├── GrepTool/               #   ripgrep-based content search
│   ├── WebFetchTool/           #   URL content fetching
│   ├── WebSearchTool/          #   Web search
│   ├── AgentTool/              #   Sub-agent spawning
│   ├── SkillTool/              #   Skill execution
│   ├── MCPTool/                #   MCP server tool invocation
│   ├── LSPTool/                #   Language Server Protocol integration
│   ├── NotebookEditTool/       #   Jupyter notebook editing
│   ├── TaskCreateTool/         #   Background task creation
│   ├── TaskUpdateTool/         #   Background task updates
│   ├── TaskStopTool/           #   Background task cancellation
│   ├── SendMessageTool/        #   Inter-agent messaging
│   ├── TeamCreateTool/         #   Team agent provisioning
│   ├── TeamDeleteTool/         #   Team agent teardown
│   ├── EnterPlanModeTool/      #   Switch to planning mode
│   ├── ExitPlanModeTool/       #   Exit planning mode
│   ├── EnterWorktreeTool/      #   Git worktree isolation
│   ├── ExitWorktreeTool/       #   Leave git worktree
│   ├── ToolSearchTool/         #   Deferred tool discovery
│   ├── ScheduleCronTool/       #   Scheduled trigger creation
│   ├── RemoteTriggerTool/      #   Remote trigger invocation
│   ├── SleepTool/              #   Proactive-mode wait
│   ├── SyntheticOutputTool/    #   Structured output generation
│   ├── TodoWriteTool/          #   Task list management
│   ├── REPLTool/               #   Interactive REPL (ant-only)
│   ├── PowerShellTool/         #   PowerShell execution (Windows)
│   └── ConfigTool/             #   Runtime config modification
│
├── components/                 # ~144 Ink/React UI components
│   ├── messages/               #   Message rendering (assistant, user, tool results)
│   ├── permissions/            #   Permission approval dialogs (~15 tool-specific)
│   ├── diff/                   #   Diff display components
│   ├── StructuredDiff/         #   Structured diff viewer
│   ├── PromptInput/            #   User input with autocompletion
│   ├── mcp/                    #   MCP server status and management UI
│   ├── tasks/                  #   Background task status display
│   ├── teams/                  #   Multi-agent team status panels
│   ├── agents/                 #   Agent creation wizard
│   ├── skills/                 #   Skill browser and installer
│   ├── Settings/               #   Settings management UI
│   ├── sandbox/                #   Sandbox status indicators
│   ├── design-system/          #   Shared design primitives
│   ├── Spinner/                #   Loading spinners
│   └── ...
│
├── hooks/                      # ~85 React hooks
│   ├── toolPermission/         #   Permission checking per tool invocation
│   │   └── handlers/           #     Interactive, coordinator, and swarm worker handlers
│   └── notifs/                 #   Notification management
│
├── services/                   # External service integrations
│   ├── api/                    #   Anthropic API client, bootstrap, file API
│   ├── mcp/                    #   MCP server connection and lifecycle management
│   ├── oauth/                  #   OAuth 2.0 authentication flow
│   ├── lsp/                    #   Language Server Protocol manager
│   ├── analytics/              #   GrowthBook feature flags + analytics
│   ├── plugins/                #   Plugin loader and registry
│   ├── compact/                #   Conversation context compression
│   ├── policyLimits/           #   Organization-level policy enforcement
│   ├── remoteManagedSettings/  #   Remote MDM-style settings
│   ├── extractMemories/        #   Automatic memory extraction from conversations
│   ├── SessionMemory/          #   In-session memory persistence
│   ├── teamMemorySync/         #   Cross-agent team memory synchronization
│   ├── settingsSync/           #   Settings synchronization
│   ├── AgentSummary/           #   Agent run summarization
│   ├── MagicDocs/              #   Automatic documentation retrieval
│   ├── PromptSuggestion/       #   Prompt suggestion engine
│   ├── autoDream/              #   Background "dream" processing
│   ├── tips/                   #   Contextual tips
│   ├── tools/                  #   Tool-related services
│   ├── toolUseSummary/         #   Tool usage summarization
│   └── tokenEstimation.ts      #   Token count estimation
│
├── bridge/                     # IDE integration bridge (~31 files)
│   ├── bridgeMain.ts           #   Main bridge loop
│   ├── bridgeMessaging.ts      #   Message protocol (JSON-based)
│   ├── bridgePermissionCallbacks.ts  # Permission delegation to IDE
│   ├── replBridge.ts           #   REPL session bridge
│   ├── sessionRunner.ts        #   Session execution management
│   ├── jwtUtils.ts             #   JWT authentication for bridge sessions
│   ├── trustedDevice.ts        #   Device trust verification
│   └── ...                     #   Remote bridge, capacity wake, polling, etc.
│
├── coordinator/                # Multi-agent coordinator mode
│   └── coordinatorMode.ts      #   Orchestration logic for multi-agent runs
│
├── state/                      # Application state management
│   ├── AppState.tsx            #   Root application state (React context)
│   ├── store.ts                #   State store
│   └── selectors.ts            #   State selectors
│
├── screens/                    # Full-screen terminal UIs
│   ├── REPL.tsx                #   Main REPL screen
│   ├── Doctor.tsx              #   Environment diagnostics screen
│   └── ResumeConversation.tsx  #   Session resume screen
│
├── tasks/                      # Background task implementations
│   ├── LocalAgentTask/         #   Local sub-agent tasks
│   ├── LocalShellTask/         #   Local shell command tasks
│   ├── RemoteAgentTask/        #   Remote agent tasks
│   ├── InProcessTeammateTask/  #   In-process teammate tasks
│   ├── DreamTask/              #   Background "dream" tasks
│   └── LocalMainSessionTask.ts #   Main session task wrapper
│
├── memdir/                     # Persistent memory system
│   ├── memdir.ts               #   Memory directory operations
│   ├── findRelevantMemories.ts #   Memory retrieval and relevance scoring
│   ├── memoryScan.ts           #   Memory scanning and indexing
│   ├── memoryTypes.ts          #   Memory type definitions
│   ├── teamMemPaths.ts         #   Team-shared memory paths
│   └── teamMemPrompts.ts       #   Team memory prompt injection
│
├── skills/                     # Skill system
│   ├── loadSkillsDir.ts        #   Skill discovery and loading
│   ├── bundledSkills.ts        #   Built-in skill definitions
│   ├── mcpSkillBuilders.ts     #   MCP-based skill construction
│   └── bundled/                #   Bundled skill implementations
│
├── plugins/                    # Plugin architecture
│   ├── builtinPlugins.ts       #   Built-in plugin registry
│   └── bundled/                #   Bundled plugins
│
├── types/                      # TypeScript type definitions
│   ├── message.ts              #   Message types (user, assistant, system, tool)
│   ├── permissions.ts          #   Permission types
│   ├── tools.ts                #   Tool progress types
│   └── generated/              #   Protobuf-generated types (analytics events)
│
├── schemas/                    # Configuration schemas (Zod v4)
├── migrations/                 # Configuration migrations
├── entrypoints/                # Initialization and SDK entry
│   ├── init.ts                 #   Startup initialization sequence
│   ├── cli.tsx                 #   CLI entrypoint
│   ├── mcp.ts                  #   MCP server mode entrypoint
│   └── sdk/                    #   SDK entrypoint for programmatic use
│
├── utils/                      # Utility functions (~200+ files)
│   ├── swarm/                  #   Multi-agent swarm utilities
│   │   ├── backends/           #     Backend executors (tmux, iTerm, in-process)
│   │   ├── teammateInit.ts     #     Teammate agent initialization
│   │   ├── teammateModel.ts    #     Teammate model selection
│   │   └── ...
│   ├── shell/                  #   Shell provider abstraction (bash, PowerShell)
│   ├── git/                    #   Git helper utilities
│   ├── github/                 #   GitHub API utilities
│   ├── settings/               #   Settings management + MDM integration
│   ├── telemetry/              #   OpenTelemetry + BigQuery instrumentation
│   ├── permissions/            #   Permission resolution logic
│   ├── model/                  #   Model selection and configuration
│   ├── memory/                 #   Memory utilities
│   ├── mcp/                    #   MCP protocol helpers
│   ├── sandbox/                #   Sandbox mode utilities
│   ├── bash/                   #   Bash command analysis and specs
│   ├── teleport/               #   Teleport (remote environment) utilities
│   ├── computerUse/            #   Computer use (GUI automation) utilities
│   ├── deepLink/               #   Deep link handling
│   ├── secureStorage/          #   Keychain / secure credential storage
│   └── ...
│
├── vim/                        # Vim mode implementation
│   ├── motions.ts              #   Vim motion commands
│   ├── operators.ts            #   Vim operators (d, y, c, etc.)
│   ├── textObjects.ts          #   Text objects (word, paragraph, etc.)
│   └── transitions.ts          #   Mode transitions (normal, insert, visual)
│
├── voice/                      # Voice input system
│   └── voiceModeEnabled.ts     #   Voice mode feature gate
│
├── buddy/                      # Companion sprite system (Easter egg)
│   ├── companion.ts            #   Deterministic companion generator (seeded PRNG)
│   ├── CompanionSprite.tsx     #   Sprite renderer component
│   ├── sprites.ts              #   ASCII sprite definitions
│   ├── types.ts                #   Species, rarities, hats, stats
│   ├── prompt.ts               #   Companion personality prompts
│   └── useBuddyNotification.tsx#   Notification integration
│
├── native-ts/                  # Native TypeScript utilities
│   ├── color-diff/             #   Color difference calculations
│   ├── file-index/             #   File indexing
│   └── yoga-layout/            #   Yoga layout engine bindings
│
├── ink/                        # Ink renderer wrapper
│   ├── components/             #   Low-level Ink components
│   ├── hooks/                  #   Ink-specific hooks
│   ├── layout/                 #   Layout management
│   ├── events/                 #   Event system
│   └── termio/                 #   Terminal I/O layer
│
├── remote/                     # Remote session management
│   ├── RemoteSessionManager.ts #   Remote session lifecycle
│   └── SessionsWebSocket.ts   #   WebSocket transport
│
├── server/                     # Server / direct-connect mode
│   ├── directConnectManager.ts #   Direct connection management
│   └── createDirectConnectSession.ts
│
├── assistant/                  # "Kairos" assistant mode (feature-flagged)
├── keybindings/                # Keybinding configuration
├── outputStyles/               # Output styling / theming
├── upstreamproxy/              # HTTP proxy configuration
├── bootstrap/                  # Bootstrap state management
├── constants/                  # Shared constants
├── context/                    # Context providers
├── moreright/                  # Additional right-panel UI
├── cli/                        # CLI transport layer
│   ├── handlers/               #   CLI message handlers
│   └── transports/             #   Transport implementations
└── query/                      # Query pipeline internals
    ├── config.ts               #   Pipeline configuration
    ├── deps.ts                 #   Dependency injection
    ├── tokenBudget.ts          #   Token budget management
    └── stopHooks.ts            #   Pipeline stop conditions
```

---

## Core Architecture

### 1. The Tool-Use Loop

At its core, Claude Code operates as a **tool-use loop**. The `QueryEngine` sends a prompt to the Anthropic API, which returns a response that may include tool-use requests. Each tool is executed locally, its output is appended to the conversation, and the loop continues until the model produces a final text response with no further tool calls.

```
User Prompt → QueryEngine → Anthropic API → [tool_use] → Execute Tool → [result] → API → ... → Final Response
```

The `QueryEngine` (`src/QueryEngine.ts`, ~1,300 lines) handles:
- Streaming API responses with real-time rendering
- Multi-turn tool-call loops with automatic continuation
- Thinking / extended thinking mode
- Retry logic with exponential backoff for transient API errors
- Token counting and cost tracking per model
- Session persistence and transcript recording
- File state snapshots for undo/rewind

### 2. Tool System (`src/tools/`)

Every tool Claude Code can invoke is a self-contained module. Each tool defines:
- **Input schema** (Zod v4) — validated before execution
- **Permission model** — what approval is required (none, user prompt, or auto-allow based on rules)
- **Execution logic** — the actual implementation
- **Progress reporting** — real-time status updates rendered in the UI

Tools are conditionally loaded based on feature flags. For example, `SleepTool` only exists when `PROACTIVE` or `KAIROS` flags are active, and `REPLTool` is restricted to internal Anthropic users (`USER_TYPE === 'ant'`).

| Tool | Description |
|---|---|
| `BashTool` | Shell command execution with output capture and timeout |
| `FileReadTool` | Read files — text, images (base64), PDFs, Jupyter notebooks |
| `FileWriteTool` | Create or overwrite files |
| `FileEditTool` | Partial file modification via unique string replacement |
| `GlobTool` | File pattern matching using glob syntax |
| `GrepTool` | Content search powered by ripgrep |
| `WebFetchTool` | Fetch and parse URL content |
| `WebSearchTool` | Web search with result summarization |
| `AgentTool` | Spawn isolated sub-agents for parallel work |
| `SkillTool` | Execute reusable skill workflows |
| `MCPTool` | Invoke tools from MCP-connected servers |
| `LSPTool` | Query Language Server Protocol for diagnostics, symbols |
| `NotebookEditTool` | Edit Jupyter notebook cells |
| `TaskCreateTool` | Create background tasks (shell, agent, dream) |
| `TaskUpdateTool` | Update running background tasks |
| `TaskStopTool` | Stop background tasks |
| `SendMessageTool` | Send messages between agents in a swarm |
| `TeamCreateTool` | Provision teammate agents for parallel work |
| `TeamDeleteTool` | Tear down teammate agents |
| `EnterPlanModeTool` | Switch to read-only planning mode |
| `ExitPlanModeTool` | Resume from planning mode to execution |
| `EnterWorktreeTool` | Create and enter an isolated git worktree |
| `ExitWorktreeTool` | Leave a git worktree and merge changes |
| `ToolSearchTool` | Discover additional tools at runtime |
| `ScheduleCronTool` | Create scheduled cron triggers |
| `RemoteTriggerTool` | Fire a remote trigger |
| `SleepTool` | Wait (for proactive / background mode) |
| `SyntheticOutputTool` | Generate structured output matching a schema |
| `TodoWriteTool` | Create and manage task lists |
| `REPLTool` | Interactive REPL (internal only) |
| `PowerShellTool` | PowerShell execution on Windows |
| `ConfigTool` | Modify runtime configuration |
| `BriefTool` | Generate brief summaries |

### 3. Command System (`src/commands/`)

Slash commands are user-facing actions invoked with a `/` prefix. The registry in `commands.ts` conditionally loads commands based on the environment and feature flags.

| Command | Description |
|---|---|
| `/commit` | Create a git commit with AI-generated message |
| `/review` | Run code review on staged changes or a PR |
| `/compact` | Compress conversation context to free token budget |
| `/doctor` | Run environment diagnostics |
| `/mcp` | Manage MCP servers (add, remove, restart) |
| `/config` | View and edit settings |
| `/login` / `/logout` | Authenticate with Anthropic or OAuth providers |
| `/memory` | View and edit persistent memories |
| `/skills` | Browse and manage skills |
| `/tasks` | View and manage background tasks |
| `/vim` | Toggle vim keybinding mode |
| `/voice` | Toggle voice input mode |
| `/diff` | View uncommitted changes |
| `/cost` | Display token usage and cost breakdown |
| `/theme` | Switch UI theme |
| `/context` | Visualize current context window |
| `/resume` | Restore a previous session |
| `/share` | Share a session transcript |
| `/desktop` | Hand off to desktop app |
| `/mobile` | Hand off to mobile app |
| `/pr_comments` | View and address PR review comments |
| `/agents` | Manage custom agent definitions |
| `/teleport` | Transfer session to a remote environment |
| `/bughunter` | Automated bug hunting mode |
| `/stickers` | View companion sticker collection |
| `/branch` | Create or switch git branches |
| `/model` | Switch the active model |
| `/plan` | Enter planning mode |
| `/effort` | Set response effort level |
| `/fast` | Toggle fast mode (smaller model) |
| `/stats` | View session statistics |
| `/export` | Export conversation transcript |
| `/rewind` | Rewind to a previous point in the conversation |

### 4. Service Layer (`src/services/`)

Services encapsulate all external integrations and background processing:

| Service | Description |
|---|---|
| `api/` | Anthropic API client, streaming, error handling, bootstrap data |
| `mcp/` | MCP server lifecycle — spawn, connect, reconnect, tool discovery |
| `oauth/` | Full OAuth 2.0 flow with PKCE, token refresh, keychain storage |
| `lsp/` | Language Server Protocol manager — launch, query, diagnostics |
| `analytics/` | GrowthBook-based feature flags, A/B testing, and event tracking |
| `plugins/` | Plugin discovery, loading, sandboxing |
| `compact/` | Conversation compression — summarize history to reclaim token budget |
| `policyLimits/` | Organization-level policy enforcement (managed settings) |
| `remoteManagedSettings/` | MDM-style remote configuration |
| `extractMemories/` | Automatically extract reusable facts from conversations |
| `SessionMemory/` | In-session memory persistence |
| `teamMemorySync/` | Synchronize shared memories across teammate agents |
| `MagicDocs/` | Retrieve relevant documentation for the current task |
| `PromptSuggestion/` | Suggest follow-up prompts based on context |
| `autoDream/` | Background processing during idle (dream mode) |
| `tokenEstimation.ts` | Fast token count estimation without API calls |

### 5. Bridge System (`src/bridge/`)

The bridge is a bidirectional communication layer that connects IDE extensions (VS Code, JetBrains) with the Claude Code CLI process. It enables:

- **Session management** — the IDE spawns and controls CLI sessions
- **Permission delegation** — tool approval prompts are forwarded to the IDE UI
- **Message passing** — JSON protocol over stdin/stdout or WebSocket
- **Authentication** — JWT-based session tokens with device trust verification
- **Attachment handling** — files and context from the IDE are injected into the session

Key files:
- `bridgeMain.ts` — Main bridge event loop
- `bridgeMessaging.ts` — Message serialization and routing
- `bridgePermissionCallbacks.ts` — Permission prompt forwarding
- `sessionRunner.ts` — Session lifecycle management
- `jwtUtils.ts` — JWT creation and validation
- `trustedDevice.ts` — Device trust establishment

### 6. Permission System (`src/hooks/toolPermission/`)

Every tool invocation passes through a permission check. The system supports multiple resolution strategies:

- **Interactive** (`interactiveHandler.ts`) — prompts the user for approval in the terminal
- **Coordinator** (`coordinatorHandler.ts`) — delegates to a coordinator agent
- **Swarm worker** (`swarmWorkerHandler.ts`) — delegates to the swarm leader

Permission modes include:
- `default` — ask the user for each sensitive operation
- `plan` — read-only mode, all write operations blocked
- `auto` — automatically approve based on configured rules and `CLAUDE.md` allowlists
- `bypassPermissions` — skip all permission checks (requires explicit opt-in)

### 7. Multi-Agent Swarms (`src/utils/swarm/`, `src/coordinator/`)

Claude Code supports spawning multiple agents that work in parallel on different parts of a task:

- **`AgentTool`** spawns isolated sub-agents, each with their own context window
- **`TeamCreateTool`** provisions "teammate" agents that can communicate via `SendMessageTool`
- **Swarm backends** support multiple execution environments:
  - `TmuxBackend` — runs each agent in a tmux pane
  - `ITermBackend` — runs each agent in an iTerm2 tab
  - `InProcessBackend` — runs agents as in-process workers
- The **coordinator** (`coordinatorMode.ts`) orchestrates task distribution and result aggregation
- **Leader permission bridge** forwards permission requests from workers to the leader agent

### 8. Memory System (`src/memdir/`)

Persistent memory allows Claude Code to remember facts across sessions:

- Memories are stored as markdown files in `~/.claude/memory/`
- `findRelevantMemories.ts` retrieves contextually relevant memories via embedding similarity
- `memoryScan.ts` indexes and catalogs stored memories
- Team-shared memories (`teamMemPaths.ts`) are synchronized across agents in a swarm
- The `extractMemories` service automatically distills reusable facts from conversations

### 9. Background Tasks (`src/tasks/`)

Claude Code can run tasks in the background while the user continues working:

| Task Type | Description |
|---|---|
| `LocalAgentTask` | A full agent session running as a background process |
| `LocalShellTask` | A shell command running in the background |
| `RemoteAgentTask` | An agent running on a remote server |
| `InProcessTeammateTask` | A teammate agent running in-process |
| `DreamTask` | Background "dream" processing during idle time |

---

## Key Files in Detail

### `main.tsx` (~4,700 lines)

The application entrypoint. Handles:
- Commander.js CLI argument parsing with dozens of flags
- Parallel startup prefetch (MDM settings, keychain, GrowthBook, API preconnect)
- React/Ink renderer initialization
- Feature flag evaluation for conditional module loading
- Multiple run modes: interactive REPL, headless, server, bridge, MCP server, SDK

### `QueryEngine.ts` (~1,300 lines)

The core engine that drives all LLM interactions. Manages:
- Prompt construction (system context, user context, memories, tool schemas)
- Streaming API calls with real-time token counting
- Tool-call extraction, validation, execution, and result injection
- Conversation turn management and continuation logic
- Error handling, retries, and rate limit backoff
- Session transcript recording
- File state snapshots for the `/rewind` feature

### `Tool.ts` (~800 lines)

Defines the type-level contracts for the entire tool system:
- `Tool<TInput>` — the core tool interface (schema, permissions, execute)
- `ToolUseContext` — execution context passed to every tool
- Permission types and resolution interfaces
- Progress reporting types per tool category
- Tool result formatting types

### `commands.ts` (~750 lines)

The slash command registry. Uses conditional imports to load different command sets based on environment (`ant` vs public) and feature flags. Manages:
- Command registration and deduplication
- Command argument parsing
- Help text generation
- Plugin-contributed commands

### `tools.ts` (~390 lines)

The tool registry. Demonstrates heavy use of feature flags for dead code elimination:

```typescript
const SleepTool = feature('PROACTIVE') || feature('KAIROS')
  ? require('./tools/SleepTool/SleepTool.js').SleepTool
  : null
```

---

## Tech Stack

| Category | Technology |
|---|---|
| Runtime | [Bun](https://bun.sh) |
| Language | TypeScript (strict mode) |
| Terminal UI | [React](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) |
| CLI Parsing | [Commander.js](https://github.com/tj/commander.js) (`@commander-js/extra-typings`) |
| Schema Validation | [Zod v4](https://zod.dev) |
| Code Search | [ripgrep](https://github.com/BurntSushi/ripgrep) (via `GrepTool`) |
| Protocols | [MCP SDK](https://modelcontextprotocol.io), LSP |
| LLM API | [Anthropic SDK](https://docs.anthropic.com) |
| Telemetry | OpenTelemetry + gRPC + BigQuery exporter |
| Feature Flags | [GrowthBook](https://www.growthbook.io) |
| Auth | OAuth 2.0 with PKCE, JWT, macOS Keychain |
| Styling | [Chalk](https://github.com/chalk/chalk) for terminal colors |

---

## Notable Design Patterns

### Parallel Startup Prefetch

Startup latency is aggressively optimized. Before the heavy module graph evaluates (~135ms of imports), three prefetch operations fire as top-level side effects:

```typescript
// main.tsx — fired before all other imports
profileCheckpoint('main_tsx_entry');
startMdmRawRead();        // MDM subprocess (plutil/reg query) in parallel
startKeychainPrefetch();   // Both macOS keychain reads in parallel (~65ms saved)
```

GrowthBook initialization, API preconnect, and bootstrap data fetch are also parallelized during startup.

### Dead Code Elimination via Feature Flags

Bun's `bun:bundle` feature flags enable compile-time dead code elimination. Entire modules are stripped from production builds:

```typescript
import { feature } from 'bun:bundle'

const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null

const coordinatorModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js')
  : null
```

Known feature flags: `PROACTIVE`, `KAIROS`, `BRIDGE_MODE`, `DAEMON`, `VOICE_MODE`, `AGENT_TRIGGERS`, `AGENT_TRIGGERS_REMOTE`, `MONITOR_TOOL`, `COORDINATOR_MODE`, `BREAK_CACHE_COMMAND`, `KAIROS_GITHUB_WEBHOOKS`, `KAIROS_PUSH_NOTIFICATION`

### Lazy Module Loading

Heavy dependencies are deferred via dynamic `import()`:
- OpenTelemetry (~400KB) — loaded only when telemetry is active
- gRPC (~700KB) — loaded only for telemetry export
- BigQuery exporter — loaded on first telemetry flush

### Agent Swarms and Teammates

Sub-agents are spawned via `AgentTool` for isolated parallel work. The swarm system goes further with `TeamCreateTool`, provisioning persistent "teammate" agents that:
- Run in separate terminal panes (tmux/iTerm) or in-process
- Communicate via `SendMessageTool` mailbox protocol
- Share memories via `teamMemorySync`
- Forward permission requests to the leader via `leaderPermissionBridge`

### Companion Sprites (Easter Egg)

The `buddy/` system generates a deterministic companion creature for each user, seeded from their config. Species include duck, goose, cat, dragon, octopus, penguin, axolotl, capybara, robot, and more — each with randomized rarity (common through legendary), hats, eye styles, and stat distributions. The companion is rendered as ASCII art via `CompanionSprite.tsx`.

### Vim Mode

A full vim emulation layer (`src/vim/`) implements motions, operators, text objects, and mode transitions (normal, insert, visual) for the prompt input.

### Context Window Management

The `/compact` command and `compact` service compress conversation history when the context window fills up, summarizing older messages to reclaim token budget while preserving essential information.

---

## Internal / Ant-Only Features

Several features are gated behind `process.env.USER_TYPE === 'ant'` (Anthropic employees only):

- `REPLTool` — interactive code evaluation
- `SuggestBackgroundPRTool` — automated PR creation suggestions
- Cache-breaking system prompt injection (`BREAK_CACHE_COMMAND` flag)
- Various internal debugging commands (`/heapdump`, `/debug-tool-call`, `/ant-trace`, etc.)

---

## Disclaimer

This repository archives source code that was leaked from Anthropic's npm registry on **2026-03-31**. All original source code is the intellectual property of [Anthropic](https://www.anthropic.com). This archive is provided for educational and research purposes.
