Accepted backlog submissions describe the original user stories, story points, risk, proposed Halfway/Final releases, acceptance criteria, and dependencies. Task ownership and progress are tracked in [Project Part 2](https://github.com/orgs/CMPUT301F26stderr/projects/2) and the [backlog issues](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues?q=is%3Aissue%20label%3Abacklog).

## Part 3: Halfway checkpoint, November 6

The target is a working Firebase-connected prototype covering the core campsite, lottery, and reservation workflow, with supporting account, notification, and administrative browsing features. Build and integrate this workflow early, then expand coverage. Halfway is a delivery commitment; Final-marked work can be completed earlier when practical.

| Area | Halfway scope |
| --- | --- |
| [Accounts and profiles](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Accounts-and-Profiles) | Device-linked identity, profile editing, app policies, and profile images. |
| [Campsite listings and availability](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Campsite-Listings-and-Availability) | Owner campsite creation/publication, listing and detail views, photo/location entry, and calendar display and offered-night editing. |
| [Discovery](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Discovery-and-Promotional-QR) | Search, location/date/guest filters, results and summaries, campsite details, and campsite map display. |
| [Lottery configuration](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Lottery-Configuration-and-Draws) and [participation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Lottery-Participation) | Single-campsite lottery creation/publication, registration and winner-booking windows, maximum winners, entrant join/leave, owner participant lists, automatic foreground draws, and a manual draw fallback. |
| [Booking and confirmation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Booking-and-Confirmation) | Winners select available stay dates, acknowledge rules/policies, and confirm a reservation with simulated payment and persistent confirmation. |
| [Reservation management](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Reservation-Management) | Entrant and owner active reservation lists, entrant cancellation, owner rejection, and full simulated refunds. |
| [Notifications](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Notifications-and-Announcements) | Win/loss notifications, their Inbox presentation and destinations, and the persisted alert preference. |
| [Administration](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Administration) | Read-only browsing of campsites, profiles, images, and notification logs. |

### Main demonstration flow

Owner creates a campsite and offers stay nights → publishes a lottery → entrant discovers the campsite and joins → registration closes and the lottery draws → a winner chooses available dates and accepts the rules → the reservation and simulated payment are confirmed → entrant and owner inspect the saved reservation.

Also demonstrate entrant cancellation or owner rejection, including the saved cancellation, full simulated refund, and released nights. The losing entrant can inspect the loss notification and outcome.

Shared session/bootstrap, navigation, loading/error handling, and persistence integration support this flow. Calendar availability and lottery eligibility must agree with booking confirmation; notification destinations must open the corresponding saved record.

### Work planned for Final

The November 30 checkpoint adds the remaining mandatory stories, including multiple-campsite lotteries and booking selection, lottery/listing editing extensions, optional waitlist limits, QR generation/scanning, past/cancelled reservation browsing, CSV export, account and administrative removal, required ratings, owner announcements/history, reservation messaging, and admin message logs. Optional WOW features are prioritized after the mandatory flows are reliable; their detailed selections remain in the feature backlogs.

The linked story summaries retain the exact requirement IDs, points, risks, and release selections. This overview consolidates those selections; weekly sprint assignments remain in GitHub Issues and Projects. Update the overview and affected story entries together when changing release scope.

## Accepted submissions

| Group | User stories | Submission |
| --- | --- | --- |
| Lottery participation | US 01.01.06, 01.02.01, 01.02.02, 01.04.03 | [Backlog and review amendments](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Lottery-Participation) |
| Discovery and promotional QR | US 01.01.01–01.01.05, 01.12.01, 02.02.01; Geolocation Support; optional WOW 2, 3, 5 | [Backlog and review amendments](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Discovery-and-Promotional-QR) |
| Administration | US 03.01.01–03.08.01, 03.12.01 | [Backlog and review amendments](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Administration) |
| Accounts and profiles | US 01.07.03, 01.08.01, 01.09.01, 01.11.01, 03.11.01; profile images; optional WOW 6 | [Backlog and review amendments](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Accounts-and-Profiles) |
| Lottery configuration and draws | US 02.04.01–02.04.07, 02.05.01, 02.09.01 | [Accepted backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Lottery-Configuration-and-Draws) |
| Booking and confirmation | US 01.04.01, 01.04.02, 01.05.01, 01.05.02, 02.11.01; first-come first-served availability | [Accepted backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Booking-and-Confirmation) |
| Notifications and announcements | US 01.03.01, 01.03.02, 01.10.01, 02.10.01, 02.10.02 | [Accepted backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Notifications-and-Announcements) |
| Ratings and reviews | US 01.13.01; optional WOW 4 threaded replies and reactions | [Accepted backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Ratings-and-Reviews) |
| Campsite listings and availability | US 02.01.01–02.01.04, 02.03.01, 02.06.01; Availability Schedule | [Accepted backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Campsite-Listings-and-Availability) |
| Reservation management | US 01.06.01, 01.06.02, 01.07.01, 01.07.02, 02.07.01–02.07.03, 02.08.01; optional WOW 1 Reservation Map | [Accepted backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Reservation-Management) |
| Reservation messaging | US 02.12.01; optional WOW 7 entrant replies | [Accepted backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Reservation-Messaging) |

Halfway/Final selections describe planned application releases. Acceptance of a backlog document does not mark its application features implemented.
