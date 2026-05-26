## ADDED Requirements

### Requirement: Entity Types
The system SHALL support four entity types: `character`, `location`, `item`, and `faction`. Each entity MUST belong to exactly one world, identified by `worldId`.

#### Scenario: Creating entities of each type
- **WHEN** the user creates a new entity
- **THEN** they MUST select one of the four types: character, location, item, or faction

---

### Requirement: Entity Aliases
Each entity SHALL support an `aliases[]` array of alternate names (nicknames, titles, disguise names). The AI MUST use aliases for auto-detection of entity references in chapter text.

#### Scenario: Entity detected by alias
- **WHEN** a chapter contains text matching an entity's alias
- **THEN** the AI includes that entity in `mentionedEntities[]` as if the primary name was used

---

### Requirement: Alter-Ego Links
An entity SHALL support `alterEgoLinks[]` to represent secret identities or dual personas. Each link MUST include `linkedEntityId`, `isRevealed` (boolean), and an optional `revealedAtChapterId`.

#### Scenario: Creating an alter-ego link
- **WHEN** the user links entity A to entity B as alter-egos
- **THEN** both entities have reciprocal `alterEgoLinks[]` entries with `isRevealed: false`

---

### Requirement: The Reveal
When `isRevealed` is set to `true` on an alter-ego link, the AI SHALL merge the knowledge lines of both entities for consistency checking going forward.

#### Scenario: Revealing an alter-ego
- **WHEN** the user sets `isRevealed: true` on an alter-ego link and specifies the `revealedAtChapterId`
- **THEN** the AI treats both entities as the same person/thing for all chapters at or after the reveal point

#### Scenario: Pre-reveal consistency
- **WHEN** `isRevealed` is `false`
- **THEN** the AI treats the two entities as separate and does not cross-reference their knowledge

---

### Requirement: Entity Mention Marks
Entity references in chapter HTML SHALL be represented as TipTap Inline Marks with `data-entity-id` and `data-mention-id` attributes. These marks MUST be injected by the client via the TipTap API after receiving `mentionedEntities[]` from the server.

#### Scenario: Entity mention rendered in HTML
- **WHEN** the client processes a `mentionedEntities[]` response
- **THEN** matching text spans are wrapped in `<span data-entity-id="entity_..." data-mention-id="mention_...">` marks via TipTap

---

### Requirement: Entity Cache
The system SHALL maintain a local `entityCache` (Map<string, LoreEntity>) loaded once when a world is opened. Hover tooltips MUST use this cache for zero-latency, zero-cost lookups — no Firestore reads on hover.

#### Scenario: Cache loaded on world open
- **WHEN** the user opens a world
- **THEN** all entities for that world are loaded into the in-memory cache

#### Scenario: Hover tooltip from cache
- **WHEN** the user hovers over an entity mention span
- **THEN** the tooltip data is retrieved from the local `entityCache` without any database query

---

### Requirement: Entity Attributes
Each entity SHALL have an `attributes` object with optional typed fields (`physicalDescription`, `personalityTraits`) and dynamic AI-extracted fields using `[key: string]: any`. This is the only place where `any` is permitted in the TypeScript codebase.

#### Scenario: AI extracts dynamic attributes
- **WHEN** the AI identifies new attributes for an entity during analysis
- **THEN** the attributes are stored in the entity's `attributes` object under dynamically named keys

---

### Requirement: Entity Relationships
Each entity SHALL support a `relationships[]` array where each entry specifies `targetEntityId`, `relationType` (family, ally, enemy, alter_ego), and `isSecret` (boolean).

#### Scenario: Adding a relationship
- **WHEN** the user or AI identifies a relationship between two entities
- **THEN** a relationship entry is added with the appropriate type and secrecy flag

---

### Requirement: Disambiguation Priority
When the same name refers to multiple entities, the system SHALL use `world.disambiguationPriority` to determine the default entity. The writer MUST be able to override this by choosing which entity a name refers to.

#### Scenario: Ambiguous name resolved by priority
- **WHEN** a name in the text matches multiple entities
- **THEN** the system uses `disambiguationPriority[keyword]` to select the default entity

#### Scenario: Writer overrides disambiguation
- **WHEN** the writer explicitly selects a different entity for an ambiguous name
- **THEN** the selection is saved to `disambiguationPriority` for future use
