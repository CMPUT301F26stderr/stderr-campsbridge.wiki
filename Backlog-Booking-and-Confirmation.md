Prepared by [by-justin](https://github.com/by-justin) for [issue #15](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/15). Accepted for the Part 2 product backlog.

[Original issue submission](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/15#issuecomment-6235496326)

## Submitted proposal

[Backlog preparation issue #15](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/15) | Owner: @by-justin

## Estimation and completion conventions

Points estimate the complete story scope, including UI, application logic, persistence, integration, and verification. They are relative estimates, not days or a report of implementation progress. Risk describes uncertainty and integration exposure. Estimates and release choices are proposals for review.

Shared work is counted once: the basic lottery flow owns its wizard infrastructure, field stories cover their additional behavior, and multiple-campsite stories extend the single-campsite flows. Shared bootstrap, theme, identity, navigation shell, and notification delivery are coordinated dependencies rather than repeated estimates.

Halfway and Final identify the proposed functional release. Completing this Part 2 assignment means accepting the backlog document; it does not mean the application stories are complete. The combined Halfway scope must be agreed across all groups.

Verification includes domain and controller tests, Firebase Emulator tests for queries and transaction invariants, and automated UI interactions for the acceptance criteria.

## Agreed interpretation and proposed release

Booking is first-come first-served among winners only. One winning opportunity permits one reservation at one campsite. The proposed booking flow uses consecutive nights and one group per campsite. The first successful transaction claims conflicting nights; tap order is not a reservation guarantee. Payment is simulated.

Halfway proposes a complete single-campsite booking with rules acknowledgement and persistent confirmation. Final adds choosing between several lottery campsites and CSV export. Confirmation notification handoff is coordinated with the notifications group.

## Story summary

| Story | Points | Risk | Proposed release |
| --- | --- | --- | --- |
| US 01.04.01 | 5 | Medium | Halfway |
| US 01.04.02 | 3 | Medium | Final |
| US 01.05.01 | 8 | High | Halfway |
| US 01.05.02 | 3 | Medium | Final |
| US 02.11.01 | 2 | Low | Halfway |

## US 01.04.01

As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for.

Points: 5 | Risk: Medium | Proposed release: Halfway

Prototype screens: 06.07, 06.13–06.14, 07.02, 07.06, 07.09.

Acceptance criteria:

- An entrant with an unused winning opportunity can inspect the selected campsite and currently available offered stay nights when the booking window is open.
- Before opening, after expiry, without a win, or after using or declining a win, the UI explains why booking is unavailable.
- The entrant can select a consecutive check-in/check-out range; checkout is excluded from occupied nights. Every occupied night must be offered by the lottery and currently free.
- Unavailable dates, an empty calendar, and a load failure have distinct feedback. A conflict found at confirmation returns the entrant to a recoverable date-selection state.
- Date boundaries follow the campsite timezone; reopening the flow refreshes availability rather than relying on an old selection.

## US 01.04.02

As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want.

Points: 3 | Risk: Medium | Proposed release: Final

Prototype screens: 07.01–07.03.

Acceptance criteria:

- A winner of a multiple-campsite lottery can inspect and choose among its included campsites, then select available stay dates for the chosen campsite.
- Changing campsite clears or revalidates the date selection and updates the guest limit, price, and rules; unavailable or unrelated campsites cannot be booked.
- Continuing and navigating back preserve the currently valid selection. Final review names the chosen campsite and stay dates.
- The same winning opportunity still permits exactly one reservation at one campsite, even if another campsite is selected or confirmation is submitted twice.

## US 01.05.01

As an entrant, I want to receive confirmation of my campsite reservation.

Points: 8 | Risk: High | Proposed release: Halfway

Prototype screens: 07.05, 07.07–07.09, 08.16.

Acceptance criteria:

- The entrant reviews campsite, dates, guest count, current simulated total, and accepted terms before confirming. Guest count must be positive and within campsite capacity.
- Confirmation calls the booking operation once per submission and shows an in-progress state; success is displayed only after the transaction commits.
- Success opens a persistent reservation summary with its booking reference and saved details; reopening the reservation shows the same booking.
- Reservation, simulated payment, occupied nights, accepted terms, and confirmation event are created together. A failure creates no partial booking or simulated charge.
- A stale price or rules change requires a refreshed review and renewed confirmation; a date conflict explains the problem without consuming the winning opportunity.
- Confirmation notification navigation opens this reservation when integrated with issue #21. A queued event is not presented as proof of OS push delivery.

## US 01.05.02

As an entrant, I want to receive reservation by notification or downloadable CSV.

Points: 3 | Risk: Medium | Proposed release: Final

Prototype screens: 08.03, 08.16, 13.01.

Acceptance criteria:

- From a confirmed reservation, the entrant can save or share a CSV containing its reference, campsite, check-in, checkout, guests, and confirmed total in CAD.
- The exported values come from the saved reservation and payment record; later listing edits do not rewrite the confirmed booking facts.
- CSV correctly escapes commas, quotes, and line breaks; the file opens as a readable table. Cancelling the Android save/share flow leaves the reservation unchanged.
- The confirmation notification opens the matching saved reservation when that delivery channel is enabled and available. Notification UI and OS delivery belong to issue #21.
- The proposed scope provides both CSV and the notification handoff. This is a team choice; the original story uses “or”.

## US 02.11.01

As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation.

Points: 2 | Risk: Low | Proposed release: Halfway

Prototype screens: 07.04–07.05, 08.04.

Acceptance criteria:

- Before confirming, the entrant can read the campsite rules and the standard simulated cancellation/refund policy.
- Submission requires explicit acknowledgement. Returning from the reader preserves the campsite, dates, and guest count.
- If the rules change before confirmation commits, the entrant must read and accept the updated terms rather than silently accepting them.
- The confirmed reservation retains the exact accepted rules, policy version, and recorded acceptance time, readable later even if the current listing changes.

## Required feature: first-come first-served availability

> Used by entrants to reserve on a first-come first-served basis.

Covered by US 01.04.01 and US 01.05.01: only winners book, and a transaction claims every requested night. Two winners attempting overlapping nights cannot both succeed; the losing attempt creates no partial reservation or charge and can choose another available range. Verify this with concurrent emulator booking attempts and the corresponding recoverable UI interaction. This adds no separate story points and does not reuse an archived US number.

## Dependencies and risk

- Issue #14: completed draws, unused winning opportunities, offered campsites/nights, and booking windows.
- Issue #20: observed campsite availability, max guests, current price, rules, and timezone.
- Issue #17: shared reservation summary/payment display and CSV fields. The booking group owns creation and its confirmation transition; reservation management owns subsequent browsing/cancellation/rejection. Build the reservation summary once and reuse it.
- Issue #21: confirmation inbox receipt processing, notification presentation, and OS delivery. Use the same confirmation event created by the booking transaction.
- Shared session/navigation integration: preserve selection across the multi-step flow and read the saved reservation using the actual entrant session.
- Record the simulated charge with the reservation in the same booking operation; no external payment gateway is required.

## Suggested implementation order

With bootstrap and winning opportunities available, wire single-campsite availability and date selection, then guest count and rules acknowledgement, transaction confirmation, and the persistent summary. Connect notification navigation with the notification group. Add multi-campsite selection and CSV save/share afterward.

## References

- [Original requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md).
- [Part 2 backlog requirements](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/01_prep.md).
- [Relevant UI illustrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking) and [interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/).

Estimates, release choices, and acceptance criteria are submitted for review.

## Acceptance

Accepted by @by-justin for issue #15. The submitted stories, numeric estimates, acceptance criteria, and proposed releases are retained.

Halfway/Final selections remain subject to coordination across the team. Closing this issue completes backlog preparation; it does not mark the application features implemented.
