Prepared by [by-justin](https://github.com/by-justin) for [issue #14](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/14). Accepted for the Part 2 product backlog.

[Original issue submission](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/14#issuecomment-6235496112)

## Submitted proposal

[Backlog preparation issue #14](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/14) | Owner: @by-justin

## Estimation and completion conventions

Points estimate the complete story scope, including UI, application logic, persistence, integration, and verification. They are relative estimates, not days or a report of implementation progress. Risk describes uncertainty and integration exposure. Estimates and release choices are proposals for review.

Shared work is counted once: the basic lottery flow owns its wizard infrastructure, field stories cover their additional behavior, and multiple-campsite stories extend the single-campsite flows. Shared bootstrap, theme, identity, navigation shell, and notification delivery are coordinated dependencies rather than repeated estimates.

Halfway and Final identify the proposed functional release. Completing this Part 2 assignment means accepting the backlog document; it does not mean the application stories are complete. The combined Halfway scope must be agreed across all groups.

Verification includes domain and controller tests, Firebase Emulator tests for queries and transaction invariants, and automated UI interactions for the acceptance criteria.

## Agreed interpretation and proposed release

A lottery belongs to one owner and can include several of that owner’s campsites. Registration and winner booking windows are separate from offered stay nights. One win allows one reservation. The Q&A allows automatic draws only while the app is open and recommends a manual fallback.

Halfway proposes a working single-campsite lottery and draw with an owner participant list. Final adds multi-campsite configuration, editable lottery management, and optional registration capacity. The Halfway baseline uses unlimited registration capacity.

## Story summary

| Story | Points | Risk | Proposed release |
| --- | --- | --- | --- |
| US 02.04.01 | 8 | Medium | Halfway |
| US 02.04.02 | 5 | Medium | Final |
| US 02.04.03 | 2 | Low | Halfway |
| US 02.04.04 | 2 | Low | Halfway |
| US 02.04.05 | 2 | Low | Halfway |
| US 02.04.06 | 5 | Medium | Final |
| US 02.04.07 | 2 | Low | Final |
| US 02.05.01 | 8 | High | Halfway |
| US 02.09.01 | 3 | Medium | Halfway |

## US 02.04.01

As a campsite owner, I want to list my campsite in a lottery for a certain period.

Points: 8 | Risk: Medium | Proposed release: Halfway

Prototype screens: 11.01–11.03, 11.07, 12.12.

Acceptance criteria:

- The owner can create a draft with a title, description, one owned campsite, and nonempty offered stay nights, then review and publish it.
- Publication rejects missing or withdrawn stay-night allocations and unpublished campsites, with an actionable error and the draft preserved.
- A successfully published lottery appears in the owner list and entrant-facing lottery flow with the saved campsite and nights; reopening it shows the same data.
- Cancelling or failing a save does not display successful publication. Publication requires registration to start in the future.

## US 02.04.02

As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period.

Points: 5 | Risk: Medium | Proposed release: Final

Prototype screens: 11.02–11.03, 11.07.

Acceptance criteria:

- The owner can include two or more of their own campsites in one lottery and choose the offered nights independently for each campsite.
- The review and persisted lottery show the correct campsite/night allocations without duplicate campsite entries.
- Before configuration freezes, the owner can remove an allocation; a lottery with no allocations cannot be published.
- One entry participates in the lottery as a whole. Winners choose one campsite when booking; allocations from other owners are outside the agreed scope.

## US 02.04.03

As a campsite owner, I want to set a registration period.

Points: 2 | Risk: Low | Proposed release: Halfway

Prototype screens: 11.04, 11.07.

Acceptance criteria:

- The owner can select a registration opening and closing date/time, with the displayed timezone made explicit.
- Opening must precede closing. Invalid input explains the correction and remains editable without saving invalid values.
- The saved registration window survives reopening and is displayed consistently to entrants.
- Entrants may join at the opening boundary and cannot join at or after the closing boundary; participation integration is coordinated with issue #16.

## US 02.04.04

As a campsite owner, I want to set a booking period.

Points: 2 | Risk: Low | Proposed release: Halfway

Prototype screens: 11.05, 11.07.

Acceptance criteria:

- The owner can configure the period when winners may make a booking, separately from the campsite stay nights.
- Booking opens at or after registration closes and ends strictly after it opens; invalid windows cannot be saved.
- The saved window is shown in the review and winner flow. Booking is unavailable before opening, at or after closing, and before draw completion.
- Changing views or reopening the lottery preserves the configured times.

## US 02.04.05

As a campsite owner, I want to set the number of lottery winners.

Points: 2 | Risk: Low | Proposed release: Halfway

Prototype screens: 11.06–11.07.

Acceptance criteria:

- The owner can enter a positive whole number of maximum winners; blank, zero, negative, and non-whole values cannot be saved.
- The review and reopened lottery show the saved maximum.
- The draw selects at most this many eligible entrants. When there are fewer eligible entrants than slots, all eligible entrants win.

## US 02.04.06

As a campsite owner, I want to update my campsite lottery listing.

Points: 5 | Risk: Medium | Proposed release: Final

Prototype screens: 12.02, 12.05, 12.12.

Acceptance criteria:

- The owner can reopen their lottery, inspect its existing values, edit permitted fields, and save persistent changes.
- Drafts and published lotteries before registration starts permit configuration and allocation changes; at registration start those fields freeze.
- Title and description may still be edited after the configuration freezes, while cancelled lotteries remain uneditable.
- A failed or rejected save preserves the entered values, explains the failure, and does not show a false saved state. Existing entries and outcomes remain unchanged.

## US 02.04.07

As a campsite owner, I want to optionally set a capacity for my lottery waitlist.

Points: 2 | Risk: Low | Proposed release: Final

Prototype screens: 11.06–11.07, 06.12.

Acceptance criteria:

- The owner can leave the waitlist limit unlimited or enter a positive whole-number registration capacity.
- The chosen setting appears in the review and persists after reopening; invalid limits are rejected.
- With a limit, concurrent joins cannot exceed the number of active waiting entries permitted. With unlimited capacity, no artificial limit is applied.
- The entrant flow explains a full waitlist and can accept another join if a participant withdraws during registration. Coordinate participation feedback with issue #16.

## US 02.05.01

As a campsite owner, I want the system to automatically draw winners after the registration period ends.

Points: 8 | Risk: High | Proposed release: Halfway

Prototype screens: 12.06, 12.08–12.09, 06.11.

Acceptance criteria:

- While the owner app is active, an eligible lottery is drawn automatically when registration has closed, without a draw-button press. Foreground resume also processes overdue draws.
- The owner has a manual fallback after registration closes. Early or cancelled draws are rejected with clear feedback.
- Eligible nonwithdrawn entries receive at most the configured number of winning opportunities; zero entrants and fewer entrants than slots are handled.
- Repeated, concurrent, or interrupted execution preserves already committed outcomes and finishes the same draw without selecting new winners.
- The UI shows drawing progress and exposes final outcomes and winner booking only after draw completion. Notification delivery is coordinated with issue #21.
- The app session used for the demonstration can actually execute the scheduled operations under the deployed configuration. No closed-app or server-side scheduling is required.

## US 02.09.01

As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery.

Points: 3 | Risk: Medium | Proposed release: Halfway

Prototype screens: 12.02, 12.06, 12.10–12.11.

Acceptance criteria:

- The owner can open one of their lotteries and inspect its entrants, with enough profile information to distinguish participants and the relevant participation status.
- Active waiting entries are distinguished from withdrawn entries and completed draw outcomes; the displayed waiting count means current WAITING entries, not everyone who ever joined.
- Joining, withdrawing, and completed draw changes appear after refresh or observation; partially completed draws are shown as pending rather than final results.
- Loading, an empty list, and load failure are distinct. Retrying a failure retains the selected lottery.

## Dependencies and risk

- Issue #20: published owned campsites and offered calendar nights. Lottery allocation must reuse these facts rather than invent a second availability model.
- Issue #16: join/withdraw actions, eligibility, and entrant feedback. Share registration boundaries, active waiting counts, and outcomes.
- Issue #22 and shared session integration: real device identity, correct active role, Firebase initialization, and access to repository operations.
- Issue #21: draw-outcome inbox delivery and notifications; the draw owns outcomes and event creation, while notification presentation/delivery stays with that group.
- Issue #15: winner eligibility, booking windows, and one reservation per winning opportunity. Multiple-campsite release must align with US 01.04.02.
- Highest uncertainty: scheduling/resuming draws through a real configured foreground app session.
- Proposed modification policy: structural configuration freezes at registration start; description/title can still change. No automatic replacement winner is required by this proposal.

## Suggested implementation order

Start with shared bootstrap and campsite prerequisites; build the basic wizard with its registration/booking/winner fields; connect entrant participation and owner participant observation; wire automatic/manual draws; verify the winner-to-booking path. Add Final extensions after that path works.

## References

- [Original requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md).
- [Part 2 backlog requirements](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/01_prep.md).
- [Relevant UI illustrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows) and [interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/).

Estimates, release choices, and acceptance criteria are submitted for review.

## Acceptance

Accepted by @by-justin for issue #14. The submitted stories, numeric estimates, acceptance criteria, and proposed releases are retained.

Halfway/Final selections remain subject to coordination across the team. Closing this issue completes backlog preparation; it does not mark the application features implemented.
