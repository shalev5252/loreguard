## ADDED Requirements

### Requirement: Per-Paragraph Direction Detection
The system SHALL automatically detect the text direction (RTL or LTR) for each paragraph independently. The detection MUST set a `dir` attribute on the ProseMirror paragraph node via a custom TipTap extension that runs on `OnUpdate`.

#### Scenario: Hebrew paragraph detected as RTL
- **WHEN** the user types a paragraph primarily in Hebrew
- **THEN** the paragraph node's `dir` attribute is set to `rtl`

#### Scenario: English paragraph detected as LTR
- **WHEN** the user types a paragraph primarily in English
- **THEN** the paragraph node's `dir` attribute is set to `ltr`

---

### Requirement: Mixed-Language Document Support
The system SHALL support documents containing both RTL (Hebrew) and LTR (English) paragraphs simultaneously. Each paragraph MUST be independently direction-detected without affecting other paragraphs in the same document.

#### Scenario: Mixed Hebrew and English document
- **WHEN** a document contains alternating Hebrew and English paragraphs
- **THEN** each paragraph has its own correct `dir` attribute — Hebrew paragraphs are `rtl`, English paragraphs are `ltr`
