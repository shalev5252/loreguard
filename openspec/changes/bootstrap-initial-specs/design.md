## Context

LoreGuard v3.0 has a comprehensive `project.md` covering architecture, conventions, database schema, cloud functions, and domain concepts. This bootstrap decomposes that monolith into focused, independently validatable OpenSpec capabilities.

The key challenge is choosing the right boundaries — too few capabilities and each spec becomes unwieldy; too many and cross-references dominate.

## Goals / Non-Goals

- **Goals:**
  - One capability per cohesive feature area
  - Each spec is self-contained enough to read in isolation
  - Requirements use SHALL/MUST for normative language
  - Every requirement has at least one Scenario
  - Cross-references between capabilities where behavior spans boundaries

- **Non-Goals:**
  - Specifying UI layout or visual design (these are implementation details)
  - Defining Cloud Function implementation patterns (covered by project.md conventions)
  - Specifying exact Gemini prompt content (non-deterministic; tested only for structure)

## Decisions

### Capability Decomposition

| Capability | Scope | Rationale |
|-----------|-------|-----------|
| `chapter-analysis` | Ctrl+S trigger → AI pipeline → structured response | The core feature; self-contained end-to-end flow |
| `entity-management` | Entity CRUD, aliases, alter-egos, mentions, cache | All entity lifecycle in one place |
| `entity-consistency` | Entity card save → consistency check | Separate from chapter-analysis (different trigger, different function) |
| `contradiction-resolution` | Contradiction display → user resolve → context learning | Post-analysis workflow, distinct from detection |
| `offline-sync` | Offline persistence, toast, FCM | Isolated platform concern |
| `bidi-text` | RTL/LTR per-paragraph detection | Isolated editor concern |
| `world-management` | World CRUD, data isolation, disambiguation | Top-level container management |
| `scratchpad` | Quick-capture notes | Small, independent feature |
| `rate-limiting` | Per-user limits, cooldown, tiering | Cross-cutting concern but self-contained rules |
| `security` | Auth, Firestore rules, function ownership | Cross-cutting concern with clear boundaries |

### Alternative Considered: Fewer Capabilities
Combining `entity-management` + `entity-consistency` + `contradiction-resolution` into a single `entity-system` capability was considered. Rejected because these have different triggers (save chapter vs save entity vs resolve contradiction), different Cloud Functions, and different UI flows.

### Alternative Considered: More Granular Capabilities
Breaking `chapter-analysis` into `full-indexing` and `lean-indexing` was considered. Rejected because they share the same trigger, the same Cloud Function, and the same response format — the difference is an implementation optimization, not a capability boundary.

## Risks / Trade-offs

- **Spec drift risk:** As code is implemented, specs may diverge from actual behavior. Mitigation: validate specs against implementation during PR reviews.
- **Cross-reference overhead:** 10 capabilities means more cross-references to maintain. Mitigation: keep references to capability names only, not specific requirement IDs.

## Open Questions

- None — the decomposition follows established domain boundaries from project.md.
