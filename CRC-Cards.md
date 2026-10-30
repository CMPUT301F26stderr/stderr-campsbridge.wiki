CRC cards describe classes, their responsibilities, and the classes they work with. Planned classes are labelled separately from existing code.

Jixin leads the rework to focus on the important model concepts. Original contributors stay credited, and each feature owner reviews the relevant responsibilities and collaborators with him.

[Coverage and shared decisions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cross-Feature-Review) · [Review issue #13](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/13)

## Reservation messaging

Prepared by [Jixin521](https://github.com/Jixin521) for [issue #7](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/7), reviewed and amended by [by-justin](https://github.com/by-justin).

Owner messages, entrant reading, and the selected WOW 7 replies share one reservation conversation. Two-way messaging targets Final; admin inspection is read-only.

![Amended CRC cards for reservation messaging](https://github.com/user-attachments/assets/7f9657c5-2427-48cc-9fbd-451727d169d5)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/7f9657c5-2427-48cc-9fbd-451727d169d5) · [Download the amended draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Jixin-Reservation-Messaging-Amended.drawio).

## Session bootstrap, dependency wiring, and platform integrations

Prepared by [by-justin](https://github.com/by-justin) for [issue #12](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/12).

App setup, device identity, location, QR, file export, and system alerts. AppContainer exists; the integration classes shown as planned still need implementation.

![CRC cards for AppContainer, SessionController, DeviceIdentityAdapter, LocationAdapter, QrAdapter, ReservationExportAdapter, and NotificationAdapter](https://github.com/user-attachments/assets/af5335a3-70b8-418a-b66c-1cfad831e37a)

[Open the full-size SVG](https://github.com/user-attachments/assets/af5335a3-70b8-418a-b66c-1cfad831e37a).

## Lottery participation, offers, and draws

Prepared by [BlerTNN](https://github.com/BlerTNN) for [issue #4](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/4).

Lottery setup, campsite/night offers, waitlist membership, and draw outcomes. BookingRepository owns reservations; session wiring schedules draws.

![CRC cards for lottery configuration, offers, entries, repositories, and planned controllers](Lottery-Participation-Draws-dark.svg)

[Open the full-size SVG](Lottery-Participation-Draws-dark.svg) · [Part 2 draw.io diagram](https://drive.google.com/file/d/1uEKFnlpBeWxFShvDRNmRQ3qlCPMFAUa8/view?usp=drive_link).

## Reservations, simulated payments, and exports

Prepared by [BlerTNN](https://github.com/BlerTNN) for [issue #5](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/5).

Booking, cancellation/rejection, full simulated refunds, and exports. The reservation map is selected WOW 1 work for Final, separate from the course-required booking flow.

![CRC cards for reservations, simulated payments, exports, and the selected reservation map](Reservations-Payments-Exports.svg)

[Open the full-size SVG](Reservations-Payments-Exports.svg) · [Part 2 draw.io diagram](https://drive.google.com/file/d/1uEKFnlpBeWxFShvDRNmRQ3qlCPMFAUa8/view?usp=drive_link).

## Administrative browsing and removal

Prepared by [Guy1000](https://github.com/Guy1000) for [issue #10](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/10), reviewed and amended by [by-justin](https://github.com/by-justin).

Read-only inspection and coordinated removal. Feature repositories supply records; removal cleanup stays in the data layer.

![CRC cards for administrative browsing and removal](https://github.com/user-attachments/assets/4fd946e2-f71e-40f7-abda-f9a113465cb4)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/4fd946e2-f71e-40f7-abda-f9a113465cb4).

## Discovery, filtering, maps, and recommendations

Prepared by [Guy1000](https://github.com/Guy1000) for [issue #11](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/11), reviewed and amended by [by-justin](https://github.com/by-justin).

Search, filters, and campsite maps. Device-radius maps are selected WOW 3 work for Final; featured campsites remain stretch. ~~Match ranking~~ is dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback).

![CRC cards for discovery, filtering, maps, and recommendations](https://github.com/user-attachments/assets/40b5f113-058f-4aee-923d-495a7b4b1b90)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/40b5f113-058f-4aee-923d-495a7b4b1b90).

## Accounts, profiles, preferences, and settings — Jingchao

Prepared by [justinjyc1123](https://github.com/justinjyc1123) for [issue #2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/2).

Account data, granted roles, settings, and the bundled policy reader. Personalization remains stretch; ~~accessibility configuration screens~~ are dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback). Existing theme/settings support remains; booking retains its own accepted terms.

![CRC cards for accounts, profiles, preferences, and settings](https://github.com/user-attachments/assets/42741e69-c957-49b3-a8c3-a4a857c60a6c)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/42741e69-c957-49b3-a8c3-a4a857c60a6c).

## Image attachments and Storage operations — Jingchao

Prepared by [justinjyc1123](https://github.com/justinjyc1123) for [issue #9](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/9).

Profile/campsite image upload, replacement, removal, and cleanup. Images use the shared image repository.

![CRC cards for image attachments and Storage operations](https://github.com/user-attachments/assets/df59ea44-85c3-4c05-99d3-53d4b13ddedc)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/df59ea44-85c3-4c05-99d3-53d4b13ddedc).

## Campsite listings, details, and availability

Prepared by [SheepishYan](https://github.com/SheepishYan) for [issue #3](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/3), reviewed and amended by [by-justin](https://github.com/by-justin).

Listing creation/publication and offered-night editing. Booking owns occupied nights and refunds; calendar saves must handle partial progress.

![CRC cards for campsite listings, details, and availability](https://github.com/user-attachments/assets/e0a8ec89-8233-4ad2-bcc5-6f0313fd9ced)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/e0a8ec89-8233-4ad2-bcc5-6f0313fd9ced) · [Download the draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Yan-Campsite-Listings-and-Availability.drawio).

## Notifications, Inbox, and announcements

Prepared by [SheepishYan](https://github.com/SheepishYan) for [issue #6](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/6), reviewed and amended by [by-justin](https://github.com/by-justin).

Saved events, per-recipient read state, and delivery. Lottery/Booking create their events; shared platform integration handles OS alerts and exports.

![CRC cards for notifications, inbox, and announcements](https://github.com/user-attachments/assets/d1c35d0c-0154-432b-bf63-5e9d71b97155)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/d1c35d0c-0154-432b-bf63-5e9d71b97155) · [Download the draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Yan-Notifications-Inbox-and-Announcements.drawio).

## Ratings, threaded reviews, and reactions

Review threads and reactions are selected WOW 4 work for Final.

Prepared by [by-justin](https://github.com/by-justin) for [issue #8](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/8).

Course-required ratings and selected replies/reactions. Rating summaries come from reviews; Discovery owns stretch carousel selection. ~~Match-score ranking~~ is dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback).

![CRC cards for ratings, threaded reviews, and reactions](https://github.com/user-attachments/assets/0a709baf-e144-4ba3-b454-be8adf52055b)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/0a709baf-e144-4ba3-b454-be8adf52055b) · [Download the draw.io file](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Ratings-Threaded-Reviews-and-Reactions.drawio).

## Updating cards

- Keep the class name, responsibilities, collaborators, requirement IDs, and existing/planned status clear.
- Preserve other members’ sections. Embed a readable image here and link the source issue or editable diagram.
- Request review in the issue; its author closes it after acceptance.
