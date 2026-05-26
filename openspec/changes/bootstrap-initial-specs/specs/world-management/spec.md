## ADDED Requirements

### Requirement: World CRUD
The system SHALL allow users to create, read, update, and delete worlds. Each world MUST include `title`, `genre` (one of: fantasy, sci-fi, dystopia, thriller, historical, other), and `plotSummary`.

#### Scenario: Creating a new world
- **WHEN** the user creates a new world with a title, genre, and plot summary
- **THEN** a `World` document is created in Firestore with the user's `userId`, timestamps, and empty `disambiguationPriority`

#### Scenario: Updating world metadata
- **WHEN** the user edits a world's title, genre, or plot summary
- **THEN** the `World` document is updated and `updatedAt` is refreshed

---

### Requirement: World-Scoped Data Isolation
All Firestore queries MUST be scoped by `worldId` at all times — no exceptions. Entities, chapters, scratchpad notes, and resolved contradictions belonging to one world MUST never be accessible from another world's context.

#### Scenario: Queries always filtered by worldId
- **WHEN** any Firestore query is executed for chapters, entities, or other world data
- **THEN** the query includes a `worldId` filter matching the currently active world

#### Scenario: Cross-world data inaccessible
- **WHEN** a user has multiple worlds
- **THEN** opening World A shows only World A's data; World B's entities, chapters, and notes are not visible or queryable

---

### Requirement: Chapter Storage Architecture
Chapter HTML content SHALL be stored in Firebase Storage at the path `worlds/{worldId}/chapters/{chapterId}.html`. Firestore SHALL only hold chapter metadata including a `contentStoragePath` pointer. Chapter content MUST never be stored in Firestore documents due to the 1MB document size limit.

#### Scenario: Chapter content in Storage
- **WHEN** a chapter is saved
- **THEN** the HTML content is uploaded to Firebase Storage at the designated path, and the Firestore chapter document contains only metadata with `contentStoragePath`

---

### Requirement: In-Universe Timeline
Each chapter SHALL have an `inUniverseTimestamp` with `timelineOrder` (numeric) and `displayLabel` (string). This supports non-linear narratives including flashbacks by separating story-internal chronological order from real-world chapter order.

#### Scenario: Non-linear chapter ordering
- **WHEN** a chapter is a flashback occurring earlier in the story timeline
- **THEN** its `timelineOrder` reflects the story-internal position, which may differ from `chapterNumber`
