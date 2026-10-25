Plan for the Part 3 Halfway checkpoint, October 25 to November 6, 2026. The [Product backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog#part-3-halfway-checkpoint-november-6) defines feature scope; the [Part 3 requirements](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-3-Requirements) define submission deliverables.

Dates below are planned merge or acceptance targets. [Issues](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues) and the [Project](https://github.com/orgs/CMPUT301F26stderr/projects/2) record actual status, blockers, reviews, and results. B/H/U/D/Q/R/S/C references are planning IDs; replace them with issue links when the tasks are created.

## Timeline

One shared date axis shows baseline merges, every individual helper, all six UML packages, meetings, and acceptance dates. Each helper bar includes implementation, review, and merge; its baseline must be accepted before work starts. Bars extend to the start of the day after the final working day. Tables below identify dependencies and acceptance criteria.

```mermaid
gantt
    title Part 3 Halfway checkpoint
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 1day
    todayMarker off
    section Baseline merges - Justin
    B0 Shared foundation            :milestone, b0, 2026-10-25, 0d
    B1 Accounts and profiles        :milestone, b1, 2026-10-26, 0d
    B2 Campsite setup               :milestone, b2, 2026-10-26, 0d
    B3 Discovery                    :milestone, b3, 2026-10-27, 0d
    B4 Lotteries                    :milestone, b4, 2026-10-27, 0d
    B5 Inbox and saved reservations :milestone, b5, 2026-10-28, 0d
    B6 Booking                      :milestone, b6, 2026-10-28, 0d
    B7 Reservation management       :milestone, b7, 2026-10-29, 0d
    B8 Alerts                       :milestone, b8, 2026-10-29, 0d
    B9 Administration               :milestone, b9, 2026-10-30, 0d

    section Helpers - Jingchao
    H01 Display name                :h01, 2026-10-26, 2d
    H02 Email and phone             :h02, 2026-10-27, 2d
    H20 Image text match            :h20, 2026-10-31, 1d
    H21 Image ordering              :h21, 2026-11-01, 1d
    H22 Audience account IDs        :h22, 2026-11-02, 1d

    section Helpers - Yan
    H03 Availability differences    :h03, 2026-10-26, 3d
    H09 Inbox ordering              :h09, 2026-10-29, 2d
    H17 Event type filter           :h17, 2026-10-31, 1d
    H18 Event text match            :h18, 2026-11-01, 1d
    H19 Event ordering              :h19, 2026-11-02, 1d

    section Helpers - Aron
    H04 Campsite ordering           :h04, 2026-10-26, 2d
    H05 Campsite text match         :h05, 2026-10-28, 2d
    H06 Guest capacity              :h06, 2026-10-29, 2d
    H15 Profile role filter         :h15, 2026-10-31, 2d
    H16 Profile text match          :h16, 2026-11-01, 2d

    section Helpers - Yuduo
    H07 Lottery windows             :h07, 2026-10-27, 2d
    H11 Available booking nights    :h11, 2026-10-29, 2d
    H12 Reservation category        :h12, 2026-10-31, 1d
    H13 Reservation ordering        :h13, 2026-11-01, 1d

    section Helpers - Jixin
    H08 Participant state filter    :h08, 2026-10-27, 2d
    H10 Unread count                :h10, 2026-10-29, 2d
    H14 Reservation campsite filter :h14, 2026-10-31, 1d
    H23 Recipient facts             :h23, 2026-10-31, 2d
    H24 Audience ordering           :h24, 2026-11-01, 2d

    section UML drafts
    U1 Bootstrap - Justin           :u1, 2026-10-26, 1d
    U2 Accounts and images - Jingchao :u2, after u1, 2d
    U3 Campsites and discovery - Yan :u3, after u1, 3d
    U4 Lotteries - Yuduo            :u4, after u1, 3d
    U5 Booking and payments - Aron  :u5, after u1, 4d
    U6 Notifications and admin - Jixin :u6, after u1, 4d

    section Meetings
    S1 Sprint planning              :milestone, plan1, 2026-10-28, 0d
    S1 Team checkpoint              :milestone, checkpoint, 2026-10-30, 0d
    S2 Sprint planning              :milestone, plan2, 2026-11-02, 0d
    S2 Full-team rehearsal          :milestone, rehearsal, 2026-11-04, 0d
    S2 Candidate review             :milestone, review, 2026-11-05, 0d
    section Acceptance
    D1 Feedback review              :milestone, d1, 2026-10-30, 0d
    Q2 First connected core journey :milestone, core, 2026-10-30, 0d
    All helpers merged              :milestone, helpers, 2026-11-02, 0d
    Q1 Automated checks accepted    :milestone, q1, 2026-11-03, 0d
    Q2 Device journey accepted      :milestone, q2, 2026-11-03, 0d
    D6 Deliverables reconciled      :milestone, d6, 2026-11-04, 0d
    R1 Release candidate            :milestone, r1, 2026-11-05, 0d
    R2 Submission                   :milestone, r2, 2026-11-06, 0d
```

Justin owns baseline delivery and final verification. U1 establishes the UML example for the other five packages; all diagrams are reconciled with merged code on November 4. All six attend meetings and rehearsal; C0 records exact lab times and the submission cutoff.

A member can begin the next task while the previous PR is in review only on a separate task branch. Keep unrelated work out of an open PR on the personal branch.

## Delivery and dependency rules

- Justin owns the baseline UI, controllers, repository integration, navigation, and tests. Yuduo provides technical review; the relevant feature owner checks its visible behavior.
- A baseline delivers buildable application paths, themed previews, matching tests, and explicit pending helper boundaries. Mandatory CI passes before merge. Its closure unlocks the dependent helper issues.
- Each helper issue includes the original relevant user-story IDs and descriptions, permitted files, exact contract, completed example, implementation steps, initially failing contract tests, coverage command, and production integration point. Justin prepares the handoff against the accepted baseline and reviews the result.
- Initially failing exercise tests stay on the task branch until the implementation passes. Each small helper's executable source has a 100% line/branch coverage target; application and platform verification use the meaningful behavioral checks in [Testing and demo](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo).
- A helper's baseline dependency prevents implementation from starting early. Documentation can be drafted while its final acceptance depends on later verification. Independent tasks do not acquire dependencies merely because they share an owner.
- A user story is complete after its required helpers are integrated and its actual application behavior is verified. A baseline merge alone does not establish story completion.
- Follow [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing): one focused PR per personal branch, review, passing checks, merge commit, and synchronization with main. Raise blockers in the issue promptly and update affected target dates together.

## Baseline issues

All baseline issues are assigned to **Justin (@by-justin)**. Dates include implementation, verification, review, and merge. Independent batches may merge earlier when accepted.

| ID | Merge target | Deliverable | Blocked by | Unlocks |
| --- | --- | --- | --- | --- |
| B0 | Oct 25 | Shared testing, Material theme/components, bootstrap, navigation, image handling, calendar, shared data/domain contracts, and offline development support. | None | B1, common development environment. |
| B1 | Oct 26 | M1 onboarding/profile editors, policies, and profile-photo integration. | B0 | H01, H02, B2. |
| B2 | Oct 26 | M2a owner inventory, campsite setup, location, draft/publication, availability editing, and hosting entry. | B0, B1 | H03, H04, B3, B4, B9. |
| B3 | Oct 27 | M2b discovery, applied filters, and shared campsite details. Reuse campsite ordering across owner and discovery views. | B2 | H05, H06, B4. |
| B4 | Oct 27 | M3a lottery setup/publication, participant views, join/leave, foreground draws, and manual fallback. | B2, B3 | H07, H08, B5, B6. |
| B5 | Oct 28 | M3b Inbox, event context, and saved reservation/payment readers. | B4 | H09, H10, B6, B8, B9. |
| B6 | Oct 28 | M3c booking wizard, confirmation, and uncertain-result recovery. | B4, B5 | H11, B7. |
| B7 | Oct 29 | M3d active reservation lists, entrant cancellation, owner rejection, refunds, and released nights. | B6 | H12, H13, H14. |
| B8 | Oct 29 | M4a saved notification preference, Android permission/channel/alerts, and cold/warm notification entry. | B5 | Q1, Q2. |
| B9 | Oct 30 | M4b read-only profile/campsite/image browsing, notification logs, and recorded audience inspection. | B2, B5 | H15 through H24. |

## Helper issues

Work windows include implementation, review, and merge. Aron is @Guy1000; Yuduo is @BlerTNN; Yan is @SheepishYan; Jingchao is @justinjyc1123; Jixin is @Jixin521. Justin reviews helper integration. Existing exercise IDs are retained where applicable.

| ID | Owner | Function or contract | Blocked by | Work window |
| --- | --- | --- | --- | --- |
| H01 | Jingchao | F01 display-name input. | B1 | Oct 26–27 |
| H02 | Jingchao | F02 optional email and phone input. | B1 | Oct 27–28 |
| H03 | Yan | F08 remaining availability differences. | B2 | Oct 26–28 |
| H04 | Aron | F11 campsite ordering. | B2 | Oct 26–27 |
| H05 | Aron | F09 campsite text matching. | B3 | Oct 28–29 |
| H06 | Aron | F10 guest-capacity matching. | B3 | Oct 29–30 |
| H07 | Yuduo | F13 lottery-window validation. | B4 | Oct 27–28 |
| H08 | Jixin | Participant-state filtering. | B4 | Oct 27–28 |
| H09 | Yan | F19 Inbox ordering. | B5 | Oct 29–30 |
| H10 | Jixin | F20 unread count. | B5 | Oct 29–30 |
| H11 | Yuduo | F15 available booking nights. | B6 | Oct 29–30 |
| H12 | Yuduo | F17 reservation category. | B7 | Oct 31 |
| H13 | Yuduo | F18 reservation ordering. | B7 | Nov 1 |
| H14 | Jixin | Reservation filtering by selected campsite. | B7 | Oct 31 |
| H15 | Aron | F12 profile-role filtering. | B9 | Oct 31–Nov 1 |
| H16 | Aron | Profile text matching. | B9 | Nov 1–2 |
| H17 | Yan | Notification-log type filtering. | B9 | Oct 31 |
| H18 | Yan | Notification-log text matching. | B9 | Nov 1 |
| H19 | Yan | Notification-event ordering. | B9 | Nov 2 |
| H20 | Jingchao | Image-target text matching. | B9 | Oct 31 |
| H21 | Jingchao | Image-target ordering. | B9 | Nov 1 |
| H22 | Jingchao | Merge account IDs needed for audience lookup. | B9 | Nov 2 |
| H23 | Jixin | Classify supplied recorded recipient facts. | B9 | Oct 31–Nov 1 |
| H24 | Jixin | Audience ordering. | B9 | Nov 1–2 |

Freeze the exact contracts for H14 and H17–H24 before publishing their baseline. They operate on supplied values; Firestore reads, transaction invariants, Android APIs, and uncertain-operation recovery remain baseline responsibilities. Reuse existing completed behavior when it already satisfies a contract.

## UML packages

Each member owns one focused class diagram with key attributes, methods, relationships, and cardinalities. Check the related CRC responsibilities and update them where necessary. Keep full definitions in the owning diagram and refer to shared classes by name elsewhere.

| ID | Owner | Draft window / target | Scope | Draft prerequisite / final comparison |
| --- | --- | --- | --- | --- |
| U1 | Justin | Oct 26 | Bootstrap, session state, dependency wiring, and platform boundaries. Establish the example used by the other five diagrams. | Agreed interfaces and CRC cards; compare B0/B8 in D6. |
| U2 | Jingchao | Oct 27–28 | Accounts, profile editing, and image attachments. | U1 example; compare B1 in D6. |
| U3 | Yan | Oct 27–29 | Campsites, availability, and discovery. | U1 example; compare B2/B3 in D6. |
| U4 | Yuduo | Oct 27–29 | Lottery configuration, participation, and draws. | U1 example; compare B4 in D6. |
| U5 | Aron | Oct 27–30 | Booking, reservations, and simulated payments. | U1 example; compare B5/B6/B7 in D6. |
| U6 | Jixin | Oct 27–30 | Notifications, Inbox, and read-only administration. | U1 example; compare B5/B8/B9 in D6. |

## Deliverables and verification

Justin owns documentation, backlog and storyboard updates, automated verification, the connected-device journey, demo preparation, and release coordination. Each member maintains their helper code and UML package and responds to review. Dates below are acceptance targets; administrative preparation can proceed alongside implementation.

| ID | Acceptance target | Deliverable | Dependencies |
| --- | --- | --- | --- |
| D0 | Oct 26 | Prepare the dated task register, owners, Project views, and native issue dependencies. Create issues after reviewing this register. | Agreed plan. |
| C0 | Oct 26 | Record exact submission cutoff, assigned lab times, demo arrangements, and individual assessment deadlines. Record any dates awaiting the TA. | Published course information and TA arrangements. |
| D1 | Oct 30 | Verify evidence addressing Part 2 feedback: dynamic tracking, visual storyboard sequences, concise Wiki, and selected WOW scope. | D0 and existing deliverable references. |
| D2 | Nov 4 | Update story-level Halfway completion, remaining work, and acceptance evidence in the backlog. Confirm verified coverage of about half the requirements. | Q1 and Q2 for final acceptance. |
| D3 | Nov 4 | Reconcile existing mockups and ordered storyboard sequences with delivered UI, transitions, requirement IDs, and shared style decisions. | Delivered baselines and Q2. |
| D4 | Nov 4 | Audit source-file introductions, KDoc, outstanding issues, realistic test data, verification instructions, software credits, and applicable library approvals. | Final merged source and tests. |
| Q1 | Nov 3 | Record passing lint/build, model/controller tests, Firebase invariants, Compose/platform and relevant intent tests, and scoped helper coverage. Report unavailable checks. | B0–B9 and H01–H24 for final acceptance. |
| Q2 | Core pass Oct 30; final pass Nov 3 | Run the real Firebase-connected, multi-account device journey, including configured maps and confirmed saved records. | First pass: B1–B6 and H01–H11. Final pass: all baselines and helpers. |
| D5 | Nov 4 | Prepare demo steps, sample records, actor handoffs, and setup/recovery instructions. All six rehearse and understand their contribution. | B6 for preparation; Q2 for final rehearsal. |
| D6 | Nov 4 | Reconcile final UML, story completion, mockups/storyboard, code documentation, test evidence, feedback resolutions, and sprint records. | U1–U6, D1–D5, Q1, Q2, S1 and current S2 record. |
| R1 | Nov 5 | Accept the release candidate, suitable APK, verified source revision, clean-build/setup instructions, and passing checks. | D6 and successful rehearsal. |
| R2 | Nov 6, by course cutoff | Submit and verify the intended source version and deliverable links are available to the TA. | R1 and C0 cutoff. |

Q2 uses the Firebase-connected build. Its core flow is owner campsite/photo/nights → lottery → two entrant joins → draw and winner/loser Inbox → winner booking/terms/simulated payment → saved reservation. The final pass adds both active lists, entrant cancellation and a separate owner rejection, refunds/released nights, admin inspection, profile reopening, and notification preference/entry.

## Meetings and sprint records

Justin facilitates as scrum master. The named recorder maintains the dated plan, attendance, decisions, accepted stories, evidence links, blockers, and carryovers in [Meeting notes](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes). Planned meetings become attendance records after they occur.

| Issue / date | Recorder | Participants | Agenda / outcome |
| --- | --- | --- | --- |
| S1, Oct 28, 45 minutes | Yan | All six | Sprint plan for Oct 28–Nov 1: story commitments, owners, baseline dependencies, test/branch walkthrough, and agreed availability. |
| S1, assigned lab during Oct 26–Nov 1 | Yan | All six and TA mentor | Review completed user stories, demonstrate current work, and record TA feedback and follow-ups. C0 records the lab time. |
| S1, Oct 30, 30 minutes | Yan | All six | Check baseline availability, initial accepted contributions, UML drafts, connected core results, and every remaining named commitment. |
| S2, Nov 2, 30 minutes | Jixin | All six | Sprint plan through submission: helper completion, verification owners, remaining blockers, deliverable acceptance, and release responsibilities. |
| S2, assigned lab during Nov 2–6 | Jixin | All six and TA mentor | Review completed stories and carryovers, demonstrate the connected app, and record TA feedback. C0 records the lab time. |
| S2, Nov 4, 45 minutes | Jixin | All six | Rehearse the device journey, actor handoffs, and setup; record failures and assign corrections. |
| S2, Nov 5, 20 minutes | Jixin | All six | Review candidate evidence and known limitations; confirm submission and demo responsibilities. |

Members keep issue updates current between meetings: accepted work, next step, blocker, and PR/evidence link. October 30 records both completed contributions and assignments through submission. All required helpers target November 2, verification November 3, deliverable reconciliation November 4, and the accepted candidate November 5.

C0 also records the course's post-submission Part 3 demonstration and individual assessment arrangements. All six attend the assigned demo and each member submits their own assessment by the course deadline.
