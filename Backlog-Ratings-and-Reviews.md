Rate campsites with threaded replies and reactions selected for Final.

Prepared by [by-justin](https://github.com/by-justin) for [issue #23](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/23). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 01.13.01 | 3 | Medium | Final |
| WOW 4: Threaded replies (selected) | 5 | Medium | Final |
| WOW 4: Review reactions (selected) | 3 | Low | Final |

## Acceptance criteria

### US 01.13.01

As an entrant, I want to give a rating for a campsite.

- An active entrant can open the rating editor for a published, nonremoved campsite and choose an integer rating from 1 to 5. A rating is required; written review text is optional, and blank text is treated as absent.
- One account has at most one review per campsite. If a review exists, the editor loads it and saving updates that review instead of adding another rating. Preserve its original creation time and record its update time.
- Saving shows progress and prevents repeated submission. A confirmed save is visible in the campsite review list and after reopening; failure preserves the rating and text, provides retry, and does not show false success.
- Cancelling an edit leaves the saved review unchanged. Invalid ratings cannot be submitted. If the campsite becomes unavailable, show an actionable unavailable state rather than reporting that the new rating was saved.
- Derive the summary from saved reviews: count each account review once and compute the arithmetic mean of their ratings. Format the mean to one decimal place for display. No reviews is shown as No ratings, not a zero-star score. Editing a review updates the mean without increasing the count.
- Published review rows identify the author, rating, optional text, and time. Loading, an empty list, and retrieval failure are distinct; reviewing a campsite does not create a reservation or require a previous stay under this proposed initial policy.

### WOW 4: Threaded replies

Entrants can reply to reviews in threads.

- An active entrant can reply to a campsite review or an existing reply within that same review. The composer identifies the selected parent so the target is unambiguous.
- Require nonblank reply text. Show submitting state, preserve the draft on failure, and add a reply only after confirmed success. Cancel leaves the published thread unchanged.
- Each reply retains its author, text, creation time, and unchangeable parent link. A parent from another review is rejected; a reply is never silently attached to a different thread.
- Opening the thread again loads saved replies with visible parent/child relationships. Order siblings by creation time ascending and reply ID as a stable tie-breaker; deep branches may use indentation limits plus explicit parent context.
- Loading, no replies, missing parent/context, and retrieval failure have understandable states. Replies do not change the campsite rating count or average.
- This selected WOW entry covers creating and reading threaded replies. Editing/deleting replies and reacting to replies are outside its initial scope.

### WOW 4: Review reactions

Entrants can react to reviews.

- An active entrant can choose LIKE or HELPFUL on an existing review. A single account has at most one selected reaction on that review.
- Choosing the currently selected reaction removes it; choosing the other reaction replaces the first. Repeatedly setting the same reaction does not create an extra record or inflate counts.
- Show the confirmed selected reaction and derive each count from saved reaction records. State persists after reopening, and the controls expose selection through labels or semantics as well as color.
- While a change is pending, prevent conflicting repeated actions or serialize them. A failed save returns to the last confirmed selection/counts and offers retry instead of claiming success.
- Reactions do not alter ratings, review text, or replies. Counts and selection are scoped to the correct review; reactions to replies are outside this entry.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Ratings | One editable 1–5 rating per account/campsite; review text is optional. Count each review once, display the mean to one decimal place, and show No ratings for an empty set. A previous stay is not required by this initial policy. |
| Replies | A parent belongs to the same review and never changes. Sort siblings by creation time, then reply ID. Creating/reading threads is selected for Final; editing/deleting replies and reacting to replies are outside this scope. |
| Reactions | One LIKE or HELPFUL per account/review; selecting it again removes it, and selecting the other replaces it. Derive counts from saved reactions. |
| Related work | Discovery/details uses rating summaries. Shared theme supplies non-color selection cues. All entries target Final; replies/reactions are selected WOW work and do not replace the course-required rating story. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/23#issuecomment-6291304296).
