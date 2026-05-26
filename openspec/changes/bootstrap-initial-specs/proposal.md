# Change: Bootstrap Initial OpenSpec Capabilities

## Why
LoreGuard's entire feature set is documented in `project.md` but has no formal OpenSpec specifications. Without specs, there is no machine-readable source of truth for requirements, no validation tooling, and no structured way to propose future changes. This change establishes the foundational capability specs that all future proposals will build upon.

## What Changes
- Creates 10 capability specs covering the full scope of LoreGuard v3.0:
  - `chapter-analysis` — AI-powered chapter consistency analysis pipeline
  - `entity-management` — Entity CRUD, aliases, alter-egos, mentions, and cache
  - `entity-consistency` — Server-side entity card consistency checking
  - `contradiction-resolution` — Contradiction display, resolution, and context learning
  - `offline-sync` — Offline persistence and cross-device sync notifications
  - `bidi-text` — Bidirectional text support for RTL/LTR mixed content
  - `world-management` — World CRUD and data isolation
  - `scratchpad` — Quick-capture notes with entity linking
  - `rate-limiting` — Per-user AI call limits and client cooldown
  - `security` — Authentication, authorization, and data isolation rules
- No code changes — this is a specs-only bootstrap

## Impact
- Affected specs: All new (no existing specs)
- Affected code: None — documentation only
- Risk: Low — additive only, no behavioral changes
