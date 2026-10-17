The selected Campsbridge prototype contains **149 references: 73 base screens, 75 state/dialog/role references, and one shared-control reference**, documented below as embedded screenshots with brief behavior and transition notes.

Setup enters the chosen entrant or owner experience; returning accounts enter an available workspace, and administrator access is granted separately.

| Workspace | Primary destinations |
| --- | --- |
| Entrant | Explore · My lotteries · Reservations · Inbox · Profile |
| Owner | Campsites · Lotteries · Reservations · Inbox · Profile |
| Administrator | Browse · Logs · Profile |

## Functionality and requirement coverage

| Functionality | References | Relevant requirements |
| --- | --- | --- |
| [Onboarding](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#onboarding) | 6 | US 01.09.01; identity/roles Q&A; optional onboarding preferences support WOW 5. |
| [Profile & account](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#profile--account) | 11 | US 01.07.03, 01.08.01, 01.09.01, 03.11.01; profile-image and role Q&A. |
| [Settings & policies](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#settings--policies) | 9 | US 01.10.01, 01.11.01; WOW 5–6. |
| [Explore & campsite details](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews#explore--campsite-details) | 15 | US 01.01.01–01.01.06, 01.12.01; geolocation features; WOW 2, 3, 5; administrator inspection also supports US 03.01.01 and 03.04.01. |
| [Reviews & replies](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews#reviews--replies) | 3 | US 01.13.01; WOW 4. |
| [Entrant lotteries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking#entrant-lotteries) | 22 | US 01.01.06, 01.02.01–01.04.03; notification entry paths are shown on the inbox page. |
| [Booking flow](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking#booking-flow) | 9 | US 01.04.01–01.05.02; US 02.11.01. |
| [Reservations & payments](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging#reservations--payments) | 16 | US 01.05.01–01.07.02, 02.07.01–02.08.01; WOW 1. |
| [Inbox & conversations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging#inbox--conversations) | 11 | US 01.03.01–01.03.02, 01.05.01–01.05.02, 01.07.02, 02.10.01–02.10.02, 02.12.01, 03.08.01, 03.12.01; WOW 7. |
| [Owner campsite workspace](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#owner-campsite-workspace) | 9 | US 02.01.01–02.03.01, 02.06.01; campsite removal also supports US 03.01.01. |
| [Campsite setup](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#campsite-setup) | 8 | US 02.01.01–02.01.04; availability and image-upload features. |
| [Lottery setup](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#lottery-setup) | 7 | US 02.04.01–02.04.07. |
| [Owner lottery workspace](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#owner-lottery-workspace) | 12 | US 02.04.06, 02.05.01, 02.09.01–02.11.01. |
| [Administration](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/07-Administration#administration) | 10 | US 03.01.01–03.08.01, 03.12.01; granted-role switching is shown on the account page. |

[Shared UI conventions and component reference](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/01-Conventions) define consistent implementation across these journeys.

Loading, failure, joined, cancelled, and submitting screenshots are states of their host screens rather than additional permanent navigation destinations. System photo pickers, QR scanning, sharing, and date/time input use platform/library surfaces; their entry and return behavior is described alongside the app screens.

These screenshots and annotations describe intended behavior; they do not establish completed Android implementation or test results.
