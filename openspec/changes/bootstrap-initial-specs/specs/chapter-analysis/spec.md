## ADDED Requirements

### Requirement: Chapter Analysis Trigger
The system SHALL initiate chapter analysis only when the user explicitly saves via `Ctrl+S`. No auto-save or background trigger SHALL initiate AI analysis.

#### Scenario: User saves chapter with Ctrl+S
- **WHEN** the user presses `Ctrl+S` in the chapter editor
- **THEN** the client computes the Change Ratio and calls the `analyzeChapter` Cloud Function

#### Scenario: Auto-save does not trigger analysis
- **WHEN** the editor auto-saves content (if implemented)
- **THEN** no AI analysis is triggered

---

### Requirement: Change Ratio Computation
The system SHALL compute the Change Ratio by comparing the plain text of the previous chapter content against the new chapter content. The comparison MUST be performed on plain text extracted by stripping all HTML tags — never on raw HTML.

#### Scenario: Change ratio computed on plain text
- **WHEN** the user saves a chapter that was previously indexed
- **THEN** the client extracts plain text from both old and new HTML, computes the ratio of changed characters, and determines whether Full or Lean Indexing is needed

#### Scenario: HTML-only changes produce zero ratio
- **WHEN** the user adds formatting (bold, italic) without changing any words
- **THEN** the Change Ratio is 0% because the plain text is identical

---

### Requirement: Full Indexing Pipeline
The system SHALL use Full Indexing (two-phase) when the Change Ratio exceeds 50% or when the chapter has never been indexed (first save). Phase 1 SHALL use Gemini Flash to extract entity names from the text. Phase 2 SHALL use Gemini Pro for deep consistency analysis with correctly scoped context rules.

#### Scenario: First save triggers full indexing
- **WHEN** a chapter is saved for the first time (no existing `sceneSummaryPoints`)
- **THEN** the system runs the two-phase Full Indexing pipeline

#### Scenario: Major rewrite triggers full indexing
- **WHEN** a chapter is saved with a Change Ratio greater than 50%
- **THEN** the system runs the two-phase Full Indexing pipeline

#### Scenario: Phase 1 extracts entities before Phase 2
- **WHEN** Full Indexing is triggered
- **THEN** Phase 1 (Gemini Flash) extracts entity names first, and Phase 2 (Gemini Pro) uses those names to load correctly scoped context rules for deep analysis

---

### Requirement: Lean Indexing Pipeline
The system SHALL use Lean Indexing when the Change Ratio is 50% or less. The client MUST compute the `changedParagraphs[]` diff and send only the changed paragraph plain text in the HTTP payload. The server MUST NOT download the full chapter from Storage during Lean Indexing.

#### Scenario: Minor edit triggers lean indexing
- **WHEN** a chapter is saved with a Change Ratio of 50% or less
- **THEN** the client sends only `changedParagraphs[]` in the request payload

#### Scenario: Server uses payload directly
- **WHEN** the `analyzeChapter` function receives a Lean Indexing request with `changedParagraphs[]`
- **THEN** the server analyzes only the provided paragraphs without downloading the full chapter HTML from Storage

---

### Requirement: Client Paragraph Diff
The system SHALL compute the paragraph-level diff on the client side. The client MUST identify which paragraphs changed between the old and new chapter content and send their plain text as `changedParagraphs[]`.

#### Scenario: Client identifies changed paragraphs
- **WHEN** the user saves a chapter eligible for Lean Indexing
- **THEN** the client compares paragraphs between old and new content and includes only changed paragraphs in the request

---

### Requirement: AI Structured Response
The `analyzeChapter` Cloud Function SHALL return a structured JSON response containing `updatedSummaryPoints`, `contradictions[]`, and `mentionedEntities[]`. The client SHALL apply all visual changes based on this response.

#### Scenario: Server returns structured data
- **WHEN** the AI analysis completes successfully
- **THEN** the Cloud Function returns `{ updatedSummaryPoints, contradictions[], mentionedEntities[] }`

#### Scenario: Client applies visual changes
- **WHEN** the client receives the analysis response
- **THEN** the client injects entity mention spans via TipTap API, updates `sceneSummaryPoints` in Firestore, and renders contradiction Decorations

---

### Requirement: Server Never Modifies HTML
The server SHALL never directly modify chapter HTML content. All visual changes (entity mention spans, contradiction highlights) MUST be applied by the client using the TipTap API based on structured data returned by the server.

#### Scenario: Entity spans applied by client
- **WHEN** the server returns `mentionedEntities[]`
- **THEN** the client injects `<span data-entity-id="..." data-mention-id="...">` marks via TipTap — the server does not touch the HTML

---

### Requirement: Scene Summary Points
The system SHALL maintain `sceneSummaryPoints` per chapter, where each fact includes `entityIds[]` and `timelineOrder`. These MUST be updated after every successful analysis.

#### Scenario: Summary points updated after analysis
- **WHEN** the `analyzeChapter` function returns `updatedSummaryPoints`
- **THEN** the client writes the updated points to the chapter's `sceneSummaryPoints` field in Firestore
