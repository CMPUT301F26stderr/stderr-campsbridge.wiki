Plan for the Part 3 Halfway checkpoint on November 6, 2026. The [Product backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog#part-3-halfway-checkpoint-november-6) defines feature scope; the [Part 3 requirements](https://ualberta-cmput301.github.io/projects/project_part3.html) define submission deliverables.

Start from `main`, which has the shared foundation. Yuduo, Jingchao, Aron and Yan own the remaining features. Jixin handles CRC/UML after his participant filter; Justin handles shared code, integration and debug polish.

Each feature owner adds the milestone's prepared tests before implementing it. No separate handoff branch is needed. Use the [issues](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues) and [Project](https://github.com/orgs/CMPUT301F26stderr/projects/3) to track progress. The old assignments are closed Not planned.

## Timeline

Implementation and milestone reviews run through November 3. Final reconciliation starts November 4; November 5 is for corrections, rehearsal and the submission candidate.

[PR #93](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/93) added the shared foundation. Dates below are targets. Finish BK1 before BK2 and NL2 before NL3, even where they share a date. Review and merge milestones as they're ready.

Status updated November 1. Red marks unfinished work past its target date; yellow marks current scheduled work; green marks completed work. BK1 to BK3 merged in [PR #107](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/107) and H08 merged in [PR #102](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/102). IN1 is in [PR #105](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/105) and the availability helper is in [PR #106](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/106), both awaiting review.

```mermaid
%%{init: {"themeVariables":{"doneTaskBkgColor":"#bbf7d0","doneTaskBorderColor":"#15803d","activeTaskBkgColor":"#fef08a","activeTaskBorderColor":"#a16207","activeTaskTextColor":"#1f2937","critBkgColor":"#fecaca","critBorderColor":"#b91c1c"}}}%%
gantt
    title Halfway implementation and reconciliation
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 1day
    todayMarker off

    section Completed preparation
    Feature boundaries and contract checklists :done, prep, 2026-10-29, 1d

    section Justin
    B0 Shared foundation                :done, milestone, b0, 2026-10-25, 0d
    B1 Accounts and profiles            :done, milestone, b1, 2026-10-26, 0d
    B2 Campsite setup                   :done, milestone, b2, 2026-10-26, 0d
    U1 Accounts and session UML         :done, u1, 2026-10-26, 1d
    B3 Discovery                        :done, milestone, b3, 2026-10-27, 0d
    B4 Lotteries                        :done, milestone, b4, 2026-10-27, 0d
    D1 Feedback review                  :done, milestone, d1, 2026-10-27, 0d
    Shared base accepted               :done, base, 2026-10-30, 1d
    Review and integrate member work    :active, integration, 2026-10-30, 5d
    Automated verification (#64)                 :checks, 2026-10-30, 5d
    Connected journeys (#65)                     :journeys, 2026-10-30, 5d
    Debug polish and shared integration :active, polish, 2026-10-31, 4d
    Demo and sample data (#70)                   :active, demo, 2026-10-28, 8d
    Backlog and requirement coverage (#67)       :backlog, 2026-11-03, 2d
    Mockups and storyboard reconciliation (#68)  :storyboard, 2026-11-03, 2d
    Source, setup and credits audit (#69)        :sourceaudit, 2026-11-03, 2d
    Final reconciliation and full checks (#73)   :reconcile, 2026-11-04, 1d
    Fixes and full-team rehearsal       :rehearsal, 2026-11-05, 1d
    Submit Part 3 (#74)                          :milestone, submission, 2026-11-06, 0d

    section Yuduo
    H07 Lottery windows                 :done, h07, 2026-10-27, 1d
    BK1 Stay inputs and price (#110)              :done, bk1, 2026-10-30, 1d
    BK2 Calendar (#111)                           :done, bk2, 2026-10-30, 1d
    BK3 Wizard screens (#112)                     :done, bk3, 2026-10-31, 1d
    BK4 Live booking and confirmation (#113)      :active, bk4, 2026-11-01, 1d
    NL1 Notification log list (#114)              :nl1, 2026-11-02, 1d
    NL2 Event detail (#115)                       :nl2, 2026-11-03, 1d
    NL3 Recorded audience (#116)                  :nl3, 2026-11-03, 1d

    section Jingchao
    H01 Display name                    :done, h01, 2026-10-26, 2d
    H02 Email and phone                 :done, h02, 2026-10-27, 2d
    RS1 Saved reader (#117)                       :done, rs1, 2026-10-30, 1d
    RS2 Active reservation lists (#118)           :active, rs2, 2026-10-31, 2d
    RS3 Cancel and reject (#119)                  :rs3, 2026-11-02, 2d

    section Aron
    H04 Campsite ordering               :done, h04, 2026-10-26, 2d
    H05 Campsite text match             :done, h05, 2026-10-28, 1d
    H06 Guest capacity                  :done, h06, 2026-10-28, 1d
    IN1 Receipt state and rules (#120)            :crit, in1, 2026-10-30, 2d
    IN2 Inbox interaction (#121)                  :active, in2, 2026-11-01, 2d
    IN3 Notification settings (#122)              :in3, 2026-11-03, 1d
    Combine prototype pages (#104)               :active, prototypes, 2026-11-01, 2d

    section Yan
    Availability helper (#37)                    :crit, yanhelper, 2026-10-30, 1d
    AD1 Browse and filters (#123)                 :active, ad1, 2026-10-31, 2d
    AD2 Profile inspection (#124)                 :ad2, 2026-11-02, 1d
    AD3 Image inspection (#125)                   :ad3, 2026-11-03, 1d
    Sprint 1 records (#71)                       :active, sprint1, 2026-10-26, 7d

    section Jixin
    U6 Notifications and admin UML      :done, u6, 2026-10-27, 1d
    Participant filter (#42)                      :done, jixinhelper, 2026-10-30, 1d
    DOC1 Focus CRC responsibilities (#126)        :crit, doc1, 2026-10-31, 1d
    DOC2 Rework UML with feature owners (#127)    :active, doc2, 2026-11-01, 3d
    DOC3 Align diagrams with merged code (#128)   :doc3, 2026-11-04, 1d
    Sprint 2 records (#72)                       :sprint2, 2026-11-02, 4d

    section Whole team
    Feature reviews and backlog updates :documents, 2026-10-30, 5d
    Implementation cutoff               :cutoff, 2026-11-03, 1d
    Submission candidate                :milestone, candidate, 2026-11-05, 0d
```

Yan also owns [meeting notes #91](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/91) and shares [Wiki cleanup #92](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/92) with Jingchao. Both remain open without target dates, so they are not plotted.

## Implementation and documentation

Each feature owner handles its screens, controller, navigation/factory and tests. Work through the milestones in order, making small commits at your own pace. Ask Justin before changing shared interfaces.

| Owner | Assignment and milestones |
| --- | --- |
| Yuduo, @BlerTNN | [Booking #94](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/94): BK1 stay validation/pricing, BK2 calendar, BK3 wizard screens, BK4 live confirmation. Then [notification inspection #95](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/95): NL1 list, NL2 detail, NL3 audience. |
| Jingchao, @justinjyc1123 | [Reservations #96](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/96): RS1 saved reservation/payment/terms reader, RS2 Active lists and rules, RS3 cancellation/rejection. |
| Aron, @Guy1000 | [Inbox/settings #97](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/97): IN1 receipt state and rules, IN2 Inbox interaction, IN3 notification settings. Also [combine the prototype pages #104](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/104), due Nov 2. |
| Yan, @SheepishYan | Finish [availability #37](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/37), then [admin browse #98](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/98): AD1 lists/filters, AD2 profiles, AD3 images. |
| Jixin, @Jixin521 | Finish [participant filtering #42](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/42), then [CRC/UML revision #99](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/99): DOC1 focused cards, DOC2 diagrams with owners, DOC3 merged-code comparison. |
| Justin, @by-justin | Shared code/platform, central navigation, debug polish, reviews, integration and release. |

Booking, saved reservations and Inbox can start independently. Prioritize Jingchao's saved reader so booking and Inbox can open it when integrated. Before then, use fixtures for local work. Yuduo builds booking before notification inspection. Yan finishes #37 and Jixin finishes #42 before their next assignments.

Add the prepared tests and declarations for each milestone, run them to see the missing behavior, then implement. Ask Justin if a contract is unclear. A peer reviews the behavior and Justin reviews integration. [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing) covers branches and PRs.

Check progress on October 31 and before the November 3 cutoff. Raise delays early. November 4 is for comparing the merged app with the deliverables and running the full acceptance checks; keep testing and integrating before then.

## CRC and UML

Jixin leads [#99](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/99), starting from the existing cards and diagrams. Each feature owner reviews their section with him. Keep the original author credits and check all packages against merged code on November 4.

Use [UML packages](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Packages) for scope and [UML notation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Notation) for drawing conventions. The original package assignments are linked below.

| Package | Original assignment |
| --- | --- |
| Accounts and session | Justin, [#58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) |
| Campsite setup and images | Jingchao, [#59](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/59) |
| Discovery and availability | Yan, [#60](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/60) |
| Lotteries | Yuduo, [#61](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/61) |
| Booking and reservations | Aron, [#62](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/62) |
| Notifications and admin | Jixin, [#63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63) |

## Deliverables and verification

Justin coordinates verification, demo preparation and release. Jixin leads CRC/UML revision; coding members review their feature's diagrams and update its backlog acceptance. Milestone checks run throughout implementation. Final reconciliation begins November 4, followed by fixes and rehearsal on November 5.

The assigned issues and Project provide the task register. Course-date confirmation is included in R1 and sprint records; final deliverable reconciliation is included in R1.

| ID | Acceptance target | Deliverable | Dependencies |
| --- | --- | --- | --- |
| [D1 #66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66) | Oct 30 | Verify evidence addressing Part 2 feedback: dynamic tracking, visual storyboard sequences, concise Wiki, and selected WOW scope. | Existing feedback and supporting deliverable references. |
| [D2 #67](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/67) | Nov 4 | Update story-level Halfway completion, remaining work, and acceptance evidence in the backlog. Confirm verified coverage of about half the requirements. | [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) and [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) for final acceptance. |
| [D3 #68](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/68) | Nov 4 | Reconcile existing mockups and ordered storyboard sequences with delivered UI, transitions, requirement IDs, and shared style decisions. | Delivered feature tracks and [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65). |
| [D4 #69](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/69) | Nov 4 | Audit source-file introductions, KDoc, outstanding issues, realistic test data, verification instructions, software credits, and applicable library approvals. | [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) and final merged source/tests. |
| [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) | Continuous checks; final run Nov 4 | Record passing lint/build, model/controller tests, Firebase invariants, Compose/platform and relevant intent tests, and scoped helper coverage. Report unavailable checks. | Reviewed common base, all five integrated feature tracks and required helpers. |
| [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) | Connected paths throughout; full run Nov 4 | Run the real Firebase-connected, multi-account device journey, including configured maps and confirmed saved records. | Integrated booking, saved reader, reservation actions, Inbox/settings, shared platform wiring and required helpers. |
| [D5 #70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70) | Walkthrough Nov 4; rehearsal Nov 5 | Prepare demo steps, sample records, actor handoffs, and setup/recovery instructions. All six rehearse and understand their contribution. | Prepare from the agreed screens and feature milestones; [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) for final rehearsal. |
| [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) | Reconcile Nov 4; accept Nov 5 | Reconcile final UML, backlog, storyboard, documentation, feedback, tests and sprint records; accept the candidate APK/revision and clean-build instructions. Confirm submission, lab/demo and assessment arrangements from published information or the TA. | [DOC #99](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/99), accepted U1/U6 material, [D1 #66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66)–[D5 #70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70), [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64), [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) and required sprint/rehearsal records. |
| [R2 #74](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/74) | Nov 6, by course cutoff | Submit and verify the intended source version and deliverable links are available to the TA. | [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) and confirmed course cutoff. |

Q2 uses the Firebase-connected build. Its core flow is owner campsite/photo/nights → lottery → two entrant joins → draw and winner/loser Inbox → winner booking/terms/simulated payment → saved reservation. The final pass adds both active lists, entrant cancellation and a separate owner rejection, refunds/released nights, admin inspection, profile reopening, and notification preference/entry.

## Meetings and sprint records

Justin facilitates as scrum master. The named recorder maintains the dated plan, attendance, decisions, accepted stories, evidence links, blockers, and carryovers in [Meeting notes](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes). Dates and durations below are planning targets; record actual attendance and outcomes after each meeting.

| Issue / planned date | Recorder | Expected participants | Planned agenda |
| --- | --- | --- | --- |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), original target Oct 28, 45 minutes | Yan | All six | Plan the sprint: story commitments, owners, dependencies, test/branch walkthrough, and member availability. |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), assigned lab during Oct 26–Nov 1 | Yan | All six and TA mentor | Review completed user stories, demonstrate current work, and record TA feedback and follow-ups. The sprint record confirms the lab time. |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), Oct 30, 30 minutes | Yan | All six | Walk through the common base and feature guides, confirm each member's milestones and availability, and review existing contributions and UML work. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 2, 30 minutes | Jixin | All six | Check remaining milestones due November 3; confirm verification owners, documentation reviews and unresolved blockers. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), assigned lab during Nov 2–6 | Jixin | All six and TA mentor | Review completed stories and carryovers, demonstrate the connected app, and record TA feedback. The sprint record confirms the lab time. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 4, 45 minutes | Jixin | All six | Compare the integrated app and deliverables, walk through the connected journey, and assign corrections. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 5, 45 minutes | Jixin | All six | Rehearse the full demo, review the candidate and known limitations, and confirm submission responsibilities. |

Members keep issue updates current between meetings: accepted work, next step, blocker, and PR/evidence link. At the October 30 check-in, confirm completed contributions and assignments through submission. Implementation and required helpers target November 3, final reconciliation and full acceptance start November 4, and the candidate and rehearsal target November 5.

R1 and the sprint records also record the course's post-submission Part 3 demonstration and individual assessment arrangements. All six attend the assigned demo and each member submits their own assessment by the course deadline.
