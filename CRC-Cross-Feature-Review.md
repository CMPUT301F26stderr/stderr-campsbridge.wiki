Accepted by [by-justin](https://github.com/by-justin) on October 20, 2026 for [review #13](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/13). This accepts the class analysis, not completed app behavior.

## Requirement coverage

All active stories have a class-analysis owner below. Repeated IDs show collaboration. Archived stories are excluded; pooling, availability, QR, Firebase, roles, images, and geolocation use these same groups.

| Feature analysis | Cards | Active requirements |
| --- | --- | --- |
| [#2: Accounts, profiles, preferences, and settings](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/2) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#accounts-profiles-preferences-and-settings--jingchao) | US 01.07.03, US 01.08.01, US 01.09.01, US 01.10.01, US 01.11.01, US 03.11.01. |
| [#3: Campsite listings, details, and availability](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/3) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#campsite-listings-details-and-availability) | US 01.01.04, US 01.01.05, US 01.01.06, US 02.01.01, US 02.01.02, US 02.01.03, US 02.01.04, US 02.03.01, US 02.06.01. |
| [#4: Lottery participation, offers, and draws](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/4) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#lottery-participation-offers-and-draws) | US 01.01.06, US 01.02.01, US 01.02.02, US 01.03.01, US 01.03.02, US 01.04.01, US 01.04.02, US 01.04.03, US 02.04.01, US 02.04.02, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.06, US 02.04.07, US 02.05.01, US 02.09.01. |
| [#5: Reservations, simulated payments, and exports](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/5) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#reservations-simulated-payments-and-exports) | US 01.04.01, US 01.04.02, US 01.05.01, US 01.05.02, US 01.06.01, US 01.06.02, US 01.07.01, US 01.07.02, US 02.07.01, US 02.07.02, US 02.07.03, US 02.08.01, US 02.11.01. |
| [#6: Notifications, Inbox, and announcements](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/6) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#notifications-inbox-and-announcements) | US 01.03.01, US 01.03.02, US 01.05.01, US 01.05.02, US 01.07.02, US 01.10.01, US 02.10.01, US 02.10.02, US 03.08.01. |
| [#7: Reservation messaging](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/7) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#reservation-messaging) | US 02.12.01, US 03.12.01. |
| [#8: Ratings, threaded reviews, and reactions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/8) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#ratings-threaded-reviews-and-reactions) | US 01.13.01. |
| [#9: Image attachments and Storage operations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/9) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#image-attachments-and-storage-operations--jingchao) | US 02.01.02, US 03.03.01, US 03.06.01. |
| [#10: Administrative browsing and removal](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/10) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#administrative-browsing-and-removal) | US 01.08.01, US 03.01.01, US 03.02.01, US 03.03.01, US 03.04.01, US 03.05.01, US 03.06.01, US 03.07.01, US 03.08.01, US 03.12.01. |
| [#11: Discovery, filtering, maps, and recommendations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/11) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#discovery-filtering-maps-and-recommendations) | US 01.01.01, US 01.01.02, US 01.01.03, US 01.01.04, US 01.01.05. |
| [#12: Session bootstrap, dependency wiring, and platform integrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/12) | [Wiki cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards#session-bootstrap-dependency-wiring-and-platform-integrations) | US 01.09.01, US 03.11.01, US 02.05.01, US 01.12.01, US 02.02.01, US 01.05.02, US 01.07.02, US 01.03.01, US 01.03.02, US 01.10.01, US 02.10.01. |

## Shared decisions

| Area | Decision |
| --- | --- |
| Booking | Use BookingRepository, not a second ReservationRepository. Booking saves reservation, occupied nights, simulated payment/refund, accepted terms, and the related event together. Cancellation does not restore a used win. |
| Administration | Share ModerationViewModel across features. It can inspect logs without sending messages, changing read state, or deleting message history. A separate image-view controller is optional. |
| Account and session | One SessionController owns identity and selected workspace. The role picker uses granted roles; it neither grants ADMIN nor creates a second session. |
| Policy readers | Profile/settings owns bundled app guidelines (US 01.11.01). Booking owns the exact terms accepted for a reservation (US 02.11.01). |
| Screen state | Controller and ViewModel names describe one screen-state role, not two required layers. Use repository interfaces; one ViewModel must not own another. |
| Data ownership | Campsites owns listings/offered nights; Lottery owns entries/offers/outcomes; Booking owns reservations/charges; Images owns uploads/attachments; Notifications owns Inbox history/delivery. |
| Images and generated output | Upload bytes to Storage, relationships to Firestore. Check uncertain publication before deleting a blob. Generate QR images and CSV from saved facts; do not store duplicate display artifacts. |
| Draws | Foreground scheduling and manual fallback use the same draw. Resume without replacing committed outcomes, and expose results only after completion. No closed-app draw or replacement winner is required. |
| Messaging | One conversation per reservation. Owner sending and entrant reading are course-required; entrant replies are selected WOW 7 work for Final. Admin inspection remains read-only. |
| Settings and maps | Preserve unrelated settings during updates. Alert opt-out keeps Inbox/messages. Required campsite maps use stored coordinates; device-radius search is selected WOW 3 work for Final. Existing palette/scale fields remain, without configuration screens. |

## Selected and dropped WOW features

| Feature | Related analysis |
| --- | --- |
| Reservation map (selected, Final) | [#5](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/5), [#12](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/12); use saved reservation locations. |
| ~~Match score~~ | [#11](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/11), [#2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/2); ~~derive ranking from preferences and filters~~. Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback). |
| Nearby map (selected, Final) | [#11](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/11), [#12](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/12); reuse campsite coordinates and the shared map integration, with device-location/radius filtering. |
| Featured carousel (stretch) | [#11](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/11), [#2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/2); derive featured selection from preferences if time permits. |
| Review replies/reactions (selected, Final) | [#8](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/8). |
| ~~Accessibility settings~~ | [#2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/2); ~~apply shared colors and sizes alongside system scaling through configuration screens~~. Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback); retained theme behavior and ordinary system scaling remain. |
| Entrant message replies (selected, Final) | [#7](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/7); extend the existing conversation. |

The [backlog selection](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog#selected-wow-features) owns scope: WOW 1/3/4/7 target Final, WOW 5 is stretch, and WOW 2/6 are dropped. The Halfway commitment is unchanged.

## Implementation work still to settle

- Connect device identity, session recovery, maps, QR, photo selection, file export, and OS alerts. Agree image limits and other platform choices before adding new rules.
- Wire foreground draws, delivery, and cleanup using a suitable user session. The global pending-work helper currently needs admin capability.
- Define screen state and navigation from the prototypes, including loading, empty, failure, and preserved input.
- Apply campsite-local reservation categories and the proposed checkout cancellation cutoff. Share owner reservation lists across owned campsites.
- Preserve settings during edits. ~~Agree match-ranking rules.~~ Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback). Define preference-based featured selection only if the stretch carousel is scheduled; it does not block browsing or booking.

[CRC cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards) · [Backlog](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md) · [Schema](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/SCHEMA.md)
