[![UI screens with clickable red outlines](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Campsbridge-UI-Transitions-preview.png)](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Campsbridge-UI-Transitions.pdf)

[Open the storyboard (PDF)](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Campsbridge-UI-Transitions.pdf). Follow each cursor and arrow to the next screen or a named destination. Click a red dotted control or destination label to jump there. Shared controls use references such as Entrant Home, Owner Home and Admin Home, with matching screen numbers. Automatic state changes are labelled below the screen; unoutlined controls are static.

[Open the interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/).

Screen numbers match the interactive prototype. On the individual screen pages, red dotted outlines and destination labels show the linked controls. Requirement IDs appear under each image.

Follow the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/01-Conventions) and [selected scope](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog#selected-wow-features). ~~Match scores and accessibility settings~~ are dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback). Their images, links, and crossed-out descriptions remain as references. WOW 1/3/4/7 target Final; WOW 5 is stretch. The Halfway commitment is unchanged.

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
| [Settings & policies](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#settings--policies) | Camping preferences, notifications, ~~accessibility~~ (dropped per TA feedback), and policies. |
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

- QR scanning, photo picking, and file sharing use Android or library surfaces. Their controls do not introduce another app screen.
- Drawing and result screens show the visible states. Automatic drawing at registration close needs no owner interaction; the manual draw is a fallback.
- The prototype uses sample content and does not establish implementation coverage. Saved data, alerts, maps, and communication need verified application wiring; recommendations remain stretch. Do not implement the crossed-out accessibility rows, match badges, or best-match scoring shown in retained images.
