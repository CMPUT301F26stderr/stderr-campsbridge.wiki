Each member produces two focused UML class diagrams: **A. Domain and persistence** and **B. UI and control**. Reuse the existing [CRC cards](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/CRC-Cards), [persistence contract](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/SCHEMA.md), [code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md), and [screen references](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes).

Justin prepares U1 first as the example. Other packages follow its notation and level of detail. Draft against agreed interfaces and models; compare the final diagrams with accepted baselines on November 4. A draft's prerequisite is U1's example, not completion of every helper in the feature.

## Common deliverable

| View | Required contents |
| --- | --- |
| A. Domain and persistence | Named entities/value objects, key typed fields, relationships/cardinalities, repository interfaces and important operations. Add concise notes mapping identities/attachments to Firestore or Storage. Kotlin repositories run in the Android app; do not invent a separate Kotlin server. |
| B. UI and control | Named ViewModels/controllers, UI state and drafts, dependency direction, and important action methods. Annotate which existing screen functions consume state and callbacks. A composable function is not a Kotlin class. |
| Visual UI references | Link the relevant existing mockups and transitions beside B. Redraw only when delivered behavior differs; no second collection of screen illustrations is needed. |
| Submission | Editable diagram source plus a readable export on the Wiki, short ownership notes, and links to referenced requirements. Update related CRC responsibilities if the design changed. |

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

## U1 example: domain and persistence

These examples show selected relationships. [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58) specifies the complete assignment, including inheritance and interface implementation. Enum-valued attributes stay in class compartments; method input/output types do not create additional associations.

```mermaid
classDiagram
    class Account {
        +String id
        +String name
        +String? email
        +String? phone
        +Set~Role~ roles
        +Preferences preferences
        +AccountSettings settings
    }
    class Role {
        <<enumeration>>
        ENTRANT
        OWNER
        ADMIN
    }
    class Preferences {
        +Set~String~ tags
        +Set~String~ amenities
    }
    class AccountSettings {
        +Boolean notificationsEnabled
    }
    class ProfileUpdate {
        +String name
        +String? email
        +String? phone
    }
    class AccountRepository {
        <<interface>>
        +get(id) Account?
        +observe(id) Flow
        +create(id, profile) Account
        +updateProfile(id, profile)
        +enableOwner(id)
    }
    class IdentityProvider {
        <<interface>>
        +establishIdentity() String
    }
    class LocalAccountProgress {
        +SetupProgress setup
        +Role? workspace
    }
    class LocalAppPreferences {
        <<interface>>
        +observe(accountId) Flow
        +setSetupProgress(accountId, progress)
        +setWorkspace(accountId, workspace)
    }
    Account "1" *-- "1" Preferences
    Account "1" *-- "1" AccountSettings
    note for Account "Shared profile document. Roles are capabilities and may coexist. Photo attachment is owned by U2."
    note for AccountSettings "Selected alert field shown. Existing stored theme fields remain in the model; configuration screens are outside Halfway scope."
    note for IdentityProvider "Returns an installation-linked account ID. Account loading belongs to AccountRepository."
    note for ProfileUpdate "Name/contact payload passed to AccountRepository; unrelated account fields are retained."
    note for LocalAccountProgress "Installation-local progress, separate from Firestore account facts. Workspace selection does not grant a role."
```

## U1 example: UI and control

```mermaid
classDiagram
    class AppViewModel {
        +StateFlow state
        +retry()
        +selectWorkspace(role)
    }
    class SessionState {
        <<sealed interface>>
        Initializing
        SetupRequired
        Ready
        Unavailable
        Failure
    }
    class OnboardingViewModel {
        +StateFlow state
        +chooseIntent(role)
        +editName(value)
        +next()
        +back()
    }
    class OnboardingUiState
    class ProfileViewModel {
        +StateFlow state
        +beginPersonalEdit()
        +beginContactEdit()
        +saveName()
        +saveContacts()
        +enableOwner()
    }
    class ProfileUiState
    class PersonalDetailsDraft {
        +String nameText
    }
    class ContactDetailsDraft {
        +String emailText
        +String phoneText
    }
    class AccountRepository {
        <<interface>>
    }
    class IdentityProvider {
        <<interface>>
    }
    class LocalAppPreferences {
        <<interface>>
    }
    class ImageSlotController {
        <<U2 reference>>
    }
    AppViewModel --> SessionState : exposes
    AppViewModel "0..*" --> "1" IdentityProvider : retains
    AppViewModel "0..*" --> "1" AccountRepository : retains
    AppViewModel "0..*" --> "1" LocalAppPreferences : retains
    OnboardingViewModel --> OnboardingUiState : exposes
    OnboardingViewModel "0..*" --> "1" AccountRepository : retains
    OnboardingViewModel "0..*" --> "1" LocalAppPreferences : retains
    ProfileViewModel --> ProfileUiState : exposes
    ProfileViewModel "1" --> "0..1" PersonalDetailsDraft : retains local input
    ProfileViewModel "1" --> "0..1" ContactDetailsDraft : retains local input
    ProfileViewModel "0..*" --> "1" AccountRepository : retains
    ProfileViewModel "1" *-- "1" ImageSlotController : manages lifecycle
    note for SessionState "AppRoot observes root state; registered routes connect owners to screen functions."
    note for OnboardingUiState "Onboarding steps receive state/callbacks. Name validation is an explicit injected helper."
    note for ProfileUiState "ProfileDetailsScreen and ContactDetailsScreen receive state/callbacks. Saving runs only on an explicit action."
```

UI reference: [onboarding and account screens](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account). Class/interface names and selected methods follow the account/session ownership boundary. The final reconciliation adds material contract changes and removes stale planned types.

## Review checklist

- Both views and their existing UI references are present.
- Core attributes/operations match the accepted contract; important relationship cardinalities and directions are clear.
- Owned values, ID associations, local drafts, observed state, and stored documents remain distinct.
- The UI depends on repository contracts; Firebase SDK types remain inside data implementations.
- Scope is Halfway; planned/unsupported paths are labelled.
- Editable sources and readable exports are available, and neighbouring packages agree on shared names.
