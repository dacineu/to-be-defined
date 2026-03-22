# External Integrations

## AI Provider APIs

«to-be-defined» supports multiple AI backends for compression and semantic operations:

### Anthropic Claude (default)

- **SDK**: `@anthropic-ai/claude-agent-sdk`
- **Integration**: `src/services/worker/agents/SDKAgent.ts`
- **Auth**: `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` (Claude Code OAuth)
- **Usage**: Primary agent for generating summaries, memory messages, and context compression.
- **Rate Limits**: Subject to Anthropic's limits; SDK handles retries.

### OpenRouter

- **Agent**: `OpenRouterAgent` (`src/services/worker/agents/OpenRouterAgent.ts`)
- **Endpoint**: OpenRouter API (https://openrouter.ai)
- **Auth**: `OPENROUTER_API_KEY`
- **Model**: Configurable via `CLAUDE_MEM_OPENROUTER_MODEL` (default: `x-ai/grok-2-1212`).
- **Billing**: Optional `enable_billing` setting to bypass rate limits on some models.
- **Features**: Supports multiple models; chooses fallback models on 429 errors.

### Google Gemini

- **Agent**: `GeminiAgent` (`src/services/worker/agents/GeminiAgent.ts`)
- **Auth**: `GEMINI_API_KEY` (or via Google application default credentials)
- **Models**: Configured via settings; supports `gemini-2.0-flash`, etc.
- **Billing**: Conditionally applies rate limiting based on billing status.
- **Note**: Does not implement resume functionality (as of Dec 2025).

**Agent Selection**: Based on configuration (`provider` setting). Each agent implements common interface (observe, act, continue, etc.). `SDKAgent` is the reference implementation.

## Databases

### SQLite

- **Driver**: `bun:sqlite` (Bun's built-in SQLite)
- **File Location**: `~/.«to-be-defined»/«to-be-defined».db` (default; configurable via `CLAUDE_MEM_DATA_DIR`)
- **Configuration**:
  - WAL mode enabled (`journal_mode=WAL`)
  - MMAP size: 256MB (`SQLITE_MMAP_SIZE_BYTES`)
  - Cache size: 10,000 pages (`SQLITE_CACHE_SIZE_PAGES`)
- **Schema**: 7+ tables (sessions, observations, summaries, prompts, transcripts, diagnostics, overviews) with 17+ migrations.
- **Migrations**: Automatic on startup; `migrations/runner.ts`.
- **Repair**: Python-assisted schema repair for malformed indexes (requires `python3`).

### Chroma Vector Database

- **Purpose**: Semantic search via embeddings.
- **Architecture**: Python subprocess managed by `uvx` (requires `uv` and Python).
- **Integration**: `ChromaMcpManager` runs Chroma as an MCP server; `ChromaSync` syncs observations.
- **Embedding Model**: Sentence Transformers (all-MiniLM-L6-v2 or similar).
- **Collection**: Per-project embeddings stored; sync ensures consistency with SQLite.
- **Backfill**: Initial sync can be extensive; runs in background with progress logging.
- **Failure**: If Chroma unavailable, falls back to FTS5 keyword search only.

## Model Context Protocol (MCP)

- **SDK**: `@modelcontextprotocol/sdk`
- **Server**: `src/servers/mcp-server.ts` exposes tools (`search`, `timeline`, `get_observation`, `list_sessions`) to Claude Code via stdio/SSE.
- **Client**: `ChromaMcpManager` acts as MCP client to talk to Chroma.
- **Transport**: Stdio for local subprocess; HTTP SSE possible.
- **Tools**: Auto-discovered by Claude Code; `mem-search` skill uses these endpoints.

## IDE Integrations

### Cursor

- **Integrator**: `CursorHooksInstaller.ts`
- **Installation**: `/plugin install` can optionally install Cursor hooks into Cursor's hook system.
- **Modes**:
  - **Unified CLI** (recommended): Cursor hook calls «to-be-defined» CLI directly; no legacy shell scripts.
  - **Legacy Shell Scripts**: `.sh` (macOS/Linux) and `.bat` (Windows) placed in Cursor hooks dir (supported for backward compatibility; installer can remove).
- **Context Updates**: Dynamic context file updates for project-specific memory.
- **Detection**: Checks `process.env.LOCALAPPDATA` on Windows, standard paths on Unix.

### Claude Code

- **Primary Target**: The plugin is designed for Claude Code.
- **Hook Registration**: Via plugin system; hooks auto-invoked.
- **OAuth**: Can use `CLAUDE_CODE_OAUTH_TOKEN` for Anthropic API if no `ANTHROPIC_API_KEY`.

## System & OS Integrations

### Process Supervision

- **Supervisor** (`src/supervisor/`):
  - Manages Bun worker process (spawn, monitor, restart).
  - PID file storage: `~/.«to-be-defined»/worker.pid` (default).
  - Signal handling: `SIGTERM`, `SIGINT`, `SIGHUP` for graceful shutdown.
- **ProcessRegistry**: Tracks child processes (e.g., Chroma subprocess) for cleanup.

### Health & Readiness

- **Endpoints**:
  - `/health` — Liveness; returns 200 if worker process alive.
  - `/ready` — Readiness; returns 200 only after initialization complete.
  - `/version` — Version string from `package.json`.
- **Timeouts**: Configurable `CLAUDE_MEM_HEALTH_TIMEOUT_MS` (default 5s).
- **Managed Mode**: Some checks suppressed if `CLAUDE_MEM_MANAGED=true` (when managed by supervisor).

### File System

- **Data Dir**: `~/.«to-be-defined»/` (default; override with `CLAUDE_MEM_DATA_DIR`).
  - Contains `«to-be-defined».db`, `logs/`, `chroma/`, `settings.json`, `worker.pid`.
- **Logs**: `~/.«to-be-defined»/logs/worker-YYYY-MM-DD.log` (Bun's built-in logger rotates daily).
- **Settings**: `~/.«to-be-defined»/settings.json` (user preferences: AI provider, models, billing, context limits).
- **Temporary Files**: Python repair script uses `os.tmpdir()`.

## Webhooks & Callbacks

- **None**: «to-be-defined» does not expose outgoing webhooks. All integrations are inbound (hooks, APIs).
- **SSE**: Server-Sent Events for real-time log streaming (`/api/logs/stream`).
- **Admin Endpoints**: `/admin/*` for shutdown, restart, settings reload (localhost only).

## Authentication & Authorization

- **Local Only**: Worker binds to `localhost` by default (`127.0.0.1`). Can be configured to bind to all interfaces? Not recommended.
- **Admin Protection**: `requireLocalhost` middleware ensures only localhost can access admin routes.
- **API Keys**: AI provider keys stored in environment variables or settings (encrypted? No, plain in settings.json; env vars preferred).
- **No User Accounts**: Single-user system; no multi-tenancy.

## External Dependencies (Binaries)

- **Bun**: Required runtime (auto-installed via smart install if missing).
- **uv**: Python package manager for Chroma (auto-installed if missing via `uvx`).
- **Python**: Required for Chroma embeddings and schema repair (Python 3.10+).
- **tree-sitter-cli**: Used during build for generating parsers? Actually devDependency but not used at runtime.

## Configuration via Environment

Key environment variables:

| Variable | Purpose |
|----------|---------|
| `CLAUDE_MEM_DATA_DIR` | Override data directory location |
| `CLAUDE_MEM_WORKER_PORT` | HTTP port (default 37777) |
| `CLAUDE_MEM_WORKER_HOST` | Bind host (default 127.0.0.1) |
| `CLAUDE_MEM_HEALTH_TIMEOUT_MS` | Health check timeout |
| `CLAUDE_MEM_OPENROUTER_MODEL` | Default OpenRouter model |
| `CLAUDE_MEM_PYTHON_VERSION` | Python version for Chroma (default 3.13) |
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude Code OAuth token (alternative) |
| `OPENROUTER_API_KEY` | OpenRouter API key |
| `GEMINI_API_KEY` | Gemini API key |
| `CLAUDE_CONFIG_DIR` | Claude Code config directory (default `~/.claude`) |
| `CLAUDE_MEM_MANAGED` | Set `true` if supervisor manages worker (affects readiness) |
| `CLAUDE_MEM_SKIP_TOOLS` | Comma-separated list of tools to skip in MCP (`ListMcpResourcesTool,SlashCommand,Skill,TodoWrite,AskUserQuestion`) |

## Internationalization

- **README**: Fully translated into 40+ languages via `scripts/translate-readme/`.
- **No runtime i18n**: UI and logs are English-only.
- **Translation Process**: Uses external translation service; cached in `.translation-cache.json`.

## Third-Party Services

- **OpenRouter**: External API; requires account and credits.
- **Anthropic**: External API; requires billing.
- **Google Gemini**: External API; requires API key and billing.
- **GitHub**: NPM registry, GitHub Actions CI, releases via `np`.
- **Mintlify**: Documentation hosting (https://docs.«to-be-defined».ai).

## Webhooks? No

«to-be-defined» does **not** send webhooks to external services. All communication is:
- Inbound: Claude Code → local hooks → worker API
- Outbound: Worker → AI provider APIs (Anthropic/OpenRouter/Gemini) and Chroma subprocess

## Security Considerations

- **API Keys**: Stored in user's settings file or environment; never transmitted except to respective AI providers.
- **Local Network**: Worker only listens on localhost by default. If bound to external interface, firewall caution.
- **Process Isolation**: Worker runs as separate process; supervisor manages with PID and signal handling.
- **Environment Sanitization**: Supervisors strips sensitive env vars from logs (see `src/supervisor/env-sanitizer.ts`).
- **SQL Injection**: Prevented via parameterized queries.
- **XSS**: Viewer UI sanitizes with `dompurify`.

## Integration Health

- **Chroma Auto-Install**: `uvx` fetches latest Chroma on first run if not present.
- **Fallbacks**: If Chroma fails to start, search degrades to FTS5 only.
- **Smart Install**: Checks for Bun, uv, python; installs if missing (user permission prompts).
- **Upgrade Safety**: Version marker files ensure idempotent installs; hooks use version check to avoid overwriting newer versions.

---

This integration matrix reflects the external dependencies and communication flows essential for «to-be-defined»'s operation. All network calls are outbound to trusted providers; no inbound external connections are accepted beyond localhost.
