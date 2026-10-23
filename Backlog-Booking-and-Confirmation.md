Use a winning opportunity to reserve a stay and receive confirmation.

Prepared by [by-justin](https://github.com/by-justin) for [issue #15](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/15). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 01.04.01 | 5 | Medium | Halfway |
| US 01.04.02 | 3 | Medium | Final |
| US 01.05.01 | 8 | High | Halfway |
| US 01.05.02 | 3 | Medium | Final |
| US 02.11.01 | 2 | Low | Halfway |

## Acceptance criteria

### US 01.04.01

As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for.

- An entrant with an unused winning opportunity can inspect the selected campsite and currently available offered stay nights when the booking window is open.
- Before opening, after expiry, without a win, or after using or declining a win, the UI explains why booking is unavailable.
- The entrant can select a consecutive check-in/check-out range; checkout is excluded from occupied nights. Every occupied night must be offered by the lottery and currently free.
- Unavailable dates, an empty calendar, and a load failure have distinct feedback. A conflict found at confirmation returns the entrant to a recoverable date-selection state.
- Date boundaries follow the campsite timezone; reopening the flow refreshes availability rather than relying on an old selection.

### US 01.04.02

As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want.

- A winner of a multiple-campsite lottery can inspect and choose among its included campsites, then select available stay dates for the chosen campsite.
- Changing campsite clears or revalidates the date selection and updates the guest limit, price, and rules; unavailable or unrelated campsites cannot be booked.
- Continuing and navigating back preserve the currently valid selection. Final review names the chosen campsite and stay dates.
- The same winning opportunity still permits exactly one reservation at one campsite, even if another campsite is selected or confirmation is submitted twice.

### US 01.05.01

As an entrant, I want to receive confirmation of my campsite reservation.

- The entrant reviews campsite, dates, guest count, current simulated total, and accepted terms before confirming. Guest count must be positive and within campsite capacity.
- Confirmation calls the booking operation once per submission and shows an in-progress state; success is displayed only after all changes are saved.
- Success opens a persistent reservation summary with its booking reference and saved details; reopening the reservation shows the same booking.
- Reservation, simulated payment, occupied nights, accepted terms, and confirmation event are created together. A failure creates no partial booking or simulated charge.
- A stale price or rules change requires a refreshed review and renewed confirmation; a date conflict explains the problem without consuming the winning opportunity.
- Confirmation notification navigation opens this reservation when integrated with issue #21. A queued event is not presented as proof of OS push delivery.

### US 01.05.02

As an entrant, I want to receive reservation by notification or downloadable CSV.

- From a confirmed reservation, the entrant can save or share a CSV containing its reference, campsite, check-in, checkout, guests, and confirmed total in CAD.
- The exported values come from the saved reservation and payment record; later listing edits do not rewrite the confirmed booking facts.
- CSV correctly escapes commas, quotes, and line breaks; the file opens as a readable table. Cancelling the Android save/share flow leaves the reservation unchanged.
- The confirmation notification opens the matching saved reservation when that delivery channel is enabled and available. Notification UI and OS delivery belong to issue #21.
- The proposed scope provides both CSV and the notification handoff. This is a team choice; the original story uses “or”.

### US 02.11.01

As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation.

- Before confirming, the entrant can read the campsite rules and the standard simulated cancellation/refund policy.
- Submission requires explicit acknowledgement. Returning from the reader preserves the campsite, dates, and guest count.
- If the rules change before confirmation commits, the entrant must read and accept the updated terms rather than silently accepting them.
- The confirmed reservation retains the exact accepted rules, policy version, and recorded acceptance time, readable later even if the current listing changes.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Booking rules | Only winners book, first-come first-served. One win permits one reservation at one campsite for consecutive nights. The first successful save claims every occupied night; selecting dates does not hold them. |
| Dates and payment | Use the campsite timezone. Check-in is occupied; checkout is not. Payment is simulated in CAD; cancellation/rejection returns the full simulated charge. |
| First-come availability | US 01.04.01 and 01.05.01 cover the required availability feature. Test overlapping booking attempts: only one can succeed, with no partial reservation or charge for the other. No extra story points are added. |
| Related work | Lottery supplies wins/windows; Campsites supplies availability, limits, price, and rules. Reuse the reservation summary with Reservation management and the alert path with Notifications. |
| CSV choice | Provide both the notification handoff and CSV export, although the original story permits either. CSV uses saved booking/payment facts; no external payment gateway is needed. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/15#issuecomment-6235496326).
