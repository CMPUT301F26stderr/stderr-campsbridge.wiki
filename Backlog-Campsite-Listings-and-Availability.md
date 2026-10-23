Create and manage campsites, publish listings, and offer stay nights.

Prepared by [SheepishYan](https://github.com/SheepishYan) for [issue #20](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/20), with review amendments by [by-justin](https://github.com/by-justin). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 02.01.01 | 3 | Medium | Halfway |
| US 02.01.02 | 8 | High | Halfway |
| US 02.01.03 | 5 | Medium | Final |
| US 02.01.04 | 3 | Medium | Halfway |
| US 02.03.01 | 3 | Medium | Halfway |
| US 02.06.01 | 5 | High | Halfway |
| Required feature: Availability Schedule | 3 | Medium | Halfway |

## Acceptance criteria

### US 02.01.01

As a campsite owner, I want to register my campsite with the app.

- An owner can start campsite setup, enter details using the shared form, review the listing, and explicitly save a draft or publish it.
- Incomplete input is retained as form state until it satisfies the campsite document contract. Do not persist a malformed campsite merely to save progress. Back between setup steps preserves entered values; cancelling setup leaves existing saved listings unchanged.
- Saving a valid draft creates a stable campsite identity associated with the current owner. Reopening it displays its saved values. Drafts remain outside entrant discovery; successful publication makes the listing discoverable.
- Submission shows progress and prevents repeated taps from creating multiple listings during the same save attempt. Report success only after saving succeeds; failure retains input and provides recovery.
- Creation and publication do not create a lottery or reservation. Offered nights are managed by the Availability Schedule entry and reused by subsequent lottery allocation.

### US 02.01.02

As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags.

- Setup provides the agreed sections: name/description, optional photo, location, capacity/price, amenities/tags, rules, availability, and review. Review shows the entered values and allows returning to the appropriate section without losing other inputs.
- Keep description, amenities, and tags distinct. Amenities and tags have set semantics; repeated selection does not create duplicates. Store the human-readable location label separately from latitude/longitude coordinates and the campsite timezone.
- Validate a nonempty name, positive whole-number maximum occupancy, finite latitude/longitude within geographic bounds, a valid IANA timezone, and a nonnegative nightly CAD price represented in integer cents. Invalid input gives field-level feedback and cannot become a malformed saved document. Do not add arbitrary required-text constraints beyond the agreed contract.
- The owner can enter campsite rules and read the standard cancellation/refund policy. The standard policy is shared application content, rather than independently editable policy text on each listing.
- A promotional photo is optional. The owner can choose, replace, remove, or skip it through the agreed flow. Uploaded bytes use Storage and the campsite's image attachment; changing a photo does not change campsite identity. An upload failure preserves form input and offers retry or omission without falsely showing the selected image as saved.
- Confirmed values, including price, rules, timezone, and the current image when present, are shown after reopening. A failed save preserves input and never reports unconfirmed changes as saved.

### US 02.01.03

As a campsite owner, I want to update details about my campsite.

- The owner opens an existing campsite's edit section with its current saved values. Reuse the setup fields and validation for name, description, location/coordinates/timezone, capacity, price, amenities, tags, and rules.
- Saving retains the campsite identity, owner, and publication history. The detail screen and reopened listing show the confirmed changes. Cancelling an edit leaves saved values unchanged.
- The owner can replace or remove the optional promotional image. Image failure is shown separately and remains recoverable; do not falsely report a failed upload as published.
- Failed detail updates retain the edits and offer retry. An unavailable or removed listing is reported explicitly instead of silently creating a replacement campsite.
- Later edits do not rewrite historical reservation snapshots, accepted terms, or simulated charges. Changing rules or price causes pending booking confirmations with stale terms/quotes to refresh and require reconfirmation through the booking workflow.
- Availability changes use the Availability Schedule operation rather than overwriting reservation claims through the details form.

### US 02.01.04

As a campsite owner, I want to view details of my campsite.

- The owner can select a campsite from their list and open its matching detail view. Show its name, location/map, description, amenities, tags, maximum guests, nightly CAD price, rules, timezone where relevant, optional image, and draft/published state.
- Missing optional images use the shared placeholder. Related rows open the selected campsite's availability and rules/location sections without losing its identity.
- Reopening or refreshing shows confirmed saved changes. Loading, retrieval failure, and an unavailable listing are distinct; the screen must not substitute another campsite's content.
- Back returns to the owner's campsite list with the previous list context where possible.

### US 02.03.01

As a campsite owner, I want to view a list of my campsites.

- The owner workspace displays the current owner's nonremoved campsites, including valid saved drafts and published listings. It does not include other owners' listings.
- Rows identify each campsite using its name, location label, optional image, and draft/published label. Selecting a row opens that listing's details; a creation action starts setup.
- With no listings, show an empty state and a clear creation action. Loading and load failure are separate states; retry does not display unrelated sample data as the owner's saved list.
- Confirmed creation, publication, or removal is reflected through observation or refresh. Returning from details preserves the list context where possible.

### US 02.06.01

As a campsite owner, I want to view the currently booked dates for my campsite.

- The owner can open the selected campsite's calendar and change the displayed month/range. Use the shared availability calendar and a legend that distinguishes booked, offered/free, and not-offered nights without relying on color alone.
- Booked nights correspond to reservation claims on that campsite's calendar. Check-in is occupied and checkout is excluded; interpret stay dates using the campsite timezone. Do not create a second independently maintained list of booked dates.
- Newly confirmed reservations and released nights after cancellation/rejection appear through observation or refresh. Another campsite's dates are never substituted.
- A month with no bookings still shows the calendar and its offered/not-offered state. Distinguish that from loading and retrieval failure; retry preserves the selected campsite and month.
- Inspecting the calendar does not change availability or reservations. Reservation management owns cancellation/rejection; those actions are not performed by tapping a booked night in the availability editor.

### Required feature: Availability Schedule

A calendar view of availability set by a campsite owner for their campsite.

- From campsite setup or management, the owner can select dates and explicitly offer or withdraw unoccupied nights. Reuse month navigation, date geometry, status labels, selection cues, and the booked-night legend.
- Missing calendar records mean not offered. An offered night is free only when it has no reservation claim. Dismissing an unsaved selection leaves saved availability unchanged.
- Booked nights cannot be withdrawn directly. Explain that the associated reservation must first be cancelled or rejected through reservation management; never clear a booking claim from the calendar editor.
- Confirmed availability survives reopening and supplies the same inventory used by lottery allocation and booking. Offering nights alone does not publish a lottery or guarantee that an entrant is eligible to book.
- Calendar edits may commit per date. After partial failure, refresh confirmed state, preserve unsaved selections, identify affected dates, and offer a retry; do not report the whole range as saved. Retrying must not duplicate dates or overwrite reservation claims.
- Handle a concurrent booking during an attempted withdrawal with conflict feedback and a refreshed calendar. Save controls show progress and prevent repeated submissions.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Listing facts | Keep description, amenities, and tags separate. Store location label, coordinates, and timezone; use CAD cents for price and the shared simulated-refund policy. |
| Availability | A missing calendar date is not offered. An offered night is free only when no reservation claims it. Checkout is not occupied. |
| Partial saves | Calendar dates may save independently. Refresh confirmed dates after failure, retain unsaved selections, identify affected dates, and offer retry. Never claim the whole range saved if only part succeeded. |
| Related work | Reuse image selection/upload with Profiles, the calendar with Lottery/Booking, and saved inventory with Discovery. Booked-night viewing and offered-night editing belong to Halfway; general listing editing is Final. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/20#issuecomment-6291422105) · [Submission 2](https://github.com/user-attachments/files/33719382/part-2-campsite-listings-availability-backlog.md).
