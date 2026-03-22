# Tech Stack

## Languages & Runtime

- **Primary Language**: TypeScript (strict mode)
- **Runtime**: Node.js (>=18.0.0)
- **JavaScript Engine**: Bun (>=1.0.0) — used for process management, bundling, and test runner
- **Module System**: ES Modules (type: "module" in package.json)

## Frameworks & Libraries

### Core Frameworks

- **Express** (^4.18.2) — HTTP server for worker API
- **React** (^18.3.1) & **React DOM** — Web Viewer UI at http://localhost:37777
- **Model Context Protocol SDK** (^1.25.1) — MCP server/client for Claude Code tool integration
- **Anthropic Claude Agent SDK** (^0.1.76) — SDK for building AI agents

### Utilities & Supporting Libraries

- **glob** (^11.0.3) — File pattern matching
- **handlebars** (^4.7.8) — Template engine (for certain outputs)
- **yaml** (^2.8.2) — YAML parsing/serialization
- **ansi-to-html** (^0.7.2) — Terminal output conversion for web viewer
- **dompurify** (^3.3.1) — DOM sanitization for viewer UI
- **zod-to-json-schema** (^3.24.6) — Schema conversion

### Development Dependencies

- **TypeScript** (^5.3.0) — Type checking and compilation
- **esbuild** (^0.27.2) — Fast bundling and build
- **tsx** (^4.20.6) — TypeScript execution (used in scripts)
- **tree-sitter** parsers — Multiple languages for smart file reading:
  - tree-sitter-c, tree-sitter-cpp, tree-sitter-go, tree-sitter-java
  - tree-sitter-javascript, tree-sitter-python, tree-sitter-ruby, tree-sitter-rust, tree-sitter-typescript

### Optional Dependencies

- **tree-kill** (^1.2.2) — Cross-platform process tree termination

## Configuration Files

- **tsconfig.json** — TypeScript configuration (target ES2022, strict, React JSX)
- **package.json** — NPM scripts, dependencies, exports
- **CLAUDE.md** (root and per-directory) — Project-specific instructions for Claude
- **.mcp.json** — MCP server configuration
- **.translation-cache.json** — i18n cache for README translations
- **.gitignore** — Standard exclusions

## Build System

- **Build Script**: `scripts/build-hooks.js` compiles TypeScript hooks to `plugin/scripts/*-hook.js`
- **Sync to Marketplace**: `scripts/sync-marketplace.cjs` copies built plugin to `~/.claude/plugins/marketplaces/thedotmack`
- **Bundling**: esbuild with define for `__DEFAULT_PACKAGE_VERSION__`
- **Distribution**: NPM package includes `dist/` and `plugin/` directories

## Test Framework

- **Runner**: Bun's built-in test runner (`bun test`)
- **Assertions**: `bun:test` (describe/it/expect, mock)
- **Coverage**: Not explicitly configured; bun supports `--coverage` flag

## Database

- **Primary**: SQLite 3 via `bun:sqlite` — local file-based storage
- **Vector Search**: Chroma (Python-based, managed via `uv` and subprocess)

## Key Directories

- `src/` — All TypeScript source code
- `dist/` — Compiled output (excluded from git, built)
- `plugin/` — Plugin scripts deployed to user's system
- `tests/` — Test suite mirroring src structure
- `docs/` — Documentation (MDX) for https://docs.«to-be-defined».ai
- `scripts/` — Build, sync, translation, and utility scripts
- `.planning/` — Project planning artifacts (STATE.md, codebase maps)
- `.claude/` — Plugin configuration and data (user's home, not in repo)

## Engineering Principles

- **Type Safety**: strict: true, noImplicitAny, consistent casing
- **Modern JS**: ES2022 target, optional chaining, nullish coalescing
- **Tree Shaking**: ESM exports with sideEffects: false implied by package format
- **Cross-Platform**: Windows, macOS, Linux support with platform-specific code paths
- **Observability**: Structured logging via `logger` utility with categories

## Version & Packaging

- **Version**: 10.6.2 (from package.json)
- **License**: AGPL-3.0
- **Repository**: https://github.com/thedotmack/«to-be-defined»
- **NPM**: Published as `«to-be-defined»` (but plugin installation uses `/plugin marketplace` commands)
- **Exports**: Main entry `./dist/index.js`, SDK entry `./dist/sdk/index.js`, modes `./plugin/modes/*`

---

## Integration Highlights

See `INTEGRATIONS.md` for external service connections.
