Prepared by [Guy1000](https://github.com/Guy1000) for [issue #18](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/18). Accepted for the Part 2 product backlog.

[Original attached submission](https://github.com/user-attachments/files/33699711/discovery-and-promotional-qr-backlog.md)

## Submitted proposal

**Issue:** [#18   Backlog: Discovery and promotional QR](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/18)
**Status:** Planning proposal for review; these estimates do not claim the UI stories are implemented.

## Scope and estimation basis

This backlog covers the seven active user stories listed in issue #18, the required Geolocation Support feature, and three optional WOW features: Match Score, Map View, and Featured Carousel.

Estimates represent the proposed effort to complete and verify each story, including UI, application logic, persistence or data access, integration, and testing. They are preliminary planning estimates and should be checked against the current codebase before being finalized. No assumption is made that an existing implementation is complete merely because a related class or repository exists.

The proposed Halfway group delivers the core campsite discovery workflow: search, filtering, result lists, campsite summaries, campsite details, and viewing a campsite's geolocation. Promotional QR generation and scanning are proposed for Final because they require a coordinated identifier or deep-link contract and end-to-end verification.

This release plan is a proposal for the combined team release. The team lead should confirm that the Halfway scope represents approximately half of the project requirements and demonstrates server connectivity.

## Story summary

| ID | Story points | Risk | Proposed release | Estimate rationale |
|---|---:|---|---|---|
| US 01.01.01 | 3 | Medium | Halfway | Search input, matching rules, result integration, and empty/error states. |
| US 01.01.02 | 5 | High | Halfway | Combines location, date, and guest-count filtering, including validation and availability rules. |
| US 01.01.03 | 3 | Medium | Halfway | Displays matching results and coordinates loading, empty, and error states. |
| US 01.01.04 | 2 | Low | Halfway | Presents existing campsite summary fields with sensible handling of missing data. |
| US 01.01.05 | 5 | Medium | Halfway | Integrates campsite details, information sections, navigation, and geolocation display. |
| US 01.12.01 | 5 | High | Final | Requires camera permission, QR decoding, campsite resolution, error handling, and navigation. |
| US 02.02.01 | 3 | Medium | Final | Generates a scannable QR code linked to a stable campsite identifier or deep link. |
| Feature 7   Geolocation Support | 3 | Medium | Halfway | Displays stored campsite coordinates on a map and handles missing coordinates or map failures. |
| **Mandatory total** | **29** | | | |
| WOW 2   Match Score | 3 | Medium | Final | Requires an agreed scoring formula and integration with filtering and result ordering. |
| WOW 3   Map View | 5 | High | Final | Adds device-location permissions, radius filtering, markers, and map/list navigation. |
| WOW 5   Featured Carousel | 3 | Medium | Final | Adds featured-result selection, preference integration, and carousel UI states. |
| **Total including optional WOW features** | **40** | | | |

Story points are relative effort estimates, not time estimates.

## Backlog items

### US 01.01.01

> As an entrant, I want to search for campsites.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - The entrant can enter and submit a search term from the campsite discovery screen.
  - Submitting a search displays campsites matching the agreed searchable fields and matching rules.
  - Selecting a result opens the corresponding campsite details.
  - If no campsites match, the app displays a clear no-results message and allows the entrant to revise the search.
  - If retrieving search results fails, the app explains the failure and allows a retry without silently discarding the search term.
  - Loading results provides visible feedback without making the discovery screen unusable.
- **Dependencies:** Discovery owns the search UI and result navigation. The campsite data-access layer owns retrieval and matching against available campsite data. US 01.01.03 owns the presentation of results; US 01.01.04 and US 01.01.05 own the summary and details views.

### US 01.01.02

> As an entrant, I want to filter campsites by location, date, and number of guests.

- **Story points:** 5
- **Risk:** High
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - The entrant can select a location, desired dates, and number of guests.
  - The app validates filter inputs and rejects invalid dates or guest counts with clear feedback.
  - Applying filters updates the campsite results to reflect the selected criteria.
  - Campsites that do not satisfy the agreed location, date-availability, or maximum-occupancy rules are excluded.
  - The entrant can reset filters and return to the unfiltered discovery view.
  - Active filters remain visible while reviewing results and when returning from campsite details.
  - If no campsites match, the app displays a no-results state and allows the entrant to adjust the filters.
  - If filtered-result retrieval fails, the app displays an error and preserves the selected criteria.
- **Dependencies:** Discovery owns filter input and application state. The campsite data-access layer owns the retrieval of matching records. US 01.01.03 displays the results. Availability data must support the agreed date-matching rules.
- **Estimate rationale:** This story combines multiple filtering dimensions and requires agreement on location matching, date availability, occupancy limits, validation, and empty states. The estimate should be revisited if substantial filtering infrastructure already exists.

### US 01.01.03

> As an entrant, I want to see a list of campsites based on my filters.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - The app displays campsites matching the active search and filter criteria.
  - Each result displays campsite summary information and provides a way to open the corresponding details.
  - Applying, modifying, or resetting filters updates the results appropriately.
  - A loading state is displayed while results are retrieved.
  - An empty state is displayed when no results match.
  - A retrieval failure produces clear feedback and a way to retry.
  - Returning from campsite details restores the previous discovery context, including active filters and the search term.
- **Dependencies:** Discovery owns result presentation and navigation. US 01.01.01 and US 01.01.02 provide search and filter criteria. US 01.01.04 supplies the summary presentation. US 01.01.05 owns the destination details view.

### US 01.01.04

> As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating.

- **Story points:** 2
- **Risk:** Low
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - Each campsite result displays its name, location, maximum occupancy, and rating when available.
  - Displayed values correspond to the correct campsite record.
  - Missing or unavailable ratings are represented clearly rather than as misleading values.
  - Long names and location descriptions remain readable within the result layout.
  - Selecting a summary opens the corresponding campsite details.
  - Missing optional images or descriptive information do not prevent the summary from being displayed.
- **Dependencies:** The campsite domain/data-access layer provides summary fields. US 01.01.03 owns the result list and US 01.01.05 owns the details destination.

### US 01.01.05

> As an entrant, I want to see details of a campsite.

- **Story points:** 5
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - The entrant can open a campsite details view from a discovery result.
  - The details view displays available campsite information, including its name, location, maximum occupancy, rating, description or amenities, and relevant tags.
  - The entrant can navigate to relevant information sections, including About, Map, Availability, and Rules, where supported by the agreed design.
  - The availability section distinguishes available or booked dates from eligibility to participate in a lottery or make a reservation.
  - If no active lottery exists, the app explains that lottery participation is unavailable without hiding the campsite's descriptive information.
  - The entrant can return to discovery without losing the previous search and filter context.
  - If campsite data cannot be loaded, the app displays a clear error or unavailable-listing state and provides a way to return.
  - Missing promotional images do not prevent the campsite details from being read.
- **Dependencies:** Discovery owns the details entry route and navigation. The campsite data-access layer provides details. Feature 7 owns the mandatory campsite geolocation display. Lottery participation owns joining a lottery, while Booking owns reservation creation; those actions are not completed by displaying campsite details.

### US 01.12.01

> As an entrant, I want to view campsite details by scanning the promotional QR code.

- **Story points:** 5
- **Risk:** High
- **Proposed release:** Final
- **Acceptance criteria:**
  - The entrant can open a QR-scanning workflow from the app.
  - The app requests camera permission when required and handles permission denial with clear feedback.
  - Scanning a valid promotional QR code resolves the referenced campsite through the agreed stable identifier or deep-link format.
  - A successful scan opens the details for the campsite identified by the QR code.
  - A malformed or unsupported code produces an understandable error and allows the entrant to scan again or return to discovery.
  - A code referencing a removed or unavailable campsite displays an appropriate unavailable-listing message.
  - Denying camera permission does not leave the entrant stuck in the scanning workflow.
  - A valid scan does not require the entrant to manually re-enter information already encoded in the QR payload.
- **Dependencies:** QR scanning owns decoding and navigation. US 02.02.01 owns QR generation. The campsite data-access layer resolves the identifier or deep link, and US 01.01.05 owns the details destination. The QR format must be agreed upon across both stories.
- **Estimate rationale:** Scanning is a cross-feature workflow involving Android camera permissions, code decoding, identifier resolution, navigation, and invalid-code handling. End-to-end verification with generated codes is included.

### US 02.02.01

> As a campsite owner, I want the system to generate a unique QR code that links to the campsite details.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Final
- **Acceptance criteria:**
  - The system generates a QR code for a registered campsite using the agreed stable identifier or supported deep-link format.
  - Scanning the generated code resolves to the intended campsite.
  - Different campsite records have distinct destinations even if their names or descriptions are identical.
  - Editing mutable descriptive fields, such as a campsite name, does not cause the QR code to resolve to a different campsite.
  - The owner can view the generated QR code through the agreed campsite-management workflow.
  - The QR code is displayed at a size and quality suitable for scanning.
  - Missing or invalid campsite identifiers do not produce misleading QR codes.
  - If a campsite is removed or unavailable, an existing code resolves to an appropriate unavailable-listing state.
- **Dependencies:** The campsite-management workflow owns the entry point for owners. The campsite domain/data-access layer supplies stable identifiers. US 01.12.01 consumes the agreed QR format and resolves the destination.
- **Estimate rationale:** The estimate assumes that a QR-generation library or equivalent platform functionality can be integrated without building a custom encoding system.

### Feature 7   Geolocation Support

> Entrants can view the campsite location by its geolocation on a map.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Halfway
- **Acceptance criteria:**
  - The campsite details view provides access to a map displaying the campsite's stored geographic location.
  - The map marker corresponds to the latitude and longitude associated with the selected campsite.
  - Opening the map section displays the correct campsite location without requiring another campsite search.
  - If coordinates are missing or invalid, the app communicates that the map location is unavailable.
  - If map data cannot load, the app displays appropriate feedback while keeping the rest of the campsite details accessible.
  - The entrant can return from the map to the campsite overview.
  - Viewing a campsite's stored location does not require access to the entrant's current device location.
- **Dependencies:** The campsite data-access layer supplies valid geographic coordinates. US 01.01.05 owns the details screen and its Map section. The implementation depends on the team's selected mapping solution.
- **Estimate rationale:** This estimate covers showing the campsite's stored location and handling basic failure states. Nearby discovery using the entrant's device location and a selectable radius belongs to optional WOW 3.

## Optional WOW scope

The problem description lists three optional features: Match Score, Map View, and Featured Carousel. They are not mandatory acceptance criteria for the seven active user stories or Feature 7. They are proposed for Final and must remain separate from required Halfway coverage.

### WOW 2   Match Score

> Campsites can be ranked using a match score based on the entrant's filters.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Final
- **Acceptance criteria:**
  - When the entrant has applied relevant filters, the app calculates or retrieves a match score for eligible campsite results.
  - Scores use an agreed, deterministic formula based on the entrant's selected criteria and available campsite information.
  - The entrant can view results ordered by match score, with higher-scoring campsites first.
  - Displayed scores or match indicators agree with the result ordering.
  - Missing preference or campsite data is handled consistently without crashing or displaying misleading scores.
  - Changing filters or preferences updates the scores and ordering.
  - If no relevant criteria are selected, the app follows an agreed default behavior instead of presenting an arbitrary score as meaningful.
- **Dependencies:** US 01.01.02 provides filter criteria; US 01.01.03 owns result ordering and presentation. The team must agree on the scoring formula, weighting, and tie-breaking behavior.
- **Estimate rationale:** The estimate assumes a simple deterministic scoring formula. A personalized recommendation engine or a new preference-management system would require additional effort.

### WOW 3   Map View

> Entrants can view campsites on a map within a selected radius from their device location.

- **Story points:** 5
- **Risk:** High
- **Proposed release:** Final
- **Acceptance criteria:**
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
- **Dependencies:** Feature 7 supplies the basic campsite map behavior. US 01.01.02 provides filter criteria, US 01.01.03 provides discovery results, and US 01.01.05 provides campsite details. Device-location permissions and the selected mapping solution must be integrated.
- **Estimate rationale:** This feature adds nearby discovery, radius-based filtering, device-location handling, markers, and map/list navigation beyond the mandatory stored-location map.

### WOW 5   Featured Carousel

> Entrants can view a carousel of featured campsites based on their preferences.

- **Story points:** 3
- **Risk:** Medium
- **Proposed release:** Final
- **Acceptance criteria:**
  - The discovery screen displays a carousel of featured campsites when eligible results are available.
  - Each carousel item presents identifying campsite information and opens the corresponding campsite details.
  - Featured campsites are selected using agreed preference-based recommendation rules.
  - If no preferences are available, the app follows an agreed fallback behavior.
  - If there are no featured results, the app avoids displaying broken or misleading items.
  - Missing campsite images use the application's shared placeholder.
  - Loading and retrieval failures are handled without blocking ordinary campsite search and filtering.
- **Dependencies:** US 01.01.03 and US 01.01.04 provide reusable result and summary information; US 01.01.05 provides the details destination. The team must agree on how featured campsites are selected and what preferences are available.
- **Estimate rationale:** The estimate assumes a simple carousel using existing campsite summary components. New preference-management functionality or a complex recommendation algorithm is outside this estimate.

## Assumptions and decisions for team agreement

1. **Search matching:** The team should confirm searchable fields and whether matching is case-insensitive or partial.
2. **Location filtering:** Agree on whether location means a region, a text field, a geographic distance, or another supported domain convention.
3. **Date availability:** Confirm how the system represents available and booked dates and whether all requested nights must be available.
4. **Guest count:** Campsites with maximum occupancy below the requested group size should not appear as matching results.
5. **Result ordering:** Establish a consistent default ordering and decide how optional Match Score affects ordering.
6. **QR format:** Use a stable campsite identifier or supported deep link so changes to mutable descriptive fields do not redirect existing QR codes.
7. **Removed listings:** Old QR codes must resolve to a clear unavailable-listing state rather than an unrelated campsite.
8. **Geolocation boundary:** Mandatory Geolocation Support displays the campsite's stored coordinates. Nearby discovery using the entrant's current location is optional WOW 3.
9. **Map provider:** Confirm the chosen map solution and any configuration or key requirements before finalizing estimates.
10. **Preferences:** Confirm which entrant preferences already exist and which would need to be added for optional recommendation features.
11. **Implementation baseline:** Review the current codebase and tests before treating the proposed estimates as final. Existing implementation can reduce remaining effort, but UI, application logic, integration, and verification must all be considered.
12. **Halfway scope:** Confirm the proposed 21-point Halfway group with the team lead and coordinate it with other feature backlogs.
13. **Scope boundaries:** QR scanning opens campsite details; it does not grant lottery eligibility or create a reservation. Lottery participation and Booking own those actions.
14. **Optional scope:** Match Score, Map View, and Featured Carousel must not be counted as mandatory requirements when assessing completion of the Halfway scope.

## Evidence reviewed

- [Issue #18   Backlog: Discovery and promotional QR](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/18)   active story IDs, original story wording, required geolocation entry, and optional WOW features.
- [Backlog Lottery Participation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Backlog-Lottery-Participation)   reference format for story summaries, estimates, acceptance criteria, dependencies, assumptions, and review amendments.
- [Project requirements and clarifications](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/doc/00_requirements.md)   source to consult for the agreed discovery and QR behavior.
- [Discovery and Reviews design references](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews)   source to consult for discovery UI and navigation conventions.
- [CMPUT 301 Project Part 2](https://ualberta-cmput301.github.io/projects/project_part2.html)   product backlog deliverable requirements.
- [CMPUT 301 Project Part 3: Halfway checkpoint](https://ualberta-cmput301.github.io/projects/project_part3.html)   release scope and server-connectivity expectations.

## Review requested

@by-justin, please review the proposed story-point estimates, risk ratings, release groupings, and assumptions above.

In particular, please confirm the Halfway scope, the stable QR identifier/deep-link contract, and the boundary between mandatory campsite geolocation and optional nearby Map View.

These are planning estimates; they do not report the UI stories as completed.

---

## Review amendments

Accepted by @by-justin for issue #18. The submitted user stories, acceptance criteria, numeric estimates, and proposed releases above are retained.

### Estimation basis

Use the complete story scope when comparing estimates across backlog groups: UI, application logic, persistence, integration, and verification. Existing implementation is useful context and does not exclude those responsibilities from the story. The submitted numeric estimates are accepted as recorded.

### Release coordination

Halfway/Final selections remain proposals for the combined team release. Coordinate dependencies with the related backlog groups before finalizing that plan. Acceptance of this document completes backlog preparation; it does not mark the application features implemented.
