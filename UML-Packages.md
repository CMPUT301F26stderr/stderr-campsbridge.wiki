Each member produces two focused UML class diagrams: **A. Domain and persistence** and **B. UI and control**. Reuse the existing [CRC cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards), [persistence contract](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/SCHEMA.md), [code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md), and [screen references](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes).

Follow [UML notation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Notation) for the agreed lecture-only symbols and reusable draw.io XML. The accepted diagrams use that shared drawing style.

The accepted [U1 diagrams](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Diagrams) are the example. Other packages follow their notation and level of detail. Draft against agreed interfaces and models; compare the final diagrams with accepted baselines on November 4. A draft's prerequisite is U1's example, not completion of every helper in the feature.

## Common deliverable

| View | Required contents |
| --- | --- |
| A. Domain and persistence | Named entities/value objects, key typed fields, relationships/cardinalities, repository interfaces and important operations. Add concise notes mapping identities/attachments to Firestore or Storage. Kotlin repositories run in the Android app; do not invent a separate Kotlin server. |
| B. UI and control | Named ViewModels/controllers, UI state and drafts, dependency direction, and important action methods. Annotate which existing screen functions consume state and callbacks. A composable function is not a Kotlin class. |
| Visual UI references | Link the relevant existing mockups and transitions beside B. Redraw only when delivered behavior differs; no second collection of screen illustrations is needed. |
| Submission | Edit your own package page(s) in the [shared Drive document](https://drive.google.com/file/d/18iuiRlERX8_84ta_s8cR4LOujFr72Gfo/view?usp=drive_link) using your `@ualberta.ca` Google account. Save the file, attach SVG exports of A and B to your issue, and tag @by-justin for review. Accepted exports appear on the [UML diagrams page](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Diagrams). Update related CRC responsibilities if the design changed. |

Show useful attributes and operations rather than every generated getter, utility, or Compose element. Keep each class's full definition in one owning package; other diagrams use a labelled reference. Use the lecture notation for association, navigability, composition/whole-part decomposition, weak aggregation, inheritance, and interface implementation. Describe multiplicities and lifecycle ownership in words as specified in each issue. A method parameter or result type does not require a separate relationship; do not add generic dashed uses-dependency arrows. Distinguish stored facts, derived values, and local drafts. Do not draw independent documents for embedded reservation payment or historical booking values.

## Package contracts

| Package / owner | A. Domain and persistence | B. UI and control | Acceptance focus |
| --- | --- | --- | --- |
| [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) Accounts, onboarding, and session / Justin | Account, Role, Preferences, AccountSettings, ProfileUpdate, AccountRepository; IdentityProvider and installation-local LocalAccountProgress/LocalAppPreferences. | AppViewModel/SessionState, OnboardingViewModel/OnboardingUiState, ProfileViewModel/ProfileUiState and editor drafts. Annotate AppRoot, onboarding steps, and profile editors. | Local setup/workspace preference never grants a role; profile/name/contact actions persist explicitly; account/photo ownership stays separate. |
| [U2 #59](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/59) Campsite creation and images / Jingchao | Campsite/CampsiteDetails, owner identity, ImageTarget/ImageAttachment, CampsiteRepository and ImageRepository. Reference Account from U1; show Storage reference rather than image bytes in Firestore. | CampsiteSetupViewModel/draft/UI state, explicit draft-save/publication stages, ImageSlotController/state, LocationPicker state/return contract. Annotate setup/review/photo/location screens. | Retained draft ID, explicit save/publication, parent-before-photo work, partial recovery, and local versus saved pin. Availability detail is owned by U3. |
| [U3 #60](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/60) Discovery and availability / Yan | Campsite and CalendarNight, offered date versus reservation claim, query inputs and CampsiteRepository read/setOffered operations. Reference the same U2 campsite type, not a duplicate discovery entity. | ExploreViewModel/state/filter draft, CampsiteDetailViewModel and AvailabilityViewModel/CampsiteAvailabilityController, shared calendar state. Annotate Explore/filter/detail/editor screens. | Working versus applied filters, checkout exclusion, one authoritative inventory owner, known/unknown inventory, and booked-night protection. |
| [U4 #61](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/61) Lottery lifecycle / Yuduo | Lottery/LotteryConfiguration, LotteryOffer, LotteryEntry/EntryState, draw result, LotteryRepository; reference Account and Campsite identities. | LotterySetupViewModel/draft and writer, LotteryListViewModel, LotteryDetailViewModel, participant and membership owners/state. Annotate setup, entry/result, and participant screens. | One offer association per campsite, membership identity, registration/booking windows, completed-draw visibility, and reservation-consumption lookup reference. |
| [U5 #62](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/62) Booking and reservations / Aron | Reservation, BookedCampsite, AcceptedTerms, Payment, ReservationCancellation, request types and BookingRepository. Reference Lottery/Campsite/Account by identity. | BookingViewModel/draft/submission, BookingWriter, ReservationListViewModel and ReservationDetailViewModel/state. Annotate wizard, saved overview/payment/terms and active lists. | Payment/terms/snapshot composition, one coordinated reserve/cancel operation, checkout exclusion, actual saved-ID handoff and unknown-result recovery. Mark action owners still under implementation until their baseline is accepted. |
| [U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63) Notifications, Inbox, and administration / Jixin | Notification/NotificationSubject, InboxReceipt, NotificationRepository; existing delivery/audience facts. Reference source records from their owning packages. | InboxViewModel/state, NotificationContentLoader/results and typed entry. Add admin browse/log owners against the B9 contract, labelling planned types until accepted. Annotate Inbox, saved targets, browse, log and audience screens. | Immutable event versus recipient receipt, read acknowledgement separate from navigation, recorded audience versus OS delivery, read-only admin paths with no markRead/resend effects. |

## Existing UI sketches to reference

| Package | Screens and existing illustration group |
| --- | --- |
| [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) | Welcome, role intent, name/interests, profile menu, personal/contact editors, and hosting introduction: [onboarding and account](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account). |
| [U2 #59](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/59) | Owner campsite inventory, setup steps, photo/location selection, review, and saved management: [owner workflows](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows). |
| [U3 #60](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/60) | Explore, filters, campsite About/Map/Availability/Rules and owner availability editor: [discovery](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews) and [owner workflows](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows). |
| [U4 #61](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/61) | Owner lottery list/setup/allocation/review, entrant waiting/results, and owner participants: [lotteries and booking](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking) and [owner workflows](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows). |
| [U5 #62](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/62) | Dates/guests/terms/review, saved reservation/payment, active lists and cancel/reject confirmation: [lotteries and booking](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking) and [reservations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging). |
| [U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63) | Inbox and event entry, notification preference, admin Browse/profile/image/log/audience: [account settings](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account), [Inbox illustrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging), and [administration](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/07-Administration). |

Only the agreed Halfway subset is included. Final-only messaging, removal and history controls in reference illustrations do not become Part 3 deliverables.

## Shared editing and review

1. Sign in with your **`@ualberta.ca` Google account** and open the [shared UML draw.io document](https://drive.google.com/file/d/18iuiRlERX8_84ta_s8cR4LOujFr72Gfo/view?usp=drive_link) through Google Drive.
2. Edit only your own package page(s), labelled U1 through U6. If your package has no page yet, add one clearly labelled with its package identifier. Keep A and B clearly identified, and preserve the other packages.
3. Follow the accepted [U1 example](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Diagrams) and [lecture notation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Notation). Use horizontal and vertical connectors, aligned groups, and readable labels.
4. Save back to the shared Drive file and confirm the changes are saved. Export A and B as separate readable SVG files.
5. Attach both SVGs to your issue, include the shared Drive link and page name(s), and tag **@by-justin** for review. Keep the issue open until acceptance; apply corrections in your own page(s) and attach updated exports.
6. Accepted diagrams are published on the [UML diagrams page](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Diagrams).

## Review checklist

- Both views and their existing UI references are present.
- Core attributes/operations match the accepted contract; important relationship cardinalities and directions are clear.
- Owned values, ID associations, local drafts, observed state, and stored documents remain distinct.
- The UI depends on repository contracts; Firebase SDK types remain inside data implementations.
- Scope is Halfway; planned/unsupported paths are labelled.
- Editable sources and readable exports are available, and neighbouring packages agree on shared names.
