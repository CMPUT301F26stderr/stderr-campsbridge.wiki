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
