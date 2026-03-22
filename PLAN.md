# «to-be-defined»: Implementation Plan

**Derivative of**: «to-be-defined» (thedotmack/«to-be-defined» v10.6.2)
**Vision**: High-performance, enterprise-ready memory system with Rust core, multi-tenancy, on-device AI, and intelligent capability integration that automatically discovers, deduplicates, and incorporates unique functionality from any ecosystem (skills, plugins, agents, MCP servers) while trimming redundant code.

---

## Executive Summary

«to-be-defined» reimagines the «to-be-defined» architecture with a **Rust core** for performance, safety, and cross-language interoperability. It adds:

- **Multi-tenancy**: Isolated projects/users with role-based access control
- **On-device AI**: Local LLM support (Ollama, llamafile) for privacy-sensitive environments
- **Enterprise features**: Audit logging, metrics, compliance reports, SSO integration
- **Capability Mapping System**: Automatic discovery and documentation of all installed Claude Code plugins/skills to prevent redundancy and optimize resource usage
- **Cloud-native**: Docker, Kubernetes deployment with horizontal scaling
- **Language bindings**: Rust core with Node.js (npm) and Python (PyPI) packages

The project maintains **100% backward compatibility** with «to-be-defined»'s data format and Claude Code hook interface.

---

## Goals

| Goal | Description | Success Metric |
|------|-------------|----------------|
| **Performance** | 10x faster observation processing, sub-millisecond query latency | P99 < 1ms for search, 10k obs/sec ingestion |
| **Security** | Zero-trust multi-tenancy, audit trail, RBAC | SOC2-ready audit logs, role-based permissions |
| **Extensibility** | Intelligent integration of capabilities from any ecosystem (skills, plugins, agents, MCP) with automatic deduplication | `«to-be-defined» capabilities import` auto-trims 50%+ code bloat, only unique features integrated |
| **Privacy** | On-device AI option (no cloud API calls) | All data stays local; no external network when using local LLM |
| **Enterprise Ready** | Containerized deployment, metrics, HA support | Helm chart, Prometheus metrics, multi-node clustering |
| **Interoperability** | Rust core accessible from Node.js and Python | `npm install «to-be-defined»` + `pip install «to-be-defined»` both work |
| **Ecosystem Compatibility** | Import/export capability manifests with OpenClaw, Codex, and other projects | JSON/YAML manifest import/export under 5s for 1000 capabilities |

---

## Non-Goals

- Rewriting Claude Code itself (only the memory plugin)
- Creating a new Claude competitor
- Building a full LLM serving platform (uses existing Ollama/cloud APIs)
- Supporting non-Claude IDEs (focus on Claude Code ecosystem)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Claude Code (IDE)                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐                  │
│  │ SessionStart│  │PostToolUse │  │    Stop    │                  │
│  └─────┬──────┘  └─────┬──────┘  └──────┬─────┘                  │
│        │ hooks         │ hooks          │ hooks                   │
└────────┼────────────────┼────────────────┼─────────────────────────┘
         │ JSON           │ JSON           │ JSON                    │
         ▼                ▼                ▼                         │
┌─────────────────────────────────────────────────────────────────────┐
│                    «to-be-defined» Plugin (Node.js)                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Hook Handlers (unchanged from upstream, minimal changes)   │   │
│  └─────────────────────────────┬───────────────────────────────┘   │
│                                │ HTTP API (localhost:37777)        │
└────────────────────────────────┼───────────────────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Rust Core Library     │
                    │   (libclaude_memo.so)   │
                    │                         │
                    │  • Session Manager     │
                    │  • Storage (SQLite)    │
                    │  • Search (RapidFuzz + │
│                    │    Optional Chroma)    │
│  • Agent Abstraction│  • AI Backends (Local/Cloud)│
│                    │  • Audit Logger       │
│                    │  • Multi-tenancy      │
│                    │  • Capability Registry│
│                    │  • **Capability Integrator**│
│                    │    - Universal Scanner    │
│                    │    - AST Analyzer         │
│                    │    - Plus-Value Engine    │
│                    │    - Rebuild Generator    │
│                    │    - Import/Export        │
│                    └─────────┬─────────────┘
│                              │ FFI (C ABI)
│                              │
│        ┌─────────────────────┼─────────────────────┐
│        │                     │                     │
│        ▼                     ▼                     ▼
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  │ Node.js     │    │ Python      │    │ Direct      │
│  │ Binding     │    │ Binding     │    │ (Rust CLI)  │
│  │ (npm)       │    │ (PyPI)      │    │             │
│  └─────────────┘    └─────────────┘    └─────────────┘
│
└─────────────────────────────────────────────────────────────
                    │
        ┌───────────┼───────────┐
        │           │           │
        ▼           ▼           ▼
  ┌─────────┐ ┌─────────┐ ┌─────────┐
  │SQLite   │ │Chroma   │ │Ollama   │
  │(local)  │ │(optional)│ │(optional)│
  └─────────┘ └─────────┘ └─────────┘
```

**Key changes from upstream**:
- Hook layer unchanged (backward compatible)
- Worker logic moved from Bun/TypeScript to Rust core
- Node.js and Python bindings wrap Rust FFI
- Optional on-device AI via Ollama
- Multi-tenancy from day one (single-tenant default)
- Comprehensive audit logging (structured JSON)
- **Intelligent Capability Integration**: Universal scanner, AST analysis, plus-value scoring, auto-trimming, rebuild generator, import/export
- **Code bloat reduction**: Automatically strip redundant functionality from imported resources, keeping only unique additions
- **Ecosystem compatibility**: Share capability manifests with OpenClaw, Codex, and other projects

---

## Phase Breakdown

### Phase 1: Foundation & Rust Core
**Duration**: 6 weeks
**Milestone**: Standalone Rust library with basic session management

#### Tasks

1. **Project Setup**
   - Create Rust workspace: `«to-be-defined»-core` (library), `«to-be-defined»-cli` (binary), `«to-be-defined»-sys` (FFI)
   - Configure CI (GitHub Actions): Rust tests, clippy, fmt, MSRV check (1.70+)
   - Set up code coverage (cargo tarpaulin)
   - Define crate structure

2. **Data Model**
   - Translate SQLite schema from «to-be-defined» to Rust types (using `rusqlite` or `sqlx`)
   - Implement migrations system (same 17 migrations as upstream)
   - Create safe abstractions: `SessionStore`, `ObservationStore`, `SummaryStore`
   - Ensure schema compatibility with upstream (same `sessions`, `observations`, etc.)

3. **Storage Layer**
   - SQLite connection pool (using `r2d2` or `bb8`)
   - WAL mode, MMAP config (256MB)
   - Transaction wrapper with retry logic
   - Schema repair (Python-assisted? Maybe Rust rewrite; see risk)
   - Malformed schema detection and auto-migration

4. **Basic Session Management**
   - Session lifecycle (create, update, complete)
   - Observation storage
   - Prompt storage
   - Simple query by session ID

5. **FFI Interface**
   - Define C-compatible functions: `claude_memo_init`, `claude_memo_store_observation`, `claude_memo_search`, etc.
   - Safety: `unsafe` blocks isolated, validation on boundaries
   - Build `libclaude_memo.so` / `claude_memo.dll`
   - Test with C client

6. **Node.js Binding (Preliminary)**
   - Use `neon` or `napi-rs` to wrap FFI
   - Publish proof-of-concept npm package
   - Basic CRUD operations from Node

7. **Documentation & Testing**
   - Rust docs (`cargo doc`)
   - Integration tests with temp SQLite files
   - Property-based tests (proptest) for edge cases
   - API docs for FFI

**Deliverables**:
- `«to-be-defined»-core/` (Rust crate)
- `«to-be-defined»-sys/` (FFI bindings)
- `«to-be-defined»-node/` (basic npm package)
- Documentation: Rust API reference, FFI spec
- Test suite: 1000+ unit/integration tests

---

### Phase 2: Search & AI Integration
**Duration**: 8 weeks
**Milestone**: Hybrid search (keyword + semantic) with local/cloud AI support

#### Tasks

1. **Search Engine**
   - Implement FTS5 wrapper (SQLite full-text search)
   - Design unified search API that queries both FTS5 and optional Chroma
   - Merge, deduplicate, rank results
   - Pagination with cursor-based API
   - Filters: project, type, date, file path, concepts

2. **Chroma Integration (Optional)**
   - Port `ChromaMcpManager` logic to Rust? Or keep as external process?
   - Decision: **Keep chroma-mcp as Python subprocess** (don't rewrite embedding model)
   - Implement MCP client in Rust (using `model-context-protocol` Rust SDK if exists, or custom stdio client)
   - Sync observations to Chroma in background
   - Backfill with throttling

3. **AI Agent Abstraction**
   - Define `Agent` trait in Rust: `start_session`, `observe`, `summarize`, `continue_session`
   - Implement `ClaudeAgent` (HTTP client to Anthropic API)
   - Implement `OpenRouterAgent` (HTTP client to OpenRouter)
   - Implement `GeminiAgent` (HTTP to Google)
   - Implement `LocalAgent` (Ollama HTTP API)
   - Agent factory based on configuration

4. **Prompt Building**
   - Port `sdk/prompts.ts` to Rust
   - Mode system: load mode definitions from JSON files
   - Build init, observation, summary, continuation prompts
   - XML output format validation

5. **Response Processing**
   - Parse XML responses from agents
   - Validate observation structure
   - Extract memory messages and summaries
   - Error handling and fallback logic

6. **Context Builder**
   - Progressive disclosure algorithm (token budgeting)
   - Timeline grouping (date/file)
   - Formatting: Markdown, colorized terminal
   - Privacy tag stripping (implement in Rust)

7. **Configuration System**
   - Load settings from `~/.«to-be-defined»/settings.json` (or new `«to-be-defined».yaml`)
   - Environment variable overrides
   - Watch for changes (hot reload)
   - Validation schema (using `validator` crate or custom)

8. **Testing & Benchmarking**
   - Benchmark search performance vs upstream
   - Load test with 100k observations
   - Memory usage profiling

**Deliverables**:
- Full search API (FTS5 + Chroma)
- All 4 agents working
- Context injection with progressive disclosure
- Benchmark report showing 10x improvement target
- Updated Node.js and Python bindings

---

### Phase 3: Multi-Tenancy & Enterprise Features
**Duration**: 6 weeks
**Milestone**: Multi-user support with RBAC and audit logging

#### Tasks

1. **Multi-Tenancy Model**
   - Introduce `tenant_id` column in sessions/observations/summaries
   - All queries must filter by tenant
   - Tenant CRUD API (admin only)
   - Project scoping (project belongs to tenant)
   - Row-level security enforced at storage layer

2. **Authentication & Authorization**
   - API key management (per-tenant, per-user)
   - JWT tokens for REST API
   - Role-based permissions: `admin`, `member`, `viewer`
   - Middleware to validate tokens and inject tenant context
   - SSO integration (OAuth 2.0, SAML) — optional, configurable

3. **Audit Logging**
   - Structured JSON audit events (every state change, every search, every data access)
   - Write-audit-first: log before action
   - Immutable log storage (append-only, signed optionally)
   - Query audit trail: `GET /api/audit?tenant_id=...&start=...`
   - Retention policy (auto-delete after 90 days configurable)
   - SOC2-compatible event types: `session.created`, `observation.stored`, `search.performed`, `settings.changed`, `user.login`

4. **Metrics & Observability**
   - Prometheus metrics endpoint (`/metrics`)
   - Counters: `claude_memo_sessions_total`, `observations_stored_total`, `search_queries_total`, `api_latency_seconds`
   - Histograms: query latency, AI response time
   - OpenTelemetry traces (optional export)
   - Health checks with detailed status

5. **Rate Limiting**
   - Per-tenant/project rate limits (configurable)
   - Token bucket algorithm
   - Backpressure responses (429 Too Many Requests)
   - Quota reset (hourly/daily)

6. **Backup & Restore**
   - Periodic SQLite backups (WAL + DB file)
   - Export/import API (per-tenant)
   - Point-in-time recovery testing

7. **High Availability** (Optional stretch)
   - Leaderless architecture? SQLite has limitations
   - Option: Read replicas (read queries fan out)
   - Option: Switch to PostgreSQL for multi-node (long-term)
   - For now: Single-node with fast failover (keepalived)

8. **Testing**
   - Multi-tenant integration tests (data isolation validation)
   - Penetration tests: privilege escalation attempts
   - Audit log completeness checks

**Deliverables**:
- Multi-tenant API with auth
- Audit log system with export
- Prometheus metrics
- Rate limiting middleware
- Documentation: security model, audit spec
- Helm chart values for enterprise config

---

### Phase 4: Capability Mapping & Intelligent Integration
**Duration**: 8 weeks
**Milestone**: Universal scanner (local + public sources), AST analysis, plus-value scoring, auto-trimming, rebuild generator, import/export

#### Problem Statement

Claude Code's extensibility (skills, plugins, MCP servers) leads to **redundant capabilities** — multiple plugins doing similar things, conflicting commands, duplicated AI calls, and massive code bloat. **Upstream «to-be-defined» only generates reports.** «to-be-defined» goes further: it **automatically integrates unique capabilities** and discards the rest, keeping the codebase lean.

Users need to:
- **Discover** capabilities from ANY ecosystem (Claude skills, npm packages, Python modules, Rust crates, CLI tools, MCP servers, GitHub repos)
- **Extract** the "plus value" each resource adds beyond existing functionality
- **Deduplicate** automatically (don't reimplement what already exists)
- **Rebuild** unique capabilities as clean, hardened Rust modules
- **Share** capability manifests with other projects (OpenClaw, Codex)
- **Import** manifests and auto-resolve conflicts

#### Goals

1. **Discover**: Find all resources from multiple ecosystems
2. **Extract**: Parse source code (AST) to understand what each resource actually does (not just metadata)
3. **Score**: Compute "plus value" (0-100) based on novelty, coverage, and duplication penalty
4. **Integrate**: Auto-trim fat and rebuild unique capabilities as Rust modules
5. **Share**: Import/export capability manifests for cross-ecosystem compatibility

#### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                 Universal Capability Integrator                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Universal Resource Scanner (supports 20+ formats)       │  │
│  │  • Claude skills (SKILL.md)                               │  │
│  │  • NPM packages (package.json + src/)                     │  │
│  │  • Python modules (pyproject.toml, setup.py)             │  │
│  │  • Rust crates (Cargo.toml, src/)                         │  │
│  │  • Go modules (go.mod, src/)                              │  │
│  │  • Ruby gems (gemspec)                                    │  │
│  │  • Java/Kotlin (pom.xml, build.gradle)                   │  │
│  │  • MCP servers (mcp.json, capability declarations)       │  │
│  │  • CLI tools (man pages, --help output)                  │  │
│  │  • GitHub repos (git clone + analysis)                   │  │
│  │  • Web APIs (OpenAPI specs, Postman collections)         │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                    │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │  AST-Based Code Analyzer (tree-sitter for 15 languages)   │  │
│  │  • Detect commands, hooks, tools, tools                  │  │
│  │  • Find external calls (fetch, axios, exec, spawn)        │  │
│  │  • Identify file/network/env access                      │  │
│  │  • Build call graphs and capability fingerprints         │  │
│  └───────────────────────────┬─────────────────────────────────┘  │
│                              │                                    │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │  Capability Registry (SQLite)                             │  │
│  │  • capabilities: id, name, type, signature, source       │  │
│  │  • implementations: code_hash, rust_module, status       │  │
│  │  • plus_value: score (0-100), unique_features, dupe_pen  │  │
│  │  • dependencies: source_resource, required_libs          │  │
│  │  • conflicts: capability_a, capability_b, resolved       │  │
│  │  • imported_from: project_id, manifest_version           │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                    │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │  Integration Engine                                        │  │
│  │  • Compare fingerprint against existing capabilities     │  │
│  │  • Calculate plus_value = f(novelty, quality, complexity)│  │
│  │  • Auto-reject: plus_value < threshold OR safety_risk>2  │  │
│  │  • For partial dupes: extract unique sub-capabilities    │  │
│  │  • Rebuild generator: synthesize clean Rust from source  │  │
│  │  • Safety hardening: remove unsafe patterns, add audits  │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                    │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │  Import/Export Layer                                       │  │
│  │  • Import manifest from OpenClaw/Codex/upstream          │  │
│  │  • Export manifest as JSON/YAML/SQLite                   │  │
│  │  • Cross-project compatibility matrix                    │  │
│  │  • Versioned capability exchange                         │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                    │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │  Report & Decision UI                                      │  │
│  │  • HTML dashboard: all capabilities, scores, decisions   │  │
│  │  • CLI: capabilities scan/import/export/rebuild          │  │
│  │  • Mermaid graphs: capability dependency tree            │  │
│  │  • CI integration: auto-block low-score imports         │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

#### Key Innovation: **Plus-Value Extraction**

Unlike upstream (which only reports), «to-be-defined»:
1. **Analyzes source code** to understand what a resource actually implements
2. **Compares** against existing capabilities using semantic similarity
3. **Scores** the "plus value" (how much unique functionality it adds)
4. **Automatically rejects** resources with low plus value or high risk
5. **Extracts** only the unique parts (auto-trimming)
6. **Rebuilds** as clean, safe Rust code (integrated into core or as module)
7. **Shares** the result via importable manifests

Example:
- Resource A implements "search" (already in core) → **Reject** (plus_value = 0)
- Resource B implements "semantic-search" (new) + "search" (dup) → **Accept** semantic-search, **reject** search (plus_value = 60)
- Resource C implements "code-review" with AI (new) → **Accept** fully (plus_value = 85)
- Resource D implements "code-review" but calls external API → **Reject** (safety_risk = HIGH)

#### Implementation Tasks

1. **Universal Resource Scanners** (Week 1-2)
   - Build pluggable scanner framework with `Scanner` trait
   - Implement 15+ format scanners:
     - `SkillScanner`: Parse SKILL.md (YAML frontmatter + body)
     - `NpmScanner`: Read package.json, analyze src/ with tree-sitter
     - `PythonScanner`: pyproject.toml, setup.py, module analysis
     - `RustScanner`: Cargo.toml, Cargo.toml, src/ analysis
     - `GoScanner`: go.mod, go.sum, source analysis
     - `RubyScanner`: .gemspec, lib/ analysis
     - `JavaScanner`: pom.xml, build.gradle, source analysis
     - `McpServerScanner`: mcp.json, capability declarations
     - `GitHubScanner`: Clone repo, auto-detect ecosystem, analyze
     - `WebApiScanner`: OpenAPI/Swagger spec parsing
     - `CliScanner`: Exec `--help` and parse output
   - Each scanner outputs standardized `ResourceManifest` with:
     - `id`, `name`, `version`, `source_url`
     - `capabilities`: array of detected features
     - `dependencies`: runtime dependencies
     - `entry_points`: commands, hooks, tools
     - `permissions`: file_access, network, shell, env_vars

2. **AST-Based Code Analyzer** (Week 2-3)
   - Integrate `tree-sitter` for 15 languages (JS/TS, Python, Rust, Go, Ruby, Java, etc.)
   - Build language-specific analyzers:
     - Command registration patterns (e.g., `claudeCode.registerCommand`)
     - Hook subscriptions (`on('tool:used')`, etc.)
     - HTTP clients (`fetch`, `axios`, `httpx`, `reqwest`)
     - File system access (`fs`, `pathlib`, `std::fs`)
     - Process execution (`child_process`, `subprocess`, `std::process::Command`)
     - Environment variable access (`process.env`, `os.getenv`, `std::env::var`)
   - Extract call graphs to understand capability behavior
   - Generate `CapabilityFingerprint`:
     - `semantic_hash`: SHA256 of capability semantics (what it does)
     - `trigger_pattern`: regex or AST match for when it activates
     - `resource_requirements`: external services, APIs, files
     - `risk_factors`: [network_external, shell_exec, env_read, file_write, ...]

3. **Capability Registry Schema** (Week 1 & 4)
   - SQLite tables:
     ```sql
     CREATE TABLE capabilities (
       id TEXT PRIMARY KEY,
       name TEXT NOT NULL,
       type TEXT NOT NULL, -- command/tool/hook/skill/mcp
       description TEXT,
       fingerprint_hash TEXT UNIQUE, -- for deduplication
       plus_value INTEGER CHECK (plus_value BETWEEN 0 AND 100),
       status TEXT DEFAULT 'analyzed', -- discovered/analyzed/accepted/rejected/integrated
       rust_module TEXT, -- path to generated Rust module if integrated
       created_at TEXT,
       updated_at TEXT
     );

     CREATE TABLE capability_sources (
       id TEXT PRIMARY KEY,
       manifest_json TEXT NOT NULL, -- full source manifest
       imported_from TEXT, -- project_id if imported
       import_version TEXT
     );

     CREATE TABLE capability_conflicts (
       capability_a TEXT,
       capability_b TEXT,
       similarity_score REAL,
       resolution TEXT, -- 'reject_b', 'merge', 'manual_review'
       notes TEXT
     );

     CREATE TABLE capability_imports (
       id TEXT PRIMARY KEY,
       manifest_source TEXT, -- file path or URL
       imported_at TEXT,
       capabilities_found INTEGER,
       capabilities_accepted INTEGER,
       imported_by TEXT
     );
     ```

4. **Deduplication & Plus-Value Engine** (Week 3)
   - **Fingerprint matching**: Use semantic hashing to detect duplicate capabilities
     - Exact match: fingerprint_hash identical → duplicate (plus_value = 0)
     - Fuzzy match: similar trigger patterns, descriptions → compute similarity score (0-1)
   - **Plus-value calculation**:
     ```
     novelty_score = 1 - max(similarity_to_existing)
     quality_score = parse_ast_quality(use_of_unsafe, test_coverage, docs)
     complexity_penalty = min(0, 0.5 - (1 / lines_of_code)) -- simpler is better
     safety_penalty = if network_external then -50 else 0
     plus_value = (novelty_score * 50 + quality_score * 50) + complexity_penalty + safety_penalty
     ```
   - **Auto-rejection rules**:
     - plus_value < 20 → reject
     - safety_risk_score > 50 → reject (user-configurable threshold)
     - license incompatible (GPL-3.0-only) → reject
     - dependency bloat (>10 transitive deps) → reject or manual review
   - **Partial deduplication**: If resource has 3 capabilities and 2 are duplicates, extract the 1 unique capability and rebuild only that

5. **Rebuild Generator** (Week 4)
   - For accepted capabilities (plus_value >= threshold), generate clean Rust implementation:
     - Template-based synthesis: capability type → Rust module template
     - Inject capability logic into template (preserving semantics)
     - Remove bloat: strip unused imports, dead code, complex abstractions
     - Safety hardening: replace unsafe patterns, add validation, audit logging
     - Generate tests based on capability API
     - Compile and test immediately (CI gate)
   - Output generator writes to `generated/capabilities/{capability_id}/`
     - `lib.rs` - main implementation
     - `mod.rs` - module declaration
     - `test.rs` - unit tests
     - `Cargo.toml` - standalone if published separately
   - Integration: merge into main workspace or publish as separate crate
   - **Important**: Only rebuild capabilities that pass quality gates; for complex ones, keep as-is with warning

6. **Import/Export Layer** (Week 4-5)
   - **Import**: `«to-be-defined» capabilities import <manifest.json>`
     - Parse manifest (JSON/YAML/SQLite dump)
     - Run capability scanner on each entry
     - Deduplication and plus-value scoring
     - Interactive review (or `--auto` to auto-accept/reject)
     - Store in local registry; optionally integrate
   - **Export**: `«to-be-defined» capabilities export --format=json|yaml|sqlite`
     - Export entire capability registry (including rejected for audit trail)
     - Include plus_value scores, decisions, imported_from
     - Sign with optional HMAC for authenticity
   - **Cross-ecosystem format**: Define `CapabilityManifest` standard (JSON Schema)
     - Versioned (v1, v2 with compatibility matrix)
     - Fields: `manifest_version`, `project_id`, `capabilities[]`, `metadata`
   - **Compatibility matrix**: Track which capability manifests are compatible with which «to-be-defined» versions
   - **OpenClaw/Codex adapters**: Converters to/from their manifest formats

7. **CLI Commands & UI** (Week 5)
   - `«to-be-defined» capabilities scan [path]` - Universal resource scan
   - `«to-be-defined» capabilities analyze <resource-id>` - Deep analysis with AST
   - `«to-be-defined» capabilities dedupe` - Find and resolve duplicates
   - `«to-be-defined» capabilities rebuild <resource-id> [--dry-run]` - Generate Rust module
   - `«to-be-defined» capabilities import <manifest> [--auto]` - Import manifest
   - `«to-be-defined» capabilities export [--format=json]` - Export registry
   - `«to-be-defined» capabilities list [--status=accepted]` - List capabilities
   - `«to-be-defined» capabilities show <id>` - Detail view
   - HTML dashboard: `/capabilities` endpoint (if worker running)
     - Search/filter by type, status, plus_value
     - Accept/Reject buttons (with reason logging)
     - Rebuild status (success/failure, logs)
     - Import history and conflict resolution timeline

8. **Webhook & CI Integration** (Week 5)
   - Webhook: POST to configurable URL when new capability discovered
   - GitHub Action: `«to-be-defined»/capabilities-scan` - scan PR changes for new capabilities
   - Auto-comment on PR with plus_value and dupe detection
   - CI gate: Fail if low-plus-value capabilities added (configurable policy)

9. **Testing**
   - Mock plugin corpus: 50 fake resources with varying quality/duplication
   - Benchmark: scan 1000 resources in <5 minutes
   - Deduplication accuracy: >95% true positive, <5% false positive
   - Rebuild success rate: >90% of accepted capabilities compile
   - Import/export round-trip: 100% data preservation

**Deliverables**:
- `«to-be-defined»-capabilities` crate (standalone but integrated into main CLI)
- Universal scanner framework with 15+ format parsers
- AST analyzer using tree-sitter (15 languages)
- Deduplication engine with fingerprint matching
- Rebuild generator with Rust templates
- Import/export subsystem (JSON/YAML/SQLite)
- CLI commands: `scan`, `analyze`, `dedupe`, `rebuild`, `import`, `export`
- HTML dashboard for manual review
- CI integration (GitHub Action)
- Documentation: capability integration spec, manifest format, scanner development guide

---

#### Architecture

```
┌──────────────────────────────────────────────────────────┐
│                  «to-be-defined» capabilities                 │
│  ┌────────────────────────────────────────────────────┐  │
│  │  Capability Discovery Scanner                      │  │
│  │  • Plugin directories (~/.claude/plugins, etc.)    │  │
│  │  • Skill registries (CLAUDE.md, SKILL.md)          │  │
│  │  • MCP server configs                              │  │
│  │  • Hook scripts (pre-hook, post-tool, etc.)        │  │
│  └───────────────────────────┬────────────────────────┘  │
│                              │                            │
│  ┌───────────────────────────▼────────────────────────┐  │
│  │  Capability Registry (SQLite tables)               │  │
│  │  capabilities: id, name, type, plugin, description│  │
│  │  triggers: capability_id, event_type, conditions  │  │
│  │  external_links: capability_id, url, purpose, freq│  │
│  │  permissions: capability_id, required_scopes       │  │
│  │  conflicts: capability_a, capability_b, reason     │  │
│  └───────────────────────────┬────────────────────────┘  │
│                              │                            │
│  ┌───────────────────────────▼────────────────────────┐  │
│  │  Analysis Engine                                    │  │
│  │  • Redundancy detection (similar triggers/outputs) │  │
│  │  • Conflict detection (duplicate commands)         │  │
│  │  • Security audit (external links, data exfiltration)│ │
│  │  • Resource mapping (skills → packages → licenses) │  │
│  └───────────────────────────┬────────────────────────┘  │
│                              │                            │
│  ┌───────────────────────────▼────────────────────────┐  │
│  │  Report Generators                                 │  │
│  │  • HTML dashboard                                 │  │
│  │  • JSON manifest (for CI)                         │  │
│  │  • Mermaid diagrams (capability graph)            │  │
│  │  • Dependency tree (packages → licenses)          │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

#### Implementation Tasks

**Weeks 1-2: Foundation Scanners & Registry**
1. **Universal Resource Scanners** (Weeks 1-2)
   - Build pluggable scanner framework with `Scanner` trait
   - Implement 15+ format scanners (local analysis):
     - `SkillScanner`: Parse SKILL.md (YAML frontmatter + body)
     - `NpmScanner`: Read package.json, analyze src/ with tree-sitter
     - `PythonScanner`: pyproject.toml, setup.py, module analysis
     - `RustScanner`: Cargo.toml, src/ analysis
     - `GoScanner`: go.mod, go.sum, source analysis
     - `RubyScanner`: .gemspec, lib/ analysis
     - `JavaScanner`: pom.xml, build.gradle, source analysis
     - `McpServerScanner`: mcp.json, capability declarations
     - `WebApiScanner`: OpenAPI/Swagger spec parsing
     - `CliScanner`: Exec `--help` and parse output
   - **NEW**: `GitHubScanner`, `GitLabScanner`, `SourceForgeScanner` - public source crawlers (see Task 10)
   - Each scanner outputs standardized `ResourceManifest`:
     - `id`, `name`, `version`, `source_url`
     - `capabilities`: array of detected features
     - `dependencies`: runtime dependencies
     - `entry_points`: commands, hooks, tools
     - `permissions`: file_access, network, shell, env_vars
     - `license` (if detected via SPDX)

2. **AST-Based Code Analyzer** (Weeks 2-3)
   - Integrate `tree-sitter` for 15 languages (JS/TS, Python, Rust, Go, Ruby, Java, etc.)
   - Build language-specific analyzers:
     - Command registration patterns (e.g., `claudeCode.registerCommand`)
     - Hook subscriptions (`on('tool:used')`)
     - HTTP clients (`fetch`, `axios`, `httpx`, `reqwest`)
     - File system access (`fs`, `pathlib`, `std::fs`)
     - Process execution (`child_process`, `subprocess`, `std::process::Command`)
     - Environment variable access (`process.env`, `os.getenv`, `std::env::var`)
   - Generate `CapabilityFingerprint`:
     - `semantic_hash`: SHA256 of capability semantics
     - `trigger_pattern`: regex or AST match
     - `resource_requirements`: external services, APIs, files
     - `risk_factors`: [network_external, shell_exec, env_read, file_write, ...]

3. **Capability Registry Schema** (Week 1 & 4)
   - Core tables with extended schema for attribution & licensing:
     ```sql
     CREATE TABLE capabilities (
       id TEXT PRIMARY KEY,
       name TEXT NOT NULL,
       type TEXT NOT NULL,
       description TEXT,
       fingerprint_hash TEXT UNIQUE,
       plus_value INTEGER CHECK (plus_value BETWEEN 0 AND 100),
       status TEXT DEFAULT 'analyzed',
       rust_module TEXT,
       created_at TEXT,
       updated_at TEXT,
       license TEXT, -- SPDX identifier (MIT, Apache-2.0, etc.)
       license_source TEXT -- URL to original license file
     );
     CREATE TABLE capability_sources (
       id TEXT PRIMARY KEY,
       manifest_json TEXT NOT NULL,
       imported_from TEXT,
       import_version TEXT
     );
     CREATE TABLE capability_conflicts (
       capability_a TEXT,
       capability_b TEXT,
       similarity_score REAL,
       resolution TEXT,
       notes TEXT
     );
     CREATE TABLE capability_imports (
       id TEXT PRIMARY KEY,
       manifest_source TEXT,
       imported_at TEXT,
       capabilities_found INTEGER,
       capabilities_accepted INTEGER,
       imported_by TEXT
     );
     -- NEW: Attribution tracking
     CREATE TABLE capability_attributions (
       capability_id TEXT,
       source_project TEXT NOT NULL,  -- e.g., "github.com/user/repo"
       source_url TEXT NOT NULL,
       source_commit TEXT,
       source_license TEXT NOT NULL,
       source_authors JSON,  -- array of strings
       original_description TEXT,
       modifications TEXT,  -- JSON array of changes
       imported_at TEXT,
       PRIMARY KEY (capability_id, source_project),
       FOREIGN KEY (capability_id) REFERENCES capabilities(id)
     );
     -- NEW: Category taxonomy
     CREATE TABLE capability_categories (
       category_id TEXT PRIMARY KEY,  -- e.g., "search/semantic"
       parent_category TEXT,
       description TEXT,
       capability_count INTEGER DEFAULT 0
     );
     CREATE TABLE capability_category_assignments (
       capability_id TEXT,
       category_id TEXT,
       confidence REAL,
       assigned_by TEXT,  -- 'auto' or 'manual'
       assigned_at TEXT,
       PRIMARY KEY (capability_id, category_id)
     );
     -- NEW: Contribution tracking
     CREATE TABLE contribution_attempts (
       capability_id TEXT,
       upstream_repo TEXT,
       pr_url TEXT,
       pr_status TEXT,
       notes TEXT,
       attempted_at TEXT
     );
     ```

4. **Deduplication & Plus-Value Engine** (Week 3)
   - **Fingerprint matching**: Semantic hashing for exact/fuzzy duplicate detection
   - **Plus-value formula**:
     ```
     novelty_score = 1 - max(similarity_to_existing)
     quality_score = parse_ast_quality(use_of_unsafe, test_coverage, docs)
     complexity_penalty = min(0, 0.5 - (1 / lines_of_code))
     safety_penalty = if network_external then -50 else 0
     plus_value = (novelty_score * 50 + quality_score * 50) + complexity_penalty + safety_penalty
     ```
   - **Auto-rejection rules**:
     - plus_value < 20 → reject
     - safety_risk_score > 50 → reject (configurable)
     - License incompatible (GPL-3.0-only, AGPL-3.0-only) → reject
     - dependency bloat (>10 transitive deps) → reject/review
   - **Partial deduplication**: Extract unique capabilities from partially-duplicate resources

5. **Rebuild Generator** (Week 4)
   - Template-based Rust code synthesis for accepted capabilities
   - Remove bloat, add safety hardening, generate tests
   - Output to `generated/capabilities/{capability_id}/`
   - Integration: merge into main workspace or publish separately
   - Compile + test gate before acceptance

6. **Import/Export Layer** (Weeks 4-5)
   - Import: `«to-be-defined» capabilities import <manifest>` - parse, scan, dedupe, review
   - Export: `«to-be-defined» capabilities export --format=json|yaml|sqlite`
   - Cross-ecosystem manifest format (JSON Schema, versioned)
   - Compatibility matrix tracking
   - OpenClaw/Codex adapters

7. **CLI Commands & UI** (Week 5)
   - `«to-be-defined» capabilities scan [path]`
   - `«to-be-defined» capabilities analyze <resource-id>`
   - `«to-be-defined» capabilities dedupe`
   - `«to-be-defined» capabilities rebuild <resource-id> [--dry-run]`
   - `«to-be-defined» capabilities import <manifest> [--auto]`
   - `«to-be-defined» capabilities export [--format=json]`
   - `«to-be-defined» capabilities list [--status=accepted]`
   - `«to-be-defined» capabilities show <id>`
   - HTML dashboard: `/capabilities` endpoint
   - **NEW**: `«to-be-defined» capabilities add-repo <url>` (analyze public repo)
   - `«to-be-defined» capabilities discover --auto` (auto-scan public sources)
   - `«to-be-defined» capabilities categorize <id> --category=...`
   - `«to-be-defined» licenses report` / `verify`
   - `«to-be-defined» capabilities suggest` (AI recommendations)
   - `«to-be-defined» capabilities what-missing`

8. **Webhook & CI Integration** (Week 5)
   - Webhook: POST on new capability discovered
   - GitHub Action: `«to-be-defined»/capabilities-scan` - scan PR changes
   - Auto-comment on PR with plus_value and dupe detection
   - CI gate: fail if low-plus-value or license-incompatible

**Weeks 6-8: Public Source Discovery, License Compliance & Attribution**

9. **Public Source Auto-Discovery** (Week 6)
   - **Crawler Framework**: Pluggable `SourceCrawler` trait
   - **GitHub Crawler**: GitHub Search API for "claude code plugin/extension"
     - Rate limiting management (authenticated: 5000/hr)
     - Pagination, deduplication, metadata extraction (stars, forks, license, last_updated)
     - Store in `discovered_projects` table with `discovery_score`
   - **GitLab Crawler**: GitLab Search API (GitLab.com + self-hosted)
   - **SourceForge Crawler**: RSS + web scraping fallback
   - **Crawl Scheduling**: Configurable (daily/weekly/monthly), respect robots.txt
   - **Quick Triage**: Filter by license (initial reject GPL-3.0-only), activity threshold
   - **Batch Processing**: `«to-be-defined» capabilities discover --auto`, `analyze-batch <file>`

10. **Repository Analyzer** (Week 6-7)
    - **Clone & Analyze Pipeline**: Shallow clone (`--depth=1`), auto-detect ecosystem, run scanners
    - **Caching**: `~/.«to-be-defined»/repo-cache/` keyed by URL+commit, TTL 30 days, cleanup >90 days
    - **Resource Limits**: Max 4 concurrent clones, disk quota 10GB
    - **Result**: Same `ResourceManifest` with `discovered_from`, `discovery_date`, `repo_metadata`
    - **Commands**: `analyze-repo <url>`, `analyze-batch <file>`

11. **License Compliance Engine** (Week 7)
    - **License Detection**: Use `spdx` crate to identify from LICENSE file, package manifests, GitHub API
    - **Compatibility Matrix** (AGPL-3.0 project):
      - ✅ Permissive: MIT, Apache-2.0, BSD-2/3, ISC, Zlib
      - ⚠️ Weak copyleft: LGPL-2.1, LGPL-3.0 (provide object files)
      - ❌ Strong copyleft: GPL-3.0-only, AGPL-3.0-only (would force relicensing)
      - ❌ Non-free: SSPL, CPAL, Commons Clause
    - **Auto-Rejection**: GPL-3.0-only → reject (user can override with `--force` acknowledging conflict)
    - **NOTICE Generation**: Auto-generate NOTICE file with required attributions
    - **License Documentation**: Generate `THIRD_PARTY_LICENSES.md` with full license texts

12. **Attribution Tracking** (Week 7)
    - **Capability Origin**: Store `source_project`, `source_url`, `source_commit`, `source_license`, `source_authors`, `original_description`, `modifications`
    - **Code Headers**: Each generated Rust module includes attribution comment with SPDX-License-Identifier
    - **NOTICE File**: Auto-generated from `capability_attributions` table
    - **Compliance Verification**: `«to-be-defined» licenses verify` ensures all attributions complete
    - **Audit Trail**: Full history of where each capability came from

13. **Source Categorization & Taxonomy** (Week 7)
    - **Hierarchical Categories**: root: search, file-edit, git, context, ai, monitoring, security, deployment, testing, documentation
    - **Auto-Classification**: Train classifier (Bayesian/decision tree) using capability name, description, AST patterns
    - **Category Tables**: `capability_categories`, `capability_category_assignments` (with confidence, assigned_by)
    - **Category-Based Export**: `«to-be-defined» export --category=search`
    - **Category Suggestions**: AI suggests grouping capabilities into modules

14. **Web Chat Integration (Expanded)** (Week 8)
    - **Capability Chat Interface** (`«to-be-defined» capabilities chat` or chat skill):
      - Multi-turn conversation for adding capabilities from any source
      - Example flow:
        1. User: "I want to add capabilities from GitHub"
        2. AI: "Searching... Found 3 repos: search-plugin (⭐150), git-helper (⭐80), context-injector (⭐200). Which interest you?"
        3. User: "Add search-plugin and context-injector"
        4. AI: "Analyzing... search-plugin: score 75 (good). context-injector: score 42 (duplicate with existing). Recommend: Add A, skip C. Proceed? (y/n)"
        5. AI: "Building Rust module... Done! Integrated as `semantic_search_v2`. Export as package?"
      - Context-aware suggestions: "You have 3 unexported capabilities. Export them?"
    - **Commands**: `discover --auto`, `suggest`, `what-missing`, `add-repo <url>`
    - **Auto-Scan Mode**: Background daemon (`--watch`) polling daily, notifications for high-value discoveries
    - **Whitelist/Blacklist**: Auto-accept if plus_value > 80, auto-reject if < 20

15. **Contribution Guidance (COO - Capability Of Origin)** (Week 8)
    - **Upstream Attribution**: `ORIGINS.md` in repo documenting sources and modifications
    - **Improvement PRs**: If «to-be-defined» improved capability (security, performance), generate PR back to upstream:
      - Create branch, include attribution, write cover letter
      - Open PR via GitHub API (only if user enabled `--contribute-back`)
      - Respect license compatibility (only contribute to MIT/Apache-2.0, NOT GPL-3.0-only)
    - **Contribution Policy**: User configurable, quality gates (tests, lint), general-purpose only (not «to-be-defined»-specific)
    - **Tracking Table**: `contribution_attempts` with PR status, notes
    - **Dashboard**: Show open/merged PRs, community impact metric

16. **License-Specific Packaging** (Week 8, integrates with Phase 4.5)
    - **Package Inclusions**:
      - MIT/Apache-2.0: LICENSE file in package root
      - GPL/LGPL: full license text in `LICENSES/` dir
      - BSD: attribution in NOTICE file
    - **Package Metadata**:
      - npm: `license` field = AGPL-3.0-or-later (with `licenseFile`)
      - PyPI: `license = {text = "AGPL-3.0-or-later"}`
      - Cargo: `license = "AGPL-3.0-or-later"`
      - Docker: `/usr/share/doc/«to-be-defined»/copyright` with all attributions
    - **Pre-Build Audit**:
      1. All capability licenses compatible with AGPL-3.0?
      2. NOTICE file complete (no missing authors)
      3. All required license texts present
      4. No "proprietary" or "all-rights-reserved" capabilities
      → Fail if audit fails
    - **User Notification**: Include "This package includes code from X projects under Y licenses" in README

**Deliverables**:
- Extend `«to-be-defined»-capabilities` crate with public source crawlers, license engine, attribution, categorization, contribution
- License compliance library (SPDX detection, compatibility matrix)
- Attributed code generator (headers, NOTICE, THIRD_PARTY_LICENSES)
- Classification engine (supervised ML for capability categorization)
- Chat interface for capability discovery & import
- GitHub Actions: daily auto-scan, PR analysis, compliance checks
- CLI commands: `discover`, `analyze-repo`, `add-repo`, `categorize`, `licenses`, `contribute`, `suggest`, `what-missing`
- Webhook integration for contribution status updates
- Test suite with mock repos of various licenses and qualities
- Documentation: discovery guide, compliance policy, contribution guidelines, categorization taxonomy

---

### Phase 4.5: Package Export & Easy Deployment
**Duration**: 3 weeks
**Milestone**: Chat-driven package export with multi-platform builds and one-click install

#### Problem Statement

After discovering and integrating unique capabilities, users need to **share** them with teammates, **deploy** to production servers, or **publish** to package registries. But manually building packages for different OS/arch combinations, writing installation docs, and troubleshooting deployment is a barrier.

«to-be-defined» must provide:
- **Chat-driven export**: "AI, package my capabilities for Ubuntu x64"
- **Auto-detection**: Discover user's system (OS, arch, installed package managers)
- **Intelligent packaging**: Build native packages (deb, rpm, Homebrew, npm, PyPI, cargo, Docker)
- **Step-by-step guides**: Auto-generated installation instructions tailored to the recipient's system
- **Easy distribution**: Single download link or command to install everything

#### Goals

1. **Chat Interface**: Natural language request → packaged deployment
2. **Multi-platform**: Support Linux (deb/rpm), macOS (Homebrew), Windows (exe/MSI), Docker, npm/PyPI/cargo
3. **Auto-detection**: AI queries user's system via CLI or web UI
4. **Smart compilation**: Build from source with architecture-specific optimizations
5. **One-click install**: Generate `curl | bash` installers or package manager commands
6. **Documentation generation**: Auto-create README, INSTALL, CHANGELOG for exported package

#### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   AI Chat Interface                         │
│  User: "Export my capabilities as a Docker image"          │
│  AI:  " Detected: Ubuntu 22.04, x64. Building..."         │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│           Package Export Orchestrator                       │
│  • Parse request (what to export, target platform)         │
│  • Query Capability Registry for selected capabilities    │
│  • Resolve dependencies (Rust crates, npm deps, etc.)      │
│  • Detect build environment (host vs target)               │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│           Platform-Specific Builders                        │
│  • DebianBuilder (deb)                                      │
│  • RpmBuilder (rpm)                                         │
│  • HomebrewBuilder (formula.rb)                            │
│  • NpmBuilder (package.json + tarball)                     │
│  • PythonBuilder (PyPI source dist + wheel)                │
│  • CargoBuilder (cargo publish + git tag)                  │
│  • DockerBuilder (multi-arch image)                        │
│  • WindowsBuilder (exe installer, MSI)                     │
│  • UniversalBuilder (static binary + tarball)              │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│           Artifact Repository & Distribution                │
│  • Build artifacts stored in ~/.«to-be-defined»/exports/       │
│  • Optional: Upload to GitHub Releases, S3, Cloud storage  │
│  • Generate: SHA256 checksums, signatures (GPG)            │
│  • Create: install.sh, README, UPGRADE instructions        │
└─────────────────────────────────────────────────────────────┘
```

#### Implementation Tasks

1. **Chat Interface & AI Orchestrator** (Week 1-2)
   - Integrate with Claude Code's chat interface (via Skill or direct)
   - Natural language parser for export requests:
     - "Package my search and file-editing capabilities"
     - "Build a Docker image for my custom capabilities"
     - "Export as a Homebrew formula for macOS"
   - AI agent (`ExportAgent`) that:
     - Asks clarifying questions if request ambiguous
     - Queries Capability Registry to select capabilities
     - Determines target platform(s) from context or explicit request
     - Generates build plan with estimated time/size
   - Progress tracking with real-time updates (via SSE or polling)
   - Error handling: failed builds → suggest alternatives

2. **Platform Detection & Requirements Analysis** (Week 2)
   - **System Detection**: When user says "for my system" or "for Ubuntu", run:
     ```bash
     uname -s  # OS
     uname -m  # arch
     (check package managers: apt, yum, brew, npm, pip, cargo, docker)
     ```
   - **Target Platform Profiles**:
     - `linux-deb`: Debian/Ubuntu (apt)
     - `linux-rpm`: RHEL/Fedora/CentOS (yum/dnf)
     - `macos-homebrew`: macOS with Homebrew
     - `windows-exe`: Windows standalone executable
     - `docker`: Multi-arch Docker image
     - `npm`: Node.js package
     - `pypi`: Python wheel + source dist
     - `cargo`: Rust crate
     - `universal`: Static binary + tarball (any OS)
   - **Dependency Resolution**: For selected capabilities, compile full dependency graph:
     - Rust crates → Cargo.toml
     - npm packages → package.json
     - Python packages → requirements.txt/pyproject.toml
     - System libs (glibc, libssl) → flag as external dependencies

3. **Build System Integration** (Week 2-3)
   - Extend existing build system (Cargo workspace) with `cargo build --release --target=x86_64-unknown-linux-gnu`
   - **Cross-compilation support**:
     - Use `cross` tool for Docker-based cross-compilation (simplify setup)
     - Or install target toolchains: `rustup target add x86_64-pc-windows-msvc`
   - **Build pipelines**:
     ```bash
     # For each target platform:
     1. cargo build --release --target=<triple>
     2. Strip binaries (upx optional for size)
     3. Package: tar.gz, deb, rpm, formula, etc.
     4. Generate checksums (SHA256)
     5. Sign with GPG (optional)
     6. Upload to artifact store
     7. Generate install manifest (manifest.json)
     ```
   - **Build caching**: Reuse previous build artifacts if capabilities unchanged
   - **Parallel builds**: Build multiple platforms simultaneously (Docker matrix)

4. **Package Builders** (Week 3)

   **DebianBuilder**:
   - Generate `debian/` directory structure: control, rules, install, changelog
   - Use `dh_make` or manual `dpkg-deb` creation
   - Declare dependencies: `Depends: libssl1.1, ca-certificates`
   - Post-install script: start systemd service? (if daemon)

   **RpmBuilder**:
   - Generate `.spec` file
   - Use `rpmbuild` or `cargo-rpm` (if exists)
   - Similar dependency declaration

   **HomebrewBuilder**:
   - Generate `formula.rb` with `url`, `sha256`, `dependencies`
   - UploadFormula to GitHub tap or local tap
   - Auto-submit to Homebrew core? (optional, requires maintainer)

   **NpmBuilder**:
   - Generate `package.json` with exported capabilities as npm commands
   - `npm pack` creates tarball
   - Optionally publish to npm (requires auth)

   **PythonBuilder**:
   - Generate `pyproject.toml` with dependencies
   - `python -m build` creates wheel + sdist
   - Upload to TestPyPI or PyPI (requires auth)

   **CargoBuilder**:
   - Already have Cargo.toml; just `cargo publish`
   - But need to decide: publish as separate crate `«to-be-defined»-capabilities-foo`?

   **DockerBuilder**:
   - Multi-stage Dockerfile:
     ```dockerfile
     FROM rust:1.80 as builder
     RUN cargo build --release --target=x86_64-unknown-linux-gnu
     FROM debian:bookworm-slim
     COPY --from=builder /usr/src/target/release/«to-be-defined» /usr/local/bin/
     CMD ["«to-be-defined»", "serve"]
     ```
   - Build for multiple arches: `docker buildx build --platform linux/amd64,linux/arm64`
   - Push to Docker Hub or GitHub Container Registry

   **WindowsBuilder**:
   - Build for `x86_64-pc-windows-msvc`
   - Use `cwinal` or `winres` to embed manifest/icon
   - Create NSIS installer or MSI with WiX
   - Sign with code signing certificate (optional)

   **UniversalBuilder**:
   - Just compile static binary (if possible)
   - Provide as `«to-be-defined»-<version>-<os>-<arch>.tar.gz`
   - Include install script: `install.sh` that copies binary to `/usr/local/bin`

5. **Documentation Generator** (Week 3)
   - **Auto-generate README.md** for exported package:
     - What capabilities are included
     - System requirements (OS version, architecture, dependencies)
     - Installation instructions (per platform)
     - Usage examples (CLI commands)
     - Configuration guide
     - Troubleshooting FAQ
   - **INSTALL.md**: Step-by-step for each supported platform
     - With screenshots? (Too heavy, but ASCII diagrams okay)
     - One-liner install command (if available)
     - Manual install steps
   - **CHANGELOG.md**: From git history or capability registry versions
   - **MANIFEST.json**: List all capabilities, sources, plus_value scores, licenses
   - **QUICKSTART.md**: "5-minute guide" to get running
   - Format: Markdown, reStructuredText, or HTML (for web view)

6. **Easy-Use Installer Scripts** (Week 3)
   - Generate `install.sh` (Linux/macOS) and `install.ps1` (Windows):
     ```bash
     #!/bin/bash
     set -e
     echo "Downloading «to-be-defined»-capabilities..."
     curl -L -o package.tar.gz https://export.server/«to-be-defined»-abc123.tar.gz
     tar -xzf package.tar.gz
     cd package
     sudo cp «to-be-defined» /usr/local/bin/
     echo "Installed! Run: «to-be-defined» serve"
     ```
   - Or one-liner: `curl https://export.server/install.sh | bash`
   - Include preflight checks: OS/arch match, dependencies present, permissions
   - Post-install verification: `«to-be-defined» --version` works?
   - Uninstall script: `uninstall.sh` that removes files and config

7. **Distribution & Delivery** (Week 3)
   - **Local export**: Save to `~/.«to-be-defined»/exports/<timestamp>/`
     - Contains: package files, checksums, docs, manifest
   - **Remote upload** (optional):
     - GitHub Releases (auto-create release, upload assets)
     - S3/MinIO bucket (presigned URLs)
     - Custom artifact server (built-in HTTP server)
   - **Shareable link**: Generate short URL with download token
   - **QR code**: For mobile download? (maybe not relevant)
   - **Metadata**: Export manifest includes `download_url`, `install_command`, `size`, `sha256`

8. **AI Chat Integration** (Week 3)
   - New chat command or slash command: `/export-capabilities`
   - Or trigger via skill: "«to-be-defined»: export capabilities"
   - Multi-turn conversation:
     1. User: "Export my capabilities for Docker"
     2. AI: "Which capabilities? (search, file-edit, git, all)"
     3. User: "Just search and file-edit"
     4. AI: "Building Docker image for linux/amd64... done. Download: https://..."
   - Context-aware defaults: If in project dir, auto-select relevant capabilities
   - Recommendations: "You have capabilities that require Ollama. Include Ollama in Docker image? (y/n)"

9. **CI/CD Integration** (Week 3)
   - GitHub Action: `«to-be-defined»/export@v1`
     - Triggers: on release, on tag, on manual dispatch
     - Inputs: `capabilities`, `platforms`, `upload_destination`
     - Outputs: `download_urls`, `install_commands`
   - Auto-deploy: On git tag v1.2.3, build packages for all platforms and attach to GitHub Release
   - Prebuilt artifacts: Users can download without building themselves

10. **Testing & Quality**
    - Test package installation on all target platforms (matrix)
    - Verify: binary runs, capabilities work, no missing dependencies
    - Smoke test: install script completes in <5 minutes
    - Security scan: check for hardcoded secrets, vulnerabilities in dependencies
    - License compliance: all dependencies licenses compatible (AGPL-3.0+)

**Deliverables**:
- `«to-be-defined»-export` subcrate with all platform builders
- Chat interface integration (Skill or CLI command)
- System detection utility (`«to-be-defined» detect-system`)
- Build orchestration CLI: `«to-be-defined» export --platforms=deb,rpm,docker --capabilities=search,file-edit`
- Installer script generators: `install.sh`, `install.ps1`
- Documentation generator (README, INSTALL, QUICKSTART)
- Artifact repository (local + optional S3/GitHub Releases)
- GitHub Action for CI/CD auto-export
- Test suite: verify packages install and run on each platform (using Docker/Vagrant/QEMU)
- User guide: "How to export and share your capabilities"

---

### Phase 5: Containerization & Cloud Deployment
**Duration**: 4 weeks
**Milestone**: Production-ready Docker image and Helm chart

#### Tasks

1. **Docker Image**
   - Multi-stage Rust build (slim final image)
   - Alpine or Debian base? Debian for broader compatibility
   - Include Ollama binary optionally (or use separate image)
   - Non-root user (`«to-be-defined»` uid 1000)
   - Healthcheck endpoint
   - Read-only root filesystem except `/data`
   - Image size target: <200MB

2. **Kubernetes**
   - Helm chart: `«to-be-defined»/`
   - ConfigMap for settings
   - PersistentVolumeClaim for SQLite data (or external DB)
   - HorizontalPodAutoscaler (HPA) based on CPU/memory
   - Ingress? Usually internal only (clusterIP)
   - Resource limits/requests (memory: 1Gi, cpu: 500m)
   - InitContainer to run migrations
   - Sidecar pattern for Ollama (if on-device AI)

3. **Operators** (Optional advanced)
   - Kubernetes operator for managing «to-be-defined» clusters
   - Custom resource: `ClaudeMemoTenant`
   - Auto-backup CronJob
   - Metrics collection

4. **Configuration Management**
   - Support for environment variables (12-factor)
   - `values.yaml` examples for:
     - Single-tenant dev
     - Multi-tenant prod
     - High-availability cluster
   - Secret management (Kubernetes secrets, HashiCorp Vault)

5. **Monitoring Stack**
   - PrometheusRule alerts (high error rate, slow queries, disk full)
   - Grafana dashboard JSON
   - Log aggregation: JSON logs to stdout (collect via Fluentd/Loki)

6. **Scaling Strategy**
   - Stateless API layer (can scale horizontally)
   - SQLite limitation: single-writer
   - Solutions:
     - Leader-only writes (election via DB advisory lock)
     - Or migrate to PostgreSQL for multi-node (future phase)
   - Session stickiness (if using local storage)

7. **Disaster Recovery**
   - Backup CronJob (daily SQLite dump to object storage)
   - Restore procedures in documentation
   - Backup encryption at rest
   - Test restore in CI

8. **CI/CD Pipeline**
   - Docker buildx for multi-arch (amd64, arm64)
   - Image push to GitHub Container Registry
   - Automated vulnerability scanning (Trivy, Grype)
   - Staging deployment (GitHub Actions environment)
   - Release to GitHub Releases (Docker image tags)

**Deliverables**:
- Dockerfile, docker-compose.yml (dev)
- Helm chart with all configs
- Prometheus alerts + Grafana dashboard
- Disaster recovery runbook
- CI/CD pipeline (build, scan, publish)

---

### Phase 6: Python Binding & Ecosystem
**Duration**: 3 weeks
**Milestone**: `pip install «to-be-defined»` works with full API

#### Tasks

1. **Python Binding**
   - Use `PyO3` to expose Rust library to Python
   - Build wheels for common platforms (manylinux, macOS, Windows)
   - Publish to PyPI
   - Async support (asyncio-compatible where appropriate)
   - Type stubs (`.pyi`) for IDE autocomplete

2. **Python Client Library**
   - High-level API: `ClaudeMemoClient` class
   - Context manager for session handling
   - Async methods (`await client.search(...)`)
   - Exceptions mapped from Rust errors
   - Documentation: Python examples, Jupyter notebook tutorial

3. **CLI Tool**
   - Rewrite original «to-be-defined» CLI in Rust (for non-Claude-Code usage)
   - Commands: `«to-be-defined» serve`, `«to-be-defined» search`, `«to-be-defined» config`, `«to-be-defined» capabilities`
   - Fish/zsh completion
   - Man page

4. **Documentation Site**
   - Migrate docs to `docs/` (MDX or Sphinx)
   - API reference (Rust, Node.js, Python)
   - Migration guide from «to-be-defined»
   - Deployment guides (Docker, Kubernetes, bare metal)
   - Security hardening guide
   - Performance tuning

**Deliverables**:
- Python package on PyPI (`«to-be-defined»`)
- CLI tool binary releases (Linux/macOS/Windows)
- Comprehensive documentation site

---

## Requirements Traceability

### Functional Requirements

| ID | Requirement | Phase | Status |
|-----|-------------|-------|--------|
| FR-1 | Store tool observations in SQLite | 1 | ✅ (upstream) |
| FR-2 | Extract observations using AI | 2 | 🔄 |
| FR-3 | Search observations by keyword (FTS5) | 2 | 🔄 |
| FR-4 | Search observations by semantic similarity (optional Chroma) | 2 | 🔄 |
| FR-5 | Inject context into new sessions (progressive disclosure) | 2 | 🔄 |
| FR-6 | Multi-tenant data isolation | 3 | ❌ |
| FR-7 | Role-based access control (RBAC) | 3 | ❌ |
| FR-8 | Audit logging for all operations | 3 | ❌ |
| FR-9 | Prometheus metrics export | 3 | ❌ |
| FR-10 | Discover installed Claude Code plugins/skills | 4 | ❌ |
| FR-11 | Map external links and data exfiltration points | 4 | ❌ |
| FR-12 | Detect redundant capabilities | 4 | ❌ |
| FR-13 | **Universal Resource Analysis** - Parse ANY resource format (npm, PyPI, Rust, Go, MCP, CLI, GitHub) | 4 | ❌ |
| FR-14 | **AST-Based Capability Extraction** - Use tree-sitter to parse source code and extract actual capabilities, triggers, and permissions | 4 | ❌ |
| FR-15 | **Plus-Value Scoring** - Automatically compute how much unique value each resource adds (0-100) | 4 | ❌ |
| FR-16 | **Auto-Trimming & Deduplication** - Reject low-value or duplicate capabilities; extract unique parts from partially-duplicate resources | 4 | ❌ |
| FR-17 | **Rebuild Generator** - Synthesize clean, hardened Rust code from accepted capabilities | 4 | ❌ |
| FR-18 | **Import/Export Pipeline** - Share capability manifests with OpenClaw, Codex, and other ecosystems | 4 | ❌ |
| FR-19 | **Hierarchical Capability Registry** - Organize capabilities by domain with versioning and compatibility matrix | 4 | ❌ |
| FR-20 | **Chat-Driven Package Export** - AI-powered natural language interface to export capabilities as packages | 4.5 | ❌ |
| FR-21 | **Multi-Platform Build System** - Automated builds for deb, rpm, Homebrew, npm, PyPI, Docker, Windows, universal binaries | 4.5 | ❌ |
| FR-22 | **Auto-Detection & Smart Compilation** - Detect user's OS/arch, resolve dependencies, cross-compile | 4.5 | ❌ |
| FR-23 | **One-Click Install** - Generate install.sh/install.ps1 scripts with preflight checks and verification | 4.5 | ❌ |
| FR-24 | **Auto-Generated Documentation** - README, INSTALL, QUICKSTART tailored to recipient's system | 4.5 | ❌ |
| FR-25 | **Easy Distribution** - Upload to GitHub Releases/S3, generate shareable links, checksums, signatures | 4.5 | ❌ |
| FR-26 | On-device AI (Ollama) | 2 | ❌ |
| FR-27 | Docker containerization | 5 | ❌ |
| FR-28 | Kubernetes deployment | 5 | ❌ |
| FR-29 | Python bindings | 6 | ❌ |
| FR-30 | **Public Source Auto-Discovery** - Crawl GitHub, GitLab, SourceForge for relevant Claude Code plugins/extensions | 4 | ❌ |
| FR-31 | **Repository Analyzer** - Clone and analyze public repos to extract capabilities (same as local analysis) | 4 | ❌ |
| FR-32 | **License Compliance Engine** - Detect open-source licenses, flag incompatible ones (GPL-3.0-only, AGPL-3.0-only with restrictions) | 4 | ❌ |
| FR-33 | **Attribution Tracking** - Record authors, sources, licenses for all imported capabilities; generate NOTICE file | 4 | ❌ |
| FR-34 | **Source Categorization** - Auto-categorize capabilities by domain (search, file-edit, git, etc.) with hierarchical taxonomy | 4 | ❌ |
| FR-35 | **Web Chat Integration** - Add projects via chat ("scan this GitHub repo: url") or enable auto-scan mode | 4 | ❌ |
| FR-36 | **Contribution Guidance** - Identify Capability Of Origin (COO) and suggest improvements back to upstream (PR generation) | 4 | ❌ |
| FR-37 | **License-Specific Packaging** - Generate packages that preserve license compliance (include LICENSE, NOTICE, source attribution) | 4.5 | ❌ |

### Non-Functional Requirements

| ID | Requirement | Target |
|-----|-------------|--------|
| NFR-1 | Rust core: memory safety, no segfaults | 100% safe Rust (except FFI) |
| NFR-2 | Performance: 10k observations/sec ingestion | Benchmark >10k/sec |
| NFR-3 | Latency: P99 search < 1ms (cached) | Load test validation |
| NFR-4 | Backward compatibility: import upstream DB | Migration script works |
| NFR-5 | Availability: 99.9% uptime (HA mode) | Kubernetes with 3 replicas |
| NFR-6 | Security: audit log tamper-evident | HMAC signatures optional |
| NFR-7 | Compliance: SOC2 Type II ready | Documentation + controls |
| NFR-8 | Universal scanner coverage | Support 15+ resource ecosystems (npm, PyPI, Rust, Go, MCP, etc.) |
| NFR-9 | Capability detection accuracy | >95% true positives, <5% false positives |
| NFR-10 | Analysis performance | Scan 1000 resources in <5 minutes |
| NFR-11 | Rebuild success rate | >90% of accepted capabilities compile and pass tests |
| NFR-12 | Import/export speed | Load/save manifest with 1000 capabilities in <5s |
| NFR-13 | Public source discovery | Crawl 1000 GitHub repos in <10 minutes respecting API rate limits |
| NFR-14 | License detection accuracy | >99% correct SPDX identification from LICENSE files and manifests |
| NFR-15 | Attribution completeness | 100% of integrated capabilities have complete attribution (source, authors, license) |
| NFR-16 | Categorization accuracy | >90% auto-categorization accuracy on test set of labeled capabilities |
| NFR-17 | Contribution pipeline | Generate valid PR for >80% of eligible improvements (license-compatible, passing tests) |
| NFR-18 | Compliance guarantee | Pre-build audit catches 100% of license incompatibilities and missing attributions |

---

## Tech Stack

### Core
- **Language**: Rust (edition 2021, MSRV 1.70)
- **Async**: Tokio (or async-std)
- **Database**: SQLite (rusqlite/sqlx) with WAL
- **Vector Search**: Chroma (external subprocess) OR Qdrant (Rust alternative? TBD)
- **AI Clients**: Reqwest (HTTP), serde (JSON)
- **Configuration**: Figment/confy or custom YAML loader

### Capability Integration (NEW)
- **AST Parsing**: `tree-sitter` (bindings for 15+ languages) with custom query patterns
- **Code Analysis**: Custom visitor pattern over AST to extract semantics
- **Fingerprinting**: SHA256 + semantic similarity (cosine similarity on feature vectors?)
- **Rebuild Generator**: Tera/Handlebars templates for Rust code synthesis
- **Manifest Formats**: JSON Schema validation, YAML serialization
- **License Compliance**: `spdx` crate for license detection, compatibility matrix
- **Attribution**: `git2` crate for extracting commit authors, `mailparse` for email handling
- **Categorization**: Optional ML (e.g., `linfa` or custom Bayesian classifier)
- **Public Source Crawling**: `reqwest` for APIs, `git2` for cloning, `rss` for feeds
- **GitHub/GitLab APIs**: `octocrab` (GitHub), `gitlab` crate (GitLab)
- **Contribution Automation**: GitHub GraphQL API for PR creation

### Package Export (NEW)
- **Cross-compilation**: `cross` (Docker-based) or `rustup` targets
- **System detection**: `sysinfo` crate, `uname`, `/etc/os-release` parsing
- **Package builders**:
  - Debian: `dpkg-deb` or `cargo-deb`
  - RPM: `cargo-rpm` or `rpmbuild`
  - Homebrew: Custom formula generator (Ruby DSL)
  - npm: `npm pack` with generated package.json
  - Python: `build` (PEP 517), `twine` for upload
  - Docker: `docker buildx` for multi-arch
  - Windows: `wixtoolset` (MSI) or `NSIS` (exe installer)
- **Installer scripts**: Bash (Linux/macOS), PowerShell (Windows)
- **Documentation**: `pandoc` for format conversion, `markdown` templates
- **Artifact storage**: Local filesystem + optional S3/CloudFront/GitHub Releases API
- **Code signing**: GPG (optional), Windows Authenticode (optional)

### Bindings
- **Node.js**: `napi-rs` (preferred over Neon for better performance)
- **Python**: `PyO3` with maturin for wheel builds
- **CLI**: Clap (argument parsing)

### DevOps
- **CI**: GitHub Actions (matrix builds for platforms)
- **Container**: Docker (multi-stage build, buildx for multi-arch)
- **Orchestration**: Kubernetes + Helm
- **Monitoring**: Prometheus + Grafana
- **Package Registries**: crates.io, npm, PyPI, Homebrew tap, GitHub Releases


---

## Directory Structure

```
«to-be-defined»/
├── «to-be-defined»-core/          # Rust library (lib.rs)
│   ├── src/
│   │   ├── lib.rs
│   │   ├── session.rs
│   │   ├── storage.rs
│   │   ├── search.rs
│   │   ├── agent.rs
│   │   ├── ai/
│   │   │   ├── mod.rs
│   │   │   ├── claude.rs
│   │   │   ├── gemini.rs
│   │   │   ├── openrouter.rs
│   │   │   └── ollama.rs
│   │   ├── mcp.rs             # MCP client for chroma-mcp
│   │   ├── audit.rs           # Audit logger
│   │   ├── rbac.rs            # Multi-tenancy, permissions
│   │   ├── config.rs
│   │   ├── capability/        # Capability registry & integration
│   │   │   ├── mod.rs
│   │   │   ├── scanner.rs          # Universal resource scanners (local + public)
│   │   │   ├── analyzer.rs         # AST-based code analyzer (tree-sitter)
│   │   │   ├── registry.rs         # Capability registry storage
│   │   │   ├── dedupe.rs           # Fingerprint matching, plus-value engine
│   │   │   ├── rebuild.rs          # Rust code synthesis generator
│   │   │   ├── manifest.rs         # Import/export serialization
│   │   │   ├── license.rs          # License detection & compliance (NEW)
│   │   │   ├── attribution.rs       # Attribution tracking & NOTICE generation (NEW)
│   │   │   ├── categorization.rs   # Auto-categorization with ML (NEW)
│   │   │   ├── contribution.rs     # Upstream contribution guidance (NEW)
│   │   │   └── crawler.rs          # Public source crawlers (GitHub/GitLab/SourceForge) (NEW)
│   │   └── export/            # Package export & distribution
│   │       ├── mod.rs
│   │       ├── orchestrator.rs
│   │       ├── detection.rs
│   │       ├── builders/
│   │       │   ├── mod.rs
│   │       │   ├── deb.rs
│   │       │   ├── rpm.rs
│   │       │   ├── homebrew.rs
│   │       │   ├── npm.rs
│   │       │   ├── python.rs
│   │       │   ├── docker.rs
│   │       │   ├── windows.rs
│   │       │   └── universal.rs
│   │       ├── docs.rs
│   │       ├── installer.rs
│   │       └── distribution.rs
│   ├── migrations/            # SQL migrations (same as upstream)
│   ├── tests/
│   ├── Cargo.toml
│   └── BUILD.md
├── «to-be-defined»-sys/           # Low-level FFI wrapper (for FFI-only users)
│   ├── src/
│   │   └── lib.rs
│   ├── build.rs
│   └── Cargo.toml
├── «to-be-defined»-node/          # Node.js binding
│   ├── src/
│   │   └── binding.rs
│   ├── lib/
│   │   └── index.js
│   ├── test/
│   ├── package.json
│   └── .npmignore
├── «to-be-defined»-python/        # Python binding
│   ├── claude_memo/
│   │   ├── __init__.py
│   │   ├── client.py
│   │   └── _core.so (built)
│   ├── pyproject.toml
│   └── README.md
├── «to-be-defined»-cli/           # Rust CLI
│   ├── src/main.rs
│   ├── commands/
│   │   ├── serve.rs
│   │   ├── search.rs
│   │   ├── capabilities.rs          # Core capability commands
│   │   ├── capabilities_scan.rs     # Universal scan (local + public)
│   │   ├── capabilities_analyze.rs  # Deep AST analysis
│   │   ├── capabilities_rebuild.rs  # Rust code generation
│   │   ├── capabilities_import.rs   # Import manifests
│   │   ├── capabilities_export.rs   # Export registry
│   │   ├── capabilities_discover.rs # Public source discovery (NEW)
│   │   ├── capabilities_add_repo.rs # Add specific repo (NEW)
│   │   ├── capabilities_categorize.rs # Categorization (NEW)
│   │   ├── capabilities_chat.rs     # Web chat interface (NEW)
│   │   ├── capabilities_licenses.rs # License compliance (NEW)
│   │   ├── capabilities_contribute.rs # Upstream contributions (NEW)
│   │   ├── export.rs                # Package export commands
│   │   ├── audit.rs
│   │   └── detect-system.rs         # OS/arch detection
│   └── Cargo.toml
├── «to-be-defined»-capabilities/  # (merged into core, but kept logically separate)
│   ├── src/ (if separate crate, but we integrated into core)
│   └── Cargo.toml
├── docker/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── dev.Dockerfile
│   ├── cross-builder.Dockerfile  # NEW: cross-compilation builder
│   └── exports/                   # NEW: generated package staging
├── helm/
│   └── «to-be-defined»/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── templates/
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   ├── hpa.yaml
│       │   ├── pdb.yaml
│       │   └── configmap.yaml
│       └── files/
│           └── settings.yaml
├── docs/
│   ├── architecture.md
│   ├── api/
│   │   ├── rust.md
│   │   ├── nodejs.md
│   │   └── python.md
│   ├── deployment/
│   │   ├── docker.md
│   │   ├── kubernetes.md
│   │   ├── monitoring.md
│   │   ├── export.md            # NEW: package export guide
│   │   └── platforms.md         # NEW: platform-specific notes
│   ├── security/
│   │   ├── audit.md
│   │   ├── rbac.md
│   │   └── hardening.md
│   ├── capabilities/
│   │   ├── discovery.md
│   │   ├── conflicts.md
│   │   ├── integration.md       # NEW: how to integrate capabilities
│   │   └── manifest.md          # NEW: manifest format spec
│   ├── export/
│   │   ├── quickstart.md        # NEW: 5-minute export guide
│   │   ├── install.md           # NEW: installation instructions for all platforms
│   │   ├── platforms.md         # NEW: supported platforms matrix
│   │   └── faq.md               # NEW: frequently asked questions
│   └── migration/
│       └── from-«to-be-defined».md
├── scripts/
│   ├── build-wheels.sh
│   ├── publish-npm.sh
│   ├── release.sh
│   ├── export-all-platforms.sh  # NEW: CI helper for multi-platform builds
│   └── verify-package.sh        # NEW: smoke test packages
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── release.yml
│       ├── docker.yml
│       ├── export.yml          # NEW: package export CI
│       └── packages.yml        # NEW: build matrix for all platforms
├── Cargo.toml (workspace)
├── Justfile (or just command runner)
├── README.md
└── LICENSE (AGPL-3.0 same as upstream)
```

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Rust learning curve** if team unfamiliar | Medium | High | Invest in training; start with small crate; use `clap-rs` examples |
| **SQLite concurrency limits** with multi-tenancy | High | Medium | Document single-writer bottleneck; plan PostgreSQL migration |
| **FFI safety violations** causing crashes | Medium | High | Extensive `unsafe` review checklist; test with C/Python fuzzers |
| **Chroma dependency** (Python) doesn't align with Rust core | Medium | Medium | Keep chroma-mcp as external process; well-defined stdio protocol |
| **On-device LLM performance** too slow | Medium | Medium | Benchmark Ollama; require GPU for production; fallback to cloud |
| **Capability scanner false positives/negatives** | Medium | Medium | Seed corpus with known-good/known-bad; iterative improvement; allow manual override |
| **Plus-value scoring misranks** capability importance | High | High | Start with conservative thresholds; human-in-the-loop for >80 score; A/B test integration decisions |
| **Rebuild generator produces buggy Rust** | High | High | Fuzzing generated code; compile + test before acceptance; human review for complex capabilities |
| **Import/export format incompatibility** with other projects | Medium | Medium | Publish manifest spec early; engage OpenClaw/Codex teams; version with backwards compat |
| **License compliance issues** from dependencies | Low | High | Automated SPDX scanning; deny GPL-3.0-only |
| **Backward compatibility break** with upstream DB | Low | High | Maintain test that imports upstream DB; nightly compatibility check |
| **AST analysis misses dynamic capabilities** (e.g., runtime-generated commands) | High | Medium | Supplement with runtime instrumentation; allow manual specification via manifest overrides |
| **Tree-sitter grammar lag** for new language features | Low | Medium | Vendor grammars; update via CI; fallback to regex when parsing fails |
| **Package export failures** due to missing cross-compilation toolchains | High | Medium | Use `cross` tool (Docker-based) to avoid host toolchain installation; provide pre-built toolchain images |
| **Cross-platform build matrix explosion** (too many targets) | High | Medium | Limit to major platforms (Linux amd64/arm64, macOS x64/arm64, Windows x64); use CI matrix for validation |
| **Installer scripts break on user systems** (permissions, paths, existing installs) | High | High | Extensive integration testing in clean VMs; preflight checks; dry-run mode; uninstall first if exists |
| **Generated documentation incomplete or inaccurate** | Medium | Medium | Validate docs against capability manifest; include capability examples auto-extracted from tests; human review before publish |
| **Dependency resolution conflicts** (capability A needs Rust 1.70, capability B needs 1.75) | Medium | High | Use workspace with single Rust version; enforce compatibility; if conflict, reject one capability or fork |
| **Package size too large** (bloat from dependencies) | Medium | Medium | Use `strip` and `upx` for binaries; use dynamic linking where possible; prune dev dependencies; set size limits |

---

## Success Criteria

**Phase 1**:
- Rust library passes 1000+ unit tests
- Can create session, store observation, retrieve by ID
- FFI works with C client example
- Node.js binding can do basic CRUD

**Phase 2**:
- Search returns results in < 5ms for 10k observations (hot cache)
- All 4 agents (Claude, Gemini, OpenRouter, Ollama) functional
- Context builder produces valid XML output
- Benchmark report shows >=5x improvement over upstream (single-threaded)

**Phase 3**:
- Multi-tenant isolation validated by integration test (tenant A cannot see tenant B data)
- RBAC enforced at API layer (user with `viewer` role cannot write)
- Audit log contains every state change (tested by replay)
- Metrics exported to Prometheus test scrape

**Phase 4**:
- `«to-be-defined» capabilities scan` (universal) correctly identifies capabilities from 15+ ecosystems (Claude skills, npm, PyPI, Rust crates, Go modules, MCP servers, GitHub repos, GitLab, SourceForge, Web APIs, CLI tools)
- AST analysis extracts actual functionality: commands, hooks, tools, external calls, file access, shell execution, env var reads
- Plus-value scoring accurately ranks capabilities (test: known duplicate gets score ~0, novel capability gets >70)
- Auto-trimming rejects 30-50% of scanned resources as low-value or duplicate
- Rebuild generator produces compilable Rust code for >90% of accepted capabilities
- Import/export successfully exchanges manifests with OpenClaw/Codex (round-trip preservation >99%)
- Hierarchical registry organizes capabilities by domain (search, file-edit, git, etc.) with inheritance
- HTML dashboard displays all capabilities, scores, decisions, and rebuild status
- CI integration blocks low-plus-value additions (configurable policy)
- Cross-project compatibility: capability manifest from Project A imports into Project B with automatic conflict resolution
- **Public source discovery**: Auto-crawl GitHub/GitLab/SourceForge finds relevant projects, extracts capabilities, caches results
- **License compliance**: 100% of integrated capabilities have SPDX license detected; GPL-3.0-only and incompatible licenses auto-rejected; NOTICE file auto-generated
- **Attribution tracking**: Every capability has complete attribution (source project, authors, commit SHA, modifications) in code headers and NOTICE file
- **Auto-categorization**: Capabilities automatically classified into taxonomy (search, file-edit, etc.) with >90% accuracy
- **Chat integration**: Users can add capabilities via chat ("scan this GitHub repo") and get AI recommendations
- **Contribution back**: System generates PRs to upstream for improvements (when license permits); track open PRs in dashboard
- **License-aware packaging**: All exported packages include proper licenses and attributions; pre-build audit ensures compliance

**Phase 4.5**:
- Chat-driven export: User says "package for Ubuntu" and gets a downloadable .deb package
- System auto-detection: Correctly identifies OS, arch, package managers on 10+ platforms
- Multi-platform builds: Successfully build for deb, rpm, Homebrew, npm, PyPI, Docker, Windows exe, universal tarball
- Package quality: All packages install without errors, binaries run, dependencies satisfied
- Documentation completeness: Auto-generated README/INSTALL/QUICKSTART cover all usage scenarios
- One-click install: `install.sh` or `install.ps1` completes in <5 minutes end-to-end
- CI/CD: GitHub Action auto-builds packages on tag and attaches to GitHub Release

**Phase 5**:
- Docker image < 200MB, starts in < 5 seconds
- Helm install produces running cluster
- Health checks pass
- Backup/restore documented and tested

**Phase 6**:
- `pip install «to-be-defined»` succeeds on Linux/macOS/Windows
- Python async API works (can `await` calls)
- CLI tool matches core functionality
- Documentation site builds without warnings

---

## Open Questions

1. **Chroma replacement?** Should we evaluate pure-Rust vector DB (e.g., `lance`, `polars` + hnsw) to eliminate Python dependency? Research needed.
2. **Multi-node clustering**: SQLite limitations may require PostgreSQL for true HA. Should we design for PostgreSQL from start or keep SQLite for simplicity?
3. **Ollama embedding size**: Does Ollama provide embeddings API or just completions? May need separate embedding model (e.g., `all-minilm` via ONNX Runtime Rust).
4. **Capability scanner accuracy**: How to handle dynamically generated skills (code that reads config at runtime)? May need runtime instrumentation + static analysis.
5. **Audit log storage**: Append-only file? Separate SQLite table? Consider rotating daily, compressing old.
6. **Plus-value algorithm tuning**: What weights for novelty vs quality vs safety? Should thresholds be user-configurable or auto-optimized?
7. **Rebuild scope**: Should we attempt to rebuild ALL accepted capabilities, or only those below complexity threshold? How to handle capabilities with complex stateful logic?
8. **Manifest compatibility**: How to handle breaking changes in capability definitions between versions? Semantic versioning for manifests?
9. **Ecosystem coordination**: Should we engage OpenClaw/Codex teams early to define common manifest format? Or define ours and provide adapters?
10. **Partial deduplication**: When capability A overlaps with B at 60%, should we merge, reject B, or extract unique parts? Policy needs refinement.
11. **Package export target selection**: Should we default to "all platforms" or smart-select based on user's stated audience? How to handle architecture-specific optimizations (e.g., AVX2)?
12. **Installer script reliability**: How to handle systems with non-standard setups (custom $PATH, different package managers, air-gapped)? Need comprehensive preflight and fallback strategies.
13. **Dependency conflict resolution**: When two capabilities require incompatible versions of the same library (e.g., reqwest 0.11 vs 0.12), how should we choose? Should we allow multiple versions in same binary (bloat) or reject one?
14. **Package signing and verification**: Should we sign packages by default? How to manage user trust on first install? Provide instructions for verifying GPG signatures?
15. **Cloud vs local artifact storage**: Should we provide built-in S3-compatible upload or rely on external services? What about self-hosted registries?
16. **Chat interface depth**: How conversational should the export interface be? Should it support multi-turn clarification, or prefer command-line flags for precision?
17. **Public source rate limits**: GitHub API limits 5000/hr authenticated, 60/hr unauthenticated. How many repos can we realistically scan per day? Should we prioritize quality over quantity?
18. **License compatibility enforcement**: Should we enforce AGPL-3.0 compatibility strictly, or allow user override with `--force` acknowledging risk? What about LGPL's object file requirement?
19. **Attribution completeness**: How to handle projects with missing author information (e.g., anonymous commits)? Should we require email? Use git log vs AUTHORS file vs package metadata?
20. **Contribution back policy**: When should we generate PRs? Only for permissive licenses? What if upstream is unresponsive? Should we fork instead?
21. **Categorization taxonomy**: What are the root categories? Should we adopt existing standard (e.g., Open Web Application Security Project categories) or define custom? How to handle multi-category capabilities?
22. **Cached repo integrity**: How to verify cached repos haven't been tampered with? Should we check commit SHA signatures? What about supply chain attacks via compromised repos?
23. **Discrimination scan**: Could the discovery crawler inadvertently favor projects from certain demographics or regions? How to ensure diverse discovery (ethical AI concerns)?
24. **False positive discovery**: How to avoid suggesting capabilities that aren't actually useful? Should we require a minimum star count or maintenance activity threshold?

---

## Next Steps

1. **Validate assumptions** with stakeholders (choose Rust stack? Confirm multi-tenancy priority? Capability integration scope? Export target platforms? Public source discovery policy?)
2. **Set up Rust workspace** scaffold (Phase 1, week 1)
3. **Write first test**: "Can create session and store observation"
4. **Prototype FFI**: Simple `add` function to validate Node/Python binding approach
5. **Prototype capability scanner**: Week 1 of Phase 4 - build tree-sitter analyzer for 1 language (TypeScript) to validate approach
6. **Design plus-value algorithm**: Define scoring rubric and test on sample corpus before building engine
7. **Define manifest format**: Publish JSON Schema for `CapabilityManifest` to enable ecosystem adoption
8. **Prototype package export**: Week 1 of Phase 4.5 - build system detection and deb builder to validate approach
9. **Design installer script templates**: Create preflight checks, dry-run mode, and uninstall logic early
10. **Prototype public source crawler**: Week 6 of Phase 4 - build GitHub search and clone pipeline to validate rate limiting and analysis throughput
11. **Design license compatibility matrix**: Define allowed/disallowed licenses, test edge cases (LGPL, SSPL)
12. **Design attribution system**: Define fields for `capability_attributions` table, test author extraction from git logs
13. **Prototype contribution generator**: Week 8 of Phase 4 - test PR generation to a dummy upstream repo
14. **Create tracking issues** in GitHub (or project board) for each task above

---

## References

- Upstream: https://github.com/thedotmack/«to-be-defined»
- Rust SQLite: `rusqlite` / `sqlx` with SQLite
- Neon: https://neon-bindings.com/
- PyO3: https://pyo3.rs/
- MCP spec: https://github.com/modelcontextprotocol/specification
- Ollama API: https://github.com/ollama/ollama/blob/main/docs/api.md
- Claude API: https://docs.anthropic.com/claude/reference/messages_post
- Debian packaging: https://www.debian.org/doc/manual/maint-guide/
- RPM packaging: https://rpm-packaging-guide.github.io/
- Homebrew formula cookbook: https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md
- npm packing & publishing: https://docs.npmjs.com/cli/v9/commands/npm-pack
- Python packaging (PEP 517/518): https://packaging.python.org/en/latest/
- Docker multi-platform builds: https://docs.docker.com/build/building/multi-platform/
- Cross-compilation with `cross`: https://github.com/cross-rs/cross
- Windows packaging: NSIS (https://nsis.sourceforge.io/) and WiX (https://wixtoolset.org/)
- System detection: `sysinfo` crate (https://crates.io/crates/sysinfo)
- SPDX license detection: https://github.com/spdx/tools-rs
- Git operations in Rust: `git2` crate (https://crates.io/crates/git2)
- GitHub API client: `octocrab` (https://crates.io/crates/octocrab)
- GitLab API: `gitlab` crate (https://crates.io/crates/gitlab)
- RSS parsing: `rss` crate (https://crates.io/crates/rss)
- Tree-sitter: https://tree-sitter.github.io/
- Supervised ML (optional): `linfa` (https://crates.io/crates/linfa)
- GPG signing: `sequoia-openpgp` or `gpgme` bindings
- License compatibility: SPDX license list (https://spdx.org/licenses/)
- Claude Code skill manifest: https://docs.claude.com/console/skills/

---

**Status**: Draft — awaiting stakeholder alignment on scope and priorities.
