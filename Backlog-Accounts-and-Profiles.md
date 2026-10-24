Set up a device-linked account, edit profiles, and manage account settings.

Prepared by [justinjyc1123](https://github.com/justinjyc1123) for [issue #22](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/22). See the [release plan and backlog conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog).

## Stories

| Story / feature | Points | Risk | Release |
| --- | ---: | --- | --- |
| US 01.07.03 | 3 | Medium | Halfway |
| US 01.08.01 | 5 | High | Final |
| US 01.09.01 | 5 | High | Halfway |
| US 01.11.01 | 1 | Low | Halfway |
| US 03.11.01 | 3 | Medium | Final |
| Required feature: Image Upload entrant profile images | 3 | Medium | Halfway |
| ~~Optional WOW 6: Color blind mode~~ | ~~3~~ | ~~Medium~~ | ~~Final~~ Dropped |
| ~~Optional WOW 6: Adjustable font, button, and UI component size~~ | ~~5~~ | ~~High~~ | ~~Final~~ Dropped |

## Acceptance criteria

### US 01.07.03

As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile.

- The entrant can open their own saved name, email and phone details and edit them through the profile/contact screens.
- Require a name containing more than whitespace. Email and phone are optional and can be cleared. Apply the proposed contact checks listed below, show errors beside the affected field, and preserve entered values. These checks do not verify ownership.
- A confirmed save updates the profile and remains visible after navigating away and restarting the app with the same identity.
- Invalid input cannot be saved. A save or connection failure preserves entered values, offers retry and does not display successful saving.
- Profile updates preserve account ID, roles, preferences, settings and the separately managed image attachment. Cancelling editing leaves saved details unchanged.

### US 01.08.01

As an entrant, I want to delete my profile.

- The entrant can request deletion from Manage account and sees an explicit confirmation explaining personal-data removal, cancellation of current/future reservations with full simulated refunds, and retained history. An account that also owns campsites receives the additional listing/lottery warning.
- Cancelling the prompt leaves the account and related records unchanged. Confirmation invokes the shared self-removal operation for the current account, not an unrelated account ID.
- Once removal is saved, the profile is inactive, editable personal fields are cleared, and normal authenticated profile/booking actions are unavailable. A reopened app does not silently recreate or reactivate that account.
- Device registrations and profile images are removed through resumable cleanup. Current/future reservations are cancelled with simulated refunds and occupied nights released. Relevant active lottery participation and owned listings/lotteries follow the existing coordinated removal contract; an inactive account cannot use a retained winning opportunity to book.
- Completed stays and referenced historical records remain as specified by the shared schema. The UI does not promise deletion of every historical record or immediate erasure of all retained content.
- If removal fails before commitment, show failure without a false removed state. If the account is already marked removed but dependent cleanup is unfinished, show that cleanup is pending. Retrying or resuming finishes the same operation without duplicate refunds; all-cleanup-complete feedback is shown only when confirmed.

### US 01.09.01

As an entrant, I want to be identified by my device, so that I do not have to use a username and password.

- First launch establishes a device-linked application identity without asking for a username or password. Name/contact setup uses that identity; email is not a login credential.
- Returning after app restart on the same installation restores the same account and saved profile, roles and settings without repeating onboarding.
- Retrying interrupted initialization or double-submitting setup does not create multiple accounts for the same established identity or overwrite an existing active profile.
- An identity/auth/network initialization failure gives a recoverable error and retry. Protected operations remain unavailable until the actual session is ready; no placeholder identity or fake success is substituted.
- Separate test installations restore distinct identities and cannot modify another account's profile/settings or register a token under that account by changing an ID. Device registrations and inbox data follow their owner/admin permissions. Current rules allow signed-in reads of account documents; private profile visibility is not an existing guarantee. Changing the FCM token does not change account identity.
- If the restored account is marked removed, show the removed-account state rather than silently reviving it.

### US 01.11.01

As an entrant, I want to see the app policy and guidelines.

- The entrant can open app guidelines and the reservation/refund policy from the policy menu, and access guidelines from the onboarding entry point.
- Readers display complete approved text in a scrollable view, with a clear title and a working Back action that returns to the originating flow without discarding entered profile data.
- The packaged text remains readable without a network connection. The policy states that payments are simulated, cancellation/rejection returns the full simulated payment, and cancellation does not grant another use of the same win.
- Guideline text explains respectful campsite use, owner rules, lottery selection and first-come booking among winners. Opening a reader does not create a booking or substitute for explicit campsite-terms acceptance in the booking flow.

### US 03.11.01

As an admin, I should be able to be a campsite owner and/or entrant with my admin profile.

- An administrator can use granted entrant and owner workspaces through the same account, without a second profile or login. Verify ADMIN+ENTRANT, ADMIN+OWNER, and all-three-role combinations using provisioned accounts.
- Switching workspace changes the available navigation/actions but preserves account ID, personal details and independently saved settings.
- Enabling owner capability uses the additive repository operation and preserves existing roles, including ADMIN; repeated enabling does not duplicate roles.
- Only actually held roles can be selected. Ordinary accounts cannot obtain ADMIN by changing UI state or role selection. Administrative capability is provisioned through an authorized process outside the self-service role picker.
- Representative owner/entrant actions use the same account ID, while switching back retains administrator access. Reopening loads the saved role set; selected workspace is temporary UI state, not a rewrite of granted roles.
- A failed role change gives feedback without showing an unconfirmed capability or navigating into an unauthorized workspace.

### Required feature: Image Upload entrant profile images

Allow entrants to upload profile images.

- The entrant can select a profile image using an Android picker, preview it and upload it to their own profile. Cancelling the picker leaves the current image unchanged.
- Proposed initial support is decodable JPEG/PNG images up to 5 MiB. Unsupported, unreadable or oversized content receives an actionable error before publication; the old image remains available. These limits are proposed UI/platform policy, not existing domain guarantees.
- A successfully published image appears on the profile and after reopening/reloading through the repository. Replacement leaves one current attachment for that account; no-image profiles use the standard placeholder.
- Removing the attachment restores the placeholder and remains removed after reopening. Obsolete Storage bytes are cleaned up through the repository's retryable workflow.
- Upload failure does not falsely report publication. If upload succeeded but publication acknowledgement is uncertain, reload and check the current attachment before deciding what to retry; never blindly delete a potentially published blob.
- Pending obsolete-blob cleanup does not hide a successfully published new image or falsely mark publication as failed. Images from another account cannot be replaced by altering a target ID under the deployed rules.

### ~~Optional WOW 6: Color blind mode~~

Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback) to reduce WOW workload.

~~Color blind mode.~~

- ~~The user can switch between Standard and Color blind mode, inspect the status preview and apply the choice. The confirmed setting survives restarting the app.~~
- ~~The palette is applied consistently to released shared components, including available/booked/selected status indicators, errors and selected controls. Statuses remain distinguishable through labels, icons or shapes as well as color.~~
- ~~Changing palette preserves content, selections and available actions. Returning to Standard restores the standard palette.~~
- ~~A failed setting save is reported without presenting the choice as persistently saved; other settings, including notification and size preferences, remain unchanged.~~
- ~~Verify released role workspaces with representative color-vision simulations and readable status/error indicators; record any screen that still bypasses shared theme components before claiming completion.~~

### ~~Optional WOW 6: Adjustable font, button, and UI component size~~

Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback) to reduce WOW workload.

~~Adjustable font, button, and UI component size.~~

- ~~The user can independently choose font size and control size, see a live preview and apply the settings. Proposed presets are Standard 1.0, Larger 1.25 and Largest 1.5 for each application scale.~~
- ~~Font scaling works alongside system text scaling. Control scaling visibly adjusts buttons and shared component dimensions, rather than changing text alone.~~
- ~~Applied values survive app restart. Resetting both to Standard restores the baseline application size; changing sizes preserves the color mode and notification setting.~~
- ~~In released entrant, owner and admin workspaces, verify all preset combinations at default and 200% system text size on a representative small supported screen. Content may scroll/reflow, but labels and primary actions remain readable/reachable without overlap or clipped essential text, including dialogs and policy readers.~~
- ~~Invalid/nonpositive/nonfinite scales are not saved. A failed save gives feedback and does not report unconfirmed settings as saved.~~

## Shared rules and dependencies

| Topic | Rule or open choice |
| --- | --- |
| Identity proposal | Use a persisted Firebase anonymous-auth session without passwords, subject to integration approval. The same installation restores its account; reinstall/data clearing or another device need not restore it. Changing a push token does not change identity. |
| Contact checks | Contacts are optional, not credentials. Proposed email rule: one @, nonempty local/domain parts, no whitespace. Proposed phone rule: at least one digit; digits, spaces, parentheses, hyphens, and one optional leading plus. Confirm these checks before implementation. |
| Image proposal | Reuse the shared picker and image repository. Proposed formats are JPEG/PNG up to 5 MiB; confirm limits. Handle failed or uncertain uploads without deleting an image that may already have been published. |
| Roles | Use one account with granted capabilities; workspace selection is separate. Owner activation adds OWNER. ADMIN is provisioned outside public setup; enabling OWNER alone does not grant ENTRANT or ADMIN. |
| Settings and collaboration | Save profile/preferences/settings without replacing unrelated values. Use one tag/amenity catalog with Discovery. Shared components and callbacks connect image/profile UI; one ViewModel must not own another. |
| Removal | Reuse coordinated removal and refunds; retain history and show unfinished cleanup honestly. Global cleanup currently needs an admin-capable client; choose a suitable recovery path rather than granting ordinary users ADMIN. Contact privacy beyond current signed-in reads remains an open decision. |
| ~~Optional accessibility~~ | ~~Presets 1.0/1.25/1.5 are proposals. Verify font/control combinations at default and 200% system text size on a 360dp portrait screen. Confirm presets, palette, and image/identity policies; these are team choices, not extra course requirements.~~ Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback). Existing theme/settings fields and tests remain; ordinary system-text scaling is preserved. |

[Designs](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account) · [Requirements and Q&A](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Requirements-and-Clarifications) · [Code boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md)

Review history: [Submission 1](https://github.com/user-attachments/files/33710604/Accounts.and.Profiles.md).
