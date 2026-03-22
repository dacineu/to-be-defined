# Code Structure

## Top-Level Directory Layout

```
./
├── src/                    # All TypeScript source
├── tests/                  # Test suite (~mirrors src/)
├── docs/                   # Documentation (MDX)
├── plugin/                # Built plugin (deployed to user system)
├── scripts/               # Build, sync, translation, utilities
├── .planning/             # Project planning (STATE.md, codebase maps)
├── .claude/               # (Local only) plugin config & data
├── .github/               # CI/CD workflows
├── openclaw/              # OpenClaw gateway installer
├── ragtime/               # Separate licensed component (PolyForm Noncommercial)
├── installer/             # Installer scripts
├── cursor-hooks/          # Cursor-specific hook assets
├── package.json           # Dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── README.md              # Main documentation (i18n)
├── CHANGELOG.md           # Auto-generated changelog
├── CLAUDE.md              # Project instructions for Claude
└── LICENSE                # AGPL-3.0
```

## Source Tree (`src/`)

```
src/
├── bin/                    # Standalone utility scripts
│   ├── cleanup-duplicates.ts
│   └── import-xml-observations.ts
├── cli/                    # Command-line interface
│   ├── adapters/          # Environment adapters
│   │   ├── claude-code.ts
│   │   ├── cursor.ts
│   │   └── raw.ts
│   ├── handlers/          # Event handlers (one per lifecycle)
│   │   ├── context.ts
│   │   ├── file-edit.ts
│   │   ├── index.ts       # Handler registry
│   │   ├── observation.ts
│   │   ├── session-init.ts
│   │   ├── session-complete.ts
│   │   ├── summarize.ts
│   │   └── user-message.ts
│   ├── claude-md-commands.ts
│   ├── hook-command.ts
│   ├── stdin-reader.ts
│   └── types.ts
├── hooks/                 # Lifecycle hook scripts (single output file)
│   └── hook-response.ts  # Compiled hook entry point
├── sdk/                   # Claude Agent SDK integration
│   ├── index.ts
│   ├── parser.ts
│   └── prompts.ts
├── servers/               # MCP server
│   └── mcp-server.ts
├── services/              # Business logic layer
│   ├── context/           # Context generation for injection
│   │   ├── ContextBuilder.ts
│   │   ├── ContextConfigLoader.ts
│   │   ├── TokenCalculator.ts
│   │   ├── ObservationCompiler.ts
│   │   ├── formatters/
│   │   │   ├── ColorFormatter.ts
│   │   │   └── MarkdownFormatter.ts
│   │   ├── sections/
│   │   │   ├── FooterRenderer.ts
│   │   │   ├── HeaderRenderer.ts
│   │   │   ├── SummaryRenderer.ts
│   │   │   └── TimelineRenderer.ts
│   │   └── index.ts
│   ├── domain/
│   │   ├── ModeManager.ts
│   │   └── types.ts
│   ├── infrastructure/    # Process & health management
│   │   ├── GracefulShutdown.ts
│   │   ├── HealthMonitor.ts
│   │   ├── ProcessManager.ts
│   │   └── index.ts
│   ├── integrations/      # IDE integrations
│   │   ├── CursorHooksInstaller.ts
│   │   ├── index.ts
│   │   └── types.ts
│   ├── queue/             # Session queue processing
│   │   └── SessionQueueProcessor.ts
│   ├── server/            # HTTP server
│   │   ├── Server.ts
│   │   ├── Middleware.ts
│   │   ├── ErrorHandler.ts
│   │   ├── allowed-constants.ts
│   │   └── index.ts
│   ├── smart-file-read/   # Tree-sitter based file parsing
│   │   ├── parser.ts
│   │   └── search.ts
│   ├── sqlite/            # Database layer
│   │   ├── Database.ts
│   │   ├── SessionStore.ts
│   │   ├── Observations.ts
│   │   ├── Sessions.ts
│   │   ├── Summaries.ts
│   │   ├── Prompts.ts
│   │   ├── Timeline.ts
│   │   ├── SessionSearch.ts
│   │   ├── Migration.ts
│   │   ├── migrations/
│   │   │   ├── runner.ts
│   │   │   └── (001–017)
│   │   ├── import/
│   │   │   ├── bulk.ts
│   │   │   └── (other)
│   │   ├── observations/
│   │   ├── prompts/
│   │   ├── sessions/
│   │   ├── summaries/
│   │   └── index.ts
│   ├── sync/              # Chroma sync & MCP
│   │   ├── ChromaMcpManager.ts
│   │   └── ChromaSync.ts
│   ├── transcripts/       # Transcript processing
│   │   ├── cli.ts
│   │   ├── config.ts
│   │   ├── processor.ts
│   │   ├── state.ts
│   │   ├── watcher.ts
│   │   └── types.ts
│   └── worker/            # Worker-specific logic
│       ├── SessionManager.ts
│       ├── SearchManager.ts
│       ├── TimelineService.ts
│       ├── FormattingService.ts
│       ├── BranchManager.ts
│       ├── DatabaseManager.ts
│       ├── SettingsManager.ts
│       ├── SSEBroadcaster.ts
│       ├── agents/
│       │   ├── SDKAgent.ts
│       │   ├── OpenRouterAgent.ts
│       │   ├── GeminiAgent.ts
│       │   ├── ResponseProcessor.ts
│       │   ├── FallbackErrorHandler.ts
│       │   └── types.ts
│       ├── http/
│       │   ├── BaseRouteHandler.ts
│       │   ├── middleware.ts
│       │   └── routes/
│       │       ├── SearchRoutes.ts
│       │       ├── SessionRoutes.ts
│       │       ├── MemoryRoutes.ts
│       │       ├── SettingsRoutes.ts
│       │       ├── LogsRoutes.ts
│       │       ├── ViewerRoutes.ts
│       │       └── DataRoutes.ts
│       ├── search/         # Search implementation details
│       ├── session/        # Session event handling
│       ├── validation/
│       ├── events/
│       ├── CLAUDE.md
│       ├── README.md
│       └── worker-types.ts
├── shared/                 # Shared utilities
│   ├── EnvManager.ts
│   ├── SettingsDefaultsManager.ts
│   ├── paths.ts
│   ├── worker-utils.ts
│   ├── hook-constants.ts
│   ├── plugin-state.ts
│   ├── timeline-formatting.ts
│   ├── EnvChecks.ts
│   └── CLAUDE.md
├── supervisor/             # Process supervision
│   ├── index.ts
│   ├── env-sanitizer.ts
│   ├── process-registry.ts
│   └── signal-handlers.ts
├── types/                  # Global type definitions
│   ├── transcript.ts
│   ├── database.ts
│   └── (others)
├── ui/                    # Web Viewer (React)
│   └── viewer/
│       ├── index.html (built)
│       └── (React components)
├── utils/                 # Logging and misc
│   ├── logger.ts
│   ├── claude-md-utils.ts
│   └── (others)
└── (index files)
```

## Test Structure (`tests/`)

```
tests/
├── context/              # Context generation tests
├── hooks/                # Hook handler tests
├── infrastructure/      # Process/health tests
├── integration/         # Integration tests
├── server/              # HTTP server tests
├── services/
│   ├── sqlite/          # Database tests
│   ├── worker/          # Worker logic tests
│   └── (others)
├── shared/              # Shared utils tests
├── supervisor/          # Supervisor tests
├── utils/               # Logger and other tests
├── CLAUDE.md            # Test suite metadata (auto-generated)
├── hook-lifecycle.test.ts
├── gemini_agent.test.ts
├── worker-spawn.test.ts
├── zombie-prevention.test.ts
└── (many *.test.ts files)
```

Tests mirror the `src/` structure and use Bun's test runner (`bun:test`).

## Build & Distribution Structure

- **Source**: `src/**/*.ts` (ES Modules)
- **Build Output**:
  - `dist/` — Main library (`index.js`, `sdk/`, `modes/`)
  - `plugin/` — Hook scripts (`scripts/*-hook.js`) and UI (`ui/viewer.html`)
  - `plugin/scripts/` — Pre/post hooks, smart install, cli
  - `plugin/modes/` — Mode definitions (JSON)
  - `plugin/ui/` — Inline viewer
- **Marketplace Sync**: `~/.claude/plugins/marketplaces/thedotmack/` mirrors built plugin

## Naming Conventions

- **Directories**: kebab-case (e.g., `smart-file-read`, `context-generator`) or camelCase for some
- **Files**: kebab-case for folders; `.ts` files use PascalCase for classes, camelCase for modules (e.g., `SessionManager.ts`, `hook-command.ts`)
- **Classes**: PascalCase (`Server`, `SessionManager`, `SearchManager`)
- **Interfaces/Types**: PascalCase (`RouteHandler`, `Observation`, `Session`)
- **Functions/variables**: camelCase (`initializeSession`, `shouldSkipSpawnOnWindows`)
- **Constants**: UPPER_SNAKE_CASE (`HOOK_TIMEOUTS`, `SQLITE_MMAP_SIZE_BYTES`)
- **Test files**: kebab-case or `.test.ts` suffix (e.g., `hook-lifecycle.test.ts`)

## Key Entry Points

| Component | Entry Point | Purpose |
|-----------|------------|---------|
| Hook (SessionStart) | `plugin/scripts/session-init-hook.js` | Initializes session, loads context |
| Hook (UserPromptSubmit) | `plugin/scripts/context-hook.js` | Captures user message |
| Hook (PostToolUse) | `plugin/scripts/observation-hook.js` | Captures tool result |
| Hook (Summary) | `plugin/scripts/summarize-hook.js` | Triggers compression |
| Hook (SessionEnd) | `plugin/scripts/session-complete-hook.js` | Finalizes session |
| CLI (direct) | `src/cli/stdin-reader.ts` | Reads stdin, routes to handlers |
| Worker API | `src/services/worker-service.ts` | Starts Bun worker (port 37777) |
| HTTP Server | `src/services/server/Server.ts` | Express app setup and route registration |
| MCP Server | `src/servers/mcp-server.ts` | Model Context Protocol tool server |
| Main SDK | `src/sdk/index.ts` | Library entry point for programmatic use |

## Configuration Locations

- **Default Settings**: `src/shared/SettingsDefaultsManager.ts`
- **Environment Handling**: `src/shared/EnvManager.ts`
- **Paths**: `src/shared/paths.ts`
- **Hook Constants**: `src/shared/hook-constants.ts` (timeouts, retries)
- **Mode Definitions**: `plugin/modes/*.json`
- **User Settings**: `~/.«to-be-defined»/settings.json` (user's home)
- **Project Context**: `.planning/STATE.md` (project-specific)

## Important Implementation Notes

- **ESM Only**: All code uses `import`/`export`, no CommonJS
- **Bun APIs**: Uses `bun:sqlite`, `bun:test`, `Bun.serve` (maybe), `bun:build` (via esbuild)
- **Tree Shaking**: ESM exports enable dead code elimination
- **Build-time Injection**: `__DEFAULT_PACKAGE_VERSION__` defined via esbuild `--define`
- **Dynamic Imports**: Some modules loaded lazily (e.g., Chroma McpManager after DB init)
- **Platform Checks**: `process.platform` used for Windows-specific logic
