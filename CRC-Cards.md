CRC cards describe each important class's responsibilities and collaborators. Existing classes should match the current code; anticipated classes must be marked as planned.

## Session bootstrap, dependency wiring, and platform integrations

Prepared by [by-justin](https://github.com/by-justin) for [issue #12](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/12). Peer review is pending.

This example covers the existing `AppContainer` and six planned classes for session bootstrap, device identity, location, QR interaction, reservation exports, and OS/push notifications. Each card separates what the class knows from what it does, lists its collaborators, and records ownership, requirement references, and its boundary.

![CRC cards for AppContainer, SessionController, DeviceIdentityAdapter, LocationAdapter, QrAdapter, ReservationExportAdapter, and NotificationAdapter](https://github.com/user-attachments/assets/af5335a3-70b8-418a-b66c-1cfad831e37a)

[Open the full-size SVG](https://github.com/user-attachments/assets/af5335a3-70b8-418a-b66c-1cfad831e37a). The SVG includes the editable draw.io diagram data and can be opened in diagrams.net.

## Adding another feature's cards

- Follow the same card format: class name, responsibilities, collaborators, existing/planned status, ownership, requirement references, and boundary.
- Check the requirements and current source code. Coordinate shared collaborators with the related issue owners.
- Export a readable diagram image and attach it to your existing CRC issue. Add a feature section here with the embedded image, a short explanation, and a link to the issue.
- Link the published Wiki section from the issue and request a teammate's review before marking the task complete.

## Lottery participation, offers, and draws

Prepared by [BlerTNN](https://github.com/BlerTNN) for [issue #4](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/4). The page covers lottery configuration and offers, entrant participation and outcomes, repository operations, and the planned UI controllers. There are no optional WOW requirements listed for this CRC issue. Cross-feature boundaries follow the shared schema: Campsite owns listing/calendar data (#3), Booking owns reservations and inventory (#5), Notifications owns delivery and inbox receipts (#6), and Session owns app lifecycle scheduling (#12).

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

Implementation coordination: share image behavior through routes, reusable components, and repository operations. The collaboration between profile and image controllers does not require one ViewModel to own or manage another ViewModel.

![CRC cards for accounts, profiles, preferences, and settings](https://github.com/user-attachments/assets/42741e69-c957-49b3-a8c3-a4a857c60a6c)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/42741e69-c957-49b3-a8c3-a4a857c60a6c).

## Image attachments and Storage operations — Jingchao

Prepared by [justinjyc1123](https://github.com/justinjyc1123) for [issue #9](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/9). Reviewed and accepted by [by-justin](https://github.com/by-justin).

These cards cover profile and campsite images, uploads, replacement, removal, and Storage cleanup. Existing and planned classes are marked separately.

![CRC cards for image attachments and Storage operations](https://github.com/user-attachments/assets/df59ea44-85c3-4c05-99d3-53d4b13ddedc)

[Open the full-size editable SVG](https://github.com/user-attachments/assets/df59ea44-85c3-4c05-99d3-53d4b13ddedc).