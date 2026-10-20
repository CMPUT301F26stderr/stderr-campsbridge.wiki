Prepared by [BlerTNN](https://github.com/BlerTNN) for [issue #16](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/16). Accepted with the review amendments below.

[Original attached submission](https://github.com/user-attachments/files/33684660/lottery-participation-backlog.md)

## Submitted proposal

# Product Backlog: Lottery Participation

**Issue:** [#16 — Backlog: Lottery participation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/16)  
**Status:** Planning proposal for review; these estimates do not claim the UI stories are implemented.

## Scope and estimation basis

This backlog covers the four active lottery participation stories listed in issue #16. Estimates represent the remaining effort to complete and verify each story from the current codebase. Lottery domain models, repository operations, Firestore transactions, and Firebase integration tests already exist. Lottery screens, controllers, and navigation remain placeholders, so the estimates include user-facing integration and verification rather than rebuilding the persistence layer.

The proposed Halfway group delivers the entrant path to discover an eligible lottery, join, and manage waitlist membership using the existing Firebase-backed repository. The decline flow is proposed for Final because it must coordinate with booking eligibility and the reservation state. This is a proposal for the combined team release plan; the team lead should confirm that the complete Halfway scope is roughly half of the project requirements and has server connectivity.

## Story summary

| ID | Story points | Risk | Proposed release | Estimate rationale |
| --- | ---: | --- | --- | --- |
| US 01.01.06 | 3 | Medium | Halfway | Connect the campsite details entry point to lottery state and the existing join operation; coordinate with Discovery/QR navigation. |
| US 01.02.01 | 2 | Medium | Halfway | Revised from the provisional 3-point example: transactional membership, capacity checks, idempotence, and Firebase verification already exist; remaining work is UI/controller integration and user-visible state/error handling. |
| US 01.02.02 | 2 | Low | Halfway | The withdrawal operation and persistence tests exist; remaining work is confirmation, UI state updates, and failure feedback. |
| US 01.04.03 | 2 | Medium | Final | Decline persistence and booking-window checks exist, but the UI must coordinate with Booking so an already-used win cannot be declined. |
| **Total** | **9** |  |  | Story points are a relative estimate for this scope, not a time estimate. |

## Backlog items

### US 01.01.06

> As an entrant, I want to join an active lottery from the campsite details screen.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - The campsite details screen shows the relevant active lottery and its registration state.
  - When registration is open, the entrant can start joining from the campsite details screen; the app shows success only after the repository operation succeeds.
  - After joining, the screen reflects the joined state, including after leaving and reopening the screen.
  - If registration is not open, the lottery is inactive, or the operation fails, the app explains why and does not show a successful join.
- **Dependencies:** Discovery/campsite details owns the entry route; Lottery owns membership and capacity; the QR flow may navigate to the same details screen but QR scanning itself is outside this story.

### US 01.02.01

> As an entrant, I want to join the waiting list for a campsite lottery.

- **Story points:** 2 (**revised from the provisional 3-point example**)
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - Joining succeeds only for a published lottery while its registration window is open and its configured waitlist capacity has not been reached.
  - A successful join is visible in the entrant's lottery list and remains visible after the screen is reopened.
  - Repeated join attempts do not create duplicate entries or increment the waiting count more than once.
  - A closed or inactive lottery, full waitlist, or repository failure produces clear feedback without falsely reporting success.
- **Estimate correction:** `LotteryRepository.join` and its Firestore implementation already enforce entrant role, registration window, waitlist capacity, and idempotent membership in a transaction. Existing Firebase integration tests cover repeated joins, withdrawal/rejoin, capacity, and closed registration. The remaining effort is the missing UI/controller flow and its verification, so 2 points is more appropriate than the example's provisional 3; Medium risk remains for reactive state and error handling.

### US 01.02.02

> As an entrant, I want to leave the waiting list for a campsite lottery.

- **Story points:** 2
- **Risk:** Low
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - A waiting entrant can choose to leave from the lottery or joined-entry view and is asked to confirm before withdrawal.
  - Cancelling the confirmation keeps the entry in the waiting state.
  - Confirming withdrawal removes the entry from the waiting count and shows the withdrawn state after the screen is reopened.
  - Repeating a withdrawal does not decrement the count twice; a withdrawn entrant can rejoin only while registration is open.
  - If withdrawal fails, the app keeps the last confirmed state and explains that the change did not complete.
- **Dependencies:** Lottery owns the membership update. Rejoining is allowed during registration according to the existing repository contract and design.

### US 01.04.03

> As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me.

- **Story points:** 2
- **Risk:** Medium
- **Proposed release:** Final
- **Acceptance criteria:**
  - An entrant with an unused winning opportunity can choose Decline during the booking window and sees a confirmation prompt.
  - Cancelling the prompt leaves the winning opportunity unchanged.
  - Confirming decline records a declined outcome that remains visible after reopening the lottery history/details.
  - The app does not allow a non-winner, an expired/closed opportunity, or an entrant with an existing reservation to decline; it explains the unavailable action.
  - A failed decline does not display a completed/declined state.
- **Dependencies:** Lottery owns winner outcomes and the decline operation; Booking owns reservation creation. The repository already rejects decline after the win has been used to create a reservation. Coordinate UI state and confirmation with the Booking flow.

## Optional WOW scope

The broader problem description lists a **Reservation map** as optional WOW work. It is not one of the active stories in issue #16, so this proposal assigns it no story points or release. It must remain separate from the mandatory lottery participation acceptance criteria and must not be counted toward required Halfway coverage.

## Assumptions and decisions for team agreement

1. **Declined-win replacement:** The Q&A leaves replacement selection to the team. This proposal keeps the current behavior: decline marks that entrant's opportunity as declined and does not automatically select a replacement winner.
2. **Participation in overlapping lotteries:** The Q&A leaves this rule to the team. This proposal permits independent membership in each lottery; the current repository keys an entry by lottery and account.
3. **Halfway scope:** The three joining/membership stories above are proposed for Halfway, subject to the team lead's review of the combined project scope. The existing repository provides Firebase connectivity, but this issue's UI work still needs to demonstrate that connection.
4. **Terminology:** “Active lottery” means published, not cancelled or drawn, and currently inside its registration window. Registration opens inclusively and closes exclusively, matching `LotteryConfiguration`.
5. **Scope boundary:** Lottery draw selection and notifications are dependencies, not work estimated by these stories. QR scanning, campsite discovery, reservation creation, and the broader booking UI remain owned by their respective feature work.

## Evidence reviewed

- [Issue #16 and its provisional US 01.02.01 example](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/16)
- [Project problem description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html) — product scenario and original story text.
- [Project Part 2 deliverables](https://ualberta-cmput301.github.io/projects/project_part2.html) — backlog fields: story points, risk, numbering, and Halfway designation.
- [Project Part 3 Halfway checkpoint](https://ualberta-cmput301.github.io/projects/project_part3.html) — approximately half the requirements and some server connectivity.
- [`doc/00_requirements.md`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md) — original requirements and Lottery/Booking Q&A, especially booking access, decline deadlines, replacement winners, and overlapping lotteries.
- [Lottery and Booking UI designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking) — entry, join/leave confirmation, registration-closed, waitlist-full, winning, expired, and declined states.
- [`OWNERSHIP.md`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md) — Lottery owns membership/capacity/outcomes; Booking owns reservations.
- [`Lottery.kt`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/lottery/Lottery.kt) and [`LotteryRepository.kt`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/lottery/LotteryRepository.kt) — current lifecycle, entry-state, join, withdraw, and decline contracts.
- [`FirestoreLotteryRepository.kt`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/data/lottery/FirestoreLotteryRepository.kt) — transactional membership/capacity checks and decline eligibility.
- [`WaitlistRepositoryTest.kt`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/test/java/io/github/CMPUT301F26stderr/campsbridge/integration/firebase/lottery/WaitlistRepositoryTest.kt) and [`WinningOpportunityTest.kt`](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/test/java/io/github/CMPUT301F26stderr/campsbridge/integration/firebase/lottery/WinningOpportunityTest.kt) — current repository-level verification.

---

**Review requested:** @by-justin, please review the estimates, proposed release grouping, and the two team decisions above. These are planning estimates; they do not report the UI stories as completed.


## Review amendments

Accepted by @by-justin for issue #16. These amendments supplement the submitted proposal; its original descriptions, acceptance criteria, estimates, and release proposals above are retained.

### Estimation basis

Use the complete story scope when comparing estimates across backlog groups: UI, application logic, persistence, integration, and verification. Existing code is useful implementation context and is not a reason to exclude those responsibilities from the story. The submitted numeric estimates are accepted as recorded; they are not silently replaced with new values.

### US 01.01.06: campsite entry behavior

Add the following acceptance criteria:

- If no eligible lottery exists, campsite details explains that joining is unavailable.
- If several eligible lotteries exist, the entrant chooses which lottery to join.
- Existing membership is shown without creating another entry.

This story owns the campsite-to-lottery entry and navigation behavior. US 01.02.01 owns the shared membership operation; estimate that operation once.

### US 01.02.02: withdrawal and rejoining

Add the following acceptance criteria:

- Withdrawal is permitted only during registration. At or after registration closes, reject the operation with clear feedback and preserve the confirmed membership and waiting count.
- Rejoining requires registration to remain open and any configured waitlist capacity to have space.

### Release dependency: waitlist capacity

Align with issue #14: Halfway proposes unlimited registration; configurable waitlist limits and their full-waitlist feedback are proposed for Final. Retain the complete capacity-related acceptance criteria in this backlog and apply them when that configuration is released. The combined team release plan remains subject to agreement across groups.

### Optional scope

No optional WOW work is assigned to this group. The Reservation Map paragraph in the original submission is an exclusion note; reservation-map planning belongs to the reservation-management group.
