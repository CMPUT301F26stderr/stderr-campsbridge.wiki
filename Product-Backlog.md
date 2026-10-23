Use [Issues](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues) and [Project Part 2](https://github.com/orgs/CMPUT301F26stderr/projects/2) for assignments, dates, and progress. The pages below record agreed feature behavior; accepting a planning task does not mean the feature is implemented.

## Backlog conventions

- Keep each original story ID and description, relative story points, Low/Medium/High risk, and Halfway/Final release.
- Estimate the complete feature, including UI, logic, saving, integration, and tests. Count shared work once; points are not days.
- Preserve input after failures, distinguish empty results from errors, and show success only after saving succeeds. Verify important boundaries and recovery paths.
- Keep optional WOW work separate. The feature pages list options; they do not commit the team to building all of them.

## Part 3: Halfway checkpoint, November 6

Build the Firebase-connected campsite, lottery, and reservation flow, with account, notification, and read-only admin support.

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

Create campsite and offer nights → publish lottery → discover and join → draw → winner chooses dates and accepts rules → confirm simulated payment → entrant and owner inspect the reservation.

Also show cancellation or owner rejection, the full simulated refund, released nights, and a losing entrant's notification/result. The shared startup, navigation, calendar, and notification links must support the same saved records.

## Final checkpoint, November 30

Add multiple-campsite lotteries/booking, general editing, waitlist limits, QR, past/cancelled reservation lists, CSV, account/admin removal, ratings, owner announcements/history, reservation messaging, and admin message logs. Prioritize required work before choosing optional additions.

Halfway work may be finished early. Change this release plan and the affected story entries together when scope changes.

## Feature backlogs

| Group | Planning record |
| --- | --- |
| Lottery participation | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Lottery-Participation) |
| Discovery and promotional QR | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Discovery-and-Promotional-QR) |
| Administration | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Administration) |
| Accounts and profiles | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Accounts-and-Profiles) |
| Lottery configuration and draws | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Lottery-Configuration-and-Draws) |
| Booking and confirmation | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Booking-and-Confirmation) |
| Notifications and announcements | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Notifications-and-Announcements) |
| Ratings and reviews | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Ratings-and-Reviews) |
| Campsite listings and availability | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Campsite-Listings-and-Availability) |
| Reservation management | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Reservation-Management) |
| Reservation messaging | [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Reservation-Messaging) |
