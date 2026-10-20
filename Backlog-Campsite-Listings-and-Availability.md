Prepared by [SheepishYan](https://github.com/SheepishYan) for [issue #20](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/20), with review amendments by [by-justin](https://github.com/by-justin). Accepted for the Part 2 product backlog.

[Original submission](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/20#issuecomment-6291422105)

## Scope and estimation conventions

Points estimate complete feature scope, including UI, application logic, persistence, integration, and verification. They are relative effort estimates, not days or a report of implementation progress. Shared form, calendar, and image infrastructure is counted once and reused.

Halfway means the Project Part 3 checkpoint; Final means Project Part 4. Release choices remain subject to coordination across backlog groups. Accepting this planning document does not mark the application features implemented.

## Proposed behavior and release scope

An owner creates and manages their own campsites through the agreed setup steps. Incomplete input remains a form draft; a persisted campsite draft satisfies the document contract and is not visible in entrant discovery until published. Publishing and later editing preserve the campsite's identity and ownership.

Halfway includes creating a listing, entering its details, viewing the owner's list/details, setting offered nights, and inspecting booked nights. General detail editing is proposed for Final. Booked-night viewing and availability editing are included in Halfway to support the lottery and booking workflow.

The initial scope uses one optional promotional image, local calendar dates interpreted in the campsite timezone, CAD prices, and the shared versioned full-refund policy. It introduces no additional persisted lifecycle status, duplicated booking calendar, or stored QR image.

## Story summary

| Entry | Points | Risk | Proposed release | Scope rationale |
| --- | ---: | --- | --- | --- |
| US 02.01.01 | 3 | Medium | Halfway | Owner-linked listing creation, draft/publication lifecycle, and save feedback. |
| US 02.01.02 | 8 | High | Halfway | Shared detail-entry flow with map location, image upload, price, rules, and validation. |
| US 02.01.03 | 5 | Medium | Final | Reuse the detail form for existing listings, including image changes and failure recovery. |
| US 02.01.04 | 3 | Medium | Halfway | Read-only owner detail sections using the shared listing and image presentation. |
| US 02.03.01 | 3 | Medium | Halfway | Owner-scoped campsite list, selection, and loading/empty/failure states. |
| US 02.06.01 | 5 | High | Halfway | Shared calendar presentation, booked-night updates, timezone boundaries, and booking integration. |
| Required feature: Availability Schedule | 3 | Medium | Halfway | Additional offer/withdraw editing on the shared calendar, including occupied-night conflicts and partial-save recovery. |

## Mandatory user stories

### US 02.01.01

> As a campsite owner, I want to register my campsite with the app.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

Acceptance criteria:

- An owner can start campsite setup, enter details using the shared form, review the listing, and explicitly save a draft or publish it.
- Incomplete input is retained as form state until it satisfies the campsite document contract. Do not persist a malformed campsite merely to save progress. Back between setup steps preserves entered values; cancelling setup leaves existing saved listings unchanged.
- Saving a valid draft creates a stable campsite identity associated with the current owner. Reopening it displays its saved values. Drafts remain outside entrant discovery; successful publication makes the listing discoverable.
- Submission shows progress and prevents repeated taps from creating multiple listings during the same save attempt. Report success only after persistence succeeds; failure retains input and provides recovery.
- Creation and publication do not create a lottery or reservation. Offered nights are managed by the Availability Schedule entry and reused by subsequent lottery allocation.

### US 02.01.02

> As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags.

Points: **8** | Risk: **High** | Proposed release: **Halfway**

Acceptance criteria:

- Setup provides the agreed sections: name/description, optional photo, location, capacity/price, amenities/tags, rules, availability, and review. Review shows the entered values and allows returning to the appropriate section without losing other inputs.
- Keep description, amenities, and tags distinct. Amenities and tags have set semantics; repeated selection does not create duplicates. Store the human-readable location label separately from latitude/longitude coordinates and the campsite timezone.
- Validate a nonblank name, positive whole-number maximum occupancy, finite latitude/longitude within geographic bounds, a valid IANA timezone, and a nonnegative nightly CAD price represented in integer cents. Invalid input gives field-level feedback and cannot become a malformed saved document. Do not add arbitrary required-text constraints beyond the agreed contract.
- The owner can enter campsite rules and read the standard cancellation/refund policy. The standard policy is shared application content, rather than independently editable policy text on each listing.
- A promotional photo is optional. The owner can choose, replace, remove, or skip it through the agreed flow. Uploaded bytes use Storage and the campsite's image attachment; changing a photo does not change campsite identity. An upload failure preserves form input and offers retry or omission without falsely showing the selected image as saved.
- Confirmed values, including price, rules, timezone, and the current image when present, are shown after reopening. A failed save preserves input and never reports unconfirmed changes as saved.

### US 02.01.03

> As a campsite owner, I want to update details about my campsite.

Points: **5** | Risk: **Medium** | Proposed release: **Final**

Acceptance criteria:

- The owner opens an existing campsite's edit section with its current saved values. Reuse the setup fields and validation for name, description, location/coordinates/timezone, capacity, price, amenities, tags, and rules.
- Saving retains the campsite identity, owner, and publication history. The detail screen and reopened listing show the confirmed changes. Cancelling an edit leaves saved values unchanged.
- The owner can replace or remove the optional promotional image. Image failure is shown separately and remains recoverable; do not falsely report a failed upload as published.
- Failed detail updates retain the edits and offer retry. An unavailable or removed listing is reported explicitly instead of silently creating a replacement campsite.
- Later edits do not rewrite historical reservation snapshots, accepted terms, or simulated charges. Changing rules or price causes pending booking confirmations with stale terms/quotes to refresh and require reconfirmation through the booking workflow.
- Availability changes use the Availability Schedule operation rather than overwriting reservation claims through the details form.

### US 02.01.04

> As a campsite owner, I want to view details of my campsite.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

Acceptance criteria:

- The owner can select a campsite from their list and open its matching detail view. Show its name, location/map, description, amenities, tags, maximum guests, nightly CAD price, rules, timezone where relevant, optional image, and draft/published state.
- Missing optional images use the shared placeholder. Related rows open the selected campsite's availability and rules/location sections without losing its identity.
- Reopening or refreshing shows confirmed saved changes. Loading, retrieval failure, and an unavailable listing are distinct; the screen must not substitute another campsite's content.
- Back returns to the owner's campsite list with the previous list context where possible.

### US 02.03.01

> As a campsite owner, I want to view a list of my campsites.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

Acceptance criteria:

- The owner workspace displays the current owner's nonremoved campsites, including valid saved drafts and published listings. It does not include other owners' listings.
- Rows identify each campsite using its name, location label, optional image, and draft/published label. Selecting a row opens that listing's details; a creation action starts setup.
- With no listings, show an empty state and a clear creation action. Loading and load failure are separate states; retry does not display unrelated sample data as the owner's saved list.
- Confirmed creation, publication, or removal is reflected through observation or refresh. Returning from details preserves the list context where possible.

### US 02.06.01

> As a campsite owner, I want to view the currently booked dates for my campsite.

Points: **5** | Risk: **High** | Proposed release: **Halfway**

Acceptance criteria:

- The owner can open the selected campsite's calendar and change the displayed month/range. Use the shared availability calendar and a legend that distinguishes booked, offered/free, and not-offered nights without relying on color alone.
- Booked nights correspond to reservation claims on that campsite's calendar. Check-in is occupied and checkout is excluded; interpret stay dates using the campsite timezone. Do not create a second independently maintained list of booked dates.
- Newly confirmed reservations and released nights after cancellation/rejection appear through observation or refresh. Another campsite's dates are never substituted.
- A month with no bookings still shows the calendar and its offered/not-offered state. Distinguish that from loading and retrieval failure; retry preserves the selected campsite and month.
- Inspecting the calendar does not change availability or reservations. Reservation management owns cancellation/rejection; those actions are not performed by tapping a booked night in the availability editor.

## Additional required feature

### Availability Schedule

> A calendar view of availability set by a campsite owner for their campsite.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

This is a required feature entry without a separate active US number. It reuses the calendar presentation estimated under US 02.06.01 and adds editing; it does not reuse an archived story ID.

Acceptance criteria:

- From campsite setup or management, the owner can select dates and explicitly offer or withdraw unoccupied nights. Reuse month navigation, date geometry, status labels, selection cues, and the booked-night legend.
- Missing calendar records mean not offered. An offered night is free only when it has no reservation claim. Dismissing an unsaved selection leaves persisted availability unchanged.
- Booked nights cannot be withdrawn directly. Explain that the associated reservation must first be cancelled or rejected through reservation management; never clear a booking claim from the calendar editor.
- Confirmed availability survives reopening and supplies the same inventory used by lottery allocation and booking. Offering nights alone does not publish a lottery or guarantee that an entrant is eligible to book.
- Calendar edits may commit per date. After partial failure, refresh confirmed state, preserve unsaved selections, identify affected dates, and offer a retry; do not report the whole range as saved. Retrying must not duplicate dates or overwrite reservation claims.
- Handle a concurrent booking during an attempted withdrawal with conflict feedback and a refreshed calendar. Save controls show progress and prevent repeated submissions.

## Dependencies and verification

- Accounts/profiles #22 and session integration provide device-linked identity and owner capability. Do not introduce username/password login into this group.
- Lottery configuration #14 consumes offered nights and owns lottery allocations. Booking #15 claims the same night inventory and validates current price, rules, and guest capacity.
- Reservation management #17 owns cancellation/rejection and release of nights. This group observes the resulting calendar state.
- Discovery/QR #18 consumes published listings and stable campsite identity. QR graphics are generated from identity; campsite editing does not create a new QR identity.
- Image integration reuses the image repository and shared photo adapter described by CRC #9/#12. Build the common photo path once; account images reuse it without duplicating campsite ownership.
- Unit tests cover field validation, cents conversion, unique selections, calendar-state mapping, and date boundaries. Controller tests cover retained input, save progress/failure, correct selected-listing routing, and recovery from partial calendar saves.
- Firebase Emulator tests verify owner-linked persistence, publication visibility, calendar claims, occupied-night withdrawal conflicts, and retry behavior. UI interactions verify the setup flow, optional-image handling, list/detail navigation, calendar legend, and error recovery. These are planned verification obligations, not claims that the features are implemented.
- Design references: owner workspace and listing/detail frames in group 09, campsite setup in group 10, and the shared O04 calendar. Use Material components and the shared calendar conventions rather than copying inconsistent exported calendar drawings.

## Review amendments

Preserve the original six US descriptions and their estimates. Replace Later with Final for general editing; move booked-date viewing to Halfway to support the initial booking flow. Add the separately estimated availability-editing entry. Specify price, rules, timezone, separate amenities/tags, optional-image replacement/removal, valid draft/publication behavior, and partial calendar-save recovery using the existing design and schema contracts. Replace the original unavailable-reference assumptions with the linked project resources.

## References

- [Issue #20](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/20) and [original submitted document](https://github.com/user-attachments/files/33719382/part-2-campsite-listings-availability-backlog.md).
- [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md).
- [Persistence contract](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/SCHEMA.md) and [code ownership](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md).
- [Owner UI references](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows) and [interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/).
- [Campsite contracts](https://github.com/CMPUT301F26stderr/stderr-campsbridge/tree/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/campsite) and [image contracts](https://github.com/CMPUT301F26stderr/stderr-campsbridge/tree/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/image).
