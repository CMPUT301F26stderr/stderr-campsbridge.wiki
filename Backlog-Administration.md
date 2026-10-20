Prepared by [Guy1000](https://github.com/Guy1000) for [issue #19](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/19). Accepted for the Part 2 product backlog.

[Original attached submission](https://github.com/user-attachments/files/33705030/administration-backlog.md)

## Submitted proposal

**Issue:** [#19   Backlog: Administration](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/19)
**Status:** Planning proposal for review; these estimates do not claim the UI stories are implemented.

## Scope and estimation basis

This backlog covers the nine active administration user stories listed in issue #19. It includes browsing and moderating campsites, profiles, images, and campsite owners, as well as reviewing notification and owner-to-entrant message logs.

Estimates represent the effort to complete and verify each story from the current codebase, including user interface, application logic, persistence, integration, and testing. The current code ownership documentation indicates that domain contracts, Firestore and Storage repository implementations, document codecs, and dependency wiring are implemented, while feature screens, controllers, navigation destinations, and platform integrations remain placeholders. The estimates therefore include the remaining user-facing workflows and their integration rather than rebuilding existing persistence infrastructure.

The proposed Halfway group delivers the core administrative browsing and log-review workflows, demonstrating server-connected reads. Destructive moderation operations are proposed for Final because they require confirmation flows, authorization, and coordination with other features that own campsite listings, accounts, reservations, and image storage.

This release plan is a proposal for the combined team release. The team lead should confirm that the complete Halfway scope represents approximately half of the project requirements and demonstrates server connectivity.

## Story summary

| ID | Story points | Risk | Proposed release | Estimate rationale |
|---|---:|---|---|---|
| US 03.01.01 | 5 | High | Final | Requires removal confirmation, campsite/availability coordination, authorization, and consistent handling of dependent data. |
| US 03.02.01 | 5 | High | Final | Requires account-removal confirmation, recovery/unavailable states, and coordination with owned listings and active activity. |
| US 03.03.01 | 3 | Medium | Final | Requires image inspection, confirmation, Storage cleanup, and verification that the parent profile or campsite remains intact. |
| US 03.04.01 | 2 | Low | Halfway | Uses the provisional issue estimate; campsite browsing and inspection are primarily read-only UI/controller integration. |
| US 03.05.01 | 3 | Medium | Halfway | Requires profile browsing, role filtering, profile inspection, and correct handling of removed or unavailable accounts. |
| US 03.06.01 | 3 | Medium | Halfway | Requires image browsing, inspection, parent-record context, and coordination with image data and Storage references. |
| US 03.07.01 | 5 | High | Final | Requires policy-related owner removal and coordination with Accounts, Campsite listings, and active reservation/lottery activity. |
| US 03.08.01 | 3 | Medium | Halfway | Requires a server-connected notification log, event details, and potentially audience inspection. |
| US 03.12.01 | 5 | High | Final | Requires locating owner-to-entrant messages, verifying reservation context, and presenting read-only conversation history. |
| **Mandatory total** | **34** | | | |

Story points are relative effort estimates, not time estimates. Risk describes uncertainty and consequences that could affect delivery, not the severity of a user's behavior.

## Backlog items

### US 03.01.01

> As an admin, I want to remove registered campsites.

- **Story points:** 5
- **Risk:** High
- **Proposed release:** Final
- **Acceptance criteria:**
  - An administrator can browse registered campsites and open the relevant campsite inspection view.
  - The inspection view identifies the selected campsite and provides a removal action to an authorized administrator.
  - Selecting removal displays a confirmation prompt identifying the campsite and explaining the consequences of removal.
  - Cancelling the prompt leaves the campsite and its associated data unchanged.
  - Confirming removal invokes the authoritative moderation operation, and the app reports success only after the operation succeeds.
  - A successfully removed campsite no longer appears in ordinary campsite browsing or discovery.
  - If removal fails, the app displays an understandable error and does not falsely report success.
  - The app handles a campsite that has already been removed or is no longer available without attempting to remove an unrelated record.
  - Removal consequences for active lotteries, reservations, availability, and associated images follow agreed cross-feature rules.
- **Dependencies:** Moderation owns campsite removal and coordinates persistence cleanup. Campsite listings and availability own listing and availability state. Lottery and Reservation management own their respective active records. Images owns image publication and Storage cleanup.
- **Estimate rationale:** The confirmation UI is only one part of this story. The estimate includes coordination with dependent features and verification of consistent behavior when a campsite has active or historical activity.

### US 03.02.01

> As an admin, I want to remove profiles.

- **Story points:** 5
- **Risk:** High
- **Proposed release:** Final
- **Acceptance criteria:**
  - An administrator can browse profiles and open the selected profile's inspection view.
  - The inspection view provides enough identifying information and relevant account context to select the correct profile.
  - The removal action displays a confirmation prompt identifying the selected profile and explaining the consequences of removal.
  - Cancelling the prompt leaves the profile unchanged.
  - Confirming removal invokes the authoritative moderation operation and displays success only after it completes.
  - A removed profile is no longer presented as an active profile in ordinary profile browsing.
  - If the profile has owned campsites, active lotteries, reservations, messages, or uploaded images, the app follows the agreed removal and retention rules.
  - If removal fails, the app displays an error and preserves the last confirmed state.
  - If a profile has already been removed, the app displays an appropriate unavailable-profile state and provides a way to return to moderation browsing.
- **Dependencies:** Moderation owns profile removal and coordinates cleanup. Accounts and profiles own account identity and role state. Campsite listings, Lottery, Reservation management, Images, Notifications, and Messaging may own dependent records or historical data.
- **Estimate rationale:** Profile removal has a wider impact than hiding an account from a list. The estimate includes confirmation, error handling, coordination of dependent records, and verification that historical information is handled consistently.

### US 03.03.01

> As an admin, I want to remove images.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Final
- **Acceptance criteria:**
  - An administrator can open an uploaded image from the administration image-browsing workflow.
  - The inspection view identifies the image and, where available, its parent profile or campsite.
  - Selecting removal displays a confirmation prompt identifying the selected image.
  - Cancelling the prompt leaves the image and its references unchanged.
  - Confirming removal invokes the authoritative image/moderation operation and reports success only after the removal operation succeeds.
  - Removing an image does not remove its parent profile or campsite.
  - If image removal involves both a database reference and a Storage object, partial failure is handled according to the existing retryable cleanup contract.
  - If the image has already been removed or is unavailable, the app displays an appropriate state and does not affect another image.
  - A failed removal produces clear feedback and does not falsely report that the image has been removed.
- **Dependencies:** Moderation owns the administrator action. Images owns Storage transfers, attachment publication, and retryable blob cleanup. US 03.06.01 owns browsing and opening uploaded images.
- **Estimate rationale:** The estimate assumes existing image persistence and cleanup operations can be reused. Additional effort is needed to integrate confirmation, inspection, and consistent feedback with the administrative UI.

### US 03.04.01

> As an admin, I want to browse campsites.

- **Story points:** 2
- **Risk:** Low
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - The administrator can browse registered campsites with enough summary information to identify each listing.
  - Selecting a campsite opens the corresponding inspection view.
  - An empty campsite list is represented explicitly.
  - A loading or retrieval failure is distinguished from an empty list.
- **Dependencies:** Moderation owns the administrative browsing workflow and inspection route. Campsite listings own campsite records and the corresponding read operation.
- **Estimate rationale:** This is the provisional example supplied in issue #19. The two-point estimate is retained pending review against the current codebase and designs. It assumes the existing campsite repository contract can supply the data and that no new persistence model is required.

### US 03.05.01

> As an admin, I want to browse profiles.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - An administrator can browse registered profiles with sufficient information to identify each profile.
  - The administrator can search profiles or filter them by role, consistent with the administration design.
  - Selecting a profile opens an inspection view showing relevant profile information, roles, image, and owned campsites when available.
  - A profile that has been removed or is unavailable is represented clearly, and the administrator can return to profile browsing.
  - An empty result set is distinguishable from a loading or retrieval failure.
  - A retrieval failure produces clear feedback and allows a retry.
  - The browsing workflow does not expose administrative removal controls to unauthorized users.
- **Dependencies:** Moderation owns profile browsing and inspection. Accounts and profiles own account information and role data. Campsite listings provide owned campsite information. US 03.02.01 and US 03.07.01 consume the profile inspection workflow for removal.
- **Estimate rationale:** The estimate includes role filtering and the profile-inspection integration shown in the administration design, rather than a simple unfiltered list.

### US 03.06.01

> As an admin, I want to browse uploaded images so I can remove them if necessary.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - An administrator can browse uploaded images available for moderation.
  - Each result displays a usable image preview or placeholder and enough information to distinguish the image.
  - The administrator can open an image for inspection.
  - The inspection view identifies the parent profile or campsite when that association is available.
  - Selecting an image for inspection does not remove it.
  - The inspection workflow provides access to the removal action described in US 03.03.01.
  - An empty image collection is represented explicitly.
  - Loading and retrieval failures are distinguished from an empty collection and provide appropriate feedback.
  - Missing or inaccessible Storage objects do not crash the browsing screen or prevent the administrator from returning to the image list.
- **Dependencies:** Moderation owns administrative browsing and inspection. Images owns image metadata, Storage access, and attachment state. US 03.03.01 owns removal and confirmation.
- **Estimate rationale:** This story includes image previews, parent-record context, and handling missing Storage objects. The estimate assumes existing image contracts and Storage operations can be reused.

### US 03.07.01

> As an admin, I want to remove campsite owners that violate app policy.

- **Story points:** 5
- **Risk:** High
- **Proposed release:** Final
- **Acceptance criteria:**
  - An administrator can locate a campsite owner through profile browsing and inspect the associated account and owned campsites.
  - The inspection view provides a removal action for an authorized administrator.
  - Selecting removal displays a confirmation prompt identifying the owner and explaining the consequences for their account and owned listings.
  - Cancelling the prompt leaves the owner account and associated records unchanged.
  - Confirming removal invokes the authoritative moderation operation and reports success only after the operation succeeds.
  - The removed owner can no longer use the removed account's owner privileges.
  - Owned campsites, active lotteries, reservations, messages, and historical records are handled according to agreed cross-feature removal rules.
  - If removal fails, the app displays an understandable error and does not falsely report success.
  - If the owner account is already removed or unavailable, the app displays an appropriate state and provides a way to return to browsing.
- **Dependencies:** Moderation owns account removal and coordinates persistence cleanup. Accounts and profiles own account and role state. Campsite listings and availability, Lottery, Reservation management, Images, and Messaging own their respective dependent data and lifecycle rules.
- **Estimate rationale:** This is a policy-related removal workflow with consequences across multiple features. It is estimated separately from ordinary profile removal because the owner role and owned resources require explicit handling.

### US 03.08.01

> As an admin, I want to review logs of all notifications.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - An administrator can open a notification log and browse persisted notification events available to the system.
  - Each log entry displays enough information to distinguish the event, including its type, relevant timestamp, and available recipient or audience information.
  - Selecting an event opens a read-only detail view with the available event information.
  - Where applicable, the administrator can inspect the intended audience or recipients of the notification.
  - The log distinguishes an empty event collection from a loading or retrieval failure.
  - A retrieval failure produces clear feedback and allows a retry.
  - Reviewing a log does not modify notification records, resend notifications, or change recipient preferences.
  - The interface handles incomplete or unavailable event details without crashing.
- **Dependencies:** Notifications owns persisted notification events, inbox receipts, and delivery coordination. Platform integration owns OS/push delivery. Moderation owns the read-only administrative log UI and navigation.
- **Estimate rationale:** The estimate assumes the existing notification data contracts provide the events to inspect. It includes a browsable log, event details, and read-only verification, but not building a new notification delivery system.

### US 03.12.01

> As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite.

- **Story points:** 5
- **Risk:** High
- **Proposed release:** Final
- **Acceptance criteria:**
  - An administrator can browse message logs for communications from campsite owners to entrants associated with a reservation.
  - Each log entry provides enough context to identify the sender, recipient, relevant campsite or reservation, and available timestamp.
  - Selecting a log entry opens a read-only conversation view displaying the available message history in the correct order.
  - The log includes only messages within the agreed scope of owner-to-entrant communications associated with reservations.
  - The administrator can distinguish an empty conversation from a loading or retrieval failure.
  - A retrieval failure produces clear feedback and allows a retry.
  - Viewing a conversation does not send messages, alter the conversation, or change reservation state.
  - If a related profile, campsite, or reservation has been removed or is unavailable, the log handles the missing context without exposing an unrelated record.
  - The interface follows the project's access-control rules for administrator-only log access.
- **Dependencies:** Messaging owns conversation records and message history. Reservation management provides reservation context. Accounts and profiles provide sender and recipient information. Moderation owns the read-only log interface and inspection navigation.
- **Estimate rationale:** The story requires joining or resolving message, participant, campsite, and reservation context while preserving read-only behavior. The estimate includes integration and verification across those contracts.

## Optional WOW scope

Issue #19 does not assign any optional WOW feature to the Administration backlog. No WOW feature is estimated or included in the mandatory story total.

Any future moderation-related enhancement beyond the active user stories should be proposed separately, approved where required, and kept distinct from mandatory Halfway acceptance criteria.

## Assumptions and decisions for team agreement

1. **Administrator authorization:** All administrative screens and operations must follow the project's role and access-control rules. Hiding a button alone is not sufficient authorization for destructive operations.
2. **Campsite removal:** Agree how active lotteries, availability, existing reservations, and historical records are handled before removing a campsite.
3. **Profile removal:** Agree whether dependent records are deleted, anonymized, retained, or made inaccessible. Preserve historical reservation and communication information where required by the project rules.
4. **Owner removal:** Agree how removal affects owned campsites and any active owner-managed activity. Owner removal is not assumed to be identical to ordinary profile removal.
5. **Image removal:** Keep parent profiles and campsites intact. Coordinate Storage deletion and database-reference cleanup through the Images feature's existing retryable operations.
6. **Already-removed resources:** All moderation flows should handle missing or previously removed records safely and avoid acting on a different record.
7. **Notification logs:** Confirm which persisted notification events are considered part of the administrative log and which recipient/audience details are available.
8. **Message logs:** Confirm the exact definition of a message associated with a reservation and which message history is retained for administrative review.
9. **Privacy and read-only behavior:** Notification and message logs should expose only the information authorized for administration and should not mutate events or conversations when viewed.
10. **Halfway scope:** The proposed Halfway stories are campsite browsing, profile browsing, image browsing, and notification logs. Confirm this scope with the team lead and coordinate it with the combined project release.
11. **Estimation baseline:** The estimates assume existing domain and persistence contracts can be reused. Revisit them if code review shows that required repository operations, security rules, queries, or cleanup coordination are missing.
12. **Scope boundary:** Moderation owns administrator actions and coordinates cleanup, while the feature that owns a record remains responsible for its domain rules and persistence contracts.

## Evidence reviewed

- [Issue #19   Backlog: Administration](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/19)   original active story IDs, wording, provisional US 03.04.01 example, coordination requirements, and submission checklist.
- [Backlog Lottery Participation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Lottery-Participation)   reference format for scope, estimation rationale, story summary, acceptance criteria, dependencies, assumptions, and review amendments.
- [Project requirements and clarifications](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md)   original administrator stories and project role definitions.
- [Administration UI designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/07-Administration)   campsite/profile/image browsing, inspection, confirmation dialogs, removed-profile recovery, and notification/message logs.
- [Code ownership and boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)   domain/data/UI/navigation/platform responsibilities and current implementation baseline.
- [Project Part 2](https://ualberta-cmput301.github.io/projects/project_part2.html)   backlog deliverable expectations.
- [Project Part 3: Halfway checkpoint](https://ualberta-cmput301.github.io/projects/project_part3.html)   proposed halfway scope and server-connectivity expectations.

---

**Review requested:** @by-justin, please review the estimates, risk ratings, acceptance criteria, and proposed release groupings. In particular, please confirm the removal consequences across Campsite listings, Accounts, Reservations, Lottery, Images, Notifications, and Messaging, along with the intended contents of the notification and message logs.

These are planning estimates; they do not report the administration UI stories as completed.

## Review amendments

Accepted by @by-justin for issue #19. The submitted user stories, acceptance criteria, numeric estimates, and proposed releases above are retained.

### Estimation basis

Use the complete story scope when comparing estimates across backlog groups: UI, application logic, persistence, integration, and verification. Existing implementation is useful context and does not exclude those responsibilities from the story. The submitted numeric estimates are accepted as recorded.

### Release coordination

Halfway/Final selections remain proposals for the combined team release. Coordinate dependencies with the related backlog groups before finalizing that plan. Acceptance of this document completes backlog preparation; it does not mark the application features implemented.
