Join and leave lottery waitlists; decline an unused win.

Prepared by [BlerTNN](https://github.com/BlerTNN) for [issue #16](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/16). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 01.01.06 | 3 | Medium | Halfway |
| US 01.02.01 | 2 | Medium | Halfway |
| US 01.02.02 | 2 | Low | Halfway |
| US 01.04.03 | 2 | Medium | Final |

## Acceptance criteria

### US 01.01.06

As an entrant, I want to join an active lottery from the campsite details screen.

- The campsite details screen shows the relevant active lottery and its registration state.
- When registration is open, the entrant can start joining from the campsite details screen; the app shows success only after the change is saved.
- After joining, the screen reflects the joined state, including after leaving and reopening the screen.
- If registration is not open, the lottery is inactive, or the operation fails, the app explains why and does not show a successful join.
- If no eligible lottery exists, explain that joining is unavailable. If several exist, let the entrant choose. Show existing membership without creating another entry.

### US 01.02.01

As an entrant, I want to join the waiting list for a campsite lottery.

- Joining succeeds only for a published lottery while its registration window is open and its configured waitlist capacity has not been reached.
- A successful join is visible in the entrant's lottery list and remains visible after the screen is reopened.
- Repeated join attempts do not create duplicate entries or increment the waiting count more than once.
- A closed or inactive lottery, full waitlist, or data-operation failure produces clear feedback without falsely reporting success.

### US 01.02.02

As an entrant, I want to leave the waiting list for a campsite lottery.

- A waiting entrant can choose to leave from the lottery or joined-entry view and is asked to confirm before withdrawal.
- Cancelling the confirmation keeps the entry in the waiting state.
- Confirming withdrawal removes the entry from the waiting count and shows the withdrawn state after the screen is reopened.
- Repeating a withdrawal does not decrement the count twice; a withdrawn entrant can rejoin only while registration is open.
- If withdrawal fails, the app keeps the last confirmed state and explains that the change did not complete.
- Reject withdrawal at or after registration closes without changing membership or the waiting count. Rejoining requires open registration and space under any configured capacity.

### US 01.04.03

As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me.

- An entrant with an unused winning opportunity can choose Decline during the booking window and sees a confirmation prompt.
- Cancelling the prompt leaves the winning opportunity unchanged.
- Confirming decline records a declined outcome that remains visible after reopening the lottery history/details.
- The app does not allow a non-winner, an expired/closed opportunity, or an entrant with an existing reservation to decline; it explains the unavailable action.
- A failed decline does not display a completed/declined state.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Registration | Joining and withdrawal start at registration opening and stop at closing. Entries belong to a lottery/account pair; membership in overlapping lotteries is independent. |
| Halfway baseline | Unlimited waitlists. Keep the capacity checks for when configurable limits arrive in Final; a withdrawn entrant can rejoin only while registration is open and space is available. |
| Declining | One unused win may be declined during booking. A reservation, even if later cancelled, consumes the win. Declining does not select a replacement winner. |
| Related work | Discovery owns the campsite entry screen; this group owns membership. Draws, notifications, booking, and QR scanning are separate features. No optional WOW work is assigned here. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/user-attachments/files/33684660/lottery-participation-backlog.md).
