## ADDED Requirements

### Requirement: Firebase Authentication
All users MUST authenticate via Firebase Auth before accessing any LoreGuard data or functionality. Unauthenticated requests MUST be rejected.

#### Scenario: Unauthenticated access denied
- **WHEN** an unauthenticated request is made to any Cloud Function or Firestore query
- **THEN** the request is rejected with an authentication error

---

### Requirement: Firestore Security Rules
All Firestore Security Rules MUST enforce `userId == request.auth.uid` to ensure users can only access their own data. No user SHALL be able to read or write another user's worlds, chapters, entities, or other documents.

#### Scenario: User reads own data
- **WHEN** an authenticated user queries their own world's documents
- **THEN** the query is allowed by Firestore Security Rules

#### Scenario: User cannot read other user's data
- **WHEN** an authenticated user attempts to query documents belonging to a different `userId`
- **THEN** the query is denied by Firestore Security Rules

---

### Requirement: Cloud Function Ownership Validation
All Cloud Functions MUST validate that the requesting user owns the `worldId` they are operating on. A function MUST NOT process a request where `world.userId` does not match `request.auth.uid`.

#### Scenario: Function validates world ownership
- **WHEN** an authenticated user calls `analyzeChapter` with a `chapterId`
- **THEN** the function verifies the chapter's `worldId` belongs to the requesting user before proceeding

#### Scenario: Function rejects unauthorized world access
- **WHEN** an authenticated user calls a Cloud Function with a `worldId` belonging to another user
- **THEN** the function rejects the request with an authorization error

---

### Requirement: No Credentials in Source Control
Firebase service account keys, `.env` files, and Gemini API credentials MUST never be committed to source control.

#### Scenario: Git ignores sensitive files
- **WHEN** a developer attempts to commit service account keys or `.env` files
- **THEN** `.gitignore` rules prevent these files from being tracked
