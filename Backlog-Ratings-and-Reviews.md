Prepared by [by-justin](https://github.com/by-justin) for [issue #23](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/23). Accepted for the Part 2 product backlog.

[Original issue submission](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/23#issuecomment-6291304296)

## Scope and estimation conventions

This is a Part 2 product-backlog submission. Points estimate the complete story scope, including UI, application logic, persistence, integration, and verification. They are relative effort estimates, not days or a report of implementation progress. Risk describes uncertainty and integration exposure. Shared infrastructure is estimated once and reused by dependent stories.

Halfway and Final identify proposed application releases. Acceptance of this document completes backlog preparation; it does not mark application features implemented. Release dependencies must be reconciled with the other backlog groups.

## Proposed behavior and release scope

One editable 1–5 rating per account/campsite, with optional written text. Rating summaries are derived from reviews rather than stored on Campsite. An active entrant may rate a published campsite without a previous-reservation prerequisite. This follows the initial domain contract and does not introduce a verified-stay badge.

The mandatory rating story is proposed for Final. Threaded replies and review reactions are separate optional Final entries. Halfway campsite summaries can display No ratings when no reviews exist; optional social behavior does not count toward mandatory coverage.

Threads belong to one review; reactions belong to the review itself. No new conversation collection, denormalized average, or stored reaction counter is proposed.

## Story summary

| Entry | Points | Risk | Proposed release | Scope rationale |
| --- | ---: | --- | --- | --- |
| US 01.13.01 | 3 | Medium | Final | Rating editor, one-review upsert, persisted feedback, and shared campsite-rating summaries. |
| Optional WOW 4: Threaded replies | 5 | Medium | Final | Thread presentation, parent selection, reply persistence, and draft/error handling. |
| Optional WOW 4: Review reactions | 3 | Low | Final | Per-account reaction selection, derived counts, persisted state, and failure recovery. |

## Mandatory backlog items

### US 01.13.01

> As an entrant, I want to give a rating for a campsite.

Points: **3** | Risk: **Medium** | Proposed release: **Final**

Acceptance criteria:

- An active entrant can open the rating editor for a published, nonremoved campsite and choose an integer rating from 1 to 5. A rating is required; written review text is optional, and blank text is treated as absent.
- One account has at most one review per campsite. If a review exists, the editor loads it and saving updates that review instead of adding another rating. Preserve its original creation time and record its update time.
- Saving shows progress and prevents repeated submission. A confirmed save is visible in the campsite review list and after reopening; failure preserves the rating and text, provides retry, and does not show false success.
- Cancelling an edit leaves the saved review unchanged. Invalid ratings cannot be submitted. If the campsite becomes unavailable, show an actionable unavailable state rather than reporting that the new rating was saved.
- Derive the summary from saved reviews: count each account review once and compute the arithmetic mean of their ratings. Format the mean to one decimal place for display. No reviews is shown as No ratings, not a zero-star score. Editing a review updates the mean without increasing the count.
- Published review rows identify the author, rating, optional text, and time. Loading, an empty list, and retrieval failure are distinct; reviewing a campsite does not create a reservation or require a previous stay under this proposed initial policy.

## Optional WOW scope

These entries are optional additions, estimated separately from the mandatory rating story. Their release remains conditional on capacity after required features.

### Optional WOW 4: Threaded replies

> Entrants can reply to reviews in threads.

Points: **5** | Risk: **Medium** | Proposed release: **Final**

Acceptance criteria:

- An active entrant can reply to a campsite review or an existing reply within that same review. The composer identifies the selected parent so the target is unambiguous.
- Require nonblank reply text. Show submitting state, preserve the draft on failure, and add a reply only after confirmed success. Cancel leaves the published thread unchanged.
- Each reply retains its author, text, creation time, and immutable parent link. A parent from another review is rejected; a reply is never silently attached to a different thread.
- Opening the thread again loads persisted replies with visible parent/child relationships. Order siblings by creation time ascending and reply ID as a stable tie-breaker; deep branches may use indentation limits plus explicit parent context.
- Loading, no replies, missing parent/context, and retrieval failure have understandable states. Replies do not change the campsite rating count or average.
- This optional entry covers creating and reading threaded replies. Editing/deleting replies and reacting to replies are outside its initial scope.

### Optional WOW 4: Review reactions

> Entrants can react to reviews.

Points: **3** | Risk: **Low** | Proposed release: **Final**

Acceptance criteria:

- An active entrant can choose LIKE or HELPFUL on an existing review. A single account has at most one selected reaction on that review.
- Choosing the currently selected reaction removes it; choosing the other reaction replaces the first. Repeatedly setting the same reaction does not create an extra record or inflate counts.
- Show the confirmed selected reaction and derive each count from saved reaction records. State persists after reopening, and the controls expose selection through labels or semantics as well as color.
- While a change is pending, prevent conflicting repeated actions or serialize them. A failed save returns to the last confirmed selection/counts and offers retry instead of claiming success.
- Reactions do not alter ratings, review text, or replies. Counts and selection are scoped to the correct review; reactions to replies are outside this entry.

## Dependencies and assumptions

- Discovery #18 owns campsite summaries and details. Share one derived rating-summary function and formatting contract. Review creation belongs here; Discovery consumes the resulting average/count.
- Accounts/profiles #22 provides the active identity and author display context. A removed profile can use an unavailable-author label while the retained review history remains readable; no new private-profile guarantees are introduced.
- Campsite listings #20 owns listing publication/removal. New ratings require an active published campsite; do not duplicate campsite lifecycle state inside review documents.
- ReviewRepository owns review/reply/reaction persistence; UI controllers own editor state and callbacks. Keep Firebase details out of screens. Reply parents and reaction selection follow the shared schema.
- Proposed initial scope has no completed-stay eligibility check, review deletion, reply editing/deletion, reply reactions, or new moderation stories. Archived rating/review-removal stories are not reactivated.
- One reaction per account/review, with LIKE or HELPFUL, follows the current domain values. The chosen toggle/replace behavior is a concrete UI proposal. Replies use stable parent IDs and deterministic sibling ordering; an accessible parent-context label may replace deep visual indentation.
- No new persisted average, count, generated display field, or thread entity is needed. Optional WOW entries share the mandatory review list/editor infrastructure without estimating it again.

## Provisional example

Retain the supplied rating example at 3 points, Medium risk, Final. The criteria above specify the 1–5 scale, optional text, editing behavior, derived summary, and failure recovery. Both optional WOW entries have separate estimates and acceptance criteria.

## Verification and design handoff

- Unit tests: average/count aggregation, empty-rating display, integer rating bounds, blank-text normalization, deterministic thread ordering/parent projection, and reaction toggle/replace rules.
- Controller tests: editor prefill, preserved drafts after failure, cancellation, submission progress, unavailable campsites, and restoration of confirmed reaction state after a failed write.
- Firebase Emulator tests: one review per author/campsite, edits preserving createdAt, valid same-review reply parents, and one reaction per account with replacement/removal.
- UI interactions: submit and reopen a rating, edit without creating a duplicate, and show accurate summary changes. If optional entries are selected, verify replying to the intended parent and reacting to the intended review.
- Proposed design references: 05.01 campsite reviews, 05.02 review thread, and 05.03 rating/review editor. Preserve shared typography, enlarged-text behavior, and non-color selected-state cues.

## References

- [Original issue #23](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/23) and its original user-story descriptions.
- [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md).
- [Persistence contract](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/SCHEMA.md) and [code ownership](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md).
- [Relevant UI references](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews) and [interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/).
- [Domain contracts](https://github.com/CMPUT301F26stderr/stderr-campsbridge/tree/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/review).

## Acceptance

Accepted by @by-justin for issue #23. The assumptions, estimates, acceptance criteria, and proposed releases are recorded above. Halfway/Final selections remain subject to coordination across the team. This completes backlog preparation; it does not mark application features implemented.
