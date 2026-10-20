CRC cards describe each important class's responsibilities and collaborators. Existing classes should match the current code; anticipated classes must be marked as planned.

[Cross-feature review and requirement coverage](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cross-Feature-Review) records the integrated ownership checks, active-story mapping, optional WOW coverage, and scenario walkthroughs for [issue #13](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/13).

## Reservation messaging

Prepared by [Jixin521](https://github.com/Jixin521) for [issue #7](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/7), reviewed and amended by [by-justin](https://github.com/by-justin). Accepted for Part 2. The four-card layout and existing model/repository responsibilities are preserved from Jixin’s submission.

These cards cover Message, FirestoreMessageRepository implementing MessageRepository, the planned ConversationViewModel, and the shared planned ModerationViewModel from #10. The conversation controller receives account/reservation context through session/route wiring, handles loading/empty/failure state, preserves failed drafts, and exposes navigation callbacks.

US 02.12.01 includes owner sending and entrant reading. Optional WOW 7 adds entrant replies in the same reservation conversation. US 03.12.01 is read-only administrative log inspection: it does not send messages, acknowledge a participant’s messages, or delete their history. Account/campsite/image removal remains separate moderation behavior. Messaging owns coordinated message/event persistence and read acknowledgements; Notifications owns alert delivery and presentation.

![Amended CRC cards for reservation messaging](https://github.com/user-attachments/assets/7f9657c5-2427-48cc-9fbd-451727d169d5)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/7f9657c5-2427-48cc-9fbd-451727d169d5) · [Download the amended draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Jixin-Reservation-Messaging-Amended.drawio). The SVG also contains its editable diagram data. The original submission remains linked in issue #7.

## Session bootstrap, dependency wiring, and platform integrations

Prepared by [by-justin](https://github.com/by-justin) for [issue #12](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/12). Included and accepted in the [cross-feature review](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cross-Feature-Review) for issue #13.

This example covers the existing `AppContainer` and six planned classes for session bootstrap, device identity, location, QR interaction, reservation exports, and OS/push notifications. Each card separates what the class knows from what it does, lists its collaborators, and records ownership, requirement references, and its boundary.

![CRC cards for AppContainer, SessionController, DeviceIdentityAdapter, LocationAdapter, QrAdapter, ReservationExportAdapter, and NotificationAdapter](https://github.com/user-attachments/assets/af5335a3-70b8-418a-b66c-1cfad831e37a)

[Open the full-size SVG](https://github.com/user-attachments/assets/af5335a3-70b8-418a-b66c-1cfad831e37a). The SVG includes the editable draw.io diagram data and can be opened in diagrams.net.

## Adding another feature's cards

- Follow the same card format: class name, responsibilities, collaborators, existing/planned status, ownership, requirement references, and boundary.
- Check the requirements and current source code. Coordinate shared collaborators with the related issue owners.
- Export a readable diagram image and attach it to your existing CRC issue. Add a feature section here with the embedded image, a short explanation, and a link to the issue.
- Link the published Wiki section from the issue and request a teammate's review before marking the task complete.

## Lottery participation, offers, and draws

Prepared by [BlerTNN](https://github.com/BlerTNN) for [issue #4](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/4). The page covers lottery configuration and offers, entrant participation and outcomes, repository operations, and the planned UI controllers. There are no optional WOW requirements listed for this CRC issue. The booking collaborator is the existing `BookingRepository` (#5); the published export uses that canonical name. Cross-feature boundaries follow the shared schema: Campsite owns listing/calendar data (#3), Booking owns reservations and inventory (#5), Notifications owns delivery and inbox receipts (#6), and Session owns app lifecycle scheduling (#12).

![CRC cards for lottery configuration, offers, entries, repositories, and planned controllers](Lottery-Participation-Draws-dark.svg)

[Open the full-size SVG](Lottery-Participation-Draws-dark.svg). The shared [Part 2 draw.io diagram](https://drive.google.com/file/d/1uEKFnlpBeWxFShvDRNmRQ3qlCPMFAUa8/view?usp=drive_link) now includes the editable BlerTNN pages for lottery participation and reservations.


## Reservations, simulated payments, and exports

Prepared by [BlerTNN](https://github.com/BlerTNN) for [issue #5](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/5). These cards cover reservation creation and history, owner rejection, cancellation and full simulated refunds, and reservation export. Existing domain and Firestore classes follow the current implementation; the entrant and owner controllers are marked planned.

The ownership boundaries follow the shared design: Campsite (#3) owns listing and calendar data; Lottery (#4) owns wins and offers; Booking (#5) coordinates reservation, inventory, simulated payment/refund, and confirmation writes; Notifications (#6) owns persisted events and inbox receipts. `ReservationExportAdapter` remains the planned platform integration in #12 and is listed as a collaborator rather than duplicated here. `ReservationMapController` is explicitly marked optional WOW and does not affect the required booking flows.

![CRC cards for reservations, simulated payments, exports, and the optional reservation map](Reservations-Payments-Exports.svg)

[Open the full-size SVG](Reservations-Payments-Exports.svg). The shared [Part 2 draw.io diagram](https://drive.google.com/file/d/1uEKFnlpBeWxFShvDRNmRQ3qlCPMFAUa8/view?usp=drive_link) includes the editable page **Yuduo - Reservations**.

## Administrative browsing and removal

Prepared by [Guy1000](https://github.com/Guy1000) for [issue #10](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/10), reviewed and amended by [by-justin](https://github.com/by-justin). These cards distinguish the existing moderation contract and removal implementation from the planned administrative ViewModel. Browsing, logs, and image deletion use their feature repositories; removal cleanup stays in the data layer.

![CRC cards for administrative browsing and removal](https://github.com/user-attachments/assets/4fd946e2-f71e-40f7-abda-f9a113465cb4)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/4fd946e2-f71e-40f7-abda-f9a113465cb4).

## Discovery, filtering, maps, and recommendations

Prepared by [Guy1000](https://github.com/Guy1000) for [issue #11](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/11), reviewed and amended by [by-justin](https://github.com/by-justin). These cards describe the planned discovery ViewModel and filters alongside existing supporting models. Account, campsite, and review models are shared with their feature analyses; nearby maps, match ranking, and the featured carousel are identified as optional WOW behavior.

![CRC cards for discovery, filtering, maps, and recommendations](https://github.com/user-attachments/assets/40b5f113-058f-4aee-923d-495a7b4b1b90)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/40b5f113-058f-4aee-923d-495a7b4b1b90).

## Accounts, profiles, preferences, and settings — Jingchao

Prepared by [justinjyc1123](https://github.com/justinjyc1123) for [issue #2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/2). Reviewed and accepted by [by-justin](https://github.com/by-justin).

These cards cover accounts, profiles, roles, preferences, and settings. Existing and planned classes are marked separately; personalization and accessibility are optional WOW work.

US 01.11.01 is owned by this profile/settings flow: navigation opens a read-only app policy/guidelines page backed by bundled resources. It requires no new persistence entity and is separate from historical booking terms.

Implementation coordination: share image behavior through routes, reusable components, and repository operations. The collaboration between profile and image controllers does not require one ViewModel to own or manage another ViewModel.

![CRC cards for accounts, profiles, preferences, and settings](https://github.com/user-attachments/assets/42741e69-c957-49b3-a8c3-a4a857c60a6c)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/42741e69-c957-49b3-a8c3-a4a857c60a6c).

## Image attachments and Storage operations — Jingchao

Prepared by [justinjyc1123](https://github.com/justinjyc1123) for [issue #9](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/9). Reviewed and accepted by [by-justin](https://github.com/by-justin).

These cards cover profile and campsite images, uploads, replacement, removal, and Storage cleanup. Existing and planned classes are marked separately.

![CRC cards for image attachments and Storage operations](https://github.com/user-attachments/assets/df59ea44-85c3-4c05-99d3-53d4b13ddedc)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/df59ea44-85c3-4c05-99d3-53d4b13ddedc).

## Campsite listings, details, and availability

Prepared by [SheepishYan](https://github.com/SheepishYan) for [issue #3](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/3), reviewed and amended by [by-justin](https://github.com/by-justin). Reviewed and accepted for Part 2.

These cards develop Yan’s campsite listing and availability analysis into the existing campsite/detail/night models, repository contract, Firestore implementation, supporting codecs, and planned campsite/calendar ViewModels.

Campsite owns listing data, publication, and offered-night editing. Lottery owns allocations and waitlist membership; Booking owns reservation lists, claims, cancellation, and refunds. Images use the shared image boundary. Calendar saves account for occupied-night conflicts and partial progress.

![CRC cards for campsite listings, details, and availability](https://github.com/user-attachments/assets/e0a8ec89-8233-4ad2-bcc5-6f0313fd9ced)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/e0a8ec89-8233-4ad2-bcc5-6f0313fd9ced) · [Download the draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Yan-Campsite-Listings-and-Availability.drawio). The SVG also contains its editable diagram data. Existing and planned classes are marked separately; these cards do not claim that pending controllers or platform integrations are implemented.

## Notifications, Inbox, and announcements

Prepared by [SheepishYan](https://github.com/SheepishYan) for [issue #6](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/6), reviewed and amended by [by-justin](https://github.com/by-justin). Reviewed and accepted for Part 2.

These cards develop Yan’s Notifications and Inbox analysis into shared event content, per-recipient receipts, the repository contract and implementation, coordinated event writes, supporting codecs, and planned inbox/announcement ViewModels.

Lottery and Booking create their own result/confirmation events through coordinated writes. Notifications owns persisted history and receipt delivery. Account settings owns alert preferences, the shared NotificationAdapter in #12 owns OS/push integration, and ReservationExportAdapter owns CSV export. Administration reuses the shared notification log contract.

![CRC cards for notifications, inbox, and announcements](https://github.com/user-attachments/assets/d1c35d0c-0154-432b-bf63-5e9d71b97155)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/d1c35d0c-0154-432b-bf63-5e9d71b97155) · [Download the draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Yan-Notifications-Inbox-and-Announcements.drawio). The SVG also contains its editable diagram data. Existing and planned classes are marked separately; these cards do not claim that pending controllers or platform integrations are implemented.

## Ratings, threaded reviews, and reactions

Prepared by [by-justin](https://github.com/by-justin) for [issue #8](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/8). Accepted for Part 2.

These cards cover Review, Reply, Reaction, the existing FirestoreReviewRepository implementation of ReviewRepository, and the planned ReviewsViewModel. Each card records responsibilities, collaborators, status, ownership, requirement references, and its boundary.

US 01.13.01 covers required campsite ratings. Threaded replies and review reactions are separate optional WOW 4 behavior; existing persistence models do not imply completed UI. Rating summaries are derived rather than stored on campsite records, and discovery owns recommendation ranking.

![CRC cards for ratings, threaded reviews, and reactions](https://github.com/user-attachments/assets/0a709baf-e144-4ba3-b454-be8adf52055b)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/0a709baf-e144-4ba3-b454-be8adf52055b) · [Download the draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Ratings-Threaded-Reviews-and-Reactions.drawio). The SVG also contains its editable diagram data.
