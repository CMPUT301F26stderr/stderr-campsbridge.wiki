Browse and remove inappropriate content; inspect notification and message logs.

Prepared by [Guy1000](https://github.com/Guy1000) for [issue #19](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/19). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 03.01.01 | 5 | High | Final |
| US 03.02.01 | 5 | High | Final |
| US 03.03.01 | 3 | Medium | Final |
| US 03.04.01 | 2 | Low | Halfway |
| US 03.05.01 | 3 | Medium | Halfway |
| US 03.06.01 | 3 | Medium | Halfway |
| US 03.07.01 | 5 | High | Final |
| US 03.08.01 | 3 | Medium | Halfway |
| US 03.12.01 | 5 | High | Final |

## Acceptance criteria

### US 03.01.01

As an admin, I want to remove registered campsites.

- An administrator can browse registered campsites and open the relevant campsite inspection view.
- The inspection view identifies the selected campsite and provides a removal action to an authorized administrator.
- Selecting removal displays a confirmation prompt identifying the campsite and explaining the consequences of removal.
- Cancelling the prompt leaves the campsite and its associated data unchanged.
- Confirming removal invokes the original moderation operation, and the app reports success only after the operation succeeds.
- A successfully removed campsite no longer appears in ordinary campsite browsing or discovery.
- If removal fails, the app displays an understandable error and does not falsely report success.
- The app handles a campsite that has already been removed or is no longer available without attempting to remove an unrelated record.
- Removal consequences for active lotteries, reservations, availability, and associated images follow agreed cross-feature rules.

### US 03.02.01

As an admin, I want to remove profiles.

- An administrator can browse profiles and open the selected profile's inspection view.
- The inspection view provides enough identifying information and relevant account context to select the correct profile.
- The removal action displays a confirmation prompt identifying the selected profile and explaining the consequences of removal.
- Cancelling the prompt leaves the profile unchanged.
- Confirming removal invokes the original moderation operation and displays success only after it completes.
- A removed profile is no longer presented as an active profile in ordinary profile browsing.
- If the profile has owned campsites, active lotteries, reservations, messages, or uploaded images, the app follows the agreed removal and retention rules.
- If removal fails, the app displays an error and preserves the last confirmed state.
- If a profile has already been removed, the app displays an appropriate unavailable-profile state and provides a way to return to moderation browsing.

### US 03.03.01

As an admin, I want to remove images.

- An administrator can open an uploaded image from the administration image-browsing workflow.
- The inspection view identifies the image and, where available, its parent profile or campsite.
- Selecting removal displays a confirmation prompt identifying the selected image.
- Cancelling the prompt leaves the image and its references unchanged.
- Confirming removal invokes the original image/moderation operation and reports success only after the removal operation succeeds.
- Removing an image does not remove its parent profile or campsite.
- If image removal involves both a database reference and a Storage object, partial failure is handled according to the existing retryable cleanup contract.
- If the image has already been removed or is unavailable, the app displays an appropriate state and does not affect another image.
- A failed removal produces clear feedback and does not falsely report that the image has been removed.

### US 03.04.01

As an admin, I want to browse campsites.

- The administrator can browse registered campsites with enough summary information to identify each listing.
- Selecting a campsite opens the corresponding inspection view.
- An empty campsite list is represented explicitly.
- A loading or retrieval failure is distinguished from an empty list.

### US 03.05.01

As an admin, I want to browse profiles.

- An administrator can browse registered profiles with sufficient information to identify each profile.
- The administrator can search profiles or filter them by role, consistent with the administration design.
- Selecting a profile opens an inspection view showing relevant profile information, roles, image, and owned campsites when available.
- A profile that has been removed or is unavailable is represented clearly, and the administrator can return to profile browsing.
- An empty result set is distinguishable from a loading or retrieval failure.
- A retrieval failure produces clear feedback and allows a retry.
- The browsing workflow does not expose administrative removal controls to unauthorized users.

### US 03.06.01

As an admin, I want to browse uploaded images so I can remove them if necessary.

- An administrator can browse uploaded images available for moderation.
- Each result displays a usable image preview or placeholder and enough information to distinguish the image.
- The administrator can open an image for inspection.
- The inspection view identifies the parent profile or campsite when that association is available.
- Selecting an image for inspection does not remove it.
- The inspection workflow provides access to the removal action described in US 03.03.01.
- An empty image collection is represented explicitly.
- Loading and retrieval failures are distinguished from an empty collection and provide appropriate feedback.
- Missing or inaccessible Storage objects do not crash the browsing screen or prevent the administrator from returning to the image list.

### US 03.07.01

As an admin, I want to remove campsite owners that violate app policy.

- An administrator can locate a campsite owner through profile browsing and inspect the associated account and owned campsites.
- The inspection view provides a removal action for an authorized administrator.
- Selecting removal displays a confirmation prompt identifying the owner and explaining the consequences for their account and owned listings.
- Cancelling the prompt leaves the owner account and associated records unchanged.
- Confirming removal invokes the original moderation operation and reports success only after the operation succeeds.
- The removed owner can no longer use the removed account's owner privileges.
- Owned campsites, active lotteries, reservations, messages, and historical records are handled according to agreed cross-feature removal rules.
- If removal fails, the app displays an understandable error and does not falsely report success.
- If the owner account is already removed or unavailable, the app displays an appropriate state and provides a way to return to browsing.

### US 03.08.01

As an admin, I want to review logs of all notifications.

- An administrator can open a notification log and browse saved notification events available to the system.
- Each log entry displays enough information to distinguish the event, including its type, relevant timestamp, and available recipient or audience information.
- Selecting an event opens a read-only detail view with the available event information.
- Where applicable, the administrator can inspect the intended audience or recipients of the notification.
- The log distinguishes an empty event collection from a loading or retrieval failure.
- A retrieval failure produces clear feedback and allows a retry.
- Reviewing a log does not modify notification records, resend notifications, or change recipient preferences.
- The interface handles incomplete or unavailable event details without crashing.

### US 03.12.01

As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite.

- An administrator can browse message logs for communications from campsite owners to entrants associated with a reservation.
- Each log entry provides enough context to identify the sender, recipient, relevant campsite or reservation, and available timestamp.
- Selecting a log entry opens a read-only conversation view displaying the available message history in the correct order.
- The log includes only messages within the agreed scope of owner-to-entrant communications associated with reservations.
- The administrator can distinguish an empty conversation from a loading or retrieval failure.
- A retrieval failure produces clear feedback and allows a retry.
- Viewing a conversation does not send messages, alter the conversation, or change reservation state.
- If a related profile, campsite, or reservation has been removed or is unavailable, the log handles the missing context without exposing an unrelated record.
- The interface follows the project's access-control rules for administrator-only log access.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Permissions | Administrative actions require the granted role; hiding controls is not enough. Ordinary participants and administrators use different actions on shared detail views. |
| Removal effects | Use shared moderation operations. Account/owner removal must handle owned listings, active lotteries, current/future reservations, refunds, and retained history consistently. Confirm warnings and retention wording. |
| Images | Removing an image removes its attachment/bytes through retryable cleanup, not the parent profile or campsite. Missing/already-removed records must not affect another item. |
| Logs | Inspection is read-only: do not resend events, change preferences, send messages, or mark participant messages read. Confirm available audience information and retained reservation-message history. |
| Release boundary | Halfway is campsite/profile/image browsing and notification logs. Removals and message logs are Final. Image inspection is shared with later removal; the read-only Halfway view must not suggest removal already works. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/07-Administration) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/user-attachments/files/33705030/administration-backlog.md).
