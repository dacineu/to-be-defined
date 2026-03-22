# Technical Debt & Concerns

## Overview

This document identifies areas of concern in the codebase: technical debt, known fragilities, performance risks, and security considerations. It is derived from code patterns, recent CLAUDE.md activity, and architectural review.

## High Severity

### 1. Dual Session ID Architecture

**Description**: The database uses two session ID columns: `content_session_id` (from Claude Code) and `memory_session_id` (internal, used for memory grouping). The latter starts as `NULL` and gets assigned on first capture.

**Concerns**:

- Complex refactor in Dec 2025 / Jan 2026 (migration 17) renamed columns and introduced dual-ID logic.
- Requires careful handling in all queries; easy to misuse.
- Tests originally expected placeholder values; were updated to expect `NULL`. Implementation and tests had mismatch (see #36650).
- Risks: accidental linking of unrelated sessions if logic error; query performance with nullable index.

**Mitigation**:

- Clear documentation in `SessionStore` comments.
- Centralize assignment logic (e.g., `ensureMemorySessionId`).
- Review all queries for correct ID usage.

### 2. Malformed Database Schema Repair

**Description**: `Database.ts` contains logic to detect and repair malformed schema (e.g., when indexes reference non-existent columns) using a Python script.

**Concerns**:

- Schema can become malformed when syncing databases across different versions (newer version adds indexes that older version can't read).
- Requires Python 3 (`sqlite3` module) and ability to shell out; may fail on Windows without Python.
- Uses `execFileSync` with temporary script; potential for race conditions or cleanup failures.

**Mitigation**:

- Ensure Python is available (smart install should handle).
- Add better error messages if repair fails.
- Consider future elimination via zero-downtime migrations (add indexes conditionally).

### 3. Chroma Vector Search Subprocess

**Description**: Chroma runs as a Python subprocess managed by `ChromaMcpManager` via MCP.

**Concerns**:

- Additional runtime dependency (Python, uv, Chroma). Increases install friction.
- Subprocess management failure modes: zombie processes, port conflicts, crashes.
- No explicit timeout on MCP connection; can hang if Chroma hangs.
- `ChromaSync.backfill()` is intensive and runs in background; may impact performance on large datasets.
- Certificate bundle creation for local TLS (line 426: "Could not create combined cert bundle") — may affect secure connections.

**Mitigation**:

- Smart install ensures dependencies.
- Implement robust subprocess monitoring (`ProcessRegistry`).
- Add backfill throttling or scheduling.
- Provide clear diagnostics when Chroma fails to start.

### 4. Observer-Only Mode & Event Loop

**Description**: Agents can run in "observer-only" mode where they don't call tools, just watch events. `SDKAgent` implements an event-driven query loop.

**Concerns**:

- Complexity in `SessionManager` event handling and agent coordination.
- Risk of missed events if observer buffer overflows or emitter fails.
- "Dual Error Logging" mentioned in CLAUDE.md (#30800): errors may be logged twice, confusing diagnostics.

**Mitigation**:

- Standardize error logging (already underway per #31622).
- Add backpressure handling for event streams.
- Ensure agents properly detach on shutdown.

## Medium Severity

### 5. Windows Process Spawning Quirks

**Description**: Special cooldown logic (`WINDOWS_SPAWN_COOLDOWN_MS = 2 * 60 * 1000`) prevents repeated spawn popups when startup fails.

**Concerns**:

- Windows support often under-tested; edge cases in path handling (`LOCALAPPDATA`, `ProgramData`).
- `tree-kill` optional dependency may be missing; could fail to clean up processes.
- `ProcessManager` uses `fork`/`spawn` with platform-specific args.

**Mitigation**:

- CI should include Windows runners.
- Document Windows-specific instructions.
- Consider using a cross-platform process manager abstraction.

### 6. Legacy Artifacts

**Deprecated Items**:

- `pendingMessages` in `worker-types.ts` — kept for compatibility, should be removed.
- `Legacy shell scripts` for Cursor — installer can remove, but older installs may still have them.
- `FTS5 infrastructure` — marked for removal in v7.0.0; must fully migrate to Chroma before then.

**Concerns**:

- Accumulation of legacy code increases maintenance burden.
- Users may be on legacy paths if they never re-ran installer.

**Mitigation**:

- Schedule removal in next major version (v7.0.0).
- Add deprecation warnings in logs or on startup.
- Update installer to clean up legacy artifacts aggressively.

### 7. Error Handling Consistency

**Description**: Some areas have double error logging (background init) or inconsistent patterns (some throw, some return error flags).

**Concerns**:

- Makes debugging harder; errors may be duplicated or lost.
- Developers may not know which pattern to follow.

**Mitigation**:

- Adopt a style guide: either throw and catch at boundary, or return result objects with `error` field.
- Standardize on `logger.error(..., { error })` with consistent categories.
- Consider adding a lint rule or code review checklist.

### 8. Settings Persistence & Schema Drift

**Description**: Settings stored in `~/.«to-be-defined»/settings.json`. `SettingsDefaultsManager` merges defaults, file, env.

**Concerns**:

- File schema may drift if fields are renamed/removed in code. Legacy fields? Not validated.
- No migration path for settings schema (unlike DB migrations).
- Could cause unexpected behavior if old settings linger.

**Mitigation**:

- Version settings file and implement migrations on load.
- Validate against schema (using Zod?) and prune unknown fields with warning.
- Document settings structure clearly.

## Low Severity / Style

### 9. Build & Sync Complexity

`scripts/sync-marketplace.cjs` copies built files to marketplace. This is critical for user experience but somewhat opaque.

**Concerns**:

- If sync fails, user installs outdated plugin.
- No checksum verification; overwrites blindly.
- Race conditions if multiple builds in parallel.

**Mitigation**:

- Add post-build verification that marketplace copy matches source.
- Log clearly when sync occurs and what changed.

### 10. Test Coverage Gaps

While tests are numerous, some areas lack depth:

- End-to-end full lifecycle (start → many sessions → shutdown) scenarios.
- Large dataset performance (e.g., 100k observations) under load.
- Network failure simulations (AI provider downtime, partial responses).
- Concurrency: multiple concurrent sessions, overlapping Chroma sync.

**Mitigation**:

- Add integration tests with Dockerized Chroma.
- Chaos tests for worker restart and recovery.
- Load tests for search endpoints.

### 11. Logging Volume

`logger.debug` statements present throughout code; in high-traffic scenarios could generate large log files.

**Concerns**:

- Disk space on long-running systems.
- Performance impact from string interpolation even if log level ignores.

**Mitigation**:

- Use lazy formatting: `logger.debug('...', () => expensiveString)` if logger supports it.
- Rotate logs more aggressively (already daily?).
- Consider log level tuning in production.

## Security Concerns

### 12. API Key Storage

Settings file stores API keys in plain text. No encryption.

**Risk**: If attacker gains filesystem access to `~/.«to-be-defined»/settings.json`, they can exfiltrate API keys.

**Mitigation**:

- Encourage use of environment variables (`ANTHROPIC_API_KEY`) which may be more protected (e.g., shell profiles).
- Document secure storage practices.
- Option: integrate with OS keychain (future).

### 13. Admin Endpoint Exposure

Admin routes require localhost but are otherwise unprotected.

**Risk**: If worker binds to `0.0.0.0` (misconfiguration), admin endpoints become accessible to network.

**Mitigation**:

- Default to `127.0.0.1` only.
- Add explicit `--public` flag to override with warning.
- Consider adding token-based auth for admin endpoints (even on localhost) to prevent local malware abuse.

### 14. MCP Tool Surface

MCP server exposes search and observation retrieval. No auth beyond localhost.

**Risk**: If MCP is exposed externally (via network binding), any local process could query private memory.

**Mitigation**:

- Ensure MCP transport is stdio (default) not HTTP when possible.
- If HTTP, bind localhost only.
- Document threat model.

## Performance Risks

### 15. Chroma Backfill

Initial sync of existing observations to Chroma can be heavy and run in background while worker is already handling requests.

**Impact**: Disk I/O, CPU usage; may slow down search queries during backfill.

**Mitigation**:

- Throttle backfill (e.g., batch size, delay between batches).
- Allow pausing/resuming.
- Consider disabling Chroma on install until manually enabled.

### 16. Search Pagination with Large Result Sets

`SearchManager` uses FTS5 + Chroma merged; pagination is cursor-based but may still scan many rows.

**Concern**: Memory usage if results are large before deduplication.

**Mitigation**:

- Apply limit early in each query (FTS5 LIMIT, Chroma top-k).
- Stream results if possible (not currently; returns full array).

### 17. Token Calculation in ContextBuilder

Token counting uses tiktoken or similar; can be CPU-intensive for large context windows.

**Concern**: Context injection might block event loop for tens of ms on big sessions.

**Mitigation**:

- Cache token counts per observation summary.
- Pre-calculate during compression.

## Architectural Smells

### 18. Monolithic Worker Service (Refactored, but still central)

Even though it's now an orchestrator, `worker-service.ts` is still the central hub. If it develops bugs, whole system fails.

**Mitigation**:

- Continue decomposing into separate processes? Not needed yet.
- Comprehensive integration tests around worker lifecycle.

### 19. Migration Spaghetti

17 migrations with column renames, index changes. Some migrations contain large data transformation (e.g., `migration_013` maybe? Not inspected all).

**Risk**: Future schema changes become harder.

**Mitigation**:

- Document each migration's purpose.
- Consider squash migrations after a few versions if DB size manageable.

### 20. Cross-Process Communication Complexity

Multiple processes: main worker, Chroma subprocess, supervisor.

**Concerns**:

- Death of Chroma subprocess needs detection and restart.
- Zombie processes if supervisor crashes.
- Signal handling order (graceful shutdown) is delicate.

**Mitigation**:

- `ProcessRegistry` already tracks children; ensure all exits are caught.
- Periodic health checks for subprocesses.
- Test crash scenarios.

## Priorities

| Rank | Concern | Effort | Impact |
|------|----------|--------|--------|
| 1 | Dual Session ID correctness | High | Critical |
| 2 | Chroma subprocess stability | Medium | High |
| 3 | Error handling standardization | Low | Medium |
| 4 | Settings schema validation | Medium | Medium |
| 5 | Windows CI coverage | Medium | Medium |
| 6 | Legacy artifact removal (pre-v7) | High | Medium |
| 7 | Admin endpoint hardening | Low | Medium |
| 8 | Search backfill throttling | Low | Low |

---

These concerns should be revisited regularly (e.g., during milestone planning). Address high-impact, low-effort items first. Monitor production logs for patterns (errors, restarts, performance).
