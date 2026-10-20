**Project:** Campsbridge (CMPUT 301, Fall 2026)<br />
**Issue:** [#24 Backlog: Reservation messaging](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/24)<br />
**Prepared:** October 20, 2026<br />
**Author:** [Jixin521](https://github.com/Jixin521); reviewed and amended by [by-justin](https://github.com/by-justin).<br />
**Status:** Reviewed and accepted for the Part 2 product backlog; the combined application release plan remains subject to cross-group coordination.<br />
**Scope:** Backlog preparation only. Application implementation and acceptance testing are tracked separately.

[Original issue submission](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/24#issuecomment-6295819005).

## Proposed backlog summary

| ID / feature | Classification | Story points | Risk | Proposed release |
| --- | --- | ---: | --- | --- |
| US 02.12.01 Owner messaging | **Mandatory** | **3** | **Medium** | **Final** |
| WOW 7 Messaging System | **Optional WOW** | **2** | **Medium** | **Final** |

Points estimate the complete feature scope, including UI, application logic, persistence, integration, and verification. They are relative effort estimates, not days or claims of implementation progress. Shared infrastructure is counted once; WOW 7 is incremental to the complete mandatory owner-message/entrant-read path. Both are proposed for the **Final** release to protect the Halfway checkpoint's focus on a working core reservation flow with server connectivity. Reconcile these choices with the combined project backlog before sprint commitments. The optional WOW is a separate enhancement and does not replace the mandatory story.

## 1. US 02.12.01 Owner messaging (mandatory)

**Original story (verbatim):**<br />
As a campsite owner, I want to message a user who is reserving my campsite.

| Field | Proposal |
| --- | --- |
| Story points | **3** |
| Risk | **Medium** |
| Release | **Final** |
| Priority | Mandatory requirement |

**Acceptance criteria (observable):**

1. From a reservation the owner manages, the owner can open a conversation clearly associated with that **specific reservation and entrant**.
2. The owner can compose and send a nonblank text message. Show submission progress and prevent repeated taps while sending. After confirmed persistence, display the message in the matching conversation with the correct sender and chronological ordering.
3. The reservation’s entrant can open the same conversation and read the owner’s saved message without enabling optional WOW 7. History remains available to both participants after reopening the screen or restarting the app with the same account; entrant replies are the optional extension.
4. An unsuccessful send gives visible failure feedback, **retains the draft**, and does not falsely show a message as delivered; the owner can retry.
5. An owner cannot send into another owner's reservation. Unrelated ordinary users cannot view or send in the conversation. Administrators retain the separately defined read-only message-log access under US 03.12.01; admin inspection never sends messages or marks a participant’s messages read. Sending requires two distinct, active reservation participants.
6. Persist the message and queue its **NEW_MESSAGE** event for the other participant in one coordinated operation. A failed operation creates neither a partial message nor a false successful notification. OS alert appearance is not a prerequisite for this story; delivery and presentation are coordinated with the notification feature.
7. The conversation shows distinct loading, empty-history, retrieval-failure, and unavailable-reservation/context states. Retry preserves the selected reservation and any composed draft. Selecting another reservation must not show messages from the previous one as its history.
8. Opening and displaying an incoming message records its first-read acknowledgement without changing it on subsequent opens. A sender cannot mark their own message read; a read failure does not falsely show a confirmed acknowledgement.
9. Use the agreed entry points: the owner and entrant reservation overview Message action and the Inbox Messages tab open the reservation conversation. Its compact stay header opens the existing reservation, and Back returns to the caller without creating duplicate reservation or conversation records.
10. Disabling application notification alerts does not block message persistence, recipient reading, conversation access, or Inbox history. Alert preferences control foreground/OS alerts through the notifications feature; they do not delete messages or receipts.

**Estimate and risk rationale:** Retain **3 points / Medium / Final** as the planning proposal for the complete owner-send/entrant-read capability: one reservation-scoped message stream, shared conversation presentation, coordinated message/event persistence, sender/recipient handling, navigation, loading/failure states, and verification. Identity, the reservation overview, and the common notification pipeline are dependencies counted in their respective groups. Medium risk reflects these integrations. This estimate is not reduced because persistence code exists; revisit it at sprint planning if the scope proves larger.

## 2. Optional WOW 7 Messaging System (two-way messaging)

**Original WOW description (verbatim):**<br />
Entrants and campsite owners can exchange messages about reservations.

| Field | Proposal |
| --- | --- |
| Story points | **2** (incremental to US 02.12.01) |
| Risk | **Medium** |
| Release | **Final** |
| Priority | **Optional WOW only not an active mandatory numbered user story** |

**Acceptance criteria (observable):**

1. Extend the mandatory conversation with an entrant composer for **their own reservation**. Opening the conversation and reading owner messages are already part of US 02.12.01 and are not counted again as optional work.
2. The entrant can send a nonblank reply; the owner can then see the reply in **the same reservation conversation**, not in a duplicate thread.
3. Both participants see a chronological shared history after navigating away and reopening, or returning to the app; each message shows the correct sender.
4. Sending from either side succeeds only for the two authorized, active reservation participants. Attempts from unrelated accounts are rejected.
5. If sending a reply fails, the entrant's draft remains intact and a clear error appears without an incorrect delivered state.
6. Entrant replies reuse the mandatory path’s first-read acknowledgement, loading/failure feedback, repeated-tap protection, and coordinated new-message event. Alert opt-out still preserves conversation and Inbox history. No separate thread, duplicate participant list, or notification pipeline is introduced.

**Estimate and risk rationale:** **2 incremental points / Medium / Final** for adding entrant replies and verifying two-way behavior using the complete mandatory conversation infrastructure. Reuse the reservation identity, history, first-read acknowledgement, notification integration, and shared composer behavior rather than estimating them again. The extension needs role-appropriate actions, owner receipt of entrant replies, failure recovery, and two-role interaction tests. The WOW feature is not a required replacement for archived US 01.14.01.

## Planning and verification boundaries

This document defines feature scope and acceptance criteria. Accepting this backlog preparation does not mark Android messaging, tests, or end-to-end delivery implemented. The domain contract and schema guide the design; estimates describe complete feature effort.

The mandatory path supplies owner sending and entrant reading. Optional WOW 7 adds entrant sending in the same conversation. Neither entry promises exactly-once delivery across arbitrary retries after an ambiguous network acknowledgement; before retrying an uncertain submission, reconcile the displayed saved history rather than claiming failure or confirmed delivery without evidence.

## Dependencies and ownership

- **Reservation management:** Supplies a valid `reservationId`, links it to `entrantId` and the campsite's `ownerId`, and provides owner/entrant navigation from the correct reservation. Booking remains owner of reservation creation and cancellation.
- **Identity and roles:** Supplies the currently authenticated, device-identified account and selected UI role; message operations must not trust a typed sender ID.
- **Notifications (#21):** Owns queued NEW_MESSAGE event delivery, Inbox handling, and alert behavior. Accounts/settings owns the persisted notification preference; platform integration owns OS/push APIs. Opt-out suppresses alerts while retaining messages, Inbox receipts, and history. Messaging creates its event with the message and does not duplicate those delivery/presentation responsibilities.
- **Administration (US 03.12.01):** Owns the **read-only admin message-log UI** using `MessageRepository.observeAll()`. This mandatory admin story belongs in the Administration backlog, not as a third item in Issue #24.
- **Architecture:** UI/Compose and ViewModels own presentation; `MessageRepository` is the domain contract; Firestore transactions and codecs stay in `data/`; `navigation/` wires screens. Tests should cover both successful and denied operations.

## Agreed planning decisions

1. **Conversation identity:** One conversation per reservation. `reservationId` is its key; do not add a separate conversation document or duplicated participant list.
2. **Reservation lifecycle:** Preserve history and permit participant messaging after cancellation or completion while both accounts remain active. A removed or unavailable participant prevents new sending with clear feedback; do not silently erase retained history. Cancelling a stay does not create a new conversation.
3. **Entry points:** The reservation overview (E10) has the owner/entrant Message action. The Inbox Messages tab (S05) opens the matching conversation (S07). Its compact stay header opens the existing reservation. The admin variant is read-only.
4. **Alerts and preferences:** A successful send stores a message and queues an event atomically. Notification opt-out suppresses alerts, not persistence, recipient reading, or Inbox history. Queueing does not prove OS alert delivery.
5. **Release alignment:** Both entries target Final. Implement mandatory owner-send/entrant-read behavior before optional replies; optional scope remains conditional on mandatory requirements being on track. Halfway continues to prioritize the core reservation flow.

## Verification and design handoff

- Unit tests: nonblank-message validation, sender/recipient presentation, chronological ordering, and reservation-to-conversation destination mapping.
- Controller tests: distinct loading/empty/error states, retained drafts, repeated-tap prevention, correct selected-reservation context, and retry/read-acknowledgement failures.
- Firebase Emulator tests: reservation-scoped history, participant-only sending with the separate admin read-only path, atomic message/event writes, and first-read timestamp preservation. Mocks do not establish those persistence invariants.
- UI interactions: owner sends and entrant reads without optional replies; both participants exchange messages when WOW 7 is selected; reservation/Inbox entry points and the stay-header return path work; alert opt-out leaves conversation and Inbox history accessible.
- Design references: E10 reservation overview; S05 Inbox Messages tab; S07 reservation conversation and failed-send state. These references define navigation intent and do not prove implemented functionality.

## Review amendments

Preserve Jixin’s original US and WOW wording, 3-point mandatory and 2-point incremental optional estimates, Medium risks, and Final release choices. Include recipient reading and first-read behavior in the mandatory path; keep entrant replies optional. Replace remaining-work estimation with full-feature scope, resolve the lifecycle and navigation questions, add loading/empty/failure behavior, and distinguish alert opt-out and read-only administration from participant messaging.

## References

- [Issue #24 assigned backlog requirements](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/24)
- [Original requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md) active US 02.12.01; WOW 7 optional; archived US 01.14.01 is not mandatory.
- [Part 2 preparation requirements](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/01_prep.md) and [Halfway checkpoint scope](https://ualberta-cmput301.github.io/projects/project_part3.html)
- [MessageRepository interface](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/messaging/MessageRepository.kt), [FirestoreMessageRepository implementation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/data/messaging/FirestoreMessageRepository.kt), and [Firestore schema](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/SCHEMA.md)
- [Ownership and boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md) and [related CRC Issue #7](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/7)
- [UI illustration reference](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging) / [interactive prototype reference](https://cmput301f26stderr.github.io/stderr-campsbridge/) (checked against the agreed E10, S05, and S07 screen plan)
