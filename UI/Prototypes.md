[Open the interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/).

The screens below show the app layout, important dialogs, and how controls move between screens. Screen numbers match the interactive prototype. Red dotted outlines mark linked controls; the arrow beside each outline names its destination. Back returns to the screen you came from. Use the screen numbers to find destinations in these pages or in the interactive prototype.

Requirement IDs appear beneath each screen. The shared UI conventions explain calendar appearance, colors, spacing, and controls that will use Android components.

| Workspace | Main destinations |
| --- | --- |
| Entrant | Explore · My lotteries · Reservations · Inbox · Profile |
| Owner | Campsites · Lotteries · Reservations · Inbox · Profile |
| Administrator | Browse · Logs · Profile |

## Screen groups

| Functionality | What it shows |
| --- | --- |
| [Onboarding](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#onboarding) | Choose an entrant or owner experience and set up a profile. |
| [Profile & account](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#profile--account) | Edit personal details, switch workspaces, and remove an account. |
| [Settings & policies](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#settings--policies) | Camping preferences, notifications, accessibility, and policies. |
| [Explore & campsite details](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews#explore--campsite-details) | Search, filters, maps, campsite information, and lottery entry. |
| [Reviews & replies](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews#reviews--replies) | Ratings, reactions, and review threads. |
| [Entrant lotteries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking#entrant-lotteries) | Join or leave a waitlist, check results, and accept or decline an opportunity. |
| [Booking](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking#booking-flow) | Choose a campsite and dates, accept rules, and confirm a stay. |
| [Reservations & payments](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging#reservations--payments) | Reservation history, cancellation, owner rejection, and simulated refunds. |
| [Inbox & conversations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging#inbox--conversations) | Notifications, announcements, and reservation messages. |
| [Owner campsite workspace](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#owner-campsite-workspace) | Manage listings, view availability, and share a promotional QR code. |
| [Campsite setup](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#campsite-setup) | Enter campsite details, upload a photo, offer nights, and publish. |
| [Lottery setup](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#lottery-setup) | Allocate campsites and nights, set windows and capacity, and publish. |
| [Owner lottery workspace](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#owner-lottery-workspace) | Manage participants, draw results, reservations, and announcements. |
| [Administration](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/07-Administration#administration) | Inspect and remove content, switch granted roles, and review logs. |

[Shared UI conventions and component reference](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/01-Conventions).

## Design notes

- Calendar drawings are illustrative. Use the shared calendar and Material date/time inputs during implementation.
- QR scanning, photo picking, and file sharing use Android or library surfaces. Their controls do not introduce another app screen.
- The lost-result screen is present; an entrant-facing lost-notification example is still needed.
- Drawing and result screens show the visible states. Automatic drawing at registration close needs no owner interaction; the manual draw is a fallback.
- Device identity, notification delivery, persistence, and personalized recommendations describe intended app behavior. The interactive prototype uses sample content.
