Prepared by [by-justin](https://github.com/by-justin) for [issue #17](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/17). Accepted for the Part 2 product backlog.

## Scope and estimation

Points estimate each complete story, including UI, application logic, persistence, integration, and verification. They are relative effort, not days or remaining work. Existing code informs the contracts and reuse; its presence does not mark these user-facing stories complete. Shared lists, overview, exporter, notification delivery, and maps are counted once and extended by later stories.

Halfway proposes entrant and owner active lists plus cancellation/rejection, alongside booking and its persistent confirmation. Final adds past/cancelled browsing, cancellation CSV/notification presentation, and the optional reservation map. These are proposed functional releases to coordinate with the combined backlog. Closing this issue accepts the planning document only.

## Story summary

| Entry | Classification | Points | Risk | Proposed release |
| --- | --- | ---: | --- | --- |
| US 01.06.01 | Mandatory | 2 | Low | Halfway |
| US 01.06.02 | Mandatory | 1 | Low | Final |
| US 01.07.01 | Mandatory | 3 | Medium | Halfway |
| US 01.07.02 | Mandatory | 2 | Medium | Final |
| US 02.07.01 | Mandatory | 3 | Medium | Halfway |
| US 02.07.02 | Mandatory | 1 | Low | Final |
| US 02.07.03 | Mandatory | 1 | Low | Final |
| US 02.08.01 | Mandatory | 2 | Medium | Halfway |
| WOW 1 Reservation Map | Optional | 3 | Medium | Final |

## Reservation conventions

- **Active:** no cancellation and local today is earlier than checkout. This includes upcoming stays and stays in progress. **Past:** no cancellation and local today is on/after checkout. **Cancelled:** cancellation metadata is present, regardless of dates. Cancellation takes precedence; owner rejection is a cancellation initiated as OWNER.
- Interpret today separately in each reservation's `bookedCampsite.timeZone`, using an injectable clock. Check-in is inclusive and checkout exclusive. Recompute on foreground return and the relevant local midnight while the screen stays open; a Firestore listener alone will not emit just because a date changes.
- Derive categories and labels from saved dates/cancellation rather than persisting a status enum. Use the same grouping rules for lists, maps, and available actions.
- **Proposed cancellation cutoff:** an uncancelled upcoming or current stay may be cancelled/rejected until its local checkout date; completed stays are read-only. Requirements do not specify a finer cutoff. This is a planning decision to validate with TA feedback, not an existing repository guarantee. Add the repository-side cutoff and boundary tests when implementing the feature; currently `cancel()` has no date guard.
- Keep booked campsite/terms snapshots and the original payment authoritative for history and exports. Resolve current entrant profile separately; never copy it into reservations solely to populate owner rows.

## Mandatory stories

### US 01.06.01

As an entrant, I want to view a list of my active reservations.

Points: **2** | Risk: **Low** | Proposed release: **Halfway**

Acceptance criteria:

- The signed-in entrant can open E09 My reservations and see only their uncancelled upcoming and current stays, showing campsite name, location, check-in, checkout, and a clear Upcoming or In progress label.
- Selecting a row opens the matching saved E10 reservation overview. Its booked campsite, guests, reference, accepted rules, and payment/refund details come from saved booking records rather than the current listing.
- Active rows sort by check-in ascending, then reservation ID. A cancelled stay leaves Active; at local checkout the stay moves to Past without needing a database edit or app restart.
- Loading, no active reservations, and retrieval failure are distinct. Retry preserves the selected category; reopening with the same account restores the saved records.

### US 01.06.02

As an entrant, I want to view a list of my past reservations.

Points: **1** | Risk: **Low** | Proposed release: **Final**

Acceptance criteria:

- The entrant can switch to Past and see their uncancelled stays whose checkout date has arrived in the booked campsite timezone, sorted by checkout descending, then reservation ID.
- Selecting a past stay opens its retained overview, accepted terms, and simulated payment. Later campsite edits or removal do not overwrite its booked name, location, or terms.
- Cancelled reservations do not also appear as completed past stays. Loading, empty, and failure states reuse the list behavior from US 01.06.01.

### US 01.07.01

As an entrant, I want to cancel my campsite reservation.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

Acceptance criteria:

- From their active reservation overview, the entrant can choose Cancel, review the campsite/dates and full simulated-refund consequence, optionally enter a reason, and explicitly confirm. Dismissing the confirmation changes nothing.
- Cancellation records the actual entrant, role, time, and optional reason; records the full simulated refund; releases every occupied night; and queues the cancellation event in one coordinated operation. Retain the reservation, original charge, accepted terms, and consumed winning opportunity.
- Show submission progress and prevent repeated taps. Confirm success only after the operation commits; the overview then shows Cancelled, and the stay leaves Active. A failed operation leaves no partial cancellation/refund/inventory release and offers retry.
- An uncertain network acknowledgement triggers a refresh of the saved reservation before retry. Repeating a completed cancellation preserves its original cancellation/refund metadata and does not duplicate the event.
- The entrant can cancel only their own uncancelled reservation before its checkout date in the booked timezone. Completed stays show no cancellation action, and the repository must reject the same operation if called directly.

### US 01.07.02

As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV.

Points: **2** | Risk: **Medium** | Proposed release: **Final**

Acceptance criteria:

- After cancellation, the entrant can revisit the saved cancelled overview and read its reference, campsite, stay dates, cancellation time, initiator/reason, and full simulated-refund amount.
- The entrant receives a persistent cancellation Inbox entry through the shared notification pipeline. Opening it opens that reservation; foreground/OS alerts follow notification preferences and system permission. A queued event alone is not presented as delivered.
- From the cancelled overview/payment page, the entrant can save or share a cancellation CSV with the same saved facts, currency, and cancellation/refund timestamps. Generate the file on demand and reuse the booking-confirmation CSV exporter; do not persist CSV blobs or a second confirmation record.
- CSV correctly escapes commas, quotes, and line breaks. Cancelling the Android picker changes no reservation data; a file failure offers retry without repeating cancellation.
- Alert opt-out retains Inbox history and the export path. Owner rejection uses the same confirmation paths and identifies the owner as initiator. Providing both notification and CSV is a planning choice; the original requirement permits either.

### US 02.07.01

As a campsite owner, I want to view a list of active reservations.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

Acceptance criteria:

- The owner can open O09 and see active reservations across their campsites, with an optional campsite filter. Entering from O02 Manage campsite starts with that campsite selected.
- Each row identifies the entrant, campsite, local stay dates, and Upcoming/In progress state. Rows use the same active definition and ascending check-in order as entrant lists, with reservation ID as tie-breaker.
- Selecting a row opens the same E10 overview with owner actions. Resolve the entrant through account data; for a removed or unavailable profile show an explicit unavailable-profile label rather than dropping the booking.
- Only reservations belonging to this owner's campsites are shown. Campsites with no reservations add no placeholder bookings; retained/removed campsite records still support history.
- Loading, empty, partial per-campsite retrieval failure, and complete failure are explicit. Never label a partially retrieved combined list as complete; retry keeps the campsite/category filter, and changing it does not leave another campsite's rows under the new heading.

### US 02.07.02

As a campsite owner, I want to view a list of past reservations.

Points: **1** | Risk: **Low** | Proposed release: **Final**

Acceptance criteria:

- The owner can select Past with the same all-campsites or one-campsite scope. Show uncancelled stays at or after local checkout, ordered by checkout descending, then reservation ID.
- Each row retains entrant context, booked campsite, and dates; selecting it opens the saved overview and payment/terms. A removed listing/profile does not erase the stay or fabricate profile details.
- Reuse the owner list's loading, empty, failure, filtering, and retry behavior. Past stays offer no rejection action.

### US 02.07.03

As a campsite owner, I want to view a list of cancelled reservations.

Points: **1** | Risk: **Low** | Proposed release: **Final**

Acceptance criteria:

- The owner can select Cancelled for all owned campsites or the selected campsite. Include entrant cancellations, owner rejections, and administrative cancellations without treating them as completed stays.
- Each row identifies the booked campsite, entrant context, stay dates, cancellation time, and initiator role. Sort by cancellation time descending, then reservation ID; opening a row shows the stored reason and simulated refund.
- Reopening retains the same records. The original cancellation actor/time remain unchanged by repeated operations; loading, empty, and failure states reuse the owner list infrastructure.

### US 02.08.01

As a campsite owner, I want to reject a reservation.

Points: **2** | Risk: **Medium** | Proposed release: **Halfway**

Acceptance criteria:

- The owner can choose Reject from an active reservation for their own campsite, inspect its entrant/stay and full simulated-refund consequence, optionally enter a reason, and explicitly confirm.
- Reuse the cancellation operation with the actual owner account and OWNER role. The reservation becomes cancelled with owner attribution, every occupied night is released, the full simulated refund is recorded, and the entrant's cancellation event is queued together.
- Owner and entrant overviews identify this as an owner rejection using saved cancellation metadata. Do not introduce a separate rejected document, duplicated status field, or payment flow.
- Use the cancellation flow's in-progress, failure, uncertain-acknowledgement refresh, and repeat-operation behavior. Cancelling the dialog performs no writes; unrelated owners and completed stays cannot be rejected.
- The entrant sees the saved outcome after refresh/reopening, and the owner list moves it out of Active. Final adds its dedicated Cancelled category and the notification/CSV presentation under US 01.07.02.

## Optional WOW 1 Reservation Map

Original feature description:

Entrants can view a map of their past and active reservations.

Points: **3** (incremental to reservation lists and shared map integration) | Risk: **Medium** | Proposed release: **Final**

Acceptance criteria:

- E09 offers List/Map for the entrant's Active and Past categories. Switching preserves the category and represents the same set of reservations; cancelled records are excluded from these map categories.
- Place markers using `bookedCampsite.location`, not the current listing or the phone's location. Later listing edits/removal cannot move a historical stay.
- Selecting a marker exposes campsite and stay-date previews and opens the correct existing reservation overview. Multiple reservations at the same coordinates remain individually selectable through the marker's preview list.
- No reservations, loading failure, and map-service unavailability have clear feedback; the ordinary list remains reachable. Displaying booked coordinates does not require device-location permission.
- Reuse the discovery map adapter and shared selection/preview component. Do not store map pins, rendered maps, or another location copy. If the shared map integration is unavailable, re-estimate before commitment rather than treating its implementation as included in these incremental points.

## Code alignment and pending integration

The current `Reservation`, `BookedCampsite`, `ReservationCancellation`, and `Payment` models supply the saved facts above. `BookingRepository.get()`, `getPayment()`, `observeForEntrant()`, and `observeForCampsite()` supply detail and history. `FirestoreBookingRepository.cancel()` already coordinates cancellation, full simulated refund, night release, and a deterministic notification event; retained reservation identity keeps the win consumed.

The existing owner API is per campsite. Compose an owner-scoped list from `CampsiteRepository.observeForOwner()` and each campsite's reservation stream, cancelling obsolete subscriptions and de-duplicating by reservation ID. Do not assume an owner-wide booking query already exists or add a redundant owner field to reservations. If a new query becomes necessary, explicitly revise the contract/indexes and tests.

Feature controllers, route wiring, list/detail UI, local-date categorization, the checkout guard, CSV save/share, and map/platform integration remain implementation work. The shared overview/payment/terms UI is coordinated with booking #15 and built once. Existing cancellation emulator tests exercise repeatability, owner attribution, full-refund metadata, night release, consumed wins, and rollback on broken inventory/missing payments. They do not establish complete UI behavior, notification presentation, cutoff enforcement, or CSV correctness, and were inspected rather than run for this planning task.

## Dependencies and estimate rationale

- **Booking and confirmation (#15):** Owns reservation creation, accepted terms, and original simulated payment/confirmation. Reuse E10/E10a/E10b and its CSV formatting/save-share infrastructure. US 01.07.02 estimates cancellation-specific fields, entry points, and verification rather than rebuilding the exporter.
- **Campsite listings (#20):** Supplies immutable ownership and retained campsite records for owner aggregation. Availability reflects cancellation's released nights; withdrawing offered nights remains an explicit owner action.
- **Accounts/session:** Supplies actual entrant/owner identity and entrant display information. Preserve useful booked facts when a current profile is unavailable.
- **Notifications (#21):** Owns fan-out, Inbox receipts, read state, alert preferences, and OS presentation. This group owns the cancellation event handoff and its reservation destination. `AppContainer.resumePendingWork()` must be scheduled after bootstrap to process pending deliveries; queueing is not proof of delivery.
- **Messaging (#24):** Reservation overview links to the existing reservation conversation; its full implementation/estimate belongs there. Cancellation does not remove conversation history or create another thread.
- **Administration:** May trigger cancellation with ADMIN attribution through its removal workflow. Retain that attribution; do not mislabel it as entrant cancellation or owner rejection.
- **Discovery/maps:** Supplies the reusable map integration. Reservation maps add historical coordinates and reservation selection, not geocoding or device-location work.

The first entrant list is **2 / Low** for stream/state presentation and detail navigation. The owner active list is **3 / Medium** because several campsite streams and partial failures need coordination. Past/cancelled categories are each **1 / Low** increments using the shared lists and grouping. Entrant cancellation is **3 / Medium** for the full transaction/action/recovery path; owner rejection adds **2 / Medium** for role-specific action and verification. Cancellation confirmation is **2 / Medium** using the shared exporter and notification pipeline. The optional map is **3 / Medium** on shared map infrastructure. Revisit estimates when combining dependencies and sprint capacity.

## Verification and implementation sequence

1. Establish pure category/action rules with injected time, then build entrant Active and the shared overview/payment/terms readers. Test same-day checkout, local midnight across timezones, in-progress stays, cancellation precedence, stable ordering, and historical snapshots after listing changes.
2. Add owner aggregation/filtering. Controller tests cover loading/empty/error, partial failures, changing campsite membership/filter, stale-subscription cleanup, and absent entrant profiles.
3. Wire cancellation and owner rejection. Controller/UI tests cover confirmation dismissal, progress, repeat taps, errors, uncertain acknowledgement, saved-result refresh, and moving out of Active. Emulator tests verify role ownership, the proposed checkout guard, one refund/event on retries, atomic rollback, calendar release, and permanently consumed wins.
4. Extend Past/Cancelled views, notification destination, and cancellation CSV. Unit tests cover escaping, saved values, currency/timestamps, and owner/admin attribution; Android intent tests cover save/share, picker cancellation, and unavailable handlers. Shared notification tests cover opt-out and recoverable delivery.
5. Add optional map after the reusable map adapter and mandatory flows are reliable. Test category parity, snapshot coordinates, same-location selection, denied device-location permission, and unavailable map service.

UI references: E09 My reservations; E10 reservation overview; E10a payment/refund; E10b accepted rules/policy; O09 owner reservations; S05 Inbox. Reuse the existing confirmation dialog and Material 3 list/empty/error components rather than creating a separate page for each state.

## References

- [Original user stories and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md)
- [Part 2 backlog requirements](https://ualberta-cmput301.github.io/projects/project_part2.html)
- [Reservation models](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/booking/Reservation.kt), [booking contract](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/booking/BookingRepository.kt), and [Firestore implementation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/data/booking/FirestoreBookingRepository.kt)
- [Persistence schema](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/SCHEMA.md) and [code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)
- [Reservation illustrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging), [owner workflows](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows), and [interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/)
