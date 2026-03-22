# «to-be-defined»: Requirements Specification

**Derivative of**: «to-be-defined» v10.6.2
**Date**: 2025-03-22
**Status**: Draft

---

## 1. Functional Requirements

### FR-1: Session Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-1.1 | Create session with `content_session_id` and `memory_session_id` | Must | Must be compatible with upstream DB format |
| FR-1.2 | Store tool observations (tool_name, tool_input, tool_output) | Must | Input/output as JSON strings |
| FR-1.3 | Store user prompts | Must | With privacy tag stripping |
| FR-1.4 | Mark session complete | Must | Updates `status` to `completed` |
| FR-1.5 | Retrieve session by `content_session_id` | Must | Used by Claude Code on resume |
| FR-1.6 | Retrieve session by `memory_session_id` | Must | For grouping observations |
| FR-1.7 | List recent sessions (with pagination) | Should | For UI and context selection |
| FR-1.8 | Auto-delete stale sessions (>30 days) | Should | Configurable retention policy |

### FR-2: AI-Powered Extraction

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-2.1 | Support Anthropic Claude API | Must | Default provider |
| FR-2.2 | Support Google Gemini API | Must | Alternative provider |
| FR-2.3 | Support OpenRouter API | Must | Multi-model gateway |
| FR-2.4 | Support local Ollama API | Must | On-device AI (privacy mode) |
| FR-2.5 | Parse XML observation format | Must | Compatible with upstream prompts |
| FR-2.6 | Extract structured observations: type, title, subtitle, facts, narrative, concepts, files_read, files_modified | Must | All fields required |
| FR-2.7 | Generate session summaries (memory compression) | Should | Every N observations or time-based |
| FR-2.8 | Multi-turn conversation with AI | Must | Maintain context across observations |
| FR-2.9 | Token budget enforcement | Must | Avoid exceeding model context limits |
| FR-2.10 | Agent fallback on API failure | Should | Fallback to another provider |

### FR-3: Search

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-3.1 | Full-text search (FTS5) | Must | Keyword matching |
| FR-3.2 | Semantic search (vector similarity) | Should | Optional via Chroma |
| FR-3.3 | Combine FTS5 + vector results | Should | Merge, deduplicate, rank |
| FR-3.4 | Filter by project/cwd | Must | Session-scoped queries |
| FR-3.5 | Filter by observation type (bugfix, feature, etc.) | Should | |
| FR-3.6 | Filter by date range | Should | |
| FR-3.7 | Filter by file path | Should | Exact and pattern |
| FR-3.8 | Pagination with cursor | Must | Avoid offset-based for large sets |
| FR-3.9 | Timeline query (around anchor observation) | Must | For context injection |
| FR-3.10 | Search within session | Must | `session_id` parameter |

### FR-4: Context Injection

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-4.1 | Progressive disclosure (layered memory) | Must | Show most relevant first |
| FR-4.2 | Token budget enforcement (configurable) | Must | Default: ~50 observations |
| FR-4.3 | Date grouping (recent → older) | Must | Timeline format |
| FR-4.4 | File grouping (optional) | Should | Group by file path |
| FR-4.5 | Privacy tag stripping before injection | Must | Remove `<private>` content |
| FR-4.6 | Output formats: Markdown (LLM), colored (terminal) | Must | Auto-detect |
| FR-4.7 | Show token counts (optional) | Should | `--show-tokens` flag |
| FR-4.8 | Inject as `<memory>` tags (configurable wrapper) | Must | Customizable tag name |

### FR-5: Multi-Tenancy (New)

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-5.1 | Tenant isolation at DB level | Must | All queries filter by `tenant_id` |
| FR-5.2 | Tenant CRUD API (admin only) | Should | Create, update, delete tenant |
| FR-5.3 | Project scoping (project belongs to tenant) | Must | Sessions inherit tenant |
| FR-5.4 | Per-tenant rate limits | Should | Configurable QPS |
| FR-5.5 | Per-tenant quotas (storage, API calls) | Should | Quota enforcement |

### FR-6: Authentication & Authorization (New)

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-6.1 | API key authentication | Must | Bearer token in Authorization header |
| FR-6.2 | JWT token support | Should | For SSO integration |
| FR-6.3 | Role-based permissions: admin, member, viewer | Must | Admin: all, member: read+write own, viewer: read-only |
| FR-6.4 | Permission checking middleware | Must | Applied to all REST endpoints |
| FR-6.5 | OAuth 2.0 flow (authorization code) | Could | For web UI login |
| FR-6.6 | SAML 2.0 SSO | Could | Enterprise integration |

### FR-7: Audit Logging (New)

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-7.1 | Log all state-changing operations | Must | CREATE/UPDATE/DELETE |
| FR-7.2 | Log all read operations (PII access) | Should | For compliance |
| FR-7.3 | Structured JSON format | Must | Include: timestamp, user_id, tenant_id, action, resource_id, ip_address, user_agent |
| FR-7.4 | Immutable storage (append-only) | Must | No UPDATE/DELETE on audit table |
| FR-7.5 | Query audit log by tenant, user, time range | Must | Admin API |
| FR-7.6 | Export audit log (CSV, JSON) | Should | For external analysis |
| FR-7.7 | Retention policy (auto-delete after N days) | Should | Configurable, default 90 days |
| FR-7.8 | Export to SIEM (syslog, HTTP webhook) | Could | Enterprise integration |

### FR-8: Metrics & Observability (New)

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-8.1 | Prometheus metrics endpoint (`/metrics`) | Must | Counter, Gauge, Histogram, Summary |
| FR-8.2 | Record API latency (histogram by endpoint) | Must | |
| FR-8.3 | Record database query duration | Should | |
| FR-8.4 | Record AI API latency (by provider) | Should | |
| FR-8.5 | Gauge: active sessions, queue depth | Must | |
| FR-8.6 | Counter: observations stored, search queries | Must | |
| FR-8.7 | OpenTelemetry traces (optional) | Could | Export to Jaeger/Tempo |

### FR-9: Capability Mapping (New)

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-9.1 | Scan for installed Claude Code plugins | Must | Check `~/.claude/plugins/marketplaces/*` |
| FR-9.2 | Parse SKILL.md files for skill metadata | Must | YAML frontmatter |
| FR-9.3 | Parse package.json for commands and hooks | Must | |
| FR-9.4 | Detect MCP servers from config | Must | `.claude/mcp.json`, `claude_desktop_config.json` |
| FR-9.5 | Static analysis to find external URLs in code | Must | Tree-sitter or grep |
| FR-9.6 | Identify data sent to external services | Should | Heuristic: HTTP request body analysis |
| FR-9.7 | Detect redundant capabilities (duplicate triggers) | Should | Matching command names, similar descriptions |
| FR-9.8 | Compute capability trust score (1-10) | Should | Based on external links, shell access, env var access |
| FR-9.9 | Generate HTML report with dashboard | Should | Includes dependency tree, licenses |
| FR-9.10 | Export capability manifest as JSON | Must | For programmatic consumption |
| FR-9.11 | Mermaid diagram generation (capability graph) | Could | |
| FR-9.12 | Track capability changes over time | Could | Historical registry (audit addons) |

### FR-10: Configuration

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-10.1 | Load settings from YAML file | Must | `~/.«to-be-defined»/config.yaml` |
| FR-10.2 | Environment variable overrides | Must | `CLAUDE_MEMO_*` prefixed |
| FR-10.3 | Hot reload on config change | Should | SIGHUP or file watcher |
| FR-10.4 | Validation schema with descriptive errors | Must | |
| FR-10.5 | Default values for all settings | Must | |
| FR-10.6 | Per-tenant configuration overrides | Could | Future |

### FR-11: Storage

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-11.1 | SQLite with WAL mode | Must | |
| FR-11.2 | Automatic migrations on startup | Must | Same 17 migrations as upstream |
| FR-11.3 | Schema repair for malformed DB | Must | Python-assisted upstream; Rust rewrite if possible |
| FR-11.4 | Connection pooling | Should | For multi-threaded access |
| FR-11.5 | Backup/restore API | Should | Export tenant data as JSON |
| FR-11.6 | Point-in-time recovery (PITR) | Could | WAL archiving |

### FR-12: Performance

| ID | Requirement | Priority | Target |
|----|-------------|----------|--------|
| FR-12.1 | Ingestion throughput | Must | >10,000 obs/sec (single node) |
| FR-12.2 | Search P99 latency (cached) | Must | < 1ms |
| FR-12.3 | Search P99 latency (uncached, FTS5) | Should | < 10ms for 100k obs |
| FR-12.4 | Search P99 latency (vector, Chroma) | Should | < 50ms for 100k obs |
| FR-12.5 | Memory usage | Must | < 512MB baseline (no AI loaded) |
| FR-12.6 | Startup time | Must | < 2 seconds to health check |
| FR-12.7 | Concurrent request handling | Must | 100 simultaneous searches without degradation |

---

## 2. Non-Functional Requirements

### NFR-1: Reliability

- **Availability**: 99.9% uptime in HA configuration (Kubernetes with 3 replicas)
- **Durability**: No data loss on crash (WAL ensures commit durability)
- **Recovery**: Automatic restart on failure (supervisor); automatic migration on schema mismatch
- **Graceful degradation**: If AI API fails, continue serving cached search results; if Chroma fails, fall back to FTS5

### NFR-2: Security

- **Authentication**: All API endpoints require valid API key or JWT (except `/health`, `/ready`, `/metrics`)
- **Authorization**: Row-level security enforced at storage layer (tenant_id filter)
- **Auditability**: Immutable audit log with tamper detection (optional HMAC)
- **Secrets**: Never log API keys; use environment variables or secure vault integration
- **Dependencies**: Automated vulnerability scanning (Trivy, cargo-audit, npm audit, safety for PyPI)
- **Least privilege**: Process runs as non-root user in container

### NFR-3: Maintainability

- **Language**: 100% safe Rust (allow `unsafe` only in FFI boundary, with justification)
- **Testing**: Unit tests for all modules; integration tests for workflows; property-based tests for edge cases
- **Documentation**: 100% public API documented (Rust docs, JSDoc, docstrings)
- **Code reviews**: All changes require review; security-sensitive changes require second reviewer
- **Linting**: Clippy, rustfmt enforced; no warnings

### NFR-4: Observability

- **Logging**: Structured JSON logs to stdout (log level configurable)
- **Metrics**: Prometheus format at `/metrics`
- **Tracing**: OpenTelemetry (optional) with Jaeger exporter
- **Health checks**: `/health` (liveness) and `/ready` (readiness) with detailed JSON status
- **Dashboards**: Grafana dashboard for key metrics (SLA, errors, latency)

### NFR-5: Compatibility

- **Data format**: 100% compatible with upstream «to-be-defined» SQLite schema (same table/column names)
- **Hook interface**: Unchanged plugin/scripts/hook-response.ts behavior (backward compatible with Claude Code)
- **API compatibility**: Match upstream API endpoints where possible (`/api/search`, `/api/context/inject`, etc.)
- **Migration tool**: Provide one-click migration from upstream DB to «to-be-defined»

### NFR-6: Portability

- **OS**: Linux (primary), macOS (secondary), Windows (tertiary, may have limitations with SQLite locking)
- **Arch**: amd64, arm64 (Docker multi-stage build)
- **Deployment**: Bare metal, Docker, Kubernetes, systemd service

### NFR-7: Licensing

- **Core**: AGPL-3.0 (same as upstream)
- **Dependencies**: Prefer MIT/Apache-2.0; reject GPL-3.0, AGPL-3.0-only (copyleft incompatibility)
- **Third-party assets**: Include only permissively licensed fonts (Monaspace Radon already bundled upstream)

---

## 3. User Stories

### Story 1: Developer Using Claude Code

> As a developer using Claude Code,
> I want «to-be-defined» to remember our previous conversation about the authentication bug,
> so that when I start a new session, Claude can reference the fix we already implemented.

**Acceptance Criteria**:
- After fixing a bug in session A, starting session B on same project shows relevant context from session A (files modified, decisions made)
- No manual lookup required
- Context stays within token budget (shows top 5 most relevant observations)

### Story 2: Team Lead with Multiple Projects

> As a team lead managing 3 projects,
> I want each project's memory isolated,
> so that project A's internal discussions don't leak to project B.

**Acceptance Criteria**:
- Multi-tenancy: each project is a separate tenant
- User can only search within their assigned tenants
- Admin can view all tenants but switching requires explicit selection

### Story 3: Privacy-Conscious Company

> As a security officer,
> I want all AI processing to happen on-premise without cloud API calls,
> so that sensitive source code never leaves our network.

**Acceptance Criteria**:
- Set `CLAUDE_MEMO_PROVIDER=ollama` and configure local Ollama endpoint
- No outbound network connections to Anthropic/Google/OpenRouter (verified by firewall logs)
- All embeddings computed locally (no external API)

### Story 4: DevOps Engineer

> As a DevOps engineer,
> I want «to-be-defined» deployed as a highly available service with metrics,
> so I can monitor health and scale horizontally.

**Acceptance Criteria**:
- Helm install produces 3 replicas with anti-affinity
- Load balancer distributes traffic
- `/metrics` endpoint exposes Prometheus metrics
- Alerts trigger on high error rate or latency
- Failover to healthy pod within 30 seconds

### Story 5: Plugin Developer

> As a Claude Code plugin developer,
> I want to know what capabilities are already installed,
> so I don't duplicate existing functionality and understand resource usage.

**Acceptance Criteria**:
- Run `«to-be-defined» capabilities scan` to list all plugins
- Report shows duplicate skills and their triggers
- Report shows external links each plugin makes
- Report shows license compliance for all dependencies

---

## 4. API Specification (High-Level)

### REST Endpoints (ClusterIP service, not externally exposed)

```
GET    /health          # Liveness
GET    /ready           # Readiness (includes AI connectivity)
GET    /metrics         # Prometheus format

# Sessions
POST   /api/sessions    # Create session (Claude Code hook)
GET    /api/sessions/:id
POST   /api/sessions/:id/complete
GET    /api/sessions    # List with filters (tenant, project, date)

# Observations
POST   /api/observations # Store tool result
GET    /api/observations # Search with filters

# Context
GET    /api/context/inject?session_id=...&token_budget=... # NB: This is called BY Claude Code, not user

# Settings (admin)
GET    /api/settings
PUT    /api/settings   # Validate and persist

# Audit (admin)
GET    /api/audit?tenant_id=...&start=...&end=...

# Capabilities
GET    /api/capabilities # Installed plugins, skills, external links

# Tenants (admin)
POST   /api/tenants
GET    /api/tenants
PUT    /api/tenants/:id
DELETE /api/tenants/:id  # Soft delete with retention

# Users (admin)
POST   /api/users        # Create user with role
GET    /api/users
PUT    /api/users/:id
POST   /api/users/:id/api_keys # Generate new API key
```

---

## 5. Configuration Schema

```yaml
# ~/.«to-be-defined»/config.yaml or ConfigMap in K8s

# Server
worker:
  host: 127.0.0.1
  port: 37777
  max_concurrent_requests: 100

# Database
database:
  path: /var/lib/«to-be-defined»/«to-be-defined».db
  wal: true
  mmap_size: 268435456  # 256MB

# Multi-tenancy
tenant:
  enabled: true
  default: "default"  # Single-tenant default
  isolation: "row_level"  # or "database" (future)

# Authentication
auth:
  type: "api_key"  # or "jwt", "none" (dev only)
  jwt:
    issuer: "«to-be-defined»"
    secret: "${JWT_SECRET}"
  api_keys:
    header: "Authorization"
    prefix: "Bearer "

# Authorization
rbac:
  roles:
    - name: "admin"
      permissions: ["*"]
    - name: "member"
      permissions: ["session:read", "session:write", "observation:read", "observation:write"]
    - name: "viewer"
      permissions: ["session:read", "observation:read"]

# AI Provider
ai:
  provider: "claude"  # "claude", "gemini", "openrouter", "ollama"
  claude:
    api_key: "${ANTHROPIC_API_KEY}"
    model: "claude-sonnet-4-5"
    auth_method: "cli"  # "cli" (subscription) or "api"
  gemini:
    api_key: "${GEMINI_API_KEY}"
    model: "gemini-2.5-flash-lite"
    rate_limiting_enabled: true
  openrouter:
    api_key: "${OPENROUTER_API_KEY}"
    model: "xiaomi/mimo-v2-flash:free"
    site_url: ""  # Analytics header (default to GitHub URL if empty)
    app_name: "«to-be-defined»"
  ollama:
    endpoint: "http://localhost:11434"
    model: "llama3.2:3b"
    keep_alive: "5m"

# Chroma / Vector Search
chroma:
  enabled: true
  mode: "local"  # "local" (uvx) or "remote"
  remote:
    host: "chroma.internal"
    port: 8000
    ssl: false
    api_key: "${CHROMA_API_KEY}"
  embedding_model: "all-MiniLM-L6-v2"  # Used by chroma-mcp

# Capability Registry
capabilities:
  auto_scan_on_install: true
  conflict_detection: true
  security_audit: true
  report_path: "/var/lib/«to-be-defined»/capabilities-report.html"

# Audit
audit:
  enabled: true
  retention_days: 90
  log_reader_access: true  # Log all read operations
  export_path: "/var/log/«to-be-defined»/audit"
  sign_with_hmac: false  # Experimental

# Metrics
metrics:
  enabled: true
  path: "/metrics"
  buckets: [0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]

# Logging
logging:
  level: "INFO"  # DEBUG, INFO, WARN, ERROR
  format: "json"  # "json" or "text"
  directory: "/var/log/«to-be-defined»"

# Rate Limiting
rate_limit:
  enabled: true
  requests_per_minute: 1000  # Per tenant/user
  burst: 100

# Backup
backup:
  enabled: true
  schedule: "0 2 * * *"  # Cron: daily at 2am
  retention_days: 30
  path: "/var/backups/«to-be-defined»"
  compress: true
```

---

## 6. Acceptance Criteria by Release

### Milestone 1: Rust Core (End of Phase 1)
- [ ] `cargo test` passes with >500 tests
- [ ] Can create session, store 1000 observations, query by ID
- [ ] FFI functions work (tested with C program)
- [ ] Node.js binding can do basic operations
- [ ] Documentation: Rust API, FFI spec, Node.js examples

### Milestone 2: AI & Search (End of Phase 2)
- [ ] All 4 agents functional (test against real APIs or mocks)
- [ ] FTS5 search returns correct results in <5ms for 10k dataset
- [ ] Context builder produces valid XML with token budgeting
- [ ] Benchmark report shows >=5x improvement over upstream
- [ ] Prometheus metrics implemented (10+ metrics)

### Milestone 3: Enterprise (End of Phase 3)
- [ ] Multi-tenant isolation validated (integration test shows cross-tenant leakage = fail)
- [ ] RBAC enforced on all API endpoints (test with user with viewer role cannot POST)
- [ ] Audit log contains 100% of state-changing events (fuzz test verifies)
- [ ] Rate limiting triggers at configured threshold
- [ ] Helm chart installs in test cluster

### Milestone 4: Capabilities (End of Phase 4)
- [ ] `«to-be-defined» capabilities scan` runs without errors
- [ ] Correctly identifies at least 5 dummy test plugins
- [ ] Redundancy detection finds known duplicate (e.g., two plugins with command "search")
- [ ] Security audit flags external links (HTTP URLs in code)
- [ ] HTML report generation < 5 seconds for 100 plugins

### Milestone 5: Deployment (End of Phase 5)
- [ ] Docker image < 200MB, starts in <5s, health check passes
- [ ] `helm install «to-be-defined»` succeeds with default values
- [ ] HPA scales from 1 to 3 replicas on CPU > 70%
- [ ] Backup job writes SQLite dump to S3/object storage
- [ ] Grafana dashboard shows all key metrics

### Milestone 6: Ecosystem (End of Phase 6)
- [ ] `pip install «to-be-defined»` succeeds on Linux/macOS/Windows (CI matrix)
- [ ] Python async API works (`await client.search(...)`)
- [ ] CLI tool matches Rust core functionality
- [ ] Documentation site builds without warnings (Sphinx/Mintlify)

---

## 7. Out of Scope (Future Phases)

- **PostgreSQL backend**: For true multi-node clustering (requires significant rewrite of storage layer)
- **Full-text search alternatives**: Elasticsearch, Meilisense (keep FTS5 + Chroma for now)
- **Web UI**: Focus on CLI/API; viewer UI is separate (could be built later)
- **Real-time collaborative sessions**: Multi-user editing same session (complex conflict resolution)
- **Mobile SDK**: Too broad; core is server-side
- **On-device embedding training**: Just inference; training requires separate pipeline
- **Advanced RBAC**: Groups, teams, resource-level permissions (use tenant + role for now)
- **Billing/subscriptions**: Assume free/self-hosted; paid SaaS is separate product

---

## 8. Dependencies

### External Services

| Service | Purpose | Required? | Fallback |
|---------|---------|-----------|----------|
| Anthropic API | AI inference (Claude) | Optional | Use other provider |
| Google Gemini API | AI inference | Optional | Use other provider |
| OpenRouter API | AI inference (many models) | Optional | Use other provider |
| Ollama (local) | On-device AI | Optional | Use cloud provider |
| Chroma (Python) | Vector search | Optional | FTS5-only mode |
| PyPI | Chroma package download | Conditional | Pre-install required |
| GitHub API | Capability scanner (plugin metadata) | Optional | Local cache |

### System Dependencies

- **Rust toolchain** (rustc, cargo) — for building
- **Python** (3.10+) — only for chroma-mcp subprocess (optional feature)
- **uv** — Python package manager for chroma-mcp (optional)
- **SQLite** — embedded, no external server needed
- **Docker** — for container builds (optional)

---

## 9. Migration Strategy

### From «to-be-defined»

1. **Database**: Same schema → no migration needed. Just point `database.path` to existing `~/.«to-be-defined»/«to-be-defined».db`.
2. **Settings**: Convert `settings.json` to `config.yaml` (automatic conversion on first run)
3. **Hooks**: Replace `plugin/scripts/*-hook.js` with shim that calls `«to-be-defined»-cli` via HTTP API. Or keep upstream hooks and point them to new worker port.
4. **AI credentials**: Reuse `ANTHROPIC_API_KEY`, etc. (EnvManager pattern still applies)
5. **Chroma data**: `~/.«to-be-defined»/chroma/` can be reused (same format)

**Compatibility mode**: Run both upstream and «to-be-defined» side-by-side on different ports for testing.

---

## 10. Glossary

| Term | Definition |
|------|------------|
| **Observation** | A structured memory extracted from tool usage (type, title, facts, etc.) |
| **Session** | A conversation between user and Claude, tracked from start to end |
| **Memory Session ID** | Internal ID that groups observations into memory groups (different from Claude Code's `content_session_id`) |
| **Tenant** | An isolated customer/project; all data scoped to tenant |
| **Capability** | Any function provided by a plugin/skill/hook (e.g., "search command", "file edit hook") |
| **FFI** | Foreign Function Interface — C-compatible boundary between Rust and other languages |
| **Progressive Disclosure** | Strategy of showing most relevant observations first to stay within token budget |
| **Chroma** | Vector database used for semantic search (run as Python subprocess) |
| **Ollama** | Local LLM runner (HTTP API) for on-device AI |

---

**Document version**: 1.0
**Last updated**: 2025-03-22
