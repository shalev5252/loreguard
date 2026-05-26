# Project Context — LoreGuard
> AI-Powered Narrative Consistency & World-Building System
> Version 3.0 | 16 architectural fixes applied across three review rounds

---

## Purpose

**LoreGuard** is a dual-channel ecosystem platform (Mobile + Web) for fiction writers, screenwriters, and tabletop RPG Dungeon Masters (DMs). Its core purpose is solving one of the most complex challenges in long-form writing: maintaining logical and narrative consistency (World-building Consistency).

The system combines an advanced browser-based rich text editor with a mobile companion app. On every explicit save (`Ctrl+S`), LoreGuard:

- Asynchronously scans the chapter using Gemini 1.5 via a two-phase token-optimized pipeline
- Automatically extracts and updates dynamic **entity cards** (characters, locations, items, factions)
- Flags physical, logical, and chronological contradictions **directly inline** within the text as TipTap Decorations
- Learns from writer-provided explanations and injects them as scoped context rules in future AI prompts

### Project Goals

| Goal | Description |
|------|-------------|
| **Narrative Consistency** | Prevent plot holes — appearance changes, non-existent items, characters in two places simultaneously |
| **Lore Automation** | AI builds and updates entity cards from prose; no manual Wiki files needed |
| **Cross-Platform Experience** | Heavy writing on desktop, quick capture on mobile, full real-time sync |
| **BiDi Text Support** | Per-paragraph automatic RTL/LTR detection for Hebrew and English simultaneously |
| **Self-Learning Engine** | User explanations for resolved warnings become binding AI context rules going forward |

---

## Tech Stack

- **Monorepo:** Turborepo + npm/pnpm workspaces
- **Frontend:** React 19, Vite, TypeScript
- **Mobile Wrapper:** Capacitor.js (wraps the React app for iOS/Android)
- **Rich Text Editor:** TipTap Editor (ProseMirror core) with custom Inline Marks and Decorations
- **Database:** Firebase Cloud Firestore (metadata only — no chapter content)
- **Backend:** Firebase Cloud Functions v2 (HTTP Callable + one Firestore `onWrite` Trigger)
- **Auth:** Firebase Auth
- **File Storage:** Firebase Storage (chapter HTML files)
- **Push Notifications:** Firebase Cloud Messaging (FCM) — server-initiated only
- **AI Model:** Google Gen AI SDK — Gemini 1.5 Pro / Flash

### Monorepo Structure

```
my-lore-project/
├── apps/
│   ├── web/            # Desktop app (React + Vite)
│   ├── mobile/         # Mobile app (React + Vite + Capacitor)
│   └── backend/        # Firebase Cloud Functions v2
└── packages/
    └── shared-types/   # TypeScript interfaces shared across all apps
```

All TypeScript interfaces are defined once in `shared-types` and consumed by `web`, `mobile`, and `backend`. No type duplication across the codebase.

---

## Project Conventions

### Code Style

- **Language:** TypeScript strict mode throughout — no `any` except in `LoreEntity.attributes` where dynamic AI-extracted fields require it
- **Formatting:** Prettier with default config; ESLint with React and TypeScript rules
- **Naming:**
  - Firestore collection names: `snake_case` (e.g. `resolved_contradictions`)
  - TypeScript interfaces: `PascalCase` (e.g. `LoreEntity`, `Chapter`)
  - Cloud Function names: `camelCase` (e.g. `analyzeChapter`, `onChapterSynced`)
  - React components: `PascalCase`
  - Hooks: `useCamelCase`
- **No ODM:** Firestore is accessed directly with typed TypeScript interfaces — no Mongoose or similar
- **No raw HTML mutation for UI state:** Contradiction highlights are rendered as TipTap Decorations only. The HTML stored in Firebase Storage must always be clean and free of contradiction markup or temporary UI state

### Architecture Patterns

**Separation of concerns between client and server:**

| Responsibility | Owner |
|---------------|-------|
| Compute Change Ratio | Client (has both old and new HTML in memory) |
| Compute paragraph diff (`changedParagraphs[]`) | Client |
| AI analysis (Full or Lean) | Server (Cloud Function) |
| Inject entity `<span>` marks into editor | Client (via TipTap API, after receiving `mentionedEntities[]` from server) |
| Apply contradiction Decorations | Client (reads `contradictions[]` from Firestore, renders via TipTap — never touches HTML) |
| Upload updated HTML to Storage | Client (after span injection) |

**Key architectural rules:**
- The server **never modifies HTML directly**. It returns structured data; the client applies all visual changes
- `Ctrl+S` is the only trigger for AI analysis on chapters. No auto-save AI triggers
- Entity card save button is the only trigger for entity consistency analysis
- All Firestore queries are scoped by `worldId` at all times — no exceptions
- Change Ratio is always computed on **plain text** after stripping HTML tags, never on raw HTML

**Two-Phase Full Indexing** (used on first save or Change Ratio > 50%):
1. Phase 1 — lightweight Gemini prompt extracts entity names from the new text
2. Phase 2 — deep consistency analysis with correctly scoped context rules injected

**Lean Indexing** (Change Ratio ≤ 50%):
- Client sends `changedParagraphs[]` (plain text) in the HTTP payload
- Server uses this directly — no Storage download needed
- Saves up to 90% of token consumption vs full indexing

**Entity mentions in HTML:**
```html
<!-- TipTap Inline Mark — written by client after AI response -->
<span data-entity-id="entity_char_john" data-mention-id="mention_abc123">
  John
</span>
```

**Entity cache pattern** (hover tooltips):
```typescript
// Loaded once on world open — zero latency, zero cost on hover
const entityCache = new Map<string, LoreEntity>(
  allEntities.map(e => [e.id, e])
);
```

### Testing Strategy

- **Unit tests:** Pure logic functions (Change Ratio computation, plain text extraction, paragraph diff, `paragraphFingerprint` hashing) must have unit test coverage
- **Integration tests:** Cloud Functions tested against the Firebase Emulator Suite (Firestore + Storage + Auth emulators)
- **E2E tests:** Critical user flows tested with Playwright on web: save chapter → AI analysis → contradiction highlight → resolve contradiction
- **AI output:** Non-deterministic — do not test Gemini response content. Test only that the Cloud Function correctly handles valid and malformed AI responses
- **No snapshot tests** for TipTap editor content — HTML output is not stable across TipTap versions

### Git Workflow

- **Branching:** `main` (production) → `develop` (staging) → `feature/short-description`
- **Commits:** Conventional Commits format — `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`
- **PRs:** All PRs target `develop`. Squash merge only. Require one review
- **Releases:** `develop` → `main` via release PR. Tag with semver (`v3.0.0`)
- **Never commit:** Firebase service account keys, `.env` files, or any Gemini API credentials

---

## Domain Context

This section documents narrative-domain concepts that AI assistants must understand to work effectively on this codebase.

### Core Concepts

| Term | Meaning in LoreGuard |
|------|----------------------|
| **World** | The top-level container for a book, series, or RPG campaign. All data is isolated per world |
| **Entity** | Any named thing in the story that can be tracked: character, location, item, or faction |
| **Lore Card** | The entity card — a structured record of everything known about an entity |
| **Alias** | An alternate name for an entity (nickname, title, disguise name) used for auto-detection in text |
| **Alter-Ego** | Two separate entity cards that represent the same underlying person/thing in the story (e.g. a character's secret identity). One entity can have multiple alter-egos |
| **The Reveal** | The narrative moment when an alter-ego relationship becomes public in the story. Setting `isRevealed: true` tells the AI to merge the entities' knowledge lines going forward |
| **Contradiction** | An AI-detected inconsistency between what is written in the current chapter and what is established in the entity cards or previous `sceneSummaryPoints` |
| **Contradiction Fingerprint** | A short stable string identifying the essence of a specific contradiction (e.g. `injury_bypass_hand`). Used to link active contradictions to resolved ones |
| **Paragraph Fingerprint** | A short hash of a paragraph's plain text content. Used to locate the paragraph for Decoration rendering without storing numeric indices (which go stale) |
| **sceneSummaryPoints** | A structured fact sheet extracted by the AI from each chapter. Each fact has `entityIds[]` and `timelineOrder` for cross-chapter consistency checking |
| **Lean Indexing** | AI analysis mode for minor edits (Change Ratio ≤ 50%): sends only changed paragraphs. Saves up to 90% in tokens |
| **Full Indexing** | AI analysis mode for first saves or major rewrites (Change Ratio > 50%): sends the full chapter text |
| **In-World Timeline** | The story's internal chronological order, tracked via `timelineOrder` numbers. Separate from real-world chapter order — supports flashbacks, non-linear narratives |
| **Prompt Bloat** | The problem of injecting too many resolved contradiction rules into the AI System Instructions, causing token waste and AI context degradation. Prevented by filtering to active entities only |
| **BiDi** | Bidirectional text — the ability to mix RTL (Hebrew) and LTR (English) text. Handled per-paragraph via TipTap's ProseMirror node attributes |
| **Disambiguation** | When the same name refers to multiple entities, the writer chooses which one. The choice is saved to `world.disambiguationPriority` |

### AI Prompt Architecture

Every call to Gemini for consistency analysis follows this structure:

```
System Instructions:
  1. World context (genre, plot summary)
  2. Known Narrative Intent & Context Rules
     (filtered resolved_contradictions for active entities only — max 30)

User Message:
  Full Indexing:  complete chapter plain text
  Lean Indexing:  existing sceneSummaryPoints + changedParagraphs[]
```

The AI returns a structured JSON response containing `updatedSummaryPoints`, `contradictions[]`, and `mentionedEntities[]`.

---

## Important Constraints

### Firestore

- **1MB document limit** — Chapter HTML is never stored in Firestore. It lives in Firebase Storage. Firestore only holds metadata and a `contentStoragePath` pointer
- **`in` query limit of 30 values** — When filtering `resolved_contradictions` by `activeEntityIds`, if the list exceeds 30 entries, split into batched queries and merge results
- **No full-text search** — Firestore does not support native full-text search. Global chapter search is deferred to a future version (V2). Current search is client-side within an open chapter only

### AI / Gemini

- **Change Ratio must be computed on plain text** — Running diff on raw HTML causes false positives because TipTap formatting changes (bold, italic, entity spans, `dir` attributes) create large HTML diffs with zero narrative change
- **Two-Phase Full Indexing is required** — On first save or major rewrites, `sceneSummaryPoints` is empty or stale. Skipping Phase 1 (entity extraction) means zero context rules are injected and all previously resolved warnings re-appear
- **Contradictions must never be stored in HTML** — Injecting `<span class="contradiction">` into the stored HTML pollutes the source file and causes TipTap editing bugs. Contradictions are stored in `chapter.contradictions[]` in Firestore and rendered as Decorations only

### Rate Limiting

- **Current hard limits per user:** 5 calls/minute, 50 calls/day
- **Client cooldown:** `Ctrl+S` disabled for 10 seconds after each successful save
- **No billing model in V1** — Cost is absorbed by the product. Tiered limits (`free` / `pro`) are architecturally ready but not yet enforced

### Offline

- **`Capacitor.Network.addListener` does not run when the app is closed** — The offline-to-online notification flow for closed apps relies entirely on the `onChapterSynced` Firestore `onWrite` Cloud Function and server-side FCM. Client-side listeners handle only the app-open case

### Security

- All Firestore Security Rules must enforce `userId == request.auth.uid`
- All Cloud Functions must validate that the requesting user owns the `worldId` they are operating on
- No Firebase service account keys or API credentials in source control

---

## External Dependencies

### Firebase (Google Cloud)

| Service | Usage |
|---------|-------|
| Cloud Firestore | All metadata: worlds, chapters (metadata), entities, scratchpad, resolved_contradictions |
| Firebase Storage | Chapter HTML files at path `worlds/{worldId}/chapters/{chapterId}.html` |
| Cloud Functions v2 | `analyzeChapter` (HTTP Callable), `analyzeEntityConsistency` (HTTP Callable), `onChapterSynced` (Firestore Trigger) |
| Firebase Auth | User authentication and identity |
| Firebase Cloud Messaging | Server-initiated push notifications for offline sync completion (app-closed case only) |
| Firestore Offline Persistence | Client-side caching for offline write support on both web and mobile |

### Google Gen AI (Gemini)

| Detail | Value |
|--------|-------|
| SDK | `@google/generative-ai` |
| Models | `gemini-1.5-pro` (deep analysis), `gemini-1.5-flash` (Phase 1 extraction) |
| Call pattern | Two-phase on Full Indexing; single-phase on Lean Indexing |
| Output format | Structured JSON — parsed and validated before use |
| Rate limiting | Server-side per-user limits protect against cost overruns |

### TipTap / ProseMirror

| Feature | Implementation |
|---------|---------------|
| Entity mentions | Custom Inline Mark with `data-entity-id` and `data-mention-id` attributes |
| Contradiction highlights | TipTap Decorations (`border-bottom: 2px dashed #ff4d4d`) — never written to stored HTML |
| BiDi direction | Custom ProseMirror extension sets `dir` attribute per paragraph node on `OnUpdate` |
| Paragraph fingerprinting | Plain text hash per paragraph used to locate paragraphs for Decoration rendering |

---

## Database Schema Reference

> **Key principle:** Firestore holds metadata only. Chapter HTML lives in Firebase Storage. Contradiction data is Firestore metadata rendered as Decorations — never injected into HTML.

### `worlds`
```typescript
interface World {
  id: string;
  userId: string;
  title: string;
  genre: 'fantasy' | 'sci-fi' | 'dystopia' | 'thriller' | 'historical' | 'other';
  plotSummary: string;
  disambiguationPriority: { [keyword: string]: string };
  createdAt: string;
  updatedAt: string;
}
```

### `chapters`
```typescript
interface Chapter {
  id: string;
  worldId: string;
  chapterNumber: number;
  title: string;
  contentStoragePath: string;   // 'worlds/{worldId}/chapters/{id}.html'
  contentWordCount: number;
  sceneSummaryPoints: {
    fact: string;
    entityIds: string[];
    timelineOrder: number;
  }[];
  contradictions: {
    id: string;
    paragraphFingerprint: string;
    errorMessage: string;
    contradictionFingerprint: string;
  }[];
  inUniverseTimestamp: {
    timelineOrder: number;
    displayLabel: string;
  };
  syncStatus: 'synced' | 'pending_analysis';
  pendingAnalysisSince?: string;
  lastIndexedLength: number;
  updatedAt: string;
}
```

### `entities`
```typescript
interface LoreEntity {
  id: string;
  worldId: string;
  type: 'character' | 'location' | 'item' | 'faction';
  name: string;
  aliases: string[];
  status: 'alive' | 'dead' | 'destroyed' | 'unknown';
  alterEgoLinks: {
    linkedEntityId: string;
    isRevealed: boolean;
    revealedAtChapterId?: string;
  }[];
  attributes: {
    physicalDescription?: string;
    personalityTraits?: string;
    [key: string]: any;
  };
  relationships: {
    targetEntityId: string;
    relationType: 'family' | 'ally' | 'enemy' | 'alter_ego';
    isSecret: boolean;
  }[];
  updatedAt: string;
}
```

### `scratchpad`
```typescript
interface ScratchpadNote {
  id: string;
  worldId: string;
  userId: string;
  text: string;
  linkedEntityIds: string[];
  createdAt: string;
}
```

### `resolved_contradictions`
```typescript
interface ResolvedContradiction {
  id: string;
  worldId: string;
  chapterId: string;
  entityId: string;
  contradictionFingerprint: string;
  userExplanation: string;
  resolvedAt: string;
}
```

### `mentions` — ❌ Removed
Entity mention data is embedded directly in chapter HTML as TipTap Inline Marks (`data-entity-id` spans). No Firestore collection exists for mentions.

---

## Cloud Functions Reference

| Function | Type | Trigger | Description |
|----------|------|---------|-------------|
| `analyzeChapter(payload)` | HTTP Callable | `Ctrl+S` | Accepts `{ chapterId, changeRatio, changedParagraphs? }`. Runs Full or Lean AI analysis. Returns `{ updatedSummaryPoints, contradictions[], mentionedEntities[] }`. Client applies all changes. |
| `analyzeEntityConsistency(entityId)` | HTTP Callable | Save on entity card | Checks updated entity for consistency against relevant world chapters. |
| `onChapterSynced` | Firestore `onWrite` Trigger | Firestore SDK syncs a `pending_analysis` doc | Sends FCM push notification from server when app is closed and offline chapters sync. |

---

## Offline & Notification Flow

| App State | Network Restores | Mechanism |
|-----------|-----------------|-----------|
| Open (foreground) | `Network.addListener` fires | In-App Toast: "X chapters ready for analysis" with Run Now / Later |
| Closed / Background | Firestore SDK silently syncs | `onChapterSynced` Trigger → server sends FCM Push to device |

---

## Complete Architecture Changes Log

All 16 fixes applied across three review rounds (v1, v2, v3).

| # | Ver | Issue | Resolution |
|---|-----|-------|------------|
| 1 | v1 | Firestore 1MB limit on chapter content | Content moved to Firebase Storage; `contentStoragePath` pointer in Firestore |
| 2 | v1 | `TextMention` indices go stale after every edit | `mentions` collection removed; entity spans embedded in HTML as TipTap Marks |
| 3 | v1 | Cloud Function triggers undefined | Two HTTP Callables: `analyzeChapter` and `analyzeEntityConsistency` |
| 4 | v1 | The Reveal merge policy undefined | `alterEgoLinks[]` array; AI reports inconsistencies; writer resolves each |
| 5 | v1 | No rate limiting on AI calls | Server-side per-user limits + 10s client cooldown; tiered-billing ready |
| 6 | v1 | `sceneSummaryPoints` was a flat `string[]` | Enriched with `entityIds[]` and `timelineOrder` per fact |
| 7 | v2 | Offline sync paradox — HTTP Callable can't auto-trigger on SDK sync | App-open: In-App Toast. App-closed: Firestore `onWrite` Trigger + FCM |
| 8 | v2 | `surroundingContext` lookup fragile and slow | `mentions` removed; entities in HTML spans; TipTap renders natively |
| 9 | v2 | Prompt Bloat from all resolved contradictions | Filter `resolved_contradictions` by `activeEntityIds` before injecting |
| 10 | v2 | Change Ratio on raw HTML caused false positives | Ratio computed on plain text only after stripping HTML tags |
| 11 | v2 | Server cannot identify changed paragraphs for Lean Indexing | Client computes diff; sends `changedParagraphs[]` in HTTP payload |
| 12 | v3 | Lean Indexing: server can't mark contradictions without HTML | Server returns contradiction list; client applies Decorations; HTML stays clean |
| 13 | v3 | Full Indexing with empty `sceneSummaryPoints` injects zero context | Two-Phase Gemini: Phase 1 extracts entities; Phase 2 runs deep analysis |
| 14 | v3 | No schema field for active contradiction data | `contradictions[]` added to `Chapter`; Decorations only — never in HTML |
| 15 | v3 | Push Notification to self when app open — disruptive UX | App-open uses In-App Toast; FCM reserved for server when app is closed |
| 16 | v3 | Hover tooltip claimed "no DB lookup" — technically impossible | Local `entityCache` Map loaded on world open; zero latency, zero cost |

---

*LoreGuard v3.0 — End of Project Context*
