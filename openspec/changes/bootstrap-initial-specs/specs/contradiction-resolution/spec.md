## ADDED Requirements

### Requirement: Contradiction Display as Decorations
Active contradictions SHALL be rendered as TipTap Decorations (e.g., `border-bottom: 2px dashed #ff4d4d`). Contradiction markup MUST never be written to the stored HTML in Firebase Storage. The stored HTML MUST always be clean and free of contradiction markup or temporary UI state.

#### Scenario: Contradiction rendered as decoration
- **WHEN** a chapter has active contradictions in `chapter.contradictions[]`
- **THEN** the client renders each contradiction as a TipTap Decoration at the paragraph identified by `paragraphFingerprint`

#### Scenario: Stored HTML remains clean
- **WHEN** the chapter HTML is uploaded to Firebase Storage
- **THEN** the HTML contains no contradiction-related spans, classes, or attributes

---

### Requirement: Paragraph Fingerprint Matching
Contradictions SHALL be linked to paragraphs via `paragraphFingerprint` — a short hash of the paragraph's plain text content. This MUST be used instead of numeric indices, which go stale after edits.

#### Scenario: Contradiction located by fingerprint
- **WHEN** the client renders contradiction Decorations
- **THEN** it matches each contradiction's `paragraphFingerprint` against computed hashes of current paragraph plain text to locate the correct paragraph

---

### Requirement: Contradiction Fingerprint Identity
Each contradiction SHALL have a `contradictionFingerprint` — a short stable string identifying the essence of the inconsistency (e.g., `injury_bypass_hand`). This fingerprint MUST link active contradictions to their resolved counterparts.

#### Scenario: Fingerprint links active to resolved
- **WHEN** a user resolves a contradiction
- **THEN** the resolution is stored with the same `contradictionFingerprint`, linking it to the original detection

---

### Requirement: User Contradiction Resolution
The user SHALL be able to resolve a contradiction by providing a textual explanation. The resolution MUST be stored as a `ResolvedContradiction` document in Firestore with `worldId`, `chapterId`, `entityId`, `contradictionFingerprint`, and `userExplanation`.

#### Scenario: User resolves contradiction with explanation
- **WHEN** the user selects a contradiction and provides an explanation
- **THEN** a `ResolvedContradiction` document is created and the contradiction is removed from the chapter's active `contradictions[]` array

---

### Requirement: Context Rules from Resolved Contradictions
Resolved contradictions SHALL be injected as scoped context rules in the AI System Instructions for future analysis. The system MUST filter `resolved_contradictions` to include only those matching `activeEntityIds` in the current analysis — never inject all resolved contradictions.

#### Scenario: Resolved contradictions injected as context
- **WHEN** the AI analyzes a chapter
- **THEN** the system queries `resolved_contradictions` filtered by entities active in the current chapter and injects their `userExplanation` as context rules in the System Instructions

#### Scenario: Prompt bloat prevention
- **WHEN** the entity list exceeds 30 entries
- **THEN** the Firestore `in` query is split into batched queries (max 30 values per `in` clause) and results are merged

#### Scenario: Maximum context rules cap
- **WHEN** resolved contradictions are loaded for injection
- **THEN** at most 30 resolved contradiction rules are included in the System Instructions to prevent prompt bloat
