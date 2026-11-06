Plan for the Part 3 Halfway checkpoint on November 6, 2026. The [Product backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog#part-3-halfway-checkpoint-november-6) defines feature scope; the [Part 3 requirements](https://ualberta-cmput301.github.io/projects/project_part3.html) define submission deliverables.

Start from `main`, which has the shared foundation. Yuduo, Jingchao, Aron and Yan own the remaining features. Jixin handles CRC/UML; Justin handles shared code, integration and debug polish.

The teammate building each feature adds the milestone's prepared tests before implementing it. No separate handoff branch is needed. Use the [issues](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues) and [Project](https://github.com/orgs/CMPUT301F26stderr/projects/3) to track progress. The old assignments are closed Not planned.

## Timeline

Implementation and milestone reviews run through November 3. Final reconciliation starts November 4; November 5 is for corrections, rehearsal and the submission candidate.

[PR #93](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/93) added the shared foundation. Dates below are targets. Finish BK1 before BK2 and NL2 before NL3, even where they share a date. Review and merge milestones as they're ready.

Updated November 5. Green marks accepted work. Unfinished work whose scheduled final day has passed is red, including blocked tasks and pending reviews. Work due today stays yellow; later work is grey. Dates use Edmonton time.

NL1–NL3 are accepted through [PR #175](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/175), [PR #176](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/176) and [PR #179](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/179). IN2 is accepted in [PR #172](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/172), and AD2 in [PR #174](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/174). RS3's implementation is accepted in [PR #170](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/170) and is green. The shared Firebase cancellation/rejection walkthrough remains pending under [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65).

UML deadlines: U2 #59 on Nov 1, U3 #60 on Nov 2, and U4 #61 and U5 #62 on Nov 3.

```mermaid
%%{init: {"themeVariables":{"doneTaskBkgColor":"#bbf7d0","doneTaskBorderColor":"#15803d","activeTaskBkgColor":"#fef08a","activeTaskBorderColor":"#a16207","activeTaskTextColor":"#1f2937","critBkgColor":"#fecaca","critBorderColor":"#b91c1c","taskBkgColor":"#e5e7eb","taskBorderColor":"#9ca3af","taskTextColor":"#1f2937","taskTextDarkColor":"#1f2937","taskTextOutsideColor":"#1f2937"},"gantt":{"barHeight":24,"barGap":10,"topPadding":50,"leftPadding":110,"rightPadding":40,"fontSize":12,"sectionFontSize":14}}}%%
gantt
    title Halfway implementation and reconciliation
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 1day
    todayMarker off

    section Completed preparation
    Agree on tasks and tests :done, prep, 2026-10-29, 1d

    section Justin
    B0 Shared foundation :done, milestone, b0, 2026-10-25, 0d
    B1, B2 Accounts and campsite setup :done, milestone, b1, 2026-10-26, 0d
    B3, B4, D1 Discovery, lotteries and feedback :done, milestone, b3, 2026-10-27, 0d
    U1 (#58), shared work, reviews and release :active, lead, 2026-10-26, 11d
    R2 Submit Part 3 (#74) :milestone, submission, 2026-11-06, 0d

    section Yuduo
    H07 Lottery windows (#41) :done, h07, 2026-10-27, 1d
    BK1 Stay inputs and price (#110) :done, bk1, 2026-10-30, 1d
    BK2 Booking calendar (#111) :done, bk2, 2026-10-30, 1d
    BK3 Booking wizard (#112) :done, bk3, 2026-10-31, 1d
    BK4 Booking confirmation (#113) :done, bk4, 2026-11-01, 1d
    NL1 Notification list (#114) :done, nl1, 2026-11-02, 1d
    NL2 Notification details (#115) :done, nl2, 2026-11-03, 1d
    NL3 Notification recipients (#116) :done, nl3, 2026-11-03, 1d

    section Jingchao
    H01 Display name (#35) :done, h01, 2026-10-26, 2d
    H02 Email and phone (#36) :done, h02, 2026-10-27, 2d
    RS1 Saved reservation (#117) :done, rs1, 2026-10-30, 1d
    RS2 Active reservations (#118) :done, rs2, 2026-10-31, 2d
    RS3 Cancel and reject (#119) :done, rs3, 2026-11-02, 2d

    section Aron
    H04 Campsite ordering (#38) :done, h04, 2026-10-26, 2d
    H05 Campsite text search (#39) :done, h05, 2026-10-28, 1d
    H06 Guest capacity (#40) :done, h06, 2026-10-28, 1d
    IN1 Inbox controller (#120) :done, in1, 2026-10-30, 2d
    IN2 Inbox screens (#121) :done, in2, 2026-11-01, 2d
    IN3 Notification settings (#122) :done, in3, 2026-11-03, 1d

    section Yan
    H03 Availability helper (#37) :done, yanhelper, 2026-10-30, 1d
    AD1 Admin lists and filters (#123) :done, ad1, 2026-10-31, 2d
    AD2 Profile inspection (#124) :done, ad2, 2026-11-02, 1d
    AD3 Image inspection (#125) :done, ad3, 2026-11-03, 1d
    S1 Sprint 1 records (#71) :done, sprint1, 2026-10-26, 7d
    S2 Sprint 2 records (#72) :active, sprint2, 2026-11-02, 4d

    section Jixin
    U6 Notification and admin UML (#63) :done, u6, 2026-10-27, 1d
    H08 Participant filter (#42) :done, jixinhelper, 2026-10-30, 1d
    DOC1 Simplify CRC cards (#126) :done, doc1, 2026-10-31, 1d
    U2 Campsite and photo UML (#59) :crit, u2, 2026-11-01, 1d
    U3 Discovery and calendar UML (#60) :crit, u3, 2026-11-02, 1d
    U4 Lottery UML (#61) :crit, u4, 2026-11-03, 1d
    U5 Booking and reservation UML (#62) :crit, u5, 2026-11-03, 1d
    DOC3 Check diagrams against code (#128) :crit, doc3, 2026-11-04, 1d

    section Whole team
    Review features and backlog :crit, documents, 2026-10-30, 5d
    Implementation cutoff :crit, cutoff, 2026-11-03, 1d
    Submission candidate :active, milestone, candidate, 2026-11-05, 0d
```

Yan has completed [meeting notes #91](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/91). [Wiki cleanup #92](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/92) is accepted and awaits closure by its original author, Yan; it has no target date and is not plotted.

## Implementation and documentation

The teammate building each feature handles its screens, controller, navigation/factory and tests. Work through the milestones in order, making small commits at your own pace. Ask Justin before changing shared interfaces.

| Owner | Work still to finish | Accepted work |
| --- | --- | --- |
| Yuduo, @BlerTNN | Review the notification diagrams with Jixin and join the final connected verification and rehearsal. | BK1–BK4, [booking #94](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/94); NL1–NL3, [notification inspection #95](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/95). |
| Jingchao, @justinjyc1123 | Join the shared Firebase cancellation/rejection walkthrough with Justin under [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65). | [RS1 #117](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/117) saved reservation reader, [RS2 #118](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/118) Active lists and [RS3 #119](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/119) cancellation/rejection, merged in [PR #170](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/170). |
| Aron, @Guy1000 | Join the connected notification preference and permission walkthrough under [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65). | [IN1 #120](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/120) Inbox controller/receipt rules, [IN2 #121](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/121) Inbox screens/navigation, and [IN3 #122](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/122) notification settings. Jingchao’s follow-up recovery/settings work is integrated alongside Aron’s commits in [PR #185](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/185) and [PR #186](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/186). |
| Yan, @SheepishYan | Join the connected admin inspection walkthrough under [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65). Record [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72) Sprint 2 meetings and reviews. | [AD1 #123](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/123) admin lists/filters, [AD2 #124](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/124) profile inspection, [AD3 #125](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/125) image inspection in [PR #181](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/181), and [availability #37](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/37). |
| Jixin, @Jixin521 | [CRC and UML #99](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/99): finish and obtain review for U2–U5 in [#59](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/59)–[#62](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/62), tracked by [DOC2 #127](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/127), then [DOC3 #128](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/128) checks the diagrams against merged code. | [DOC1 #126](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/126) simplified CRC cards and [participant filtering #42](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/42). |
| Justin, @by-justin | Shared code/platform, central navigation, debug polish, reviews, integration and release. Finish the verification and deliverables listed below. | Shared foundation and earlier feature milestones; [D1 #66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66) Part 2 feedback review. |

Booking, the saved reservation reader, both Active lists, cancellation/rejection, Inbox, notification inspection and admin profile inspection are on `main`. Notification settings and admin image inspection are also merged. The full Firebase journey is still checked in Q2.

Add the prepared tests and declarations for each milestone, run them to see the missing behavior, then implement. Ask Justin if a contract is unclear. A peer reviews the behavior and Justin reviews integration. [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing) covers branches and PRs.

Raise delays in the relevant issue before the November 3 cutoff. November 4 is for comparing the merged app with the deliverables and running the full acceptance checks; keep testing and integrating before then.

## CRC and UML

Jixin prepares the diagrams and reviews each part with the teammates below. Use [#127](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/127) for the drawing tasks and [UML notation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Notation) for the drawing style. Keep the original author credits. The final comparison with `main` is [#128](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/128) on November 4.

| Package | Current task | Review with | Original contributor |
| --- | --- | --- | --- |
| Accounts and session | Existing [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58), check in #128 | Justin | Justin |
| Campsite setup and photos | [U2 #59](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/59) | Jingchao and Justin | Jingchao |
| Discovery and availability | [U3 #60](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/60) | Yan and Justin | Yan |
| Lotteries | [U4 #61](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/61) | Yuduo and Justin | Yuduo |
| Booking and reservations | [U5 #62](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/62) | Yuduo and Jingchao | Aron |
| Notifications and admin | Existing [U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63), update in #128 | Aron, Yan and Yuduo | Jixin |

## Deliverables and verification

Justin coordinates verification, demo preparation and release. Jixin leads CRC/UML revision; coding members review their feature's diagrams and update its backlog acceptance. Milestone checks run throughout implementation. Final reconciliation begins November 4, followed by fixes and rehearsal on November 5.

The assigned issues and Project provide the task register. Course-date confirmation is included in R1 and sprint records; final deliverable reconciliation is included in R1.

| ID | Status | Acceptance target | Deliverable | Dependencies |
| --- | --- | --- | --- | --- |
| [D1 #66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66) | Done | Oct 30 | Verify evidence addressing Part 2 feedback: dynamic tracking, visual storyboard sequences, concise Wiki, and selected WOW scope. | Existing feedback and supporting deliverable references. |
| [D2 #67](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/67) | Open | Nov 4 | Update story-level Halfway completion, remaining work, and acceptance evidence in the backlog. Confirm verified coverage of about half the requirements. | [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) and [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) for final acceptance. |
| [D3 #68](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/68) | Open | Nov 4 | Reconcile existing mockups and ordered storyboard sequences with delivered UI, transitions, requirement IDs, and shared style decisions. | Delivered feature tracks and [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65). |
| [D4 #69](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/69) | Open | Nov 4 | Audit source-file introductions, KDoc, outstanding issues, realistic test data, verification instructions, software credits, and applicable library approvals. | [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) and final merged source/tests. |
| [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64) | Open | Continuous checks; final run Nov 4 | Record passing lint/build, model/controller tests, Firebase invariants, Compose/platform and relevant intent tests, and scoped helper coverage. Report unavailable checks. | Reviewed common base, all five integrated feature tracks and required helpers. |
| [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) | Open | Connected paths throughout; full run Nov 4 | Run the real Firebase-connected, multi-account device journey, including configured maps and confirmed saved records. | Integrated booking, saved reader, reservation actions, Inbox/settings, shared platform wiring and required helpers. |
| [D5 #70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70) | Open | Walkthrough Nov 4; rehearsal Nov 5 | Prepare demo steps, sample records, actor handoffs, and setup/recovery instructions. All six rehearse and understand their contribution. | Prepare from the agreed screens and feature milestones; [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) for final rehearsal. |
| [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) | Open | Reconcile Nov 4; accept Nov 5 | Reconcile final UML, backlog, storyboard, documentation, feedback, tests and sprint records; accept the candidate APK/revision and clean-build instructions. Confirm submission, lab/demo and assessment arrangements from published information or the TA. | [DOC #99](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/99), accepted U1/U6 material, [D1 #66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66)–[D5 #70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70), [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64), [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) and required sprint/rehearsal records. |
| [R2 #74](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/74) | Open | Nov 6, by course cutoff | Submit and verify the intended source version and deliverable links are available to the TA. | [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) and confirmed course cutoff. |

Q2 uses the Firebase-connected build. Its core flow is owner campsite/photo/nights → lottery → two entrant joins → draw and winner/loser Inbox → winner booking/terms/simulated payment → saved reservation. The final pass adds both active lists, entrant cancellation and a separate owner rejection, refunds/released nights, admin inspection, profile reopening, and notification preference/entry.

## Meetings and sprint records

Justin facilitates as scrum master. The named recorder maintains the dated plan, attendance, decisions, accepted stories, evidence links, blockers, and carryovers in [Meeting notes](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes). Dates and durations below are planning targets; record actual attendance and outcomes after each meeting.

| Issue / planned date | Recorder | Expected participants | Planned agenda |
| --- | --- | --- | --- |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), original target Oct 28, 45 minutes | Yan | All six | Plan the sprint: story commitments, owners, dependencies, test/branch walkthrough, and member availability. |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), assigned lab during Oct 26–Nov 1 | Yan | All six and TA mentor | Review completed user stories, demonstrate current work, and record TA feedback and follow-ups. The sprint record confirms the lab time. |
| [S1 #71](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/71), Oct 30, 30 minutes | Yan | All six | Walk through the common base and feature guides, confirm each member's milestones and availability, and review existing contributions and UML work. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 2, 30 minutes | Yan | All six | Check remaining milestones due November 3; confirm verification owners, documentation reviews and unresolved blockers. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), assigned lab during Nov 2–6 | Yan | All six and TA mentor | Review completed stories and carryovers, demonstrate the connected app, and record TA feedback. The sprint record confirms the lab time. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 4, 45 minutes | Yan | All six | Compare the integrated app and deliverables, walk through the connected journey, and assign corrections. |
| [S2 #72](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/72), Nov 5, 45 minutes | Yan | All six | Rehearse the full demo, review the candidate and known limitations, and confirm submission responsibilities. |

Members keep issue updates current between meetings: accepted work, next step, blocker, and PR/evidence link. Implementation and required helpers target November 3, final reconciliation and full acceptance start November 4, and the candidate and rehearsal target November 5.

R1 and the sprint records also record the course's post-submission Part 3 demonstration and individual assessment arrangements. All six attend the assigned demo and each member submits their own assessment by the course deadline.
