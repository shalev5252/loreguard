## ADDED Requirements

### Requirement: Firestore Offline Persistence
The system SHALL use Firestore Offline Persistence for client-side caching on both web and mobile platforms. Chapters edited while offline MUST be cached locally and synced when the network is restored.

#### Scenario: Offline chapter editing
- **WHEN** the user edits a chapter while offline
- **THEN** the changes are cached locally by Firestore SDK and synced automatically when the network is restored

---

### Requirement: App-Open Network Restore Notification
When the app is in the foreground and network connectivity is restored, the system SHALL display an In-App Toast notification informing the user that offline chapters are ready for analysis. The toast MUST offer "Run Now" and "Later" options.

#### Scenario: Network restored while app is open
- **WHEN** the network is restored and the app is in the foreground
- **THEN** `Capacitor.Network.addListener` fires and an In-App Toast is displayed: "X chapters ready for analysis" with Run Now / Later buttons

---

### Requirement: App-Closed Sync Notification
When the app is closed or in the background and offline chapters sync via the Firestore SDK, the `onChapterSynced` Firestore `onWrite` Trigger SHALL detect the sync and send an FCM push notification from the server to the user's device.

#### Scenario: Offline chapter syncs while app is closed
- **WHEN** the Firestore SDK silently syncs a chapter with `syncStatus: 'pending_analysis'` while the app is closed
- **THEN** the `onChapterSynced` Cloud Function fires and sends an FCM push notification to the user's device

---

### Requirement: Client Listener Limitation
`Capacitor.Network.addListener` does NOT run when the app is closed. The system MUST NOT rely on client-side listeners for the app-closed case. All closed-app notifications MUST use the server-side `onChapterSynced` trigger and FCM.

#### Scenario: No client listener when app is closed
- **WHEN** the app is closed and the network is restored
- **THEN** the client-side `Network.addListener` does not fire; the system relies entirely on the `onChapterSynced` Firestore trigger and server-sent FCM

---

### Requirement: Sync Status Tracking
Each chapter SHALL have a `syncStatus` field with values `'synced'` or `'pending_analysis'`. When a chapter is edited offline, the status MUST be set to `'pending_analysis'`. An optional `pendingAnalysisSince` timestamp SHALL track when the chapter entered the pending state.

#### Scenario: Status set to pending on offline edit
- **WHEN** a chapter is saved while offline
- **THEN** `syncStatus` is set to `'pending_analysis'` and `pendingAnalysisSince` is set to the current timestamp
