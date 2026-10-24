Support one two-way reservation conversation for the owner and entrant, selected for Final.

Prepared by Jixin521; reviewed and amended by by-justin for [issue #24](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/24). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 02.12.01 | 3 | Medium | Final |
| WOW 7 Messaging System (selected) | 2 | Medium | Final |

## Acceptance criteria

### US 02.12.01

As a campsite owner, I want to message a user who is reserving my campsite.

- From a reservation the owner manages, the owner can open a conversation clearly associated with that specific reservation and entrant.
- The owner can compose and send a nonblank text message. Show submission progress and prevent repeated taps while sending. After successful saving, display the message in the matching conversation with the correct sender and chronological ordering.
- The reservation’s entrant can open the same conversation and read the owner’s saved message under US 02.12.01. History remains available to both participants after reopening the screen or restarting the app with the same account; entrant replies are the selected WOW 7 extension.
- An unsuccessful send gives visible failure feedback, retains the draft, and does not falsely show a message as delivered; the owner can retry.
- An owner cannot send into another owner's reservation. Unrelated ordinary users cannot view or send in the conversation. Administrators retain the separately defined read-only message-log access under US 03.12.01; admin inspection never sends messages or marks a participant’s messages read. Sending requires two distinct, active reservation participants.
- Persist the message and queue its NEW_MESSAGE event for the other participant in one coordinated operation. A failed operation creates neither a partial message nor a false successful notification. OS alert appearance is not a prerequisite for this story; delivery and presentation are coordinated with the notification feature.
- The conversation shows distinct loading, empty-history, retrieval-failure, and unavailable-reservation/context states. Retry preserves the selected reservation and any composed draft. Selecting another reservation must not show messages from the previous one as its history.
- Opening and displaying an incoming message records its first-read acknowledgement without changing it on subsequent opens. A sender cannot mark their own message read; a read failure does not falsely show a confirmed acknowledgement.
- Use the agreed entry points: the owner and entrant reservation overview Message action and the Inbox Messages tab open the reservation conversation. Its compact stay header opens the existing reservation, and Back returns to the caller without creating duplicate reservation or conversation records.
- Disabling application notification alerts does not block message saving, recipient reading, conversation access, or Inbox history. Alert preferences control foreground/OS alerts through the notifications feature; they do not delete messages or receipts.

### WOW 7 Messaging System

Selected for Final. Entrants and campsite owners can exchange messages about reservations.

- Extend the mandatory conversation with an entrant composer for their own reservation. Opening the conversation and reading owner messages are already part of US 02.12.01 and are not counted again as WOW work.
- The entrant can send a nonblank reply; the owner can then see the reply in the same reservation conversation, not in a duplicate thread.
- Both participants see a chronological shared history after navigating away and reopening, or returning to the app; each message shows the correct sender.
- Sending from either side succeeds only for the two authorized, active reservation participants. Attempts from unrelated accounts are rejected.
- If sending a reply fails, the entrant's draft remains intact and a clear error appears without an incorrect delivered state.
- Entrant replies reuse the mandatory path’s first-read acknowledgement, loading/failure feedback, repeated-tap protection, and coordinated new-message event. Alert opt-out still preserves conversation and Inbox history. No separate thread, duplicate participant list, or notification pipeline is introduced.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Conversation | One conversation per reservation, identified by reservationId. Participants are the entrant and campsite owner; do not store another thread or duplicate participant list. |
| Lifetime | Keep history after cancellation/completion and permit sending while both participants remain active. An unavailable/removed participant prevents new sends with clear feedback, not silent history deletion. |
| Entry points | Reservation details opens the conversation; Inbox Messages opens the same one. Its stay summary returns to the existing reservation. Admin inspection is separate and read-only. |
| Reading and alerts | The recipient records the first-read time; the sender cannot read their own message on the recipient’s behalf. Save the message and new-message event together. Alert opt-out retains messages and Inbox history; queued events do not prove OS delivery. |
| Course and team scope | Owner sending and entrant reading are course-required. Entrant replies are selected WOW 7 work, estimated once at 2 additional points. Both entries target Final. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/24#issuecomment-6295819005).
