# «to-be-defined» Project State

**Created**: 2025-03-22
**Status**: Planning phase — requirements being defined
**Current milestone**: M1 — Rust Core (not started)

---

## Project Overview

Derivative of «to-be-defined» with:
- Rust core (performance, safety)
- Multi-tenancy & RBAC
- On-device AI (Ollama)
- Enterprise features (audit, metrics)
- Capability mapping system
- Node.js & Python bindings
- Cloud-native deployment (Docker/K8s)

---

## Milestone Progress

| Milestone | Name | Status | Start | End | Completion |
|-----------|------|--------|-------|-----|------------|
| M1 | Rust Core | 📋 Planned | - | - | 0% |
| M2 | Search & AI | 📋 Planned | - | - | 0% |
| M3 | Enterprise | 📋 Planned | - | - | 0% |
| M4 | Capability Mapping | 📋 Planned | - | - | 0% |
| M5 | Deployment | 📋 Planned | - | - | 0% |
| M6 | Ecosystem | 📋 Planned | - | - | 0% |

---

## Current Phase: Planning

### Completed
- ✅ Project vision defined
- ✅ Architecture diagram drafted
- ✅ Requirements specification written (REQUIREMENTS.md)
- ✅ Implementation plan created (PLAN.md)
- ✅ Codebase mapping of upstream (`.planning/codebase/`)

### In Progress
- 📝 Stakeholder alignment on scope (waiting on user confirmation)

### Upcoming
- 🔜 Set up Rust workspace scaffolding
- 🔜 Create GitHub repository (if desired)
- 🔜 Begin Phase 1, Week 1: "Session Management"

---

## Key Decisions Made

| Date | Decision | Rationale |
|------|----------|-----------|
| 2025-03-22 | Use Rust for core | Performance, memory safety, cross-language FFI |
| 2025-03-22 | Keep upstream hook interface unchanged | Backward compatibility with Claude Code |
| 2025-03-22 | Multi-tenancy from day 1 | Enterprise requirement, better isolation |
| 2025-03-22 | Capability registry as core feature | Prevent redundancy, security audit |
| 2025-03-22 | Keep Chroma as Python subprocess | Avoid rewriting ML embedding stack |
| 2025-03-22 | License: AGPL-3.0 (same as upstream) | Compliance with upstream |

---

## Open Questions / Blockers

| Question | Impact | Owner | Status |
|----------|--------|-------|--------|
| Confirm Rust stack with team? | High | Stakeholder | Open |
| allocate developer resources for 6-month effort? | High | Manager | Open |
| Choose between `rusqlite` vs `sqlx`? | Medium | Tech lead | Research needed |
| Evaluate `napi-rs` vs `neon` for Node binding? | Medium | Developer | Research needed |
| Determine Chroma replacement long-term? | Medium | Architect | Deferred to post-M2 |
| Define exact capability scanner heuristics? | Low | Developer | To be refined in M4 |
| Will users accept Docker-only deployment? | Medium | Product | Unknown |

---

## Risk Log

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| Rust learning curve if team unfamiliar | Medium | High | Training, pair programming, start small | Open |
| SQLite concurrency limits with multi-tenancy | High | Medium | Document limits; plan PostgreSQL migration | Open |
| FFI safety violations causing crashes | Medium | High | Extensive `unsafe` review; fuzzing | Open |
| Chroma Python dependency size | High | Medium | Keep external; warn users about download size | Open |
| Performance targets not met | Low | High | Benchmark early and often; profile hotspots | Open |
| License incompatibility from dependencies | Low | High | Automated SPDX scanning in CI; deny GPL-3.0 | Open |

---

## Resource Requirements

| Resource | Quantity | Notes |
|----------|----------|-------|
| Rust developers | 2-3 FTE | 6 months |
| DevOps engineer | 0.5 FTE | Phase 3-5 |
| QA engineer | 0.5 FTE | Throughout |
| Kubernetes cluster (test) | 1 | For integration testing |
| CI/CD minutes | ~2000/month | GitHub Actions or similar |
| Container registry storage | ~100 GB | Multi-arch images |

Estimated cost: $300k–$500k (personnel + infrastructure) for MVP.

---

## Success Metrics (Project-Level)

- **Performance**: 10x faster than upstream (measured by benchmark suite)
- **Adoption**: 100+ GitHub stars within 3 months of v1.0 release
- **Enterprise**: 5+ enterprise deployments with multi-tenancy
- **Compatibility**: 100% of upstream test suite passes (imported DB)
- **Security**: Zero critical vulnerabilities in first 6 months (per Trivy/cargo-audit)

---

## Timeline (Gantt)

```
Week:   1—4  5—8  9—12 13—16 17—20 21—24 25—28 29—32 33—36
Phase:
  M1    [██████░░░░░░░░░░░░░░░░░░░░░░░░]
  M2          [██████████████░░░░░░░░░░░░░]
  M3                    [██████████████░░░░░]
  M4                          [██████████████░]
  M5                                [███████░░░]
  M6                                      [███]
```

6 months total (~26 weeks), with some overlap between phases.

---

## Stakeholders

| Role | Name | Contact | Responsibilities |
|------|------|---------|------------------|
| Project Sponsor | TBD | | Funding, strategic direction |
| Tech Lead | TBD | | Architecture, code reviews, milestone sign-off |
| Dev Team | TBD | | Implementation |
| DevOps | TBD | | CI/CD, Kubernetes, monitoring |
| QA | TBD | | Test plans, acceptance testing |
| Product Owner | User (you) | | Requirements, prioritization |

---

## References

- Upstream codebase: `/home/dacineu/dev/dev-web/«to-be-defined»` (local clone)
- Upstream docs: https://docs.«to-be-defined».ai
- This plan: `«to-be-defined»/PLAN.md`
- Requirements: `«to-be-defined»/REQUIREMENTS.md`
- Codebase map: `«to-be-defined»/.planning/codebase/` (copy of upstream analysis)

---

**Next actions**:
1. User (you) to confirm scope and approve plan
2. Create GitHub repo `«to-be-defined»` (private or public?)
3. Invite contributors
4. Initialize Rust workspace
5. Write first test: "Can create session and store observation"

---

*This STATE.md will be updated weekly to track progress.*
