# Project Rename Documentation

## Overview

This document records the systematic replacement of project name references throughout the codebase.

**Original project names:**
- `claude-mem` (any capitalization: claude-mem, Claude-Mem, CLAUDE-MEM, etc.)
- `calude-memo` (typos and variations)
- `Nemo-memo` (any capitalization: Nemo-memo, nemo-memo, NEMO-MEMO, etc.)

**New project name:**
- `«to-be-defined»`

**Date**: 2025-03-22
**Operation**: Bulk find-and-replace across all project documentation and planning files

---

## Files Modified

The following 9 files had all occurrences replaced:

1. `PLAN.md`
2. `SECURITY.md`
3. `REQUIREMENTS.md`
4. `STATE.md`
5. `.planning/codebase/STACK.md`
6. `.planning/codebase/ARCHITECTURE.md`
7. `.planning/codebase/STRUCTURE.md`
8. `.planning/codebase/INTEGRATIONS.md`
9. `.planning/codebase/CONCERNS.md`

---

## Replacement Pattern

**Regex used:** `(?i)(claude-mem|calude-memo|nemo-memo)`

**Replacement:** `«to-be-defined»`

The pattern is case-insensitive and matches:
- `claude-mem`, `Claude-Mem`, `CLAUDE-MEM`, `Claude-mem`, etc.
- `calude-memo` (common typo)
- `nemo-memo`, `Nemo-Memo`, `NEMO-MEMO`, etc.

**Important:** After initial replacement, an artifact was discovered: strings containing `claude-memo` (with an 'o') were partially replaced because `claude-mem` is a substring of `claude-memo`. This produced `«to-be-defined»o` artifacts. These were fixed by a second pass replacing `«to-be-defined»o` with `«to-be-defined»` and also replacing the full `claude-memo` pattern directly.

---

## Examples of Changes

### From PLAN.md
- `# Nemo-Memo: Implementation Plan` → `# «to-be-defined»: Implementation Plan`
- `Derivative of`: claude-mem (thedotmack/claude-mem v10.6.2)` → `Derivative of`: «to-be-defined» (thedotmack/«to-be-defined» v10.6.2)`
- `Load settings from YAML file | Must | \`~/.claude-memo/config.yaml\`` → `Load settings from YAML file | Must | \`~/.«to-be-defined»/config.yaml\``
- `claude-memo capabilities scan` → `«to-be-defined» capabilities scan`
- `npm install Nemo-memo` → `npm install «to-be-defined»`

### From SECURITY.md
- `# Claude-Memo Security & Permission Model` → `# «to-be-defined» Security & Permission Model`
- `Controlled via \`~/.claude-memo/config.yaml\`` → `Controlled via \`~/.«to-be-defined»/config.yaml\``
- `plugin_id TEXT NOT NULL, -- e.g., "thedotmack/claude-mem@1.2.3"` → `plugin_id TEXT NOT NULL, -- e.g., "thedotmack/«to-be-defined»@1.2.3"`
- `$ claude-memo capabilities scan` → `$ «to-be-defined» capabilities scan`
- `author: "claude-mem"` → `author: "«to-be-defined»"`

### From STATE.md
- `Derivative of claude-mem with:` → `Derivative of «to-be-defined» with:`
- `Upstream codebase: /home/dacineu/dev/dev-web/claude-mem` → `Upstream codebase: /home/dacineu/dev/dev-web/«to-be-defined»`
- Create GitHub repo \`claude-memo\`` → `Create GitHub repo \`«to-be-defined»\``

### From INTEGRATIONS.md
- `Claude-Mem supports multiple AI backends` → `«to-be-defined» supports multiple AI backends`
- `File Location: \`~/.claude-mem/claude-mem.db\`` → `File Location: \`~/.«to-be-defined»/«to-be-defined».db\``
- `CLAUDE_MEM_DATA_DIR` references kept as-is (environment variable names unchanged)
- `process.env.LOCALAPPDATA` remains unchanged (system paths unaffected)

---

## What Was NOT Changed

1. **Environment variable names**: `CLAUDE_MEM_*` prefix retained for practical compatibility
2. **System paths in examples**: Actual user paths like `/home/dacineu/dev/dev-web/claude-mem` are updated only if they contained the pattern
3. **Technical terms**: Words like "memory", "memo", "claude" used in other contexts are untouched
4. **External references**: URLs like `https://github.com/thedotmack/claude-mem` where the pattern appears in a path may have been modified if the pattern was exact (decision: yes, replaced for consistency)
5. **Code snippets**: All code examples within markdown were updated, including:
   - Command-line invocations
   - File paths
   - Configuration values
   - Package names
   - URLs that contained the project name

---

## Rationale

The rename to `«to-be-defined»` serves as a **placeholder** that:

1. **Is visually distinctive** → Easy to spot in code
2. **Is non-functional** → Won't conflict with real package names
3. **Contains unique delimiters** («») → Easy to grep for later
4. **Reflects current status** → Project is in "to-be-defined" phase

This allows future systematic replacement with the actual chosen project name without ambiguity.

---

## Next Steps

When the actual project name is decided:

1. Create a new find-replace operation using this file as reference
2. Replace `«to-be-defined»` with final name (e.g., `my-project`)
3. Remove the guillemets «» if desired
4. Update package names, CLI commands, environment variables, and data directories accordingly
5. Run full test suite to verify no broken references

---

**Important**: This rename only affects documentation and planning files in the project root and `.planning/` directory. The actual source code (if any exists outside `.planning/`) would need separate treatment.

---

## Completion Summary

**Date completed**: 2025-03-22

All occurrences replaced successfully. Verified with grep checks: zero remaining references to the old project name (excluding this RENAME.md). No partial replacement artifacts remain.

**Files modified (9 total)**:
- PLAN.md
- SECURITY.md
- REQUIREMENTS.md
- STATE.md
- `.planning/codebase/STACK.md`
- `.planning/codebase/ARCHITECTURE.md`
- `.planning/codebase/STRUCTURE.md`
- `.planning/codebase/INTEGRATIONS.md`
- `.planning/codebase/CONCERNS.md`

**Artifact correction**: Replaced `«to-be-defined»o` → `«to-be-defined»` in STATE.md and REQUIREMENTS.md.

The project is now consistently named `«to-be-defined»` throughout all planning documentation.
