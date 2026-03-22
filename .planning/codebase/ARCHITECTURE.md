# Architecture

## Overview

«to-be-defined» is a persistent memory compression system for Claude Code. It captures tool usage across sessions, compresses observations using AI, and injects relevant context into future conversations.

The architecture follows a **layered, domain-driven design** with clear separation between hooks, orchestration, domain services, infrastructure, and persistence.

## System Layers

### 1. Lifecycle Hooks (Entry Points)

Claude Code invokes 5 hook scripts at key moments:

- `SessionStart` — Initializes new session, loads relevant memory
- `UserPromptSubmit` — Captures user messages and tool use
- `PostToolUse` — Records tool execution results
- `Summary` — Triggers compression and summarization
- `SessionEnd` — Finalizes session, persists state

Hook scripts live in `plugin/scripts/*-hook.js` (compiled from `src/hooks/`). They are thin wrappers that delegate to the CLI layer.

**Additional pre-hook**: "Smart Install" checks dependencies before first run.

### 2. CLI Layer

Located in `src/cli/`, the CLI provides adapters for different environments:

- `adapters/claude-code.ts` — Adapter for Claude Code
- `adapters/cursor.ts` — Adapter for Cursor IDE
- `adapters/raw.ts` — Raw JSON input handling

Handlers in `src/cli/handlers/` process each event type:

- `session-init.ts` — Session initialization
- `user-message.ts` — User message capture
- `file-edit.ts` — File edit events
- `observation.ts` — Tool result capture
- `summarize.ts` — Summarization trigger
- `session-complete.ts` — Session finalization

Each handler executes business logic via worker API calls or direct service invocation.

### 3. Worker Service (Orchestrator)

**Main file**: `src/services/worker-service.ts` (formerly 2000-line monolith, now ~300-line orchestrator)

The worker runs as a separate Bun process on port 37777. It:

- Starts the HTTP server (`src/services/server/Server.ts`)
- Manages process lifecycle (PID files, health monitoring)
- Delegates to domain services for business logic
- Coordinates background initialization (database, search, agents)
- Handles graceful shutdown and restart
- Manages MCP connections (ChromaMcpManager)

**Infrastructure services** (`src/services/infrastructure/`):

- `ProcessManager.ts` — Spawn/kill workers, PID management, stale process cleanup
- `HealthMonitor.ts` — Health checks, readiness probes, port availability
- `GracefulShutdown.ts` — Coordinated shutdown with timeout

### 4. Domain Services

Core business logic resides in `src/services/worker/`:

- `SessionManager.ts` — Event-driven session lifecycle, database-first persistence
- `SearchManager.ts` — Hybrid search (FTS5 + Chroma), timeline generation
- `TimelineService.ts` — Timeline formatting and grouping
- `FormattingService.ts` — Output formatting (table, rich, JSON)
- `BranchManager.ts` — Branch switching for settings/versioning
- `DatabaseManager.ts` — Database connection and migration coordination
- `SettingsManager.ts` — Settings persistence and defaults

**Agents** (`src/services/worker/agents/`):

- `SDKAgent.ts` — Default agent using Anthropic Claude (via Claude Agent SDK)
- `OpenRouterAgent.ts` — OpenRouter API integration
- `GeminiAgent.ts` — Google Gemini API integration

Agents implement a common interface and support observer-only mode for streaming.

### 5. HTTP Server & Routes

**Server**: `src/services/server/Server.ts` — Express app setup

**Middleware** (`src/services/server/Middleware.ts`):

- `createMiddleware` — Authentication, rate limiting, logging
- `summarizeRequestBody` — Request size limits
- `requireLocalhost` — Admin endpoint protection

**Routes** (`src/services/worker/http/routes/`):

- `SearchRoutes.ts` — Search, timeline, decisions, changes, context APIs
- `SessionRoutes.ts` — Session CRUD and observations
- `MemoryRoutes.ts` — Memory and summary storage
- `SettingsRoutes.ts` — Settings management, branch switching
- `LogsRoutes.ts` — Worker log streaming
- `ViewerRoutes.ts` — Web UI assets and API proxy
- `DataRoutes.ts` — Import/export

All routes extend `BaseRouteHandler` with `wrapHandler` for error handling.

### 6. Persistence Layer

#### SQLite (`src/services/sqlite/`)

- `Database.ts` — Connection management, WAL mode, MMAP config, schema repair (Python-assisted)
- `SessionStore.ts` — Main repository: sessions, observations, summaries, prompts
- `Observations.ts`, `Sessions.ts`, `Summaries.ts`, `Prompts.ts` — Focused data access
- `Timeline.ts` — Timeline queries
- `SessionSearch.ts` — FTS5 full-text search
- `migrations/` — Schema migrations (17+ versions) with runner

**Schema**:

- `sessions` — Session metadata (content_session_id, memory_session_id, status, timestamps)
- `observations` — Tool use, results, prompts, with type categorization
- `summaries` — Session summaries and memory messages
- `prompts` — User prompts with tool use context
- `transcripts` — Full conversation transcripts (for viewer)
- `diagnostics` — Worker health and errors
- `overviews` — Project overviews (mode-specific)

#### Chroma Vector Database

- `src/services/sync/ChromaSync.ts` — Syncs observations to Chroma for semantic search
- `src/services/sync/ChromaMcpManager.ts` — Manages MCP connection to Chroma subprocess
- Python-based (`uvx`), uses Sentence Transformers for embeddings

### 7. Search & Context

**Hybrid Search**:

1. **FTS5** — Keyword search for exact matches
2. **Chroma** — Vector similarity for semantic matches
3. **Filtering** — By project, type, date, concept, file path

**Context Generation** (`src/services/context/`):

- `ContextBuilder.ts` — Assembles context from memory with progressive disclosure
- `TokenCalculator.ts` — Token counting for budget enforcement
- `formatters/` — Markdown, colorized output
- `sections/` — Header, summary, timeline, footer rendering

### 8. MCP Server

**File**: `src/servers/mcp-server.ts`

Exposes tools to Claude via Model Context Protocol:

- `search` — Full-text + semantic search
- `timeline` — Chronological context
- `get_observation` — Fetch specific observation
- `list_sessions` — Session listing

MCP server runs in same process as worker and communicates via stdio or SSE.

### 9. UI — Web Viewer

**React UI** (`src/ui/viewer/`):

- Built to `plugin/ui/viewer.html` (inline bundle)
- Served at http://localhost:37777
- Real-time memory stream via SSE
- Settings, search, project management

### 10. Integration Layer

**Cursor Integration** (`src/services/integrations/CursorHooksInstaller.ts`):

- Installs hooks into Cursor's hook system
- Updates context files dynamically
- Supports unified CLI mode (preferred) and legacy shell scripts

**Smart Install** (`src/cli/handlers/index.ts` → `smart-install`):

- Checks dependencies (Bun, uv, Python) before hooking
- Auto-installs missing components

## Data Flow

### Session Lifecycle

1. **Start** — Hook calls CLI → SessionManager.initializeSession() → loads recent context
2. **User Message** — Captured, stored as observation or prompt
3. **Observation** — Tool use/result stored via SessionManager
4. **Summarize** — Periodic compression; AI generates summaries/memory messages
5. **End** — Marks session complete, final background tasks

### Search Query

1. Client calls `/api/search?query=...`
2. SearchRoutes → SearchManager.search()
3. Parallel:
   - FTS5 query for keyword matches
   - Chroma query for semantic matches
4. Merge, deduplicate, apply filters
5. Return unified result set with metadata

### Context Injection

1. New session → SessionStart hook
2. Worker API `/api/context/inject` called by Claude Code
3. ContextBuilder loads relevant observations (progressive disclosure)
4. Returns formatted context (with `<memory>` tags or custom format)
5. Claude auto-injects into conversation

## Key Architectural Patterns

- **Orchestrator Pattern** — worker-service.ts delegates to specialized services
- **Domain-Driven Design** — Domain services encapsulate business rules
- **Repository Pattern** — SessionStore, Observations, etc. abstract persistence
- **Event-Driven** — SessionManager emits events; observers (agents) react
- **Dependency Injection** — Constructors accept interfaces (e.g., routes receive managers)
- **Graceful Degradation** — Fallbacks for missing Chroma, malformed DB schemas
- **Background Initialization** — Worker starts quickly; heavy init (search, Chroma) runs async
- **Progressive Disclosure** — Token budgets and layered retrieval to control cost

## Cross-Cutting Concerns

- **Logging**: Structured logger with categories (SYSTEM, HTTP, DB, CHROMA, etc.)
- **Error Handling**: Centralized errorHandler middleware; try/catch with error logging
- **Observability**: Health endpoints (`/health`, `/ready`), log streaming
- **Security**: Localhost-only admin endpoints; API key validation; environment sanitization
- **Configuration**: SettingsDefaultsManager + EnvManager; layered from defaults, file, env
- **Testing**: Bun test; mirrors src structure; integration tests for server, worker, MCP
- **Internationalization**: README fully translated; codebase strings mostly English

## Deployment Model

- **Installation**: Via `/plugin marketplace add thedotmack/«to-be-defined»` then `/plugin install`
- **Worker**: Bun service managed by supervisor (see `src/supervisor/`)
- **Port**: 37777 (configurable via `CLAUDE_MEM_WORKER_PORT`)
- **Data Dir**: `~/.«to-be-defined»/` (configurable via `CLAUDE_MEM_DATA_DIR`)
- **Auto-start**: Hooks auto-start worker on demand if not running
- **Cross-Platform**: Windows, macOS, Linux with platform-specific adjustments (e.g., Windows spawn cooldown)

## Evolution & Technical Debt

- **Recent Refactor**: worker-service.ts split into orchestrator (Dec 2025) — reduced from 2000 to 300 lines
- **Migration Complexity**: 17+ DB migrations; schema repair logic requires Python
- **Dual ID System**: content_session_id vs memory_session_id requires careful handling
- **Legacy Artifacts**: pendingMessages deprecated; FTS5 marked for removal in v7.0.0; legacy shell script support
- **Windows Quirks**: Special spawn cooldown, PID management, path handling

See `CONCERNS.md` for detailed risk assessment.
