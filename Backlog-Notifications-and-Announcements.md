Show lottery results and reservation notices; send owner announcements.

Prepared by [by-justin](https://github.com/by-justin) for [issue #21](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/21). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 01.03.01 | 8 | High | Halfway |
| US 01.03.02 | 3 | Medium | Halfway |
| US 01.10.01 | 2 | Low | Halfway |
| US 02.10.01 | 5 | Medium | Final |
| US 02.10.02 | 3 | Low | Final |

## Acceptance criteria

### US 01.03.01

As an entrant, I want to receive a notification when I win the campsite lottery.

- After the lottery draw is fully committed, a winning entrant receives one persistent LOTTERY_WON entry in their Inbox for that lottery. Partial draw outcomes are not exposed as final results.
- The notification identifies the lottery, states that the entrant was selected, and explains that dates still need to be reserved during the booking period. It does not claim a reservation has already been made.
- Opening the entry navigates to the matching winning opportunity, whose current state controls available actions. Before booking opens, show the opening time; after expiry or cancellation, show the corresponding state without offering an invalid booking action.
- When application alerts are enabled and system permission permits them, processing the event produces an OS alert. Denied system permission does not prevent Inbox history. Replaying the same event does not create a second Inbox item or repeatedly alert while re-observing it.
- Inbox content survives reopening. Its order is newest event first, with notification ID as a stable tie-breaker. Opening a successfully loaded entry records its first-read time without changing the lottery or booking.
- Loading, an empty Inbox, and retrieval failure are distinct. Failed delivery remains retryable; a queued event is not reported as delivered. No automatic screen change occurs when the event arrives.

### US 01.03.02

As an entrant, I want to receive a notification when I lose the campsite lottery.

- After a completed draw, an eligible entrant who was not selected receives one persistent LOTTERY_LOST Inbox entry for that lottery. Withdrawn entrants are excluded from the draw-result audience.
- The entry identifies the lottery and clearly says the entrant was not selected. Opening it shows the matching completed result without winner-only booking controls.
- Use the same read-state, alert preference, ordering, permission fallback, and retry behavior as the win-notification story. Repeated delivery does not create duplicate Inbox items.
- Include an explicit entrant-facing lost-notification example in the UI handoff and verification data. A lost-result screen alone does not illustrate the notification entry.
- If its linked lottery is removed or inaccessible, retain the notification history and provide an unavailable-destination state with a working Back action.

### US 01.10.01

As an entrant, I want to opt out of receiving notifications.

- The entrant can turn application notification alerts off and back on. The control displays the last confirmed setting and distinguishes an in-progress save.
- The confirmed preference survives reopening settings and restarting the application with the same account.
- With alerts disabled, subsequent event processing suppresses application-triggered OS alerts and foreground alert banners; events still appear in the Inbox and existing history is retained.
- Enabling alerts applies to subsequently processed events; simply reloading old Inbox history does not replay alerts. The application preference does not itself grant Android notification permission.
- Updating this preference preserves color mode, font scale, control scale, and unrelated account fields. A failed save offers retry and does not display an unconfirmed value as persistently saved.

### US 02.10.01

As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery.

- From an owned lottery, the owner can compose a nonblank title and message, inspect the lottery/audience context, and explicitly send the announcement. Whitespace-only values are rejected while preserving the draft.
- Capture recipients when sending: include entrants who joined and have not withdrawn, including those with OFFERED, LOST, or DECLINED outcomes; exclude withdrawn entrants. An empty audience is shown explicitly and Send is unavailable.
- A confirmed send publishes one unchangeable announcement event and its captured delivery work, and appears in the owner sent history. Later membership changes do not silently recompute the captured audience.
- Recipients can read the title, body, sender, time, and related lottery from their Inbox. Tapping the related lottery opens its current state. Recipient alert preferences affect alerts, not retained history.
- Show sending progress and block repeated taps. A definite publication failure preserves the draft and offers retry. If acknowledgement is uncertain, refresh/check the saved result sent history before offering another send; do not claim either successful delivery or guaranteed absence of publication.
- Receipt delivery to recipients may finish after publication. Display publication and pending delivery separately, retain failed delivery work for retry, and do not duplicate receipts or reset first-read times during recovery.

### US 02.10.02

As a campsite owner, I want to view a list of all notifications I have sent.

- The owner can open sent announcements from their Inbox or selected lottery management view. Include only events they sent, filtering to the selected lottery when entered through that lottery.
- Show announcement title, sent time, and related lottery; sort newest first with event ID as a stable tie-breaker. A successful publication remains visible after reopening the list.
- Selecting an entry opens its saved title/body, sender/time, and related lottery. An old event remains readable even when the destination lottery is no longer active.
- The empty, loading, and failure states are distinct; retry preserves the current lottery context. Inspecting sent history does not resend an announcement or alter recipient read state.
- Do not treat publication time or an Inbox read receipt as proof of OS push delivery. Where audience information is shown, identify what is confirmed and leave unavailable delivery detail explicitly unconfirmed.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| History and alerts | Keep shared events and per-account read receipts. Turning alerts off suppresses OS alerts and foreground banners, not Inbox history. App settings do not grant Android permission. |
| Delivery | A saved event queued for delivery is not proof of delivery or an OS alert. Retry unfinished delivery without duplicate receipts or resetting first-read times. Closed-app FCM delivery is not required by this plan. |
| Ordering and navigation | Newest event first, then notification ID. Opening a loaded entry records its first read and opens the matching saved record; receiving one does not automatically change screens. |
| Related work | Lottery owns result events and completion; Booking/Messaging own their events and destination behavior. Notifications owns delivery and presentation. Preserve unrelated account settings when saving the alert preference. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/21#issuecomment-6291303777).
