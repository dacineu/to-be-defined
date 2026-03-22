# Testing

## Framework

- **Test Runner**: Bun's built-in test runner (`bun test`)
- **Assertions**: `bun:test` (`describe`, `it`, `expect`, `mock`, `beforeEach`, `afterEach`)
- **Mocking**: Bun's `mock` function for creating spies and mocks

## Commands

```bash
# Run all tests
npm test              # => bun test

# Run specific test suites
npm run test:sqlite   # tests/sqlite/
npm run test:agents   # tests/worker/agents/
npm run test:search   # tests/worker/search/
npm run test:context  # tests/context/
npm run test:infra    # tests/infrastructure/
npm run test:server   # tests/server/

# With coverage (not configured by default)
bun test --coverage
```

## Test Structure

Tests reside in `tests/` mirroring `src/` organization:

```
tests/
├── context/              # ContextBuilder, formatting, token calculator
├── hooks/                # Hook handlers and lifecycle
├── infrastructure/      # ProcessManager, HealthMonitor, GracefulShutdown
├── integration/         # End-to-end or external integrations
├── server/              # Express server, middleware, routes
├── services/
│   ├── sqlite/          # Database layer, migrations, queries
│   ├── worker/          # SessionManager, SearchManager, agents
│   └── (others)
├── shared/              # Shared utilities (EnvManager, paths)
├── supervisor/          # Process supervision, registry
├── utils/               # Logger, claude-md utils
├── gemini_agent.test.ts
├── hook-lifecycle.test.ts
├── worker-spawn.test.ts
└── zombie-prevention.test.ts
```

## Test Patterns

### Unit Tests

Test individual functions/classes in isolation.

Example from `tests/hook-lifecycle.test.ts`:

```ts
import { describe, it, expect } from 'bun:test';
import { getEventHandler } from '../src/cli/handlers/index.js';

describe('Hook Lifecycle - Event Handlers', () => {
  it('should return handler for all recognized event types', async () => {
    const recognizedTypes = ['context', 'session-init', ...];
    for (const type of recognizedTypes) {
      const handler = getEventHandler(type);
      expect(handler).toBeDefined();
      expect(handler.execute).toBeDefined();
    }
  });
});
```

### Integration Tests

Test interactions between components, often with real dependencies (e.g., SQLite in-memory or temp file).

Example: `tests/services/sqlite/session_store.test.ts` exercises `SessionStore` against a real database file.

### Mocking

Use `mock` from `bun:test` to create spies:

```ts
const mockFn = mock((arg) => arg * 2);
mockFn(5);
expect(mockFn).toHaveBeenCalledWith(5);
```

For more complex scenarios, create manual mocks or use test doubles.

### Database Tests

- Use a temporary SQLite file (created in system temp dir) to avoid polluting dev data.
- Clean up after tests (delete temp file).
- Insert test data and verify queries.
- Migration tests verify schema evolution.

Example pattern seen in `CLAUDE.md` notes for `session_store.test.ts`.

### Server Tests

- Spin up Express app with test routes.
- Use `supertest`? Not evident — likely direct HTTP calls using Bun's fetch or custom client.
- Test route handlers with mock request/response objects or real HTTP.

Example: `tests/server/` contains endpoint tests.

### Agent Tests

- `tests/worker/agents/gemini_agent.test.ts` added recently (Jan 2026) for Gemini integration.
- Use mocks for HTTP requests to avoid real API calls (usually).
- Validate error handling, retry logic, rate limiting.

## Test Coverage & Quality

- **No explicit coverage threshold**; manual review.
- **CI/CD**: GitHub Actions workflows exist (`.github/workflows/`):
  - `claude.yml` — likely general CI
  - `claude-code-review.yml` — code review automation
  - `convert-feature-requests.yml`
  - `npm-publish.yml`
  - `summary.yml`

Review workflow files for exact test commands.

### Recent Test Activity (from CLAUDE.md)

- Hook lifecycle validation (Dec 2025)
- SessionStore tests for memory session ID refactor (Jan 2026)
- Gemini agent model tests (Jan 2026)
- Smart install version marker tests (Dec 2025)
- Context generation and timeline rendering (Dec 2025)
- Zombie prevention (process cleanup) (Dec 2025)

## Writing New Tests

1. Create file `tests/<module>/<description>.test.ts`.
2. Import the module under test from `../src/...`.
3. Use `describe`/`it` blocks.
4. Keep tests fast and isolated; avoid network calls when possible (mock external APIs).
5. For database tests, use temporary files and clean up in `afterEach`.
6. For worker/service tests, consider using in-memory fakes or partial mocks.

## Regression Testing

- When fixing bugs, add a test that reproduces the issue and verifies the fix.
- Example: "Phase 1 Implementation Completed via Subagent" (Jan 2026) added tests for memory session ID NULL handling after discovering implementation-test mismatch.

## Performance Tests

Not a formal suite, but some tests measure timing (e.g., worker-spawn). Consider adding benchmarks for critical paths (search, context building) if performance regressions become a concern.

## Known Test Gaps

- End-to-end test with actual Claude Code hook invocation? Likely limited.
- UI/viewer tests? Possibly manual or separate (not in Bun test suite).
- Long-running stability (days) not covered.
- Multi-process race conditions? Some tests exist (zombie-prevention) but complex.

## Debugging Failing Tests

```bash
# Run a single test file with verbose logging
bun test tests/services/sqlite/session_store.test.ts

# Run with --watch for TDD
bun test --watch

# Increase log level in code (logger) to debug
# Set LOG_LEVEL=debug env var (if supported) or modify logger.ts
```

---

Tests are essential for maintaining stability across the complex stateful system (sessions, database migrations, background tasks). Keep them fast, deterministic, and well-structured.
