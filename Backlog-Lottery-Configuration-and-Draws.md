Configure lotteries, offer campsite nights, and draw winners.

Prepared by [by-justin](https://github.com/by-justin) for [issue #14](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/14). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 02.04.01 | 8 | Medium | Halfway |
| US 02.04.02 | 5 | Medium | Final |
| US 02.04.03 | 2 | Low | Halfway |
| US 02.04.04 | 2 | Low | Halfway |
| US 02.04.05 | 2 | Low | Halfway |
| US 02.04.06 | 5 | Medium | Final |
| US 02.04.07 | 2 | Low | Final |
| US 02.05.01 | 8 | High | Halfway |
| US 02.09.01 | 3 | Medium | Halfway |

## Acceptance criteria

### US 02.04.01

As a campsite owner, I want to list my campsite in a lottery for a certain period.

- The owner can create a draft with a title, description, one owned campsite, and nonempty offered stay nights, then review and publish it.
- Publication rejects missing or withdrawn stay-night allocations and unpublished campsites, with an actionable error and the draft preserved.
- A successfully published lottery appears in the owner list and entrant-facing lottery flow with the saved campsite and nights; reopening it shows the same data.
- Cancelling or failing a save does not display successful publication. Publication requires registration to start in the future.

### US 02.04.02

As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period.

- The owner can include two or more of their own campsites in one lottery and choose the offered nights independently for each campsite.
- The review and saved lottery show the correct campsite/night allocations without duplicate campsite entries.
- Before configuration freezes, the owner can remove an allocation; a lottery with no allocations cannot be published.
- One entry participates in the lottery as a whole. Winners choose one campsite when booking; allocations from other owners are outside the agreed scope.

### US 02.04.03

As a campsite owner, I want to set a registration period.

- The owner can select a registration opening and closing date/time, with the displayed timezone made explicit.
- Opening must precede closing. Invalid input explains the correction and remains editable without saving invalid values.
- The saved registration window survives reopening and is displayed consistently to entrants.
- Entrants may join at the opening boundary and cannot join at or after the closing boundary; participation integration is coordinated with issue #16.

### US 02.04.04

As a campsite owner, I want to set a booking period.

- The owner can configure the period when winners may make a booking, separately from the campsite stay nights.
- Booking opens at or after registration closes and ends strictly after it opens; invalid windows cannot be saved.
- The saved window is shown in the review and winner flow. Booking is unavailable before opening, at or after closing, and before draw completion.
- Changing views or reopening the lottery preserves the configured times.

### US 02.04.05

As a campsite owner, I want to set the number of lottery winners.

- The owner can enter a positive whole number of maximum winners; blank, zero, negative, and non-whole values cannot be saved.
- The review and reopened lottery show the saved maximum.
- The draw selects at most this many eligible entrants. When there are fewer eligible entrants than slots, all eligible entrants win.

### US 02.04.06

As a campsite owner, I want to update my campsite lottery listing.

- The owner can reopen their lottery, inspect its existing values, edit permitted fields, and save persistent changes.
- Drafts and published lotteries before registration starts permit configuration and allocation changes; at registration start those fields freeze.
- Title and description may still be edited after the configuration freezes, while cancelled lotteries remain uneditable.
- A failed or rejected save preserves the entered values, explains the failure, and does not show a false saved state. Existing entries and outcomes remain unchanged.

### US 02.04.07

As a campsite owner, I want to optionally set a capacity for my lottery waitlist.

- The owner can leave the waitlist limit unlimited or enter a positive whole-number registration capacity.
- The chosen setting appears in the review and persists after reopening; invalid limits are rejected.
- With a limit, concurrent joins cannot exceed the number of active waiting entries permitted. With unlimited capacity, no artificial limit is applied.
- The entrant flow explains a full waitlist and can accept another join if a participant withdraws during registration. Coordinate participation feedback with issue #16.

### US 02.05.01

As a campsite owner, I want the system to automatically draw winners after the registration period ends.

- While the owner app is active, an eligible lottery is drawn automatically when registration has closed, without a draw-button press. Foreground resume also processes overdue draws.
- The owner has a manual fallback after registration closes. Early or cancelled draws are rejected with clear feedback.
- Eligible nonwithdrawn entries receive at most the configured number of winning opportunities; zero entrants and fewer entrants than slots are handled.
- Repeated, concurrent, or interrupted execution preserves already committed outcomes and finishes the same draw without selecting new winners.
- The UI shows drawing progress and exposes final outcomes and winner booking only after draw completion. Notification delivery is coordinated with issue #21.
- The app session used for the demonstration can actually execute the scheduled operations under the deployed configuration. No closed-app or server-side scheduling is required.

### US 02.09.01

As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery.

- The owner can open one of their lotteries and inspect its entrants, with enough profile information to distinguish participants and the relevant participation status.
- Active waiting entries are distinguished from withdrawn entries and completed draw outcomes; the displayed waiting count means current WAITING entries, not everyone who ever joined.
- Joining, withdrawing, and completed draw changes appear after refresh or observation; partially completed draws are shown as pending rather than final results.
- Loading, an empty list, and load failure are distinct. Retrying a failure retains the selected lottery.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Ownership and dates | A lottery contains campsites from one owner. Offered stay nights are separate from registration and winner-booking windows. One win permits one reservation. |
| Halfway baseline | Single-campsite lotteries with unlimited registration. Multi-campsite setup, optional capacity, and general editing are Final extensions. |
| Editing | At registration start, freeze allocations, windows, winner limits, and capacity. Title/description may still change. Cancelled lotteries cannot be edited. |
| Drawing | Automatic processing is required while the owner app is active, with manual fallback. Resume overdue/interrupted draws without changing committed outcomes; closed-app scheduling is not required. No replacement winner is selected after a decline. |
| Related work | Campsites supply offered nights; participation owns join/leave; booking owns reservations; notifications deliver the result. The actual owner session must be able to run due draws and resume delivery. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/14#issuecomment-6235496112).
