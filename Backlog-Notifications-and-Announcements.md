Prepared by [by-justin](https://github.com/by-justin) for [issue #21](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/21). Accepted for the Part 2 product backlog.

[Original issue submission](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/21#issuecomment-6291303777)

## Scope and estimation conventions

This is a Part 2 product-backlog submission. Points estimate the complete story scope, including UI, application logic, persistence, integration, and verification. They are relative effort estimates, not days or a report of implementation progress. Risk describes uncertainty and integration exposure. Shared infrastructure is estimated once and reused by dependent stories.

Halfway and Final identify proposed application releases. Acceptance of this document completes backlog preparation; it does not mark application features implemented. Release dependencies must be reconciled with the other backlog groups.

## Proposed behavior and release scope

Use one durable in-app Inbox, shared event content, and per-recipient read receipts. Lottery results are published to entrants only after draw completion. OS alerts are a separate presentation/delivery path controlled by the application preference and system permission.

Halfway proposes win/loss notifications, the shared Inbox and alert path, and the opt-out control. Final adds owner announcements and sent history. Closed-app remote FCM delivery is not required by this initial proposal; if selected, plan it separately with the platform integration. Do not equate persisted events or receipts with verified push delivery.

US 01.03.01 owns the common notification pipeline and Inbox infrastructure; US 01.03.02 adds loss-specific behavior. Booking/cancellation and messaging reuse this pipeline while owning the events and destination behavior associated with their own stories.

## Story summary

| Entry | Points | Risk | Proposed release | Scope rationale |
| --- | ---: | --- | --- | --- |
| US 01.03.01 | 8 | High | Halfway | Shared Inbox, event rendering, result navigation, durable delivery, and permitted OS alert integration. |
| US 01.03.02 | 3 | Medium | Halfway | Loss-specific content, outcome gating, navigation, and regression verification using the shared notification pipeline. |
| US 01.10.01 | 2 | Low | Halfway | A persisted alert toggle and feedback integrated with the shared settings and notification paths. |
| US 02.10.01 | 5 | Medium | Final | Announcement composition, frozen recipient selection, coordinated publication/delivery, and recovery feedback. |
| US 02.10.02 | 3 | Low | Final | A sender-scoped list and read-only detail using the existing shared event representation. |

## Mandatory backlog items

### US 01.03.01

> As an entrant, I want to receive a notification when I win the campsite lottery.

Points: **8** | Risk: **High** | Proposed release: **Halfway**

Acceptance criteria:

- After the lottery draw is fully committed, a winning entrant receives one persistent LOTTERY_WON entry in their Inbox for that lottery. Partial draw outcomes are not exposed as final results.
- The notification identifies the lottery, states that the entrant was selected, and explains that dates still need to be reserved during the booking period. It does not claim a reservation has already been made.
- Opening the entry navigates to the matching winning opportunity, whose current state controls available actions. Before booking opens, show the opening time; after expiry or cancellation, show the corresponding state without offering an invalid booking action.
- When application alerts are enabled and system permission permits them, processing the event produces an OS alert. Denied system permission does not prevent Inbox history. Replaying the same event does not create a second Inbox item or repeatedly alert while re-observing it.
- Inbox content survives reopening. Its order is newest event first, with notification ID as a stable tie-breaker. Opening a successfully loaded entry records its first-read time without changing the lottery or booking.
- Loading, an empty Inbox, and retrieval failure are distinct. Failed delivery remains retryable; a queued event is not reported as delivered. No automatic screen change occurs when the event arrives.

### US 01.03.02

> As an entrant, I want to receive a notification when I lose the campsite lottery.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

Acceptance criteria:

- After a completed draw, an eligible entrant who was not selected receives one persistent LOTTERY_LOST Inbox entry for that lottery. Withdrawn entrants are excluded from the draw-result audience.
- The entry identifies the lottery and clearly says the entrant was not selected. Opening it shows the matching completed result without winner-only booking controls.
- Use the same read-state, alert preference, ordering, permission fallback, and retry behavior as the win-notification story. Repeated delivery does not create duplicate Inbox items.
- Include an explicit entrant-facing lost-notification example in the UI handoff and verification data. A lost-result screen alone does not illustrate the notification entry.
- If its linked lottery is removed or inaccessible, retain the notification history and provide an unavailable-destination state with a working Back action.

### US 01.10.01

> As an entrant, I want to opt out of receiving notifications.

Points: **2** | Risk: **Low** | Proposed release: **Halfway**

Acceptance criteria:

- The entrant can turn application notification alerts off and back on. The control displays the last confirmed setting and distinguishes an in-progress save.
- The confirmed preference survives reopening settings and restarting the application with the same account.
- With alerts disabled, subsequent event processing suppresses application-triggered OS alerts and foreground alert banners; events still appear in the Inbox and existing history is retained.
- Enabling alerts applies to subsequently processed events; simply reloading old Inbox history does not replay alerts. The application preference does not itself grant Android notification permission.
- Updating this preference preserves color mode, font scale, control scale, and unrelated account fields. A failed save offers retry and does not display an unconfirmed value as persistently saved.

### US 02.10.01

> As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery.

Points: **5** | Risk: **Medium** | Proposed release: **Final**

Acceptance criteria:

- From an owned lottery, the owner can compose a nonblank title and message, inspect the lottery/audience context, and explicitly send the announcement. Whitespace-only values are rejected while preserving the draft.
- Capture recipients when sending: include entrants who joined and have not withdrawn, including those with OFFERED, LOST, or DECLINED outcomes; exclude withdrawn entrants. An empty audience is shown explicitly and Send is unavailable.
- A confirmed send publishes one immutable announcement event and its captured delivery work, and appears in the owner sent history. Later membership changes do not silently recompute the captured audience.
- Recipients can read the title, body, sender, time, and related lottery from their Inbox. Tapping the related lottery opens its current state. Recipient alert preferences affect alerts, not retained history.
- Show sending progress and block repeated taps. A definite publication failure preserves the draft and offers retry. If acknowledgement is uncertain, refresh/reconcile sent history before offering another send; do not claim either successful delivery or guaranteed absence of publication.
- Receipt fan-out may finish after publication. Display publication and pending delivery separately, retain failed delivery work for retry, and do not duplicate receipts or reset first-read times during recovery.

### US 02.10.02

> As a campsite owner, I want to view a list of all notifications I have sent.

Points: **3** | Risk: **Low** | Proposed release: **Final**

Acceptance criteria:

- The owner can open sent announcements from their Inbox or selected lottery management view. Include only events they sent, filtering to the selected lottery when entered through that lottery.
- Show announcement title, sent time, and related lottery; sort newest first with event ID as a stable tie-breaker. A successful publication remains visible after reopening the list.
- Selecting an entry opens its saved title/body, sender/time, and related lottery. An old event remains readable even when the destination lottery is no longer active.
- The empty, loading, and failure states are distinct; retry preserves the current lottery context. Inspecting sent history does not resend an announcement or alter recipient read state.
- Do not treat publication time or an Inbox read receipt as proof of OS push delivery. Where audience information is shown, identify what is confirmed and leave unavailable delivery detail explicitly unconfirmed.

## Dependencies and assumptions

- Lottery configuration/draws #14 owns winner selection, entry outcomes, and the draw-completion gate. Notifications render and deliver those outcomes, and never reselect winners.
- Accounts/profiles #22 owns identity and shared AccountSettings storage. This group owns the alert opt-out control. Updating notificationsEnabled must preserve accessibility fields; use a field-scoped or latest-state merge contract rather than overwriting a stale settings object.
- Shared platform/session integration, CRC #12, owns Android alert APIs, permission handling, identity initialization, and lifecycle scheduling. The common notification pipeline is counted once in US 01.03.01. It must run through a session-appropriate processing path; the global pending-work helper must not be assumed callable by every ordinary user session.
- Booking #15 and reservation management #17 own confirmation/cancellation events and their reservation destination. Messaging #24 owns new-message events and reservation conversation resolution. Reuse the shared Inbox and alert preference; do not estimate those pipelines again.
- Administration #19 consumes shared events and recipient read receipts for read-only logs. Log inspection must not mark recipient receipts read or resend alerts.
- The proposed owner audience is captured at send time from nonwithdrawn entries. Keep those captured recipients until receipt delivery finishes; do not add a second permanent audience copy merely for this backlog. Historical recipient inspection uses available receipt data and must not claim missing delivery information is known.
- Opt-out suppresses future alerts processed while disabled; it does not erase Inbox records. Enabling does not replay old history. No alert-delivery guarantee is made while the app is closed under the initial foreground proposal.
- No optional WOW work is assigned to this group. The Messages tab may host messaging entry points, but two-way conversation behavior remains in #24.

## Provisional example and release adjustment

Retain the opt-out example estimate of 2 points and Low risk. Propose Halfway instead of Final so the application-level control ships with the first notification alerts. Its persistence, history-retention, and failed-save criteria remain included. The combined release plan still needs cross-group coordination.

## Verification and design handoff

- Unit tests: outcome-to-copy/destination mapping; newest-first ordering and ties; opt-out predicate; validation of nonblank announcements; membership-state recipient selection.
- Controller tests: loading/empty/error states, mark-read failure, preserved announcement drafts, repeated-tap protection, and preserving other settings during opt-out changes.
- Firebase Emulator tests: completed-draw gating, one receipt per event/recipient, captured audience, recovery without resetting read timestamps, and interrupted fan-out. Mocks cannot establish those transaction/delivery invariants.
- Android interactions: open the correct lottery/reservation, recover from an unavailable destination, and verify OS alert permission/preference behavior through the selected adapter. Add a lost-notification Inbox example alongside the existing lost-result reference.
- Proposed design references: 03.03 notification settings; 12.03–12.04 owner announcements; 13.01, 13.02, 13.07, 13.11 Inbox and announcement detail. These references are design inputs, not proof of implemented behavior.

## References

- [Original issue #21](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/21) and its original user-story descriptions.
- [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md).
- [Persistence contract](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/SCHEMA.md) and [code ownership](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md).
- [Relevant UI references](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging) and [interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/).
- [Domain contracts](https://github.com/CMPUT301F26stderr/stderr-campsbridge/tree/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/notification).

## Acceptance

Accepted by @by-justin for issue #21. The assumptions, estimates, acceptance criteria, and proposed releases are recorded above. Halfway/Final selections remain subject to coordination across the team. This completes backlog preparation; it does not mark application features implemented.
