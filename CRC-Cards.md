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

[Open the full-size SVG](Lottery-Participation-Draws-dark.svg). The shared [Part 2 draw.io diagram](https://drive.google.com/file/d/1uEKFnlpBeWxFShvDRNmRQ3qlCPMFAUa8/view?usp=drive_link) is still awaiting the editable BlerTNN page; its editor currently reports a disconnected session.
