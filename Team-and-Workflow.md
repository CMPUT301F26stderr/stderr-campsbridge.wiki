## Resources

| Resource | Usage |
| --- | --- |
| [Project Part 2](https://github.com/orgs/CMPUT301F26stderr/projects/2) | Track task ownership and progress. Move your issue between the current Todo, In Progress, and Done statuses. |
| [Issues](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues) | Read task scope and acceptance criteria; record progress, blockers, deliverable links, and review feedback. |
| [CRC cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards) | Publish the class analysis. The session/platform cards provide a formatting example. |
| [UI references](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/00-Overview) | Consult the agreed screen illustrations and interaction descriptions. |
| [Requirements and clarifications](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md) | Check active user-story IDs, Q&A, and optional WOW features before designing a feature. |
| [Part 2 deliverables](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/01_prep.md) | Check the required backlog, UI/storyboard, CRC, and collaboration deliverables. |
| [Application repository](https://github.com/CMPUT301F26stderr/stderr-campsbridge) | Read and change application code, tests, and executable configuration. |
| [Code ownership and boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md) | Check which package or repository owns an operation and how dependencies should flow. |
| [Contribution guide](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/CONTRIBUTING.md) | Follow the local setup, checks, branching, and pull-request conventions for code changes. |
| [Download latest APK](https://github.com/CMPUT301F26stderr/stderr-campsbridge/releases/download/beta/app-debug.apk) | Download the debug APK from the latest verified main build. The [rolling beta release](https://github.com/CMPUT301F26stderr/stderr-campsbridge/releases/tag/beta) identifies its source commit and CI run. |
| [CI runs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/actions/workflows/ci.yml) | Inspect build/check results and download run-specific APKs or reports. Actions artifacts are retained for 14 days. |

## Current tasks

Current assignments cover CRC analysis and documentation. Detailed scope and acceptance criteria are in the issues; live progress is tracked in the Project.

| Team member | CRC tasks |
| --- | --- |
| [Justin Zhang / by-justin](https://github.com/by-justin) | [#12 Session bootstrap, dependency wiring, and platform integrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/12)<br>[#13 Cross-feature review and requirement coverage](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/13) |
| [Yuduo Tian / BlerTNN](https://github.com/BlerTNN) | [#4 Lotteries, participation, and draws](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/4)<br>[#5 Reservations, simulated payments, and exports](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/5) |
| [Aron Derksen / Guy1000](https://github.com/Guy1000) | [#10 Administrative browsing and removal](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/10)<br>[#11 Discovery, filtering, maps, and recommendations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/11) |
| [Yan Zhou / SheepishYan](https://github.com/SheepishYan) | [#3 Campsite listings, details, and availability](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/3)<br>[#6 Notifications, inbox, and announcements](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/6) |
| [Jingchao Yang / justinjyc1123](https://github.com/justinjyc1123) | [#2 Accounts, profiles, preferences, and settings](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/2)<br>[#9 Image attachments and Storage operations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/9) |
| [Jixin Zhang / Jixin521](https://github.com/Jixin521) | [#7 Reservation messaging](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/7)<br>[#8 Ratings, threaded reviews, and reactions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/8) |

The cross-feature review in #13 follows the feature analyses and checks the completed set for coverage, consistent ownership, and compatible collaborators.

## CRC workflow

1. Read your issue, its requirement references, and the related domain/data code. Move the task to In Progress when work begins.
2. Coordinate shared classes and interfaces with the affected issue owners. Record blockers or decisions in the issue.
3. Publish cards on the CRC Wiki page using the example format. When editing the Wiki through Git, pull before committing and preserve other members' sections.
4. Post the Wiki section link in your issue and request a teammate's review. Keep the task In Progress while review or corrections are outstanding.
5. After the acceptance criteria and review are complete, close the issue and set its Project status to Done.

Record each person's work through their own commits, issue updates, and reviews. Application code changes follow the contribution guide and pull-request checks.
