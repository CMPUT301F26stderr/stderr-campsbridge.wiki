View reservations, cancel or reject a stay, and show simulated refunds.

Prepared by [by-justin](https://github.com/by-justin) for [issue #17](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/17). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 01.06.01 | 2 | Low | Halfway |
| US 01.06.02 | 1 | Low | Final |
| US 01.07.01 | 3 | Medium | Halfway |
| US 01.07.02 | 2 | Medium | Final |
| US 02.07.01 | 3 | Medium | Halfway |
| US 02.07.02 | 1 | Low | Final |
| US 02.07.03 | 1 | Low | Final |
| US 02.08.01 | 2 | Medium | Halfway |
| WOW 1 Reservation Map (selected) | 3 | Medium | Final |

## Acceptance criteria

### US 01.06.01

As an entrant, I want to view a list of my active reservations.

- The signed-in entrant can open E09 My reservations and see only their uncancelled upcoming and current stays, showing campsite name, location, check-in, checkout, and a clear Upcoming or In progress label.
- Selecting a row opens the matching saved E10 reservation overview. Its booked campsite, guests, reference, accepted rules, and payment/refund details come from saved booking records rather than the current listing.
- Active rows sort by check-in ascending, then reservation ID. A cancelled stay leaves Active; at local checkout the stay moves to Past without needing a database edit or app restart.
- Loading, no active reservations, and retrieval failure are distinct. Retry preserves the selected category; reopening with the same account restores the saved records.

### US 01.06.02

As an entrant, I want to view a list of my past reservations.

- The entrant can switch to Past and see their uncancelled stays whose checkout date has arrived in the booked campsite timezone, sorted by checkout descending, then reservation ID.
- Selecting a past stay opens its retained overview, accepted terms, and simulated payment. Later campsite edits or removal do not overwrite its booked name, location, or terms.
- Cancelled reservations do not also appear as completed past stays. Loading, empty, and failure states reuse the list behavior from US 01.06.01.

### US 01.07.01

As an entrant, I want to cancel my campsite reservation.

- From their active reservation overview, the entrant can choose Cancel, review the campsite/dates and full simulated-refund consequence, optionally enter a reason, and explicitly confirm. Dismissing the confirmation changes nothing.
- Cancellation records the actual entrant, role, time, and optional reason; records the full simulated refund; releases every occupied night; and queues the cancellation event in one coordinated operation. Retain the reservation, original charge, accepted terms, and consumed winning opportunity.
- Show submission progress and prevent repeated taps. Confirm success only after the operation commits; the overview then shows Cancelled, and the stay leaves Active. A failed operation leaves no partial cancellation/refund/inventory release and offers retry.
- An uncertain network acknowledgement triggers a refresh of the saved reservation before retry. Repeating a completed cancellation preserves its original cancellation/refund metadata and does not duplicate the event.
- The entrant can cancel only their own uncancelled reservation before its checkout date in the booked timezone. Completed stays show no cancellation action, and the repository must reject the same operation if called directly.

### US 01.07.02

As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV.

- After cancellation, the entrant can revisit the saved cancelled overview and read its reference, campsite, stay dates, cancellation time, initiator/reason, and full simulated-refund amount.
- The entrant receives a persistent cancellation Inbox entry through the shared notification pipeline. Opening it opens that reservation; foreground/OS alerts follow notification preferences and system permission. A queued event alone is not presented as delivered.
- From the cancelled overview/payment page, the entrant can save or share a cancellation CSV with the same saved facts, currency, and cancellation/refund timestamps. Generate the file on demand and reuse the booking-confirmation CSV exporter; do not persist CSV blobs or a second confirmation record.
- CSV correctly escapes commas, quotes, and line breaks. Cancelling the Android picker changes no reservation data; a file failure offers retry without repeating cancellation.
- Alert opt-out retains Inbox history and the export path. Owner rejection uses the same confirmation paths and identifies the owner as initiator. Providing both notification and CSV is a planning choice; the original requirement permits either.

### US 02.07.01

As a campsite owner, I want to view a list of active reservations.

- The owner can open O09 and see active reservations across their campsites, with an optional campsite filter. Entering from O02 Manage campsite starts with that campsite selected.
- Each row identifies the entrant, campsite, local stay dates, and Upcoming/In progress state. Rows use the same active definition and ascending check-in order as entrant lists, with reservation ID as tie-breaker.
- Selecting a row opens the same E10 overview with owner actions. Resolve the entrant through account data; for a removed or unavailable profile show an explicit unavailable-profile label rather than dropping the booking.
- Only reservations belonging to this owner's campsites are shown. Campsites with no reservations add no placeholder bookings; retained/removed campsite records still support history.
- Loading, empty, partial per-campsite retrieval failure, and complete failure are explicit. Never label a partially retrieved combined list as complete; retry keeps the campsite/category filter, and changing it does not leave another campsite's rows under the new heading.

### US 02.07.02

As a campsite owner, I want to view a list of past reservations.

- The owner can select Past with the same all-campsites or one-campsite scope. Show uncancelled stays at or after local checkout, ordered by checkout descending, then reservation ID.
- Each row retains entrant context, booked campsite, and dates; selecting it opens the saved overview and payment/terms. A removed listing/profile does not erase the stay or fabricate profile details.
- Reuse the owner list's loading, empty, failure, filtering, and retry behavior. Past stays offer no rejection action.

### US 02.07.03

As a campsite owner, I want to view a list of cancelled reservations.

- The owner can select Cancelled for all owned campsites or the selected campsite. Include entrant cancellations, owner rejections, and administrative cancellations without treating them as completed stays.
- Each row identifies the booked campsite, entrant context, stay dates, cancellation time, and initiator role. Sort by cancellation time descending, then reservation ID; opening a row shows the stored reason and simulated refund.
- Reopening retains the same records. The original cancellation actor/time remain unchanged by repeated operations; loading, empty, and failure states reuse the owner list infrastructure.

### US 02.08.01

As a campsite owner, I want to reject a reservation.

- The owner can choose Reject from an active reservation for their own campsite, inspect its entrant/stay and full simulated-refund consequence, optionally enter a reason, and explicitly confirm.
- Reuse the cancellation operation with the actual owner account and OWNER role. The reservation becomes cancelled with owner attribution, every occupied night is released, the full simulated refund is recorded, and the entrant's cancellation event is queued together.
- Owner and entrant overviews identify this as an owner rejection using saved cancellation metadata. Do not introduce a separate rejected document, duplicated status field, or payment flow.
- Use the cancellation flow's in-progress, failure, uncertain-acknowledgement refresh, and repeat-operation behavior. Cancelling the dialog performs no writes; unrelated owners and completed stays cannot be rejected.
- The entrant sees the saved outcome after refresh/reopening, and the owner list moves it out of Active. Final adds its dedicated Cancelled category and the notification/CSV presentation under US 01.07.02.

### WOW 1 Reservation Map

Selected for Final. Entrants can view their reservations on a map.

- E09 offers List/Map for the entrant's Active and Past categories. Switching preserves the category and represents the same set of reservations; cancelled records are excluded from these map categories.
- Place markers using `bookedCampsite.location`, not the current listing or the phone's location. Later listing edits/removal cannot move a historical stay.
- Selecting a marker exposes campsite and stay-date previews and opens the correct existing reservation overview. Multiple reservations at the same coordinates remain individually selectable through the marker's preview list.
- No reservations, loading failure, and map-service unavailability have clear feedback; the ordinary list remains reachable. Displaying booked coordinates does not require device-location permission.
- Reuse the discovery map adapter and shared selection/preview component. Do not store map pins, rendered maps, or another location copy. If the shared map integration is unavailable, re-estimate before commitment rather than treating its implementation as included in these incremental points.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Categories | Cancelled takes precedence. Otherwise a stay is Active before its campsite-local checkout date, including upcoming/current stays, and Past on or after checkout. |
| Date changes | Use the saved campsite timezone and an injected clock. Update categories on foreground return and relevant local midnight; a database listener alone does not detect time passing. |
| Cancellation cutoff | Proposed policy: cancel/reject only before the local checkout date. Validate this with the TA. The repository must enforce it too; this guard is not yet implemented. |
| History | Keep saved campsite details, accepted terms, original payment, and consumed win. Resolve current entrant information separately; do not copy it into each booking. |
| Related work | Booking creates reservations and the shared detail/payment view. Cancellation, refunds, released nights, and their event must save together. Notifications and CSV use the same saved facts. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)
