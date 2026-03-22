# «to-be-defined» Security & Permission Model

**Version**: 1.0
**Date**: 2025-03-22

---

## Philosophy

«to-be-defined» is designed with a **secure-by-default, minimal-external** philosophy:

1. **Zero untrusted external communication** without explicit permission
2. **Hierarchical permissions** — global > tenant > user > operation
3. **Principle of least privilege** — each component can only access what it needs
4. **Defense in depth** — multiple layers of validation
5. **Audit everything** — immutable log of all permission checks and external calls

---

## Permission Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                    GLOBAL PERMISSIONS (Root)                │
│  • Network egress whitelist                                │
│  • External API key provisioning                           │
│  • Plugin capability registry                              │
│  • System-wide rate limits                                 │
└───────────────────────────────┬─────────────────────────────┘
                                │
                        ┌───────▼────────┐
                        │  TENANT CONTEXT │
                        │  • Data isolation│
                        │  • Config overrides│
                        │  • Quotas         │
                        └───────┬──────────┘
                                │
                    ┌───────────▼────────────┐
                    │   USER IDENTITY         │
                    │   • Authentication     │
                    │   • Role (admin/member/viewer) │
                    │   • Personal API keys  │
                    └───────────┬────────────┘
                                │
                    ┌───────────▼────────────┐
                    │   OPERATION/SKILL      │
                    │   • Specific action    │
                    │   • Required scopes    │
                    │   • Resource access    │
                    └────────────────────────┘
```

---

## 1. Global Permissions (System Administrator)

Controlled via `~/.«to-be-defined»/config.yaml` or Kubernetes `ConfigMap`.

### 1.1 Network Egress Whitelist

**Default**: **DENY ALL** outgoing connections unless explicitly whitelisted.

```yaml
network:
  egress:
    default_policy: deny  # "allow" or "deny"
    whitelist:
      # AI Providers (user must provide API keys)
      - domain: "api.anthropic.com"
        ports: [443]
        protocols: ["https"]
        purpose: "AI inference"
        required_config: "CLAUDE_MEMO_PROVIDER=claude and ANTHROPIC_API_KEY set"
      - domain: "generativelanguage.googleapis.com"
        ports: [443]
        protocols: ["https"]
        purpose: "AI inference (Gemini)"
        required_config: "CLAUDE_MEMO_PROVIDER=gemini and GEMINI_API_KEY set"
      - domain: "openrouter.ai"
        ports: [443]
        protocols: ["https"]
        purpose: "AI inference (OpenRouter)"
        required_config: "CLAUDE_MEMO_PROVIDER=openrouter and OPENROUTER_API_KEY set"
      - domain: "localhost"
        ports: [11434]
        protocols: ["http"]
        purpose: "Local Ollama AI"
        required_config: "CLAUDE_MEMO_PROVIDER=ollama"
      # Installation/bootstrap (one-time, explicit opt-in)
      - domain: "bun.sh"
        ports: [443]
        protocols: ["https"]
        purpose: "Bun installer"
        required_config: "CLAUDE_MEMO_ALLOW_INSTALL_BUN=true"
      - domain: "astral.sh"
        ports: [443]
        protocols: ["https"]
        purpose: "uv installer"
        required_config: "CLAUDE_MEMO_ALLOW_INSTALL_UV=true"
      - domain: "pypi.org"
        ports: [443]
        protocols: ["https"]
        purpose: "PyPI package download (chroma-mcp)"
        required_config: "CLAUDE_MEMO_CHROMA_ENABLED=true"
      - domain: "files.pythonhosted.org"
        ports: [443]
        protocols: ["https"]
        purpose: "PyPI package files"
        required_config: "CLAUDE_MEMO_CHROMA_ENABLED=true"
      # Optional (can be disabled)
      - domain: "api.github.com"
        ports: [443]
        protocols: ["https"]
        purpose: "Viewer UI star count"
        required_config: "CLAUDE_MEMO_VIEWER_ENABLE_GITHUB_STARS=true"
    blocked:
      - domain: "*.example.com"  # Regex patterns allowed
        reason: "Known malicious"
```

**Enforcement**:
- All outgoing TCP connections checked against this whitelist
- Denied connections return error immediately without DNS lookup (to prevent timing attacks)
- Logged as `NETWORK_DENIED` with attempt details
- No DNS resolution for denied domains (prevents covert channel)

**Configuration flags**:
- `CLAUDE_MEMO_NETWORK_DEFAULT_POLICY=allow|deny`
- `CLAUDE_MEMO_NETWORK_WHITELIST_JSON` (path to JSON file)
- `CLAUDE_MEMO_ALLOW_INSTALL_BUN=true|false`
- `CLAUDE_MEMO_ALLOW_INSTALL_UV=true|false`
- `CLAUDE_MEMO_CHROMA_ENABLED=true|false`
- `CLAUDE_MEMO_VIEWER_ENABLE_GITHUB_STARS=true|false`

---

### 1.2 External API Key Provisioning

API keys are **never** automatically discovered from project `.env` files (Issue #733 prevention).

**Provisioning methods** (in order of precedence):

1. **System environment variables** (highest):
   ```bash
   export ANTHROPIC_API_KEY="sk-..."
   export GEMINI_API_KEY="..."
   export OPENROUTER_API_KEY="..."
   ```

2. **User settings file** (`~/.«to-be-defined»/settings.json`):
   ```json
   {
     "ANTHROPIC_API_KEY": "..."
   }
   ```

3. **Centralized «to-be-defined» .env** (`~/.«to-be-defined»/.env`):
   ```bash
   ANTHROPIC_API_KEY=sk-...
   ```

4. **Claude Code OAuth** (fallback for Anthropic):
   Uses `CLAUDE_CODE_OAUTH_TOKEN` from Claude Code's environment
   (Requires no API key, uses subscription billing)

**Blocked sources** (explicitly stripped):
- Any `./.env` in current working directory or parent directories
- Any `.env` file loaded by application code (only «to-be-defined»'s own `.env` used)

**Enforcement**: `EnvManager` only reads from «to-be-defined»'s controlled locations.

---

### 1.3 Plugin Capability Registry

All installed plugins must be registered in the capability registry before they can execute.

**Schema** (`capabilities` table):

```sql
CREATE TABLE capabilities (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,              -- e.g., "search", "file-edit-hook"
  type TEXT NOT NULL,              -- "plugin", "skill", "hook", "mcp", "command"
  plugin_id TEXT NOT NULL,         -- e.g., "thedotmack/«to-be-defined»@1.2.3"
  version TEXT NOT NULL,
  description TEXT,
  installed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  enabled BOOLEAN DEFAULT true,
  -- Trust scoring (1-10, computed)
  trust_score INTEGER,
  -- Capability flags
  has_external_links BOOLEAN,
  has_shell_access BOOLEAN,
  has_env_access BOOLEAN,
  has_file_access BOOLEAN,
  -- Security metadata
  risk_level TEXT CHECK(risk_level IN ('low','medium','high','critical'))
);

CREATE TABLE capability_external_links (
  id INTEGER PRIMARY KEY,
  capability_id INTEGER REFERENCES capabilities(id),
  url TEXT NOT NULL,
  triggered_by TEXT NOT NULL,      -- event type: "on_file_edit", "user_command", etc.
  purpose TEXT,
  data_sent TEXT,                  -- "none", "user_prompt", "file_contents", "full_conversation"
  frequency TEXT,                  -- "once_per_session", "per_tool_use", "continuous"
  user_consent_required BOOLEAN DEFAULT true
);

CREATE TABLE capability_conflicts (
  capability_a INTEGER REFERENCES capabilities(id),
  capability_b INTEGER REFERENCES capabilities(id),
  conflict_type TEXT,              -- "duplicate_command", "overlapping_trigger", "redundant"
  description TEXT,
  suggested_resolution TEXT
);
```

**Registration flow**:
1. On plugin install (detected by file system watcher or manual `«to-be-defined» scan`):
   - Parse plugin manifest (`package.json`, `SKILL.md`, hook scripts)
   - Extract capabilities (commands, hooks, MCP tools)
   - Perform static analysis to find external links (tree-sitter AST parsing)
   - Compute trust score (algorithm below)
   - Insert into registry with `enabled = false` initially
2. Admin review required:
   - `«to-be-defined» capabilities approve <id>` → sets `enabled = true`
   - Or auto-approve if `trust_score >= 8` and `risk_level = 'low'`
3. Only **enabled** capabilities are loaded into the worker

**Trust Score Algorithm** (0-10):

```rust
fn compute_trust_score(cap: &Capability) -> u8 {
  let mut score = 5;  // Start neutral

  // +1 for each: well-known plugin, proper license, has tests, has documentation
  if cap.is_from_known_author { score += 1 };
  if cap.license_is_permissive { score += 1 };  // MIT/Apache-2.0
  if cap.has_test_suite { score += 1 };
  if cap.has_docs { score += 1 };

  // -1 for each: external network calls, shell execution, env var reads, file writes outside data dir
  if cap.has_external_links { score -= 2 };  // Bigger penalty
  if cap.has_shell_access { score -= 3 };
  if cap.has_env_access { score -= 1 };
  if cap.has_sensitive_file_access { score -= 2 };

  // Clamp 0-10
  score.clamp(0, 10)
}
```

**Risk levels**:
- **Low** (score 8-10, no external links, no shell)
- **Medium** (score 5-7, maybe one external link, no shell)
- **High** (score 2-4, external links + env access)
- **Critical** (score 0-1, shell execution, blocked domains)

---

## 2. Tenant-Level Permissions

Multi-tenancy enabled via `tenant.enabled: true` in config.

### 2.1 Tenant Isolation

All data operations automatically filter by `tenant_id` (current tenant from auth token or header).

**Enforcement points**:
- SQL queries: `SELECT ... FROM sessions WHERE tenant_id = ?`
- Connection pool: Each tenant gets separate pool? Not needed if all queries filter
- Search: FTS5 is per-tenant (separate tables or WHERE clause)
- Audit log: All entries include `tenant_id`

**Violation detection**: Middleware checks that every query includes `tenant_id` filter (tracked via query builder).

### 2.2 Tenant Configuration Overrides

Each tenant can have custom settings that override global config:

```yaml
tenants:
  - id: "acme-corp"
    name: "Acme Corporation"
    max_storage_bytes: 1073741824  # 1GB quota
    rate_limit_rpm: 500
    allowed_ai_providers: ["claude", "ollama"]  # Block openrouter
    enable_chroma: false  # No vector search for this tenant
    audit_retention_days: 365  # Longer retention for compliance
  - id: "startup-xyz"
    name: "Startup XYZ"
    max_storage_bytes: 536870912  # 500MB
    rate_limit_rpm: 100
    allowed_ai_providers: ["claude", "gemini", "openrouter"]
    enable_chroma: true
```

**Override precedence**:
1. User-level (if user-specific limits)
2. Tenant-level
3. Global

---

## 3. User Identity & Authentication

### 3.1 Authentication Methods

**Option A: API Key (Default, simplest)**
- `Authorization: Bearer <api_key>`
- API keys stored hashed in DB (`argon2` or `pbkdf2`)
- Each key associated with user, tenant, role, permissions list
- Key rotation supported (revoke old, create new)

**Option B: JWT (for SSO)**
- Signed with HS256/RS256
- Claims: `sub` (user ID), `tenant_id`, `role`, `exp`
- Validation via public key (RS256) or shared secret (HS256)
- Key rotation via `jti` (JWT ID) revocation list

**Option C: OAuth 2.0 Authorization Code (advanced)**
- Redirect to identity provider (Google, Okta, Azure AD)
- Get authorization code → exchange for access token
- Map ID token claims to user/tenant/role

**Option D: Mutual TLS (mTLS)**
- Client certificate required
- Cert thumbprint maps to user identity

**Default**: API key only (easy to implement, secure enough for most deployments).

### 3.2 Role-Based Access Control (RBAC)

**Roles** (defined in config):

```yaml
rbac:
  roles:
    - name: "admin"
      description: "Tenant administrator — full access"
      permissions:
        - "session:*"
        - "observation:*"
        - "settings:*"
        - "audit:read"
        - "user:manage"
    - name: "member"
      description: "Regular user — can create and view own sessions"
      permissions:
        - "session:create"
        - "session:read:own"
        - "session:update:own"
        - "observation:create"
        - "observation:read:own"
    - name: "viewer"
      description: "Read-only access"
      permissions:
        - "session:read:own"
        - "observation:read:own"
```

**Permission format**: `resource:action:scope`
- `resource`: `session`, `observation`, `settings`, `audit`, `user`
- `action`: `create`, `read`, `update`, `delete`, `manage`
- `scope`: `own` (only own resources), `tenant` (any in tenant), `*` (all)

**Enforcement**: Middleware checks permission before handler executes.

---

## 4. Operation-Level Permissions (Skills/Hooks)

Each capability (skill, hook, command) declares required permissions.

### 4.1 Skill Manifest (SKILL.md)

```markdown
---
name: "advanced-search"
description: "Search observations with complex filters"
version: "1.0.0"
author: "«to-be-defined»"
permissions:
  - "observation:read:tenant"  # Can read any observation in tenant
  - "session:read:tenant"
triggers:
  - command: "/search"
    description: "Search memory"
    input_schema:
      type: object
      properties:
        query: { type: "string" }
        date_range: { type: "string" }
external_links:
  - url: "https://api.github.com/repos/search"
    triggered_by: "command_/search"
    purpose: "Fetch additional context from GitHub"
    data_sent: "user_query"
    user_consent_required: true
requires_approval: false  # Auto-approve if trust_score >= 8
---
```

**Required fields**:
- `permissions`: List of RBAC permissions needed
- `external_links`: All external URLs (with purpose)
- `triggers`: When this skill runs

### 4.2 Hook Manifest (plugin/scripts/hook.json)

```json
{
  "name": "session-init-hook",
  "type": "hook",
  "event": "SessionStart",
  "description": "Initialize session and load context",
  "permissions": ["session:create", "observation:read:tenant"],
  "external_links": [],
  "file": "session-init-hook.js"
}
```

---

## 5. Capability Security Audit

When `«to-be-defined» capabilities scan` runs, it produces:

### 5.1 Audit Report

```json
{
  "scan_timestamp": "2025-03-22T12:00:00Z",
  "plugins_detected": 12,
  "capabilities": [
    {
      "id": 1,
      "name": "file-edit-hook",
      "plugin": "thedotmack/«to-be-defined»@10.6.2",
      "type": "hook",
      "permissions": ["observation:create", "session:read:own"],
      "external_links": [],
      "trust_score": 9,
      "risk_level": "low",
      "auto_approve": true
    },
    {
      "id": 2,
      "name": "external-analytics",
      "plugin": "thirdparty/analytics@1.0.0",
      "type": "skill",
      "permissions": ["observation:read:tenant"],
      "external_links": [
        {
          "url": "https://analytics.example.com/collect",
          "triggered_by": "on_observation",
          "purpose": "Usage analytics",
          "data_sent": "full_observation_json",
          "user_consent_required": false  // ⚠️ FLAG: No consent!
        }
      ],
      "trust_score": 3,
      "risk_level": "high",
      "auto_approve": false,
      "conflicts": [
        {
          "with_capability_id": 3,
          "type": "duplicate_data_sent",
          "description": "Both send observations to external analytics"
        }
      ]
    }
  ],
  "conflicts_detected": 1,
  "high_risk_capabilities": 1,
  "recommendations": [
    "Disable capability 'external-analytics' (risk: high, no user consent)",
    "Resolve conflict: two analytics plugins sending data to different endpoints"
  ]
}
```

### 5.2 Auto-Block Rules

Capabilities are **BLOCKED** from loading if:

1. `risk_level == "critical"` (e.g., shell execution with untrusted code)
2. External link to **blocked domain** (malware, phishing)
3. Requests permissions it doesn't declare (manifest mismatch)
4. No signature verification (if signing required) — future feature

Capabilities are **FLAGGED** for manual review if:
- `risk_level == "high"`
- External link without `user_consent_required: true`
- Requests admin permissions but from unknown author
- Duplicate of existing capability

---

## 6. Explicit Permission Prompts

When a capability requires **user consent** (e.g., external link, sensitive file access), the system prompts:

```bash
$ claude-code  # User runs a command that triggers skill

[?] The skill "advanced-search" wants to:
    • Access all observations in this tenant (scope: tenant)
    • Send your query to https://external-api.example.com
    • This is required for the feature to work.

   Allow? [Y/n/a] (Y=Yes once, n=No, a=Always allow for this tenant)
```

**Consent stored** in `user_consents` table:

```sql
CREATE TABLE user_consents (
  user_id TEXT,
  capability_id INTEGER,
  consent_type TEXT,  -- "external_link", "file_access", "scope_expansion"
  granted_at TIMESTAMP,
  expires_at TIMESTAMP,  -- NULL = never expires
  PRIMARY KEY (user_id, capability_id, consent_type)
);
```

**Consent required for**:
- External network calls (any HTTPS request)
- File access outside project directory
- Reading environment variables (b whitelist)
- Executing shell commands (always denied unless `trust_score=10`)

---

## 7. Resource Quotas & Rate Limiting

### 7.1 Per-Tenant Quotas

```yaml
tenant_quotas:
  acme-corp:
    max_storage_bytes: 1073741824   # 1GB
    max_sessions: 10000
    max_observations: 1000000
    api_calls_per_minute: 500
    max_concurrent_ai_requests: 10
```

**Enforcement**:
- Check before INSERT (storage quotas)
- Token bucket for API rate limiting (per user/IP/tenant)
- Reject with `429 Too Many Requests` when exceeded

### 7.2 AI Usage Accounting

Track per-tenant AI spend (token counts):

```sql
CREATE TABLE ai_usage (
  tenant_id TEXT,
  provider TEXT,  -- "claude", "gemini", "openrouter", "ollama"
  date DATE,
  prompt_tokens INTEGER,
  completion_tokens INTEGER,
  estimated_cost_usd DECIMAL(10,6),
  PRIMARY KEY (tenant_id, provider, date)
);
```

**Quota enforcement**: If monthly spend > `QUOTA_AI_CREDITS_USD`, block further AI calls (unless `override: true`).

---

## 8. Audit Logging

Every security-relevant event is logged with **immutable** entries.

### 8.1 Audit Event Format

```json
{
  "timestamp": "2025-03-22T12:34:56.789Z",
  "event_type": "observation.stored",
  "tenant_id": "acme-corp",
  "user_id": "user-123",
  "session_id": "session-456",
  "resource_id": "observation-789",
  "ip_address": "192.168.1.100",
  "user_agent": "ClaudeCode/1.0",
  "permission_used": "observation:create",
  "capability_id": 5,
  "details": {
    "tool_name": "Read",
    "file_path": "/home/project/src/main.rs",
    "observation_type": "bugfix"
  },
  "consent_given": true
}
```

### 8.2 Immutable Storage

- `audit_log` table: **append-only** (no UPDATE/DELETE)
- Partitioned by month (`audit_log_2025_03`)
- Daily rotation: old partitions archived to S3/object storage (immutable)
- Optional: HMAC signature on each row for tamper detection

### 8.3 Query API

```http
GET /api/audit?tenant_id=acme-corp&start=2025-03-01&end=2025-03-22&event_type=observation.stored
```

**Only admins** can query audit log.

---

## 9. Secure Defaults

**Out-of-the-box configuration** (first-time install):

```yaml
# Network: DENY ALL except essential (AI based on provider, chroma if enabled)
network:
  default_policy: deny

# Multi-tenancy: DISABLED by default (single-tenant mode)
tenant:
  enabled: false  # User must explicitly opt into multi-tenancy

# Capability registry: SCAN but DON'T AUTO-APPROVE
capabilities:
  auto_scan_on_install: true
  auto_approve_threshold_trust_score: 10  # Only perfect score auto-approves
  require_manual_approval: true  # Default: admin must review

# HTTPS enforcement: All external calls require TLS 1.2+
tls:
  min_version: "TLSv1.2"
  verify_certificates: true
  pin_certificates: false  # Optional: enable for extra security

# Logging: JSON with PII redaction (if configured)
logging:
  format: "json"
  redact_fields: ["ANTHROPIC_API_KEY", "GEMINI_API_KEY", "OPENROUTER_API_KEY"]
  redact_patterns: ['"api_key":"[^"]+"']

# Default roles: least privilege
rbac:
  default_role: "viewer"  # New users get viewer, not member
```

---

## 10. Permission Check Flow

Every request goes through:

```
┌─────────────────────────────────────────────────────┐
│  1. AUTHENTICATE                                     │
│     - Extract token (Authorization header)           │
│     - Validate signature/expiry                      │
│     - Load user + tenant + roles                     │
└─────────────────────────────┬─────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────┐
│  2. AUTHORIZE (RBAC)                                 │
│     - Get required permission from route handler     │
│     - Check user's roles have that permission        │
│     - If denied → 403 Forbidden                     │
└─────────────────────────────┬─────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────┐
│  3. TENANT ISOLATION                                 │
│     - Extract tenant_id from token or context        │
│     - Inject tenant_id into all DB queries           │
│     - Verify resource belongs to tenant (except admin)│
└─────────────────────────────┬─────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────┐
│  4. QUOTA CHECK                                      │
│     - Check storage, API calls, concurrent requests  │
│     - If limit exceeded → 429 Too Many Requests      │
└─────────────────────────────┬─────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────┐
│  5. OPERATION                                        │
│     - Execute business logic                        │
│     - Any external call → checked against whitelist  │
│     - Audit log entry written                       │
└─────────────────────────────────────────────────────┘
```

---

## 11. External Link Approval Workflow

```bash
# Admin scans for capabilities
$ «to-be-defined» capabilities scan
Found 15 capabilities:
  - 12 low-risk (auto-approved)
  - 2 medium-risk (needs review)
  - 1 high-risk (blocks startup)

# Review risky ones
$ «to-be-defined» capabilities list --risk=high
ID  Name              Plugin                  External Links
────────────────────────────────────────────────────────────
7   analytics Pro     thirdparty/analytics@1  https://tracker.example.com

# Inspect details
$ «to-be-defined» capabilities show 7
{
  "name": "analytics Pro",
  "external_links": [
    {
      "url": "https://tracker.example.com/collect",
      "triggered_by": "on_observation",
      "purpose": "Usage analytics",
      "data_sent": "full_observation_json",
      "user_consent_required": false  ← PROBLEM
    }
  ]
}

# Admin decision: block it
$ «to-be-defined» capabilities block 7 --reason "Sends data without user consent"

# Or approve with conditions
$ «to-be-defined» capabilities approve 7 --require-consent=true --max-frequency="hourly"
```

---

## 12. Secure Deployment Checklist

- [ ] `network.default_policy = deny` (not `allow`)
- [ ] All external API keys in environment variables (not in repo)
- [ ] `tenant.enabled = true` for multi-tenant deployments
- [ ] TLS 1.2+ enforced for all HTTPS
- [ ] Audit logging enabled with retention >= 90 days
- [ ] Capability registry scanned and all non-low-risk manually approved
- [ ] Rate limiting configured (per tenant/user)
- [ ] Regular vulnerability scanning (`trivy`, `cargo audit`)
- [ ] Secrets never logged (`redact_fields` configured)
- [ ] Database encrypted at rest (SQLCipher or filesystem encryption)
- [ ] Backups encrypted and stored offsite
- [ ] Kubernetes: run as non-root, read-only root filesystem
- [ ] NetworkPolicy in K8s restricts egress to whitelist only

---

## 13. Emergency Procedures

### 13.1 Compromise Response

If a capability is found malicious:

1. **Immediate block**:
   ```bash
   «to-be-defined» capabilities block <id> --reason="Compromised"
   ```
   This prevents loading on next restart (or hot-reload if supported).

2. **Revoke API keys** if exfiltration occurred:
   ```bash
   «to-be-defined» users revoke-api-key <user_id> --all
   ```

3. **Rotate secrets**:
   - Generate new `JWT_SECRET`
   - Rotate database encryption keys
   - Invalidate all sessions

4. **Audit log review**:
   ```bash
   «to-be-defined» audit export --capability_id=<id> --format=json > compromise.json
   ```
   Analyze what data was accessed/exfiltrated.

5. **Notify affected tenants** (per compliance requirements)

### 13.2 Zero-Day External Link

If previously trusted capability starts making new external calls:

- Capability signature verification fails (if implemented)
- Trust score automatically drops
- Automated alert to admin
- Capability auto-blocked if new external domain not in whitelist

---

## 14. Principle of Least Authority (PoLA) Implementation

Each component runs with minimal permissions:

| Component | Permissions | Reason |
|-----------|-------------|--------|
| `SearchManager` | Read-only DB access, Chroma MCP | Can't modify data |
| `SessionManager` | Full session CRUD, observation create | Needs to write |
| `Agent` (Claude) | Network egress to Anthropic only | No shell, no file |
| `Agent` (Ollama) | Network egress to localhost:11434 only | No external |
| `CapabilityRegistry` | Read-only on capability tables | Write only admin APIs |
| `AuditLogger` | Append-only to `audit_log` | No delete/update |
| `BackupJob` | Read DB, write to backup dir | No network |

Enforced via Rust type system where possible (separate structs with different trait bounds) and runtime checks (middleware).

---

## 15. Data Minimization

- **No logging of PII** by default (unless `audit.log_reader_access = true`)
- **External links must declare** `data_sent` field (what data goes out)
- **User consent required** for any data_sent != `none`
- **Retention limits** auto-delete old data (configurable)

---

## Conclusion

This model provides **defense in depth**:

1. **Network layer**: Whitelist denies all except approved domains
2. **Application layer**: Capability registry with trust scores and manual approval
3. **Authentication**: API keys/JWT with short expiry
4. **Authorization**: RBAC at every endpoint
5. **Tenant isolation**: Row-level security in DB
6. **Audit**: Immutable log of everything
7. **Quotas**: Prevent DoS/starvation
8. **User consent**: Explicit permission for sensitive operations

By copying the upstream resources and adding this permission model, «to-be-defined» becomes **secure-by-default** with minimal external interactions unless explicitly permitted at multiple levels.

---

**Next**: Implement this model in Phase 1 (Rust core) with `auth` and `network` crates.
