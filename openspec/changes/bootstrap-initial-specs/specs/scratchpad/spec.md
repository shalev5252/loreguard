## ADDED Requirements

### Requirement: Scratchpad Notes
The system SHALL provide a scratchpad feature where users can create quick-capture notes within a world. Each note MUST include `text` and optional `linkedEntityIds[]` to associate notes with specific entities.

#### Scenario: Creating a scratchpad note
- **WHEN** the user creates a new scratchpad note with text and optionally links entities
- **THEN** a `ScratchpadNote` document is created in Firestore with the user's `userId`, `worldId`, linked entity IDs, and a creation timestamp

#### Scenario: Notes scoped to world
- **WHEN** the user views scratchpad notes
- **THEN** only notes belonging to the current `worldId` are displayed

---

### Requirement: Entity-Linked Notes
Scratchpad notes SHALL support linking to one or more entities via `linkedEntityIds[]`. This allows users to associate quick ideas or reminders with specific characters, locations, items, or factions.

#### Scenario: Note linked to multiple entities
- **WHEN** the user creates a note and links it to two entities
- **THEN** the note's `linkedEntityIds` contains both entity IDs, and the note appears when viewing either entity's related notes
