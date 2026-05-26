## ADDED Requirements

### Requirement: Entity Card Save Trigger
The system SHALL trigger entity consistency analysis only when the user explicitly saves an entity card via the save button. No other action SHALL initiate entity consistency checking.

#### Scenario: Save button triggers analysis
- **WHEN** the user clicks the save button on an entity card
- **THEN** the `analyzeEntityConsistency` Cloud Function is called with the entity's ID

---

### Requirement: Entity Consistency Check
The `analyzeEntityConsistency` Cloud Function SHALL check an updated entity for consistency against all relevant chapters in the same world. It SHALL return any detected inconsistencies between the entity card data and existing chapter content.

#### Scenario: Consistency check against world chapters
- **WHEN** the `analyzeEntityConsistency` function is called with an `entityId`
- **THEN** the function loads the entity and relevant chapter data, runs AI analysis, and returns any detected inconsistencies

#### Scenario: Analysis scoped to world
- **WHEN** entity consistency is checked
- **THEN** only chapters belonging to the same `worldId` as the entity are included in the analysis
