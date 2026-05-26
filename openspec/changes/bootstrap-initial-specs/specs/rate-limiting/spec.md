## ADDED Requirements

### Requirement: Server-Side Per-User Rate Limits
The system SHALL enforce server-side per-user rate limits on AI analysis calls. The hard limits MUST be: 5 calls per minute and 50 calls per day per user.

#### Scenario: User exceeds per-minute limit
- **WHEN** a user makes more than 5 AI analysis calls within one minute
- **THEN** the Cloud Function rejects the request with a rate limit error

#### Scenario: User exceeds daily limit
- **WHEN** a user makes more than 50 AI analysis calls in a single day
- **THEN** the Cloud Function rejects the request with a daily limit error

---

### Requirement: Client-Side Save Cooldown
The client SHALL disable the `Ctrl+S` save trigger for 10 seconds after each successful save to prevent rapid consecutive AI analysis requests.

#### Scenario: Cooldown after save
- **WHEN** the user successfully saves a chapter (triggering AI analysis)
- **THEN** `Ctrl+S` is disabled for 10 seconds before the next save is allowed

---

### Requirement: Tiered Billing Readiness
The rate limiting architecture SHALL be designed to support tiered limits (`free` / `pro`) in the future. The tier enforcement MUST NOT be active in V1 — all users receive the same hard limits.

#### Scenario: Tiered limits not enforced in V1
- **WHEN** the system is running in V1
- **THEN** all users have the same rate limits (5/minute, 50/day) regardless of any future tier designation
