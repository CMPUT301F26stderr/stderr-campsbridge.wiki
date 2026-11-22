**Final timeline**

Finish by **November 28, end of day**, Edmonton time. The course deadline is **November 30 at 5 p.m.** November 29–30 is contingency time, not planned feature work.

The proposed work dates include implementation, checks, review and merge. Merge each milestone as it is ready. All required features should be on `main` by November 24; November 25–26 is for the combined app, Firebase rehearsal and diagrams. Rehearse on November 27, then finish corrections and submission checks on November 28.

**Gantt chart**

Updated November 22. Green means accepted; yellow means ready for review or within its scheduled work window; red means unfinished or unconfirmed after its target day; grey means scheduled later. Overdue work stays red while awaiting review or a prerequisite. Dates use Edmonton time and whole calendar days, including weekends. Paired task codes form one milestone.

CS1 is accepted through [PR #205](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/205). ACC1 and ACC3 are accepted through [PR #206](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/206). RS4 is accepted through [PR #208](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/208). REV1 and REV4 are accepted through [PR #209](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/209). QR1 and QR2 are accepted through [PR #207](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/207) and [PR #213](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/213). LOT1 and LOT3 are accepted through [PR #216](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/216) and [PR #217](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/217). LOT2 is accepted through [PR #219](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/219). LOT4 is accepted through [PR #222](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/222). AD4 and AD5 are accepted through [PR #212](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/212), [PR #218](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/218) and the [shared inspection wiring](https://github.com/CMPUT301F26stderr/stderr-campsbridge/commit/1d2a59284a8b3bb5d519fb106fae48a3eaac6403). AD6 is accepted through [PR #220](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/220). AD7 and AD8 are accepted through [PR #221](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/221). ANN1 is accepted through [PR #223](https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/223). The November 15 meeting is recorded in [Meeting Record 3](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Record-3).

```mermaid
%%{init: {"themeVariables":{"doneTaskBkgColor":"#bbf7d0","doneTaskBorderColor":"#15803d","activeTaskBkgColor":"#fef08a","activeTaskBorderColor":"#a16207","activeTaskTextColor":"#1f2937","critBkgColor":"#fecaca","critBorderColor":"#b91c1c","taskBkgColor":"#e5e7eb","taskBorderColor":"#9ca3af","taskTextColor":"#1f2937","taskTextDarkColor":"#1f2937","taskTextOutsideColor":"#1f2937"},"gantt":{"barHeight":24,"barGap":10,"topPadding":50,"leftPadding":110,"rightPadding":40,"fontSize":12,"sectionFontSize":14}}}%%
gantt
    title Final implementation and reconciliation
    dateFormat YYYY-MM-DD HH:mm
    axisFormat %b %d
    tickInterval 1day
    todayMarker off
    accTitle: Final project schedule, November 13 to 30, 2026
    accDescr: Feature work ends November 24. Verification and diagrams end November 26. Rehearsal is November 27. Team completion is November 28 end of day. The course deadline is November 30 at 5 p.m. Edmonton time.

    section Justin
    Shared baseline accepted :done, milestone, baseline, 2026-11-13 00:00, 0d
    Shared integration, Firebase and release :active, lead, 2026-11-14 00:00, 15d

    section Yuduo
    CS1#58; Edit campsite details (#146) :done, cs1, 2026-11-14 00:00, 2d
    LOT1 / LOT3#58; Multi-site setup and capacity (#151, #153) :done, lot13, 2026-11-16 00:00, 2d
    LOT2#58; Edit saved lotteries (#152) :done, lot2, 2026-11-18 00:00, 2d
    LOT4#58; Collaborating owners (#199) :done, lot4, 2026-11-20 00:00, 2d
    BK5#58; Winner campsite choice (#145) :active, bk5, 2026-11-22 00:00, 1d
    LP1#58; Decline a win (#154) :lp1, 2026-11-23 00:00, 1d

    section Jingchao
    ACC1 / ACC3#58; Removal and profile photos (#140, #196) :done, acc13, 2026-11-14 00:00, 2d
    RS4#58; Reservation history (#160) :done, rs4, 2026-11-16 00:00, 1d
    REV1 / REV4#58; Ratings and written reviews (#157, #197) :done, rev14, 2026-11-17 00:00, 2d
    MSG1 / MSG2#58; Reservation conversations (#163, #198) :crit, msg12, 2026-11-19 00:00, 3d

    section Aron
    QR1 / QR2#58; Display and scan QR codes (#147, #148) :done, qr12, 2026-11-14 00:00, 2d
    ANN1#58; Send announcements (#155) :done, ann1, 2026-11-17 00:00, 2d
    ANN2#58; Sent history (#156) :active, ann2, 2026-11-22 00:00, 2d

    section Yan
    AD4#58; Remove campsites and profiles (#142) :done, ad4, 2026-11-16 00:00, 1d
    AD5#58; Remove images (#143) :done, ad5, 2026-11-17 00:00, 1d
    AD7 / AD8#58; Moderate feedback (#200, #201) :done, ad78, 2026-11-19 00:00, 2d
    ACC2#58; Shared-account workspaces (#141) :crit, acc2, 2026-11-21 00:00, 1d

    section Jixin
    AD6#58; Read-only message logs (#144) :done, ad6, 2026-11-19 00:00, 3d
    DOC4#58; Final CRC and UML (#203) :doc4, 2026-11-25 00:00, 2d

    section Whole team
    Team meeting :done, milestone, meeting15, 2026-11-15 00:00, 0d
    Team meeting :crit, milestone, meeting17, 2026-11-17 00:00, 0d
    Team meeting :milestone, meeting24, 2026-11-24 00:00, 0d
    Features merged :milestone, features, 2026-11-24 23:59, 0d
    Team meeting :milestone, meeting26, 2026-11-26 00:00, 0d
    Integrated checks complete :milestone, checked, 2026-11-26 23:59, 0d
    Demo rehearsal :rehearsal, 2026-11-27 00:00, 1d
    Team complete :milestone, complete, 2026-11-28 23:59, 0d
    Course deadline (5 pm) :milestone, deadline, 2026-11-30 17:00, 0d

    click cs1 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/146"
    click lot13 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/151"
    click lot2 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/152"
    click lot4 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/199"
    click bk5 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/145"
    click lp1 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/154"
    click ad6 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/144"
    click acc13 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/140"
    click rs4 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/160"
    click rev14 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/157"
    click msg12 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/163"
    click qr12 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/147"
    click ann1 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/155"
    click ann2 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/156"
    click ad4 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/142"
    click ad5 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/143"
    click ad78 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/200"
    click acc2 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/141"
    click doc4 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/203"
    click baseline href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/pull/202"
    click meeting15 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes"
    click meeting17 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes"
    click meeting24 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes"
    click meeting26 href "https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes"
```

**Tasks**

| Owner | Task | Work dates |
| --- | --- | --- |
| Yuduo | [CS1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/146): Edit campsite details | Nov 14–15 |
| Yuduo | [LOT1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/151) / [LOT3](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/153): Multi-site setup and capacity | Nov 16–17 |
| Yuduo | [LOT2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/152): Edit saved lotteries | Nov 18–19 |
| Yuduo | [LOT4](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/199): Collaborating owners | Nov 20–21 |
| Yuduo | [BK5](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/145): Winner campsite choice | Nov 22 |
| Yuduo | [LP1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/154): Decline a win | Nov 23 |
| Jingchao | [ACC1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/140) / [ACC3](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/196): Removal and profile photos | Nov 14–15 |
| Jingchao | [RS4](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/160): Reservation history | Nov 16 |
| Jingchao | [REV1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/157) / [REV4](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/197): Ratings and written reviews | Nov 17–18 |
| Jingchao | [MSG1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/163) / [MSG2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/198): Reservation conversations | Nov 19–21 |
| Aron | [QR1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/147) / [QR2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/148): Display and scan QR codes | Nov 14–15 |
| Aron | [ANN1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/155): Send announcements | Nov 17–18 |
| Aron | [ANN2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/156): Sent history | Nov 22–23 |
| Yan | [AD4](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/142): Remove campsites and profiles | Nov 16 |
| Yan | [AD5](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/143): Remove images | Nov 17 |
| Yan | [AD7](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/200) / [AD8](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/201): Moderate feedback | Nov 19–20 |
| Yan | [ACC2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/141): Shared-account workspaces | Nov 21 |
| Jixin | [AD6](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/144): Read-only message logs | Nov 19–21 |
| Jixin | [DOC4](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/203): Final CRC and UML | Nov 25–26 |

**Team meetings**

Meet as a team on November 15, 17, 24 and 26. The chart marks the dates; times are still to be confirmed (Edmonton time). Use [Meeting notes](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Meeting-Notes) for the records.

**Dependencies and shared work**

Jingchao’s account-removal work finishes before Yan’s admin removal. His feedback page finishes before Yan’s moderation, and his messaging finishes before Aron’s sent-history integration. Feature owners check their area of the diagrams as their PRs merge; Jixin finishes the accepted overview on November 25–26.

Justin handles shared interfaces, ongoing reviews and merges, Firebase setup, combined verification and release in one workstream through November 28. Have the Final Firebase project, seeded demo accounts and release connection ready by November 20 so the final rehearsal can use shared live data.

Optional maps, carousel, CSV, threaded replies and reactions stay outside this schedule. Raise delays in the assigned issue before its target day; keep the November 28 team finish fixed.
