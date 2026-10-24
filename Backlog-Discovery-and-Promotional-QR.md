Find campsites, inspect details and maps, and open listings through QR codes.

Prepared by [Guy1000](https://github.com/Guy1000) for [issue #18](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/18). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 01.01.01 | 3 | Medium | Halfway |
| US 01.01.02 | 5 | High | Halfway |
| US 01.01.03 | 3 | Medium | Halfway |
| US 01.01.04 | 2 | Low | Halfway |
| US 01.01.05 | 5 | Medium | Halfway |
| US 01.12.01 | 5 | High | Final |
| US 02.02.01 | 3 | Medium | Final |
| Feature 7 Geolocation Support | 3 | Medium | Halfway |
| ~~WOW 2 Match Score~~ | ~~3~~ | ~~Medium~~ | ~~Final~~ Dropped |
| WOW 3 Map View (selected) | 5 | High | Final |
| WOW 5 Featured Carousel (stretch) | 3 | Medium | Final, if time permits |

## Acceptance criteria

### US 01.01.01

As an entrant, I want to search for campsites.

- The entrant can enter and submit a search term from the campsite discovery screen.
- Submitting a search displays campsites matching the agreed searchable fields and matching rules.
- Selecting a result opens the corresponding campsite details.
- If no campsites match, the app displays a clear no-results message and allows the entrant to revise the search.
- If retrieving search results fails, the app explains the failure and allows a retry without silently discarding the search term.
- Loading results provides visible feedback without making the discovery screen unusable.

### US 01.01.02

As an entrant, I want to filter campsites by location, date, and number of guests.

- The entrant can select a location, desired dates, and number of guests.
- The app validates filter inputs and rejects invalid dates or guest counts with clear feedback.
- Applying filters updates the campsite results to reflect the selected criteria.
- Campsites that do not satisfy the agreed location, date-availability, or maximum-occupancy rules are excluded.
- The entrant can reset filters and return to the unfiltered discovery view.
- Active filters remain visible while reviewing results and when returning from campsite details.
- If no campsites match, the app displays a no-results state and allows the entrant to adjust the filters.
- If filtered-result retrieval fails, the app displays an error and preserves the selected criteria.

### US 01.01.03

As an entrant, I want to see a list of campsites based on my filters.

- The app displays campsites matching the active search and filter criteria.
- Each result displays campsite summary information and provides a way to open the corresponding details.
- Applying, modifying, or resetting filters updates the results appropriately.
- A loading state is displayed while results are retrieved.
- An empty state is displayed when no results match.
- A retrieval failure produces clear feedback and a way to retry.
- Returning from campsite details restores the previous discovery context, including active filters and the search term.

### US 01.01.04

As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating.

- Each campsite result displays its name, location, maximum occupancy, and rating when available.
- Displayed values correspond to the correct campsite record.
- Missing or unavailable ratings are represented clearly rather than as misleading values.
- Long names and location descriptions remain readable within the result layout.
- Selecting a summary opens the corresponding campsite details.
- Missing optional images or descriptive information do not prevent the summary from being displayed.

### US 01.01.05

As an entrant, I want to see details of a campsite.

- The entrant can open a campsite details view from a discovery result.
- The details view displays available campsite information, including its name, location, maximum occupancy, rating, description or amenities, and relevant tags.
- The entrant can navigate to relevant information sections, including About, Map, Availability, and Rules, where supported by the agreed design.
- The availability section distinguishes available or booked dates from eligibility to participate in a lottery or make a reservation.
- If no active lottery exists, the app explains that lottery participation is unavailable without hiding the campsite's descriptive information.
- The entrant can return to discovery without losing the previous search and filter context.
- If campsite data cannot be loaded, the app displays a clear error or unavailable-listing state and provides a way to return.
- Missing promotional images do not prevent the campsite details from being read.

### US 01.12.01

As an entrant, I want to view campsite details by scanning the promotional QR code.

- The entrant can open a QR-scanning workflow from the app.
- The app requests camera permission when required and handles permission denial with clear feedback.
- Scanning a valid promotional QR code resolves the referenced campsite through the agreed stable identifier or deep-link format.
- A successful scan opens the details for the campsite identified by the QR code.
- A malformed or unsupported code produces an understandable error and allows the entrant to scan again or return to discovery.
- A code referencing a removed or unavailable campsite displays an appropriate unavailable-listing message.
- Denying camera permission does not leave the entrant stuck in the scanning workflow.
- A valid scan does not require the entrant to manually re-enter information already encoded in the QR payload.

### US 02.02.01

As a campsite owner, I want the system to generate a unique QR code that links to the campsite details.

- The system generates a QR code for a registered campsite using the agreed stable identifier or supported deep-link format.
- Scanning the generated code resolves to the intended campsite.
- Different campsite records have distinct destinations even if their names or descriptions are identical.
- Editing mutable descriptive fields, such as a campsite name, does not cause the QR code to resolve to a different campsite.
- The owner can view the generated QR code through the agreed campsite-management workflow.
- The QR code is displayed at a size and quality suitable for scanning.
- Missing or invalid campsite identifiers do not produce misleading QR codes.
- If a campsite is removed or unavailable, an existing code resolves to an appropriate unavailable-listing state.

### Feature 7 Geolocation Support

Attach an owner-provided geolocation to a campsite; entrants can view it on a map.

- The campsite details view provides access to a map displaying the campsite's stored geographic location.
- The map marker corresponds to the latitude and longitude associated with the selected campsite.
- Opening the map section displays the correct campsite location without requiring another campsite search.
- If coordinates are missing or invalid, the app communicates that the map location is unavailable.
- If map data cannot load, the app displays appropriate feedback while keeping the rest of the campsite details accessible.
- The entrant can return from the map to the campsite overview.
- Viewing a campsite's stored location does not require access to the entrant's current device location.

### ~~WOW 2 Match Score~~

Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback) to reduce WOW workload.

~~Entrants can see how well campsites match their search criteria.~~

- ~~When the entrant has applied relevant filters, the app calculates or retrieves a match score for eligible campsite results.~~
- ~~Scores use an agreed, deterministic formula based on the entrant's selected criteria and available campsite information.~~
- ~~The entrant can view results ordered by match score, with higher-scoring campsites first.~~
- ~~Displayed scores or match indicators agree with the result ordering.~~
- ~~Missing preference or campsite data is handled consistently without crashing or displaying misleading scores.~~
- ~~Changing filters or preferences updates the scores and ordering.~~
- ~~If no relevant criteria are selected, the app follows an agreed default behavior instead of presenting an arbitrary score as meaningful.~~

### WOW 3 Map View

Selected for Final. Entrants can view campsites on a map within a selected radius from their device location.

- The entrant can switch from list discovery to a map view.
- The app requests device-location permission when nearby discovery requires it.
- When permission is granted and device location is available, the map can center on the entrant's current location.
- The entrant can select a supported radius, and the displayed campsite markers reflect that radius.
- Each marker corresponds to a campsite with valid coordinates.
- Selecting a marker displays a campsite preview and provides a way to open the corresponding details.
- The map respects applicable active search and filter criteria.
- If permission is denied or device location is unavailable, the app explains the limitation and provides a suitable way to return to list discovery.
- If no campsites match the selected radius, the app displays a clear empty state.
- Map-loading and data-retrieval failures do not make the rest of the discovery workflow unusable.

### WOW 5 Featured Carousel

Stretch goal, if time permits. Entrants can view a carousel of featured campsites based on their preferences.

- The discovery screen displays a carousel of featured campsites when eligible results are available.
- Each carousel item presents identifying campsite information and opens the corresponding campsite details.
- Featured campsites are selected using agreed preference-based recommendation rules.
- If no preferences are available, the app follows an agreed fallback behavior.
- If there are no featured results, the app avoids displaying broken or misleading items.
- Missing campsite images use the application's shared placeholder.
- Loading and retrieval failures are handled without blocking ordinary campsite search and filtering.

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Choices to settle | Define searchable fields, text matching, location meaning, date-availability checks, and stable ordering before implementing filters. Every requested stay night must meet the agreed availability rule; campsite capacity must fit the group. |
| Maps | Required geolocation shows stored campsite coordinates. Device location, selected radius, and nearby map discovery are selected WOW 3 work for Final. Reuse the shared map integration; keep permission-denied and location-unavailable fallbacks. |
| QR identity | Encode stable campsite identity or an agreed deep link. Edits must not redirect old codes; missing/removed campsites show an unavailable state. Scanning opens details and does not join or reserve automatically. |
| Related work | Campsites owns listing/calendar data; Lottery owns participation; Booking owns reservations. Shared result cards/detail routes support QR and optional recommendations. |
| WOW scope | ~~Match formula, weights, tie-breaking, and match-score ordering (WOW 2).~~ Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback). WOW 5 remains stretch: agree featured-selection and no-preference fallback rules before implementation. Existing preferences and ordinary search/filtering remain. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/user-attachments/files/33699711/discovery-and-promotional-qr-backlog.md).
