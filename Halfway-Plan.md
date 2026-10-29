Plan for the Part 3 Halfway checkpoint, October 25 to November 6, 2026. The [Product backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog#part-3-halfway-checkpoint-november-6) defines feature scope; the [Part 3 requirements](https://ualberta-cmput301.github.io/projects/project_part3.html) define submission deliverables.

Dates below are planned merge or acceptance targets. [Issues](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues) and the [Project](https://github.com/orgs/CMPUT301F26stderr/projects/3) record actual status, blockers, reviews, and results. B/H/U/D/Q/R/S references link to the assigned issues below. Native issue dependencies record blockers; helpers become Ready only after their baseline is accepted and their refreshed handoff is supplied.

## Timeline

One shared date axis shows baseline merges, every individual helper, all six UML packages, meetings, and acceptance dates. Each helper bar includes implementation, review, and merge; its baseline must be accepted before work starts. Bars extend to the start of the day after the final working day. Tables below identify dependencies and acceptance criteria.

Green **Done** items are accepted; yellow **Ready** items have their prerequisites and, for helpers, their handoff available. **Handoff pending** means the baseline is accepted but the prepared task branch is still required. Labels include the status; use the issue links in the tables below. Colors reflect the current Project status; dates remain planned targets.

B1–B4 and the completed H01/H04/H07 helpers remain accepted. [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30) and [B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31) are reopened after [withdrawing their publication](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/90), so their implementation can be divided into smaller team-owned tasks. B5 is Ready for that breakdown; B6 and downstream B7/B8/B9 are Blocked. H09/H10/H11 are Blocked; their old handoff branches are reference material only. H02/H03 and H05/H06/H08 retain their existing handoffs. Revised implementation scopes and assignments are pending; the dates below remain planning targets.

```mermaid
%%{init: {"themeVariables":{"doneTaskBkgColor":"#bbf7d0","doneTaskBorderColor":"#15803d","activeTaskBkgColor":"#fef08a","activeTaskBorderColor":"#a16207"}}}%%
gantt
    title Part 3 Halfway checkpoint
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 1day
    todayMarker off
    section Baseline merges - Justin
    B0 Shared foundation (Done) :milestone, done, b0, 2026-10-25, 0d
    B1 Accounts and profiles (Done) :milestone, done, b1, 2026-10-26, 0d
    B2 Campsite setup (Done) :milestone, done, b2, 2026-10-26, 0d
    B3 Discovery (Done) :milestone, done, b3, 2026-10-27, 0d
    B4 Lotteries (Done) :milestone, done, b4, 2026-10-27, 0d
    B5 Inbox and saved reservations (Ready) :milestone, active, b5, 2026-10-28, 0d
    B6 Booking (Blocked) :milestone, b6, 2026-10-28, 0d
    B7 Reservation management (Blocked) :milestone, b7, 2026-10-29, 0d
    B8 Alerts (Blocked) :milestone, b8, 2026-10-29, 0d
    B9 Administration (Blocked) :milestone, b9, 2026-10-30, 0d

    section Helpers - Jingchao
    H01 Display name (Done) :done, h01, 2026-10-26, 2d
    H02 Email and phone (Ready) :active, h02, 2026-10-27, 2d
    H20 Image text match            :h20, 2026-10-31, 1d
    H21 Image ordering              :h21, 2026-11-01, 1d
    H22 Audience account IDs        :h22, 2026-11-02, 1d

    section Helpers - Yan
    H03 Availability differences (Ready) :active, h03, 2026-10-26, 3d
    H09 Inbox ordering (Blocked) :h09, 2026-10-29, 2d
    H17 Event type filter           :h17, 2026-10-31, 1d
    H18 Event text match            :h18, 2026-11-01, 1d
    H19 Event ordering              :h19, 2026-11-02, 1d

    section Helpers - Aron
    H04 Campsite ordering (Done) :done, h04, 2026-10-26, 2d
    H05 Campsite text match (Ready) :active, h05, 2026-10-28, 2d
    H06 Guest capacity (Ready) :active, h06, 2026-10-29, 2d
    H15 Profile role filter         :h15, 2026-10-31, 2d
    H16 Profile text match          :h16, 2026-11-01, 2d

    section Helpers - Yuduo
    H07 Lottery windows (Done) :done, h07, 2026-10-27, 2d
    H11 Available booking nights (Blocked) :h11, 2026-10-29, 2d
    H12 Reservation category        :h12, 2026-10-31, 1d
    H13 Reservation ordering        :h13, 2026-11-01, 1d

    section Helpers - Jixin
    H08 Participant state filter (Ready) :active, h08, 2026-10-27, 2d
    H10 Unread count (Blocked) :h10, 2026-10-29, 2d
    H23 Recipient facts             :h23, 2026-10-31, 2d
    H24 Audience ordering           :h24, 2026-11-01, 2d

    section UML drafts
    U1 Accounts and session - Justin (Done) :done, u1, 2026-10-26, 1d
    U2 Campsites and images - Jingchao (Ready) :active, u2, after u1, 2d
    U3 Discovery and availability - Yan (Ready) :active, u3, after u1, 3d
    U4 Lotteries - Yuduo (Ready) :active, u4, after u1, 3d
    U5 Booking and payments - Aron (Ready) :active, u5, after u1, 4d
    U6 Notifications and admin - Jixin (Done) :done, u6, after u1, 4d

    section Meetings
    S1 Sprint planning              :milestone, plan1, 2026-10-28, 0d
    S1 Team checkpoint              :milestone, checkpoint, 2026-10-30, 0d
    S2 Sprint planning              :milestone, plan2, 2026-11-02, 0d
    S2 Full-team rehearsal          :milestone, rehearsal, 2026-11-04, 0d
    S2 Candidate review             :milestone, review, 2026-11-05, 0d
    section Acceptance
    D1 Feedback review (Done) :milestone, done, d1, 2026-10-30, 0d
    Q2 First connected core journey :milestone, core, 2026-10-30, 0d
    All helpers merged              :milestone, helpers, 2026-11-02, 0d
    Q1 Automated checks accepted    :milestone, q1, 2026-11-03, 0d
    Q2 Device journey accepted      :milestone, q2, 2026-11-03, 0d
    R1 Deliverables reconciled      :milestone, reconcile, 2026-11-04, 0d
    R1 Release candidate            :milestone, r1, 2026-11-05, 0d
    R2 Submission                   :milestone, r2, 2026-11-06, 0d
```

Justin coordinates baseline integration and final verification. B5/B6 will be implemented through smaller team-owned tasks; each task must define its production scope, tests and permitted files before work starts. U1 establishes the UML example for the other five packages; all diagrams are reconciled with merged code on November 4. All six attend meetings and rehearsal; Sprint records and R1 record confirmed lab/demo arrangements and the submission cutoff.

A member can begin the next task while the previous PR is in review only on a separate task branch. Keep unrelated work out of an open PR on the personal branch.

[H07 #41](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/41) is integrated through [PR #84](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/84), with [final PR verification](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/runs/40590487897) passed. [U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63) is accepted and published with both views on the [UML diagrams page](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Diagrams#u6-notifications-inbox-and-administration); its B9 content remains planned until that baseline is accepted.

## Delivery and dependency rules

- Justin owns architecture, integration and review. B5/B6 implementation will be shared through smaller team-owned tasks covering production behavior, with explicit boundaries and tests. The task breakdown and assignees must be agreed before implementation resumes; existing helper assignments remain tracked separately.
- A baseline delivers buildable application paths, themed previews, matching tests, and explicit pending helper boundaries. Mandatory CI passes before merge. Its closure clears the baseline dependency; each helper becomes Ready after its prepared handoff is supplied.
- Each helper issue includes the original relevant user-story IDs and descriptions, permitted files, exact contract, completed example, implementation steps, initially failing contract tests, coverage command, and production integration point. Justin prepares the handoff against the accepted baseline and reviews the result.
- The [task development guide](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Task-Development) defines the local examples and acceptance workflow. Initially failing exercise tests stay on the task branch until the implementation passes. Each small helper's executable source has a 100% line/branch coverage target; application and platform verification use the meaningful behavioral checks in [Testing and demo](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo).
- A helper's baseline dependency prevents implementation from starting early. Documentation can be drafted while its final acceptance depends on later verification. Independent tasks do not acquire dependencies merely because they share an owner.
- A user story is complete after its required helpers are integrated and its actual application behavior is verified. A baseline merge alone does not establish story completion.
- Follow [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing): one focused PR per personal branch, review, passing checks, merge commit, and synchronization with main. Raise blockers in the issue promptly and update affected target dates together.

## Baseline issues

Baseline issues track integration under **Justin (@by-justin)**. B5/B6 will have smaller implementation tasks owned by team members; those task assignments are pending. Dates include implementation, verification, review and merge. Independent batches may merge earlier when accepted.

| ID | Merge target | Deliverable | Blocked by | Unlocks |
| --- | --- | --- | --- | --- |
| [B0 #25](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/25) | Oct 25 | Shared testing, Material theme/components, bootstrap, navigation, image handling, calendar, shared data/domain contracts, and offline development support. | None | [B1 #26](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/26), common development environment. |
| [B1 #26](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/26) | Oct 26 | M1 onboarding/profile editors, policies, and profile-photo integration. | [B0 #25](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/25) | [H01 #35](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/35), [H02 #36](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/36), [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27). |
| [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27) | Oct 26 | M2a owner inventory, campsite setup, location, draft/publication, availability editing, and hosting entry. | [B0 #25](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/25), [B1 #26](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/26) | [H03 #37](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/37), [H04 #38](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/38), [B3 #28](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/28), [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29), [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34). |
| [B3 #28](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/28) | Oct 27 | M2b discovery, applied filters, and shared campsite details. Reuse campsite ordering across owner and discovery views. | [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27) | [H05 #39](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/39), [H06 #40](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/40), [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29). |
| [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29) | Oct 27 | M3a lottery setup/publication, participant views, join/leave, foreground draws, and manual fallback. | [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27), [B3 #28](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/28) | [H07 #41](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/41), [H08 #42](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/42), [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30), [B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31). |
| [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30) | Oct 28 | M3b Inbox, event context, and saved reservation/payment readers. | [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29) | [H09 #43](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/43), [H10 #44](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/44), [B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31), [B8 #33](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/33), [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34). |
| [B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31) | Oct 28 | M3c booking wizard, confirmation, and uncertain-result recovery. | [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29), [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30) | [H11 #45](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/45), [B7 #32](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/32). |
| [B7 #32](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/32) | Oct 29 | M3d active reservation lists, entrant cancellation, owner rejection, refunds, and released nights. | [B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31) | [H12 #46](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/46), [H13 #47](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/47). |
| [B8 #33](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/33) | Oct 29 | M4a saved notification preference, Android permission/channel/alerts, and cold/warm notification entry. | [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30) | [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64), [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65). |
| [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Oct 30 | M4b read-only profile/campsite/image browsing, notification logs, and recorded audience inspection. | [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27), [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30) | [H15 #48](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/48) through [H24 #57](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/57). |

## Helper issues

Work windows include implementation, review, and merge. Aron is @Guy1000; Yuduo is @BlerTNN; Yan is @SheepishYan; Jingchao is @justinjyc1123; Jixin is @Jixin521. Justin reviews helper integration. Existing exercise IDs are retained where applicable.

| ID | Owner | Function or contract | Blocked by | Work window |
| --- | --- | --- | --- | --- |
| [H01 #35](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/35) | Jingchao | F01 display-name input. | [B1 #26](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/26) | Oct 26–27 |
| [H02 #36](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/36) | Jingchao | F02 optional email and phone input. | [B1 #26](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/26) | Oct 27–28 |
| [H03 #37](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/37) | Yan | F08 remaining availability differences. | [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27) | Oct 26–28 |
| [H04 #38](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/38) | Aron | F11 campsite ordering. | [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27) | Oct 26–27 |
| [H05 #39](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/39) | Aron | F09 campsite text matching. | [B3 #28](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/28) | Oct 28–29 |
| [H06 #40](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/40) | Aron | F10 guest-capacity matching. | [B3 #28](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/28) | Oct 29–30 |
| [H07 #41](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/41) | Yuduo | F13 lottery-window validation. | [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29) | Oct 27–28 |
| [H08 #42](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/42) | Jixin | Participant-state filtering. | [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29) | Oct 27–28 |
| [H09 #43](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/43) | Yan | F19 Inbox ordering. | [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30) | Oct 29–30 |
| [H10 #44](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/44) | Jixin | F20 unread count. | [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30) | Oct 29–30 |
| [H11 #45](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/45) | Yuduo | F15 available booking nights. | [B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31) | Oct 29–30 |
| [H12 #46](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/46) | Yuduo | F17 reservation category. | [B7 #32](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/32) | Oct 31 |
| [H13 #47](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/47) | Yuduo | F18 reservation ordering. | [B7 #32](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/32) | Nov 1 |
| [H15 #48](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/48) | Aron | F12 profile-role filtering. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Oct 31–Nov 1 |
| [H16 #49](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/49) | Aron | Profile text matching. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Nov 1–2 |
| [H17 #50](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/50) | Yan | Notification-log type filtering. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Oct 31 |
| [H18 #51](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/51) | Yan | Notification-log text matching. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Nov 1 |
| [H19 #52](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/52) | Yan | Notification-event ordering. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Nov 2 |
| [H20 #53](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/53) | Jingchao | Image-target text matching. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Oct 31 |
| [H21 #54](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/54) | Jingchao | Image-target ordering. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Nov 1 |
| [H22 #55](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/55) | Jingchao | Merge account IDs needed for audience lookup. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Nov 2 |
| [H23 #56](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/56) | Jixin | Classify supplied recorded recipient facts. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Oct 31–Nov 1 |
| [H24 #57](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/57) | Jixin | Audience ordering. | [B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) | Nov 1–2 |

H14 is retired: reservation campsite filtering is already implemented. Keep its behavior and verify it through the existing list tests. H15–H24 are assigned against B9; their supplied-value contracts are defined in the issues. B9 must freeze the types, callers, tests and examples before their handoffs become Ready. They operate on supplied values; Firestore reads, transaction invariants, Android APIs, and uncertain-operation recovery remain baseline responsibilities. Reuse existing completed behavior when it already satisfies a contract.

## UML packages

Each member owns two focused class diagrams: domain/persistence and UI/control. Include key attributes, methods, relationships, and cardinalities. Check the related CRC responsibilities and update them where necessary. Keep full definitions in the owning diagram and refer to shared classes by name elsewhere.

| ID | Owner | Draft window / target | Scope | Draft prerequisite / final comparison |
| --- | --- | --- | --- | --- |
| [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) | Justin | Oct 26 | Accounts, onboarding, session state, dependency wiring and local progress. Both UML views establish the example. | Agreed interfaces/CRC; compare [B0 #25](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/25)/[B1 #26](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/26) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U2 #59](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/59) | Jingchao | Oct 27–28 | Campsite creation, images, location and publication ownership. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U3 #60](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/60) | Yan | Oct 27–29 | Discovery, campsite details and availability. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27)/[B3 #28](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/28) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U4 #61](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/61) | Yuduo | Oct 27–29 | Lottery configuration, participation and draws. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U5 #62](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/62) | Aron | Oct 27–30 | Booking, reservations and simulated payments. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30)/[B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31)/[B7 #32](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/32) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63) | Jixin | Oct 27–30 | Notifications, Inbox and read-only administration. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30)/[B8 #33](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/33)/[B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |

Each package includes a domain/persistence class diagram and a UI/control class diagram, with references to the existing screen mockups. The [UML package contracts and U1 example](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Packages) name the required types, relationships, boundaries and acceptance criteria.

## Deliverables and verification

Justin owns documentation, backlog and storyboard updates, automated verification, the connected-device journey, demo preparation, and release coordination. Each member maintains their helper code and UML package and responds to review. Dates below are acceptance targets; administrative preparation can proceed alongside implementation.

The assigned issues and Project provide the task register. Course-date confirmation is included in R1 and sprint records; final deliverable reconciliation is included in R1.

| ID | Acceptance target | Deliverable | Dependencies |
| --- | --- | --- | --- |
| [D1 #66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66) | Oct 30 | Verify evidence addressing Part 2 feedback: dynamic tracking, visual storyboard sequences, concise Wiki, and selected WOW scope. | Existing feedback and supporting deliverable references. |
| [D2 #67](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/67) | Nov 4 | Update story-level Halfway completion, remaining work, and acceptance evidence in the backlog. Confirm verified coverage of about half the requirements. | [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) and [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) for final acceptance. |
| [D3 #68](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/68) | Nov 4 | Reconcile existing mockups and ordered storyboard sequences with delivered UI, transitions, requirement IDs, and shared style decisions. | Delivered baselines and [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65). |
| [D4 #69](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/69) | Nov 4 | Audit source-file introductions, KDoc, outstanding issues, realistic test data, verification instructions, software credits, and applicable library approvals. | [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) and final merged source/tests. |
| [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) | Nov 3 | Record passing lint/build, model/controller tests, Firebase invariants, Compose/platform and relevant intent tests, and scoped helper coverage. Report unavailable checks. | [B0 #25](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/25)–[B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) and all active helper tasks for final acceptance. |
| [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) | Core pass Oct 30; final pass Nov 3 | Run the real Firebase-connected, multi-account device journey, including configured maps and confirmed saved records. | First pass: [B1 #26](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/26)–[B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31) and [H01 #35](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/35)–[H11 #45](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/45). Final pass: all baselines and helpers. |
| [D5 #70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70) | Nov 4 | Prepare demo steps, sample records, actor handoffs, and setup/recovery instructions. All six rehearse and understand their contribution. | [B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31) for preparation; [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) for final rehearsal. |
| [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) | Reconcile Nov 4; accept Nov 5 | Reconcile final UML, backlog, storyboard, documentation, feedback, tests and sprint records; accept the candidate APK/revision and clean-build instructions. Confirm submission, lab/demo and assessment arrangements from published information or the TA. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58)–[U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63), [D1 #66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66)–[D5 #70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70), [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64), [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) and required sprint/rehearsal records. |
| [R2 #74](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/74) | Nov 6, by course cutoff | Submit and verify the intended source version and deliverable links are available to the TA. | [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) and confirmed course cutoff. |

Q2 uses the Firebase-connected build. Its core flow is owner campsite/photo/nights → lottery → two entrant joins → draw and winner/loser Inbox → winner booking/terms/simulated payment → saved reservation. The final pass adds both active lists, entrant cancellation and a separate owner rejection, refunds/released nights, admin inspection, profile reopening, and notification preference/entry.

## Meetings and sprint records

Justin facilitates as scrum master. The named recorder maintains the dated plan, attendance, decisions, accepted stories, evidence links, blockers, and carryovers in [Meeting notes](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes). Planned meetings become attendance records after they occur.

| Issue / date | Recorder | Participants | Agenda / outcome |
| --- | --- | --- | --- |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), Oct 28, 45 minutes | Yan | All six | Sprint plan for Oct 28–Nov 1: story commitments, owners, baseline dependencies, test/branch walkthrough, and agreed availability. |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), assigned lab during Oct 26–Nov 1 | Yan | All six and TA mentor | Review completed user stories, demonstrate current work, and record TA feedback and follow-ups. The sprint record confirms the lab time. |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), Oct 30, 30 minutes | Yan | All six | Check baseline availability, initial accepted contributions, UML drafts, connected core results, and every remaining named commitment. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 2, 30 minutes | Jixin | All six | Sprint plan through submission: helper completion, verification owners, remaining blockers, deliverable acceptance, and release responsibilities. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), assigned lab during Nov 2–6 | Jixin | All six and TA mentor | Review completed stories and carryovers, demonstrate the connected app, and record TA feedback. The sprint record confirms the lab time. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 4, 45 minutes | Jixin | All six | Rehearse the device journey, actor handoffs, and setup; record failures and assign corrections. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 5, 20 minutes | Jixin | All six | Review candidate evidence and known limitations; confirm submission and demo responsibilities. |

Members keep issue updates current between meetings: accepted work, next step, blocker, and PR/evidence link. October 30 records both completed contributions and assignments through submission. All required helpers target November 2, verification November 3, deliverable reconciliation November 4, and the accepted candidate November 5.

R1 and the sprint records also record the course's post-submission Part 3 demonstration and individual assessment arrangements. All six attend the assigned demo and each member submits their own assessment by the course deadline.
