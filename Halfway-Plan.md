Plan for the Part 3 Halfway checkpoint on November 6, 2026. The [Product backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog#part-3-halfway-checkpoint-november-6) defines feature scope; the [Part 3 requirements](https://ualberta-cmput301.github.io/projects/project_part3.html) define submission deliverables.

Shared scaffolding and test contracts are prepared. Yuduo, Jingchao, Aron and Yan own the remaining feature implementation. Jixin leads CRC/UML rework after completing his participant-filter task; Justin owns shared integration, reviews and debug polish.

Dates below are targets. [Issues](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues) and the [Project](https://github.com/orgs/CMPUT301F26stderr/projects/3) record actual work and reviews. Their older baseline/helper breakdown still needs to be updated to match these assignments.

## Timeline

Implementation and milestone reviews run through November 3. Final reconciliation starts November 4; November 5 is for corrections, rehearsal and the submission candidate.

Each member starts after the reviewed base is available in the course repository. Bars are delivery windows rather than full-day effort estimates. Finish BK1 before BK2 and NL2 before NL3 within their shared dates. Run checks and review each stage as it arrives.

```mermaid
%%{init: {"themeVariables":{"doneTaskBkgColor":"#bbf7d0","doneTaskBorderColor":"#15803d"}}}%%
gantt
    title Halfway implementation and reconciliation
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 1day
    todayMarker off

    section Completed preparation
    Shared foundation and milestone contracts :done, prep, 2026-10-29, 1d

    section Justin
    B0 Shared foundation                :done, milestone, b0, 2026-10-25, 0d
    B1 Accounts and profiles            :done, milestone, b1, 2026-10-26, 0d
    B2 Campsite setup                   :done, milestone, b2, 2026-10-26, 0d
    U1 Accounts and session UML         :done, u1, 2026-10-26, 1d
    B3 Discovery                        :done, milestone, b3, 2026-10-27, 0d
    B4 Lotteries                        :done, milestone, b4, 2026-10-27, 0d
    D1 Feedback review                  :done, milestone, d1, 2026-10-27, 0d
    Course base and task handoff        :base, 2026-10-30, 1d
    Review and integrate member work    :integration, 2026-10-30, 5d
    PR checks and connected paths       :checks, 2026-10-30, 5d
    Debug polish and shared integration :polish, 2026-10-31, 4d
    Final reconciliation and full checks :crit, reconcile, 2026-11-04, 1d
    Fixes and full-team rehearsal       :rehearsal, 2026-11-05, 1d
    Submit                              :milestone, submission, 2026-11-06, 0d

    section Yuduo
    H07 Lottery windows                 :done, h07, 2026-10-27, 1d
    BK1 Stay inputs and price           :bk1, 2026-10-30, 1d
    BK2 Calendar                        :bk2, 2026-10-30, 1d
    BK3 Wizard screens                  :bk3, 2026-10-31, 1d
    BK4 Live booking and confirmation   :bk4, 2026-11-01, 1d
    NL1 Notification log list           :nl1, 2026-11-02, 1d
    NL2 Event detail                    :nl2, 2026-11-03, 1d
    NL3 Recorded audience               :nl3, 2026-11-03, 1d

    section Jingchao
    H01 Display name                    :done, h01, 2026-10-26, 2d
    H02 Email and phone                 :done, h02, 2026-10-27, 2d
    RS1 Saved reader                    :rs1, 2026-10-30, 1d
    RS2 Active reservation lists        :rs2, 2026-10-31, 2d
    RS3 Cancel and reject               :rs3, 2026-11-02, 2d

    section Aron
    H04 Campsite ordering               :done, h04, 2026-10-26, 2d
    H05 Campsite text match             :done, h05, 2026-10-28, 1d
    H06 Guest capacity                  :done, h06, 2026-10-28, 1d
    IN1 Receipt state and rules         :in1, 2026-10-30, 2d
    IN2 Inbox interaction               :in2, 2026-11-01, 2d
    IN3 Notification settings           :in3, 2026-11-03, 1d

    section Yan
    Availability helper                 :yanhelper, 2026-10-30, 1d
    AD1 Browse and filters              :ad1, 2026-10-31, 2d
    AD2 Profile inspection              :ad2, 2026-11-02, 1d
    AD3 Image inspection                :ad3, 2026-11-03, 1d

    section Jixin
    U6 Notifications and admin UML      :done, u6, 2026-10-27, 1d
    Participant filter and tests        :jixinhelper, 2026-10-30, 1d
    DOC1 Focus CRC responsibilities     :doc1, 2026-10-31, 1d
    DOC2 Rework UML with feature owners :doc2, 2026-11-01, 3d
    DOC3 Align diagrams with merged code :doc3, 2026-11-04, 1d

    section Whole team
    Feature reviews and backlog updates :documents, 2026-10-30, 5d
    Implementation cutoff               :cutoff, 2026-11-03, 1d
    Submission candidate                :milestone, candidate, 2026-11-05, 0d
```

## Implementation and documentation

Each coding assignment includes screen content, state/controller behavior, feature navigation/factory and tests. Keep the agreed boundaries, implement against the supplied contracts and demonstrate each milestone before review. Members can make small commits at their own pace.

| Owner | Milestones in order |
| --- | --- |
| Yuduo, @BlerTNN | BK1 stay validation/pricing; BK2 calendar; BK3 wizard screens; BK4 live booking and confirmation; NL1 notification log list; NL2 event detail; NL3 recorded audience. |
| Jingchao, @justinjyc1123 | RS1 saved reservation/payment/terms reader; RS2 entrant/owner lists and their rules; RS3 cancellation/rejection. |
| Aron, @Guy1000 | IN1 receipt state and ordering/unread rules; IN2 Inbox interaction/navigation; IN3 notification settings. |
| Yan, @SheepishYan | Availability helper first; AD1 browse/filtering; AD2 profile inspection; AD3 image inspection. |
| Jixin, @Jixin521 | Participant filter and its tests first; DOC1 focus CRC responsibilities; DOC2 rework UML with feature owners; DOC3 align diagrams with merged code on November 4. |
| Justin, @by-justin | Common-base handoff, shared repositories/platform boundaries, central navigation, debug polish, reviews and integration. |

Justin reviews and merges the shared base before teammates start their implementation branches. Each feature depends on the base and its own earlier milestones. Request shared-contract changes through Justin rather than editing another member's files.

Yuduo builds booking before notification inspection. Keep the features separate: the second reads existing events and recipient facts; it does not add another notification-delivery system. Prioritize Jingchao's saved reader for integration, because booking and Inbox eventually open it. Their earlier stages can use fixtures while it is built.

Jixin simplifies the existing cards and diagrams around important model concepts, responsibilities and relationships. Original contributors stay credited. Each feature owner explains their changes and reviews the relevant material with him; documentation is not left for Jixin to infer from code alone.

Use the supplied tests before implementing behavior. Add the fixed declarations needed to compile, confirm failures describe missing behavior, then implement and run the agreed checks. Preserve accepted helper implementations and contributor history. A peer reviews behavior; Justin reviews boundaries and integrates with a merge commit through [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing).

Check progress together on October 31 and again before the November 3 cutoff. Raise missed milestones early. Final reconciliation on November 4 is the code/document comparison and full acceptance run, not the first time the team combines or tests its work.

## UML packages

Jixin leads CRC/UML revision across the packages. Original contributors remain credited and help review their material; current feature owners check the classes they implement. U1 and U6 are accepted starting points, not a reason to skip the final code comparison. Reconcile every package on November 4. The dates below are the original draft targets; issues record actual progress.

Each package has a domain/persistence view and a UI/control view. Keep the important classes, responsibilities and relationships readable, and update related CRC cards where needed.

| ID | Original package owner | Original draft target | Scope | Draft prerequisite / final comparison |
| --- | --- | --- | --- | --- |
| [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) | Justin | Oct 26 | Accounts, onboarding, session state, dependency wiring and local progress. Both UML views establish the example. | Agreed interfaces/CRC; compare [B0 #25](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/25)/[B1 #26](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/26) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U2 #59](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/59) | Jingchao | Oct 27–28 | Campsite creation, images, location and publication ownership. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U3 #60](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/60) | Yan | Oct 27–29 | Discovery, campsite details and availability. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B2 #27](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/27)/[B3 #28](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/28) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U4 #61](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/61) | Yuduo | Oct 27–29 | Lottery configuration, participation and draws. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B4 #29](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/29) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U5 #62](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/62) | Aron | Oct 27–30 | Booking, reservations and simulated payments. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30)/[B6 #31](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/31)/[B7 #32](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/32) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |
| [U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63) | Jixin | Oct 27–30 | Notifications, Inbox and read-only administration. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) example; compare [B5 #30](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/30)/[B8 #33](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/33)/[B9 #34](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/34) during [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) reconciliation. |

Each package includes a domain/persistence class diagram and a UI/control class diagram, with references to the existing screen mockups. The [UML package contracts and U1 example](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Packages) name the required types, relationships, boundaries and acceptance criteria.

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
| [R1 #73](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/73) | Reconcile Nov 4; accept Nov 5 | Reconcile final UML, backlog, storyboard, documentation, feedback, tests and sprint records; accept the candidate APK/revision and clean-build instructions. Confirm submission, lab/demo and assessment arrangements from published information or the TA. | [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58)–[U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63), [D1 #66](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/66)–[D5 #70](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/70), [Q1 #64](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/64), [Q2 #65](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/65) and required sprint/rehearsal records. |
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
