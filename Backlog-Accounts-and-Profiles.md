Prepared by [justinjyc1123](https://github.com/justinjyc1123) for [issue #22](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/22). Accepted with the review amendments below.

[Original attached submission](https://github.com/user-attachments/files/33710604/Accounts.and.Profiles.md)

## Submitted proposal

Prepared by: @justinjyc1123 (Jingchao)
Issue: [#22   Backlog: Accounts and profiles](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/22)
Version: 2026-10-20, revision 2   checked proposal for review
Code baseline: `d198194e9b7240d13b915849a738315f84bcc6ab`

## Scope and estimation basis

This proposal covers the five active stories in issue #22, the required entrant Image Upload feature, and two separate optional WOW 6 entries. It is a planning deliverable, not a claim that Android features are implemented. Completion requires @by-justin's acceptance; keep the issue open and In Progress during review.

Points are relative effort estimates using 1, 2, 3, 5 or 8, not days. They include the remaining UI, controller, persistence integration, error handling and verification needed to complete each story from the current codebase. Existing domain/data responsibilities remain part of the complete story, but implemented repositories and codecs are reused rather than rebuilt. Risk expresses remaining uncertainty and integration exposure. All estimates and releases are proposals, not agreed team commitments.

Account models, Firestore profile/settings/preferences operations, additive owner capability, and push registration already exist. The image repository implements publication, replacement, removal and retryable cleanup. Moderation implements self-removal and dependent cleanup. Feature screens/controllers, navigation, real device/auth initialization and foreground recovery wiring remain integration work. Persisted settings alone do not implement accessibility presentation.

Shared work is counted once. Device identity/session setup is assigned to US 01.09.01 and coordinated with CRC #12. Profile/contact editing is assigned to US 01.07.03; image work is a separate entry. Multi-role work adds workspace behavior rather than reimplementing each owner/entrant feature. Alert opt-out belongs to backlog #21, and camping recommendation behavior belongs to #18. Both WOW entries reuse common settings infrastructure coordinated with #21 and can be selected independently. If both are implemented, build and estimate shared settings plumbing once.

## Proposed release scope

Halfway proposes device-linked setup and return, editable persistent contact details, policy access, and profile images. This supplies a useful entrant account flow with actual Firestore/Storage connectivity. Final adds coordinated self-removal and administrator multi-role integration. The two WOW entries are optional Final proposals and must not displace mandatory work or count toward required coverage.

The team lead must confirm the combined Halfway plan across all groups, targeting roughly half the project requirements with working server connectivity. These account stories alone do not establish that project-wide target.

## Summary

| Entry | Points | Risk | Proposed release | Estimate rationale |
| --- | --- | --- | --- | --- |
| US 01.07.03 | 3 | Medium | Halfway | Reuse profile persistence; integrate two edit screens, input validation, saved state and failure recovery. |
| US 01.08.01 | 5 | High | Final | Reuse moderation cleanup; verify interruption recovery and consequences across bookings, images, tokens and owner data. |
| US 01.09.01 | 5 | High | Halfway | Account creation exists, but device/auth identity and session recovery are platform integration decisions. |
| US 01.11.01 | 1 | Low | Halfway | Reuse prototype policy text and reader design; package approved text and navigation. |
| US 03.11.01 | 3 | Medium | Final | Roles and enableOwner exist; integrate granted-role selection and verify one identity across workspaces. |
| Required feature: Image Upload   entrant profile images | 3 | Medium | Halfway | Reuse image publication/cleanup; add picker, preview, status and reconciliation behavior. |
| Optional WOW 6: Color blind mode | 3 | Medium | Final | Reuse colorMode persistence; integrate shared palette and non-color indicators across screens. |
| Optional WOW 6: Adjustable font, button, and UI component size | 5 | High | Final | Reuse scale fields/settings flow; adapt shared components and verify layouts with system scaling. |

Mandatory total: 20 points. Optional total: 8 points. Totals are scope summaries, not time or capacity commitments.

## Mandatory backlog items

### US 01.07.03

> As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

Design references: 02.01 Profile menu; 02.02 Personal details; 02.03 Contact details; 02.08 Failed save.

Acceptance criteria:

- The entrant can open their own saved name, email and phone details and edit them through the profile/contact screens.
- Name must contain a non-whitespace character. Email and phone are optional and can be cleared. Under the proposed validation policy, a nonempty email has one @, nonempty local/domain parts and no whitespace; a nonempty phone contains at least one digit and only digits, spaces, parentheses, hyphens and an optional single leading plus sign. For example, camper@example.com and +1 (780) 555-0123 pass, while camper@, two@@example.com and call-me fail. Errors identify the field and preserve its input. This is format checking, not ownership verification.
- A confirmed save updates the profile and remains visible after navigating away and restarting the app with the same identity.
- Invalid input cannot be saved. A repository/network failure preserves entered values, offers retry and does not display successful saving.
- Profile updates preserve account ID, roles, preferences, settings and the separately managed image attachment. Cancelling editing leaves persisted details unchanged.

Example review: retain the provisional **3 points / Halfway**, but revise **Low to Medium risk** because real screen/controller/session integration and failure recovery remain. Retain all four example criteria and make optional fields, validation and unrelated-state preservation explicit. `ProfileUpdate` and `updateProfile` already exist; their current nonblank-name check does not implement email/phone UI validation. Image Upload is estimated separately.

Dependencies: US 01.09.01; shared profile navigation; existing AccountRepository and FirestoreAccountRepository. Validation rules are proposed for agreement, not an existing requirement.

### US 01.08.01

> As an entrant, I want to delete my profile.

Points: **5** | Risk: **High** | Proposed release: **Final**

Design references: 02.04 Manage account; 02.05 Delete profile; 02.09 Profile removed; 02.11 Owner deletion warning.

Acceptance criteria:

- The entrant can request deletion from Manage account and sees an explicit confirmation explaining personal-data removal, cancellation of current/future reservations with full simulated refunds, and retained history. An account that also owns campsites receives the additional listing/lottery warning.
- Cancelling the prompt leaves the account and related records unchanged. Confirmation invokes the shared self-removal operation for the current account, not an unrelated account ID.
- Once removal is durably recorded, the profile is inactive, editable personal fields are cleared, and normal authenticated profile/booking actions are unavailable. A reopened app does not silently recreate or reactivate that account.
- Device registrations and profile images are removed through resumable cleanup. Current/future reservations are cancelled with simulated refunds and occupied nights released. Relevant active lottery participation and owned listings/lotteries follow the existing coordinated removal contract; an inactive account cannot use a retained winning opportunity to book.
- Completed stays and referenced historical records remain as specified by the shared schema. The UI does not promise deletion of every historical record or immediate erasure of all retained content.
- If removal fails before commitment, show failure without a false removed state. If the account is already marked removed but dependent cleanup is unfinished, show that cleanup is pending. Retrying or resuming finishes the same operation without duplicate refunds; all-cleanup-complete feedback is shown only when confirmed.

Dependencies: ModerationRepository.removeAccount; Administration #19 / CRC #10; Reservation management #17; image CRC #9; lottery ownership; CRC #12 foreground resumePendingWork. No new cascade-delete implementation belongs in the profile controller. Current global resumePendingWork queries require an admin-capable client (Firebase README). Verify self-removal and retry under entrant/removal-actor permissions. Agree an authorized administrative recovery session or appropriately scoped recovery before claiming completion; do not grant ordinary entrants ADMIN. If cleanup completion cannot be confirmed through the current contract, show pending/unconfirmed status rather than inventing success.

### US 01.09.01

> As an entrant, I want to be identified by my device, so that I do not have to use a username and password.

Points: **5** | Risk: **High** | Proposed release: **Halfway**

Design references: 01.01–01.03 password-free onboarding; 01.06 setup failure; 02.04 account management.

Acceptance criteria:

- First launch establishes a device-linked application identity without asking for a username or password. Name/contact setup uses that identity; email is not a login credential.
- Returning after app restart on the same installation restores the same account and saved profile, roles and settings without repeating onboarding.
- Retrying interrupted initialization or double-submitting setup does not create multiple accounts for the same established identity or overwrite an existing active profile.
- An identity/auth/network initialization failure gives a recoverable error and retry. Protected operations remain unavailable until the actual session is ready; no placeholder identity or fake success is substituted.
- Separate test installations restore distinct identities and cannot modify another account's profile/settings or register a token under that account by changing an ID. Device registrations and inbox data follow their owner/admin permissions. Current rules allow signed-in reads of account documents; private profile visibility is not an existing guarantee. Changing the FCM token does not change account identity.
- If the restored account is marked removed, show the removed-account state rather than silently reviving it.

Proposed implementation assumption: use a device-local, persisted Firebase anonymous-auth session as the initial password-free identity mechanism, subject to #12/team approval and deployed rule validation. Clearing app data, reinstalling, moving to another device and cross-device recovery are not promised to recover the old account; the limitation must be explained in account guidance. The exact identity mechanism and whether a stronger device binding is required remain explicit agreement questions. Email/password is not an acceptable fallback under Q&A 9.

Dependencies: CRC #12 DeviceIdentityAdapter/SessionController, Firebase configuration and access rules, AppContainer wiring and foreground recovery. This estimate includes identity integration once; dependent features do not each duplicate it.

### US 01.11.01

> As an entrant, I want to see the app policy and guidelines.

Points: **1** | Risk: **Low** | Proposed release: **Halfway**

Design references: 01.01 policy entry; 03.07 policy menu; 03.08 guidelines; 03.09 reservation/refund policy.

Acceptance criteria:

- The entrant can open app guidelines and the reservation/refund policy from the policy menu, and access guidelines from the onboarding entry point.
- Readers display complete approved text in a scrollable view, with a clear title and a working Back action that returns to the originating flow without discarding entered profile data.
- The packaged text remains readable without a network connection. The policy states that payments are simulated, cancellation/rejection returns the full simulated payment, and cancellation does not grant another use of the same win.
- Guideline text explains respectful campsite use, owner rules, lottery selection and first-come booking among winners. Opening a reader does not create a booking or substitute for explicit campsite-terms acceptance in the booking flow.

Dependencies: team-approved copy and packaged policy resources; Booking #15 owns acknowledgement and historical accepted terms. No separate online policy service is proposed.

### US 03.11.01

> As an admin, I should be able to be a campsite owner and/or entrant with my admin profile.

Points: **3** | Risk: **Medium** | Proposed release: **Final**

Design references: 02.06 role switch; 02.07 admin profile; 02.10 granted-role sheet; 01.05 start hosting.

Acceptance criteria:

- An administrator can use granted entrant and owner workspaces through the same account, without a second profile or login. Verify ADMIN+ENTRANT, ADMIN+OWNER, and all-three-role combinations using provisioned accounts.
- Switching workspace changes the available navigation/actions but preserves account ID, personal details and independently saved settings.
- Enabling owner capability uses the additive repository operation and preserves existing roles, including ADMIN; repeated enabling does not duplicate roles.
- Only actually held roles can be selected. Ordinary accounts cannot obtain ADMIN by changing UI state or role selection. Administrative capability is provisioned through an authorized process outside the self-service role picker.
- Representative owner/entrant actions use the same account ID, while switching back retains administrator access. Reopening loads the persisted role set; selected workspace is temporary UI state, not a rewrite of granted roles.
- A failed role change gives feedback without showing an unconfirmed capability or navigating into an unauthorized workspace.

Dependencies: US 01.09.01; Account.roles and enableOwner; Administration; owner/entrant navigation and representative feature flows. Existing owner/entrant stories retain ownership of their full behavior and are not re-estimated here.

### Required feature: Image Upload   entrant profile images

> Allow entrants to upload profile images.

Points: **3** | Risk: **Medium** | Proposed release: **Halfway**

Design reference: 02.02 Personal details includes Change photo and Remove. Q&A 12 supports uploading, replacing and removing profile images. This feature has no new US number; archived US 01.08.02 is not reactivated.

Acceptance criteria:

- The entrant can select a profile image using an Android picker, preview it and upload it to their own profile. Cancelling the picker leaves the current image unchanged.
- Proposed initial support is decodable JPEG/PNG images up to 5 MiB. Unsupported, unreadable or oversized content receives an actionable error before publication; the old image remains available. These limits are proposed UI/platform policy, not existing domain guarantees.
- A successfully published image appears on the profile and after reopening/reloading through the repository. Replacement leaves one current attachment for that account; no-image profiles use the standard placeholder.
- Removing the attachment restores the placeholder and remains removed after reopening. Obsolete Storage bytes are cleaned up through the repository's retryable workflow.
- Upload failure does not falsely report publication. If upload succeeded but publication acknowledgement is uncertain, reload/reconcile the current attachment before deciding what to retry; never blindly delete a potentially published blob.
- Pending obsolete-blob cleanup does not hide a successfully published new image or falsely mark publication as failed. Images from another account cannot be replaced by altering a target ID under the deployed rules.

Dependencies: image CRC #9 and ImageRepository; platform image picker; profile display; foreground cleanup scheduling. Firestore holds attachment metadata and Storage holds bytes; URLs are resolved rather than persisted on Account.

## Optional WOW backlog items

### Optional WOW 6: Accessibility Mode   Color blind mode

> Color blind mode.

Points: **3** | Risk: **Medium** | Proposed release: **Final**

Design references: 03.04 Accessibility menu; 03.05 Colorblind mode and status preview.

Acceptance criteria:

- The user can switch between Standard and Color blind mode, inspect the status preview and apply the choice. The confirmed setting survives restarting the app.
- The palette is applied consistently to released shared components, including available/booked/selected status indicators, errors and selected controls. Statuses remain distinguishable through labels, icons or shapes as well as color.
- Changing palette preserves content, selections and available actions. Returning to Standard restores the standard palette.
- A failed setting save is reported without presenting the choice as persistently saved; other settings, including notification and size preferences, remain unchanged.
- Verify released role workspaces with representative color-vision simulations and readable status/error indicators; record any screen that still bypasses shared theme components before claiming completion.

Dependencies: AccountSettings.colorMode, shared theme/components, Notifications #21 for preserving combined settings, and released screens in other groups. Proposed scope is one shared color-blind palette as represented by the existing enum, not several new color-mode values. No requirement points are assigned to mandatory stories for this optional work.

### Optional WOW 6: Accessibility Mode   Adjustable font, button, and UI component size

> Adjustable font, button, and UI component size.

Points: **5** | Risk: **High** | Proposed release: **Final**

Design references: 03.04 Accessibility menu; 03.06 Text & control sizes, live preview and Standard/Larger/Largest choices.

Acceptance criteria:

- The user can independently choose font size and control size, see a live preview and apply the settings. Proposed presets are Standard 1.0, Larger 1.25 and Largest 1.5 for each application scale.
- Font scaling works alongside system text scaling. Control scaling visibly adjusts buttons and shared component dimensions, rather than changing text alone.
- Applied values survive app restart. Resetting both to Standard restores the baseline application size; changing sizes preserves the color mode and notification setting.
- In released entrant, owner and admin workspaces, verify all preset combinations at default and 200% system text size on a representative small supported screen. Content may scroll/reflow, but labels and primary actions remain readable/reachable without overlap or clipped essential text, including dialogs and policy readers.
- Invalid/nonpositive/nonfinite scales are not persisted. A failed save gives feedback and does not report unconfirmed settings as saved.

Dependencies: AccountSettings.fontScale/controlScale; common settings save/observation wiring coordinated with #21, independently of color mode; shared typography and controls across feature groups. Proposed verification uses a 360 dp-wide portrait viewport at default display density, with default and 200% system text scaling. Preset values and the supported-device test matrix require agreement. The model accepts finite positive values and does not itself define these UI limits. Responsive layout and cross-feature verification account for High risk.

## Dependencies and decisions requiring agreement

| Coordination | Proposed boundary or decision | Agreement needed |
| --- | --- | --- |
| Image CRC #9 | Reuse ImageRepository for publication, replacement, removal and cleanup; profile owns the entry point. | Confirm picker/validation ownership and proposed JPEG/PNG, 5 MiB limit. |
| Notifications and announcements #21 | That group owns US 01.10.01 and notification delivery. Account settings storage is shared. | Coordinate full-object updateSettings writes so alert and accessibility changes preserve each other; agree concurrent-edit handling. |
| Discovery and promotional QR #18 | Account owns stored tags/amenities; Discovery owns recommendations and their optional WOW behavior. | Share the tag/amenity catalog and any preference editor; do not add a separate mandatory camping-preference story to #22. |
| Administration #19 and Reservation management #17 | Reuse removal coordination, inactive account checks, cancellation/refund and retained history. | Confirm deletion warning, pending-cleanup feedback, retention wording and cancellation/timezone boundaries; do not promise complete historical erasure. |
| CRC #12 / shared bootstrap | Use one real device-linked session and permission-appropriate recovery. | Approve anonymous auth/device binding, reinstall guidance and the authorized recovery executor; current global recovery requires admin capability. |
| Account visibility | Preserve required authorized reads; enforce ownership on edits and private device/inbox access. | Agree contact visibility with Administration and owner participant views. Stricter privacy needs coordinated schema/query/rule changes. |
| Admin role provisioning | Provision ADMIN outside the public picker; use additive OWNER and granted role sets. | Agree provisioning process and how an admin missing ENTRANT acquires that capability; enableOwner alone cannot grant ENTRANT or ADMIN. |
| Policies and contact validation | Ship approved policy text locally; contacts are optional and not credentials. | Approve wording and the proposed basic format checks. |
| Optional WOW 6 | Reuse existing settings fields; implement shared palette and responsive controls only if selected. | Confirm presets, palette, coverage matrix and capacity after mandatory work. |
| Team release | Halfway: identity, editing, policy, image. Final: removal, admin roles; optional WOW separate. | Team lead confirms aggregate requirements coverage, server connectivity and dependent release sequencing. |

These are concrete proposals with explicit open decisions, not claims that other issue owners have agreed. Re-estimate affected scope if the agreed identity, removal, file-validation or accessibility policy changes materially.

## Verification and suggested order

1. Integrate device/auth bootstrap and existing-account recovery; verify identity isolation and initialization errors against configured Firebase rules.
2. Connect profile/contact editing and policy navigation. Exercise success, invalid input, failure, cancel and restart flows.
3. Add the shared image picker/repository flow; verify replacement, removal, ambiguous publication and deferred cleanup with repository/emulator coverage plus UI interactions.
4. Integrate multi-role navigation with provisioned accounts and removal with Administration/Booking. Verify cleanup interruption/retry, retained history and no duplicate simulated refund using Firebase Emulator scenarios and controller tests.
5. If approved, add optional palette and size presentation and run the cross-screen accessibility matrix.

Reuse existing domain/repository tests as evidence and regression coverage. Add meaningful controller/UI verification for the observable criteria; do not report tests as run by this planning task. The prototype is a design reference, not proof that Android persistence or error handling is implemented.

## Review revision notes

Revision 2 corrects the account-read privacy assumption, records the admin-only global recovery limitation, makes the WOW entries independently selectable, and specifies proposed validation examples and the layout test viewport. Points, releases and verbatim story descriptions are unchanged.

Additional evidence: [Firebase integration README](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/d198194e9b7240d13b915849a738315f84bcc6ab/firebase/README.md), [Firestore rules](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/d198194e9b7240d13b915849a738315f84bcc6ab/firebase/firestore.rules), and [Storage rules](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/d198194e9b7240d13b915849a738315f84bcc6ab/firebase/storage.rules).

## Evidence reviewed

- [Issue #22 and provisional example](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/22), including the five original descriptions and required/optional additions.
- [Original requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/d198194e9b7240d13b915849a738315f84bcc6ab/doc/00_requirements.md): Q&A 9 device identification, 10 roles, 11 removal/refunds and 12 profile images.
- [Part 2](https://ualberta-cmput301.github.io/projects/project_part2.html) and [Halfway checkpoint](https://ualberta-cmput301.github.io/projects/project_part3.html).
- [Account/onboarding Wiki reference](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account). The Wiki was unavailable through the reader; the corresponding versioned prototype screen sources and [wiring map](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/d198194e9b7240d13b915849a738315f84bcc6ab/prototype/wiring.json) were used instead. [Interactive prototype](https://cmput301f26stderr.github.io/stderr-campsbridge/) is the hosted design reference; no live interaction verification is claimed.
- Prototype source text reviewed for 02.02 personal details, 02.05/02.11 deletion warnings, 02.10 granted roles, 03.05 colorblind mode, 03.06 sizes, and 03.08/03.09 policy readers; related route IDs are recorded per entry above.
- [OWNERSHIP.md](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/d198194e9b7240d13b915849a738315f84bcc6ab/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md) and [SCHEMA.md](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/d198194e9b7240d13b915849a738315f84bcc6ab/firebase/SCHEMA.md).
- [Account.kt](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/d198194e9b7240d13b915849a738315f84bcc6ab/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/account/Account.kt), AccountRepository, FirestoreAccountRepository, AccountDocument and DeviceRegistrationDocument.
- Image.kt, ImageRepository, ImagePublicationException, ImageAttachmentDocument and FirebaseImageRepository in [domain/image](https://github.com/CMPUT301F26stderr/stderr-campsbridge/tree/d198194e9b7240d13b915849a738315f84bcc6ab/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/domain/image) and [data/image](https://github.com/CMPUT301F26stderr/stderr-campsbridge/tree/d198194e9b7240d13b915849a738315f84bcc6ab/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/data/image).
- ModerationRepository and FirestoreModerationRepository for self-removal and resumable dependent cleanup; [CRC #2](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/2), [#9](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/9), and [#12](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/12) for related analysis and integration boundaries.

Review requested: @by-justin, please review the estimates, revised example risk, proposed release grouping and explicit team decisions. No Android feature or team agreement is reported as completed by this document.

## Review amendments

Accepted by @by-justin for issue #22. The original story descriptions, acceptance criteria, numeric estimates, and proposed release selections above are retained.

### Estimation basis

Use the complete story scope when comparing estimates across backlog groups: UI, application logic, persistence, integration, and verification. Existing implementation is useful context and does not exclude those responsibilities from the story. Read references to remaining effort in the submitted proposal in that light. The submitted numeric estimates are accepted as recorded.

### Shared image behavior

Coordinate profile and image presentation through routes, shared components, and repository operations. A ViewModel should not own or manage another ViewModel's lifecycle. The CRC collaborator names describe feature collaboration, not a requirement to couple their ViewModel instances.

### Proposed policies and release coordination

The proposed contact-format checks, image format/size limits, accessibility presets, and identity integration decisions remain explicit implementation proposals to coordinate with the relevant owners. They are not additional course requirements.

Halfway/Final selections remain proposals for the combined team release. Acceptance of this backlog completes the planning task; it does not mark the application features implemented.
