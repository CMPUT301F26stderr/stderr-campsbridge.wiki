[![UI screens with clickable red outlines](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Campsbridge-UI-Transitions-preview.png)](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Campsbridge-UI-Transitions.pdf)

[Open the storyboard (PDF)](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/Campsbridge-UI-Transitions.pdf). Follow the labeled arrows from each cursor. A line bridge marks a crossing, not a connection. Each screen appears once; destination tags are used only when more than five different screens lead to it. Click a red dotted control or arrow label to jump to its destination. Automatic state changes are marked explicitly.

[Open the interactive storyboard](https://cmput301f26stderr.github.io/stderr-campsbridge/).

Screen numbers match the interactive prototype. On the individual screen pages, red dotted outlines and destination labels show the linked controls. Requirement IDs appear under each image.

Follow the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#design-notes) and [selected scope](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Product-Backlog#selected-wow-features). ~~Match scores and accessibility settings~~ are dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback). Their images, links, and crossed-out descriptions remain as references. WOW 1/3/4/7 target Final; WOW 5 is stretch. The Halfway commitment is unchanged.

| Workspace | Main destinations |
| --- | --- |
| Entrant | Explore · My lotteries · Reservations · Inbox · Profile |
| Owner | Campsites · Lotteries · Reservations · Inbox · Profile |
| Administrator | Browse · Logs · Profile |

## Screen groups

| Functionality | What it shows |
| --- | --- |
| [Onboarding](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#onboarding) | Choose an entrant or owner experience and set up a profile. |
| [Profile & account](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#profile--account) | Edit personal details, switch workspaces, and remove an account. |
| [Settings & policies](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account#settings--policies) | Camping preferences, notifications, ~~accessibility~~ (dropped per TA feedback), and policies. |
| [Explore & campsite details](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews#explore--campsite-details) | Search, filters, maps, campsite information, and lottery entry. |
| [Reviews & replies](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/03-Discovery-and-Reviews#reviews--replies) | Ratings, reactions, and review threads. |
| [Entrant lotteries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking#entrant-lotteries) | Join or leave a waitlist, check results, and accept or decline an opportunity. |
| [Booking](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/04-Lotteries-and-Booking#booking-flow) | Choose a campsite and dates, accept rules, and confirm a stay. |
| [Reservations & payments](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging#reservations--payments) | Reservation history, cancellation, owner rejection, and simulated refunds. |
| [Inbox & conversations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/05-Reservations-and-Messaging#inbox--conversations) | Notifications, announcements, and reservation messages. |
| [Owner campsite workspace](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#owner-campsite-workspace) | Manage listings, view availability, and share a promotional QR code. |
| [Campsite setup](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#campsite-setup) | Enter campsite details, upload a photo, offer nights, and publish. |
| [Lottery setup](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#lottery-setup) | Allocate campsites and nights, set windows and capacity, and publish. |
| [Owner lottery workspace](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/06-Owner-Workflows#owner-lottery-workspace) | Manage participants, draw results, reservations, and announcements. |
| [Administration](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/07-Administration#administration) | Inspect and remove content, switch granted roles, and review logs. |

[Shared UI conventions and component reference](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#design-notes).

## Design notes

- QR scanning, photo picking, and file sharing use Android or library surfaces. Their controls do not introduce another app screen.
- Drawing and result screens show the visible states. Automatic drawing at registration close needs no owner interaction; the manual draw is a fallback.
- The prototype uses sample content and does not establish implementation coverage. Saved data, alerts, maps, and communication need verified application wiring; recommendations remain stretch. Do not implement the crossed-out accessibility rows, match badges, or best-match scoring shown in retained images.

Use Material 3 and one shared visual style across all workspaces. Screen images guide content and flow; they do not define separate styles.

| Area | Shared rule |
| --- | --- |
| Theme | White surfaces, Inter, green #00874A, supporting green #006E3B, text #18231D, and error/destructive reference #A83836. Check readable contrast. |
| Headers | Resting app bar and content share a white surface. No permanent title divider or contrasting header band; row/section dividers are fine. |
| Controls | Reuse actions, fields, navigation, summaries, status labels, dialogs, and progress where useful. Prefer standard Material controls; avoid custom-drawn ordinary controls and overly complex wrappers. |
| Calendars | Use Material date/range/time pickers for ordinary input. Share one availability calendar for viewing, offering nights, lottery allocation, and booking; screenshot grids are illustrative. |
| Layout | Fill the available window, including short source frames. Allow scrolling for small screens, keyboards, and enlarged text. |
| Feedback | Preserve input after failure, prevent repeated submission, and confirm success only after saving succeeds. |
| Text, status, and integrations | Keep status meaningful without color alone and preserve system-text scaling. <s>Color-blind and font/control-size settings screens</s> are dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback); existing theme behavior and tests remain. Maps, photos, QR, and system pickers use suitable integrations. |

## Shared controls

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-15-01" name="screen-15-01"></a>15.01 · Shared controls</th>
<th width="33%" align="left"></th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/b63d41cd-c87f-4839-b8eb-52754efbab64"><img src="https://github.com/user-attachments/assets/b63d41cd-c87f-4839-b8eb-52754efbab64" alt="15.01 Shared controls with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"></td>
<td width="33%" valign="top" align="center"></td>
</tr>
<tr>
<td width="33%" valign="top">Reference for themed actions, fields, tabs, rows, and non-color status indicators.<br /><br />Shared component reference</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>
These are static design references; calendar appearance, header separators, colors, and frame heights are normalized through the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#design-notes).

## Onboarding

Get started → starting intent → name → interests → Explore, or name → start hosting → first campsite / owner workspace; Back preserves choices.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-01-01" name="screen-01-01"></a>01.01 · S01 Welcome</th>
<th width="33%" align="left"><a id="screen-01-02" name="screen-01-02"></a>01.02 · S01a Starting intent</th>
<th width="33%" align="left"><a id="screen-01-03" name="screen-01-03"></a>01.03 · S01b Your name</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/1b9d9509-ab0d-4a13-9728-0f5f9cdb15cf"><img src="https://github.com/user-attachments/assets/1b9d9509-ab0d-4a13-9728-0f5f9cdb15cf" alt="01.01 S01 Welcome with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/069d21ff-db89-44fb-9556-b5f703fd1998"><img src="https://github.com/user-attachments/assets/069d21ff-db89-44fb-9556-b5f703fd1998" alt="01.02 S01a Starting intent with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/24745436-f8c4-49f8-b214-20b92e368c33"><img src="https://github.com/user-attachments/assets/24745436-f8c4-49f8-b214-20b92e368c33" alt="01.03 S01b Your name with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Introduces the app; Get started opens the starting-intent step.<br /><br />US 01.09.01, US 01.11.01</td>
<td width="33%" valign="top">Choose whether to find campsites or start hosting; Next retains the choice and opens name setup.<br /><br />US 01.09.01, Feature 5</td>
<td width="33%" valign="top">Enter a name for the device-based identity; Continue initializes the account and follows the chosen starting experience.<br /><br />US 01.09.01, US 01.07.03</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-01-04" name="screen-01-04"></a>01.04 · S01c Camping interests</th>
<th width="33%" align="left"><a id="screen-01-05" name="screen-01-05"></a>01.05 · S01d Start hosting</th>
<th width="33%" align="left"><a id="screen-01-06" name="screen-01-06"></a>01.06 · S01b Setup failure</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/cf9f4647-f734-43c5-ba2d-834dc2ed825f"><img src="https://github.com/user-attachments/assets/cf9f4647-f734-43c5-ba2d-834dc2ed825f" alt="01.04 S01c Camping interests with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/a2a5ed99-9947-4428-a1d6-85d04a72808e"><img src="https://github.com/user-attachments/assets/a2a5ed99-9947-4428-a1d6-85d04a72808e" alt="01.05 S01d Start hosting with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/b79fb730-a3f3-48d5-9c1b-cdad0145bb8a"><img src="https://github.com/user-attachments/assets/b79fb730-a3f3-48d5-9c1b-cdad0145bb8a" alt="01.06 S01b Setup failure with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Choose optional camping interests; Continue or Skip opens Explore, and preferences remain editable later.<br /><br />WOW 5 (stretch)</td>
<td width="33%" valign="top">Start hosting by adding a first campsite, or choose Set up later to open the campsite workspace.<br /><br />US 02.01.01, Feature 5</td>
<td width="33%" valign="top">Retain the entered name and offer retry without creating another identity.<br /><br />US 01.09.01, US 01.07.03</td>
</tr>
</tbody>
</table>

## Profile & account

Profile → personal details / contact details / settings; role switching opens an available workspace on the same identity, while deletion requires confirmation.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-02-01" name="screen-02-01"></a>02.01 · S02 Profile menu</th>
<th width="33%" align="left"><a id="screen-02-02" name="screen-02-02"></a>02.02 · S02a Personal details</th>
<th width="33%" align="left"><a id="screen-02-03" name="screen-02-03"></a>02.03 · S02b Contact details</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/850f5e0f-e507-432f-80cf-3d193e9387a5"><img src="https://github.com/user-attachments/assets/850f5e0f-e507-432f-80cf-3d193e9387a5" alt="02.01 S02 Profile menu with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/16e1b7bf-2319-45bd-ab4c-005cfb6b88a9"><img src="https://github.com/user-attachments/assets/16e1b7bf-2319-45bd-ab4c-005cfb6b88a9" alt="02.02 S02a Personal details with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e479bc7a-bf43-418f-afd2-a3c329397593"><img src="https://github.com/user-attachments/assets/e479bc7a-bf43-418f-afd2-a3c329397593" alt="02.03 S02b Contact details with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Open personal details, contact details, settings, or the available role-switching and hosting actions.<br /><br />US 01.07.03, US 01.08.01, Feature 5</td>
<td width="33%" valign="top">Edit the name or change/remove the profile photo; Save returns to the profile menu.<br /><br />US 01.07.03, Feature 6</td>
<td width="33%" valign="top">Edit optional email and phone contact details; these fields do not replace device-based identification.<br /><br />US 01.07.03</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-02-04" name="screen-02-04"></a>02.04 · S03f Manage account</th>
<th width="33%" align="left"><a id="screen-02-05" name="screen-02-05"></a>02.05 · Delete profile confirmation</th>
<th width="33%" align="left"><a id="screen-02-06" name="screen-02-06"></a>02.06 · Role switching</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/3a6240df-47d5-48c6-99af-8e9d3eb052ef"><img src="https://github.com/user-attachments/assets/3a6240df-47d5-48c6-99af-8e9d3eb052ef" alt="02.04 S03f Manage account with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/b6295dd4-fc93-4b72-a2ac-110616c15c37"><img src="https://github.com/user-attachments/assets/b6295dd4-fc93-4b72-a2ac-110616c15c37" alt="02.05 Delete profile confirmation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/be85ab71-3e9c-4dd0-a15b-db60f3f2d3e0"><img src="https://github.com/user-attachments/assets/be85ab71-3e9c-4dd0-a15b-db60f3f2d3e0" alt="02.06 Role switching with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Open profile deletion and review its consequences before confirming.<br /><br />US 01.08.01, US 01.09.01</td>
<td width="33%" valign="top">Confirm profile removal after reviewing consequences, or keep the profile.<br /><br />US 01.08.01</td>
<td width="33%" valign="top">Switch to another available workspace on the same account.<br /><br />Feature 5</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-02-07" name="screen-02-07"></a>02.07 · S02 Administrator profile</th>
<th width="33%" align="left"><a id="screen-02-08" name="screen-02-08"></a>02.08 · S02a Save failure</th>
<th width="33%" align="left"><a id="screen-02-09" name="screen-02-09"></a>02.09 · S03f Profile removed</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ec245dba-039c-465d-935f-5eab3e1a20f6"><img src="https://github.com/user-attachments/assets/ec245dba-039c-465d-935f-5eab3e1a20f6" alt="02.07 S02 Administrator profile with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/d0255247-c633-45b2-bd75-586fae82e863"><img src="https://github.com/user-attachments/assets/d0255247-c633-45b2-bd75-586fae82e863" alt="02.08 S02a Save failure with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/8d75c388-3234-4c22-868c-c73f4166f35c"><img src="https://github.com/user-attachments/assets/8d75c388-3234-4c22-868c-c73f4166f35c" alt="02.09 S03f Profile removed with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Open profile tasks and switch among workspaces available to the administrator account.<br /><br />US 03.11.01, Feature 5</td>
<td width="33%" valign="top">Retain edited personal details and offer retry without reporting a successful save.<br /><br />US 01.07.03</td>
<td width="33%" valign="top">Confirm the profile is removed and leave the deleted account without silently recreating it.<br /><br />US 01.08.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-02-10" name="screen-02-10"></a>02.10 · Administrator role switching</th>
<th width="33%" align="left"><a id="screen-02-11" name="screen-02-11"></a>02.11 · S03f Owner profile deletion</th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/85c3a3e7-f8a3-4151-b0ac-79a9ca1c9cb7"><img src="https://github.com/user-attachments/assets/85c3a3e7-f8a3-4151-b0ac-79a9ca1c9cb7" alt="02.10 Administrator role switching with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/b2921a31-6bc1-4828-b70d-ab540575c4a0"><img src="https://github.com/user-attachments/assets/b2921a31-6bc1-4828-b70d-ab540575c4a0" alt="02.11 S03f Owner profile deletion with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"></td>
</tr>
<tr>
<td width="33%" valign="top">Select from roles already granted to the administrator account.<br /><br />US 03.11.01, Feature 5</td>
<td width="33%" valign="top">Confirm owner profile removal with listing, lottery, reservation, and simulated-refund consequences.<br /><br />US 01.08.01</td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>

## Settings & policies

Settings → preferences / notifications / ~~accessibility~~ / account / policies. ~~Accessibility opens color or sizing controls.~~ Dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback). A policy opens its reader; the retained settings illustration does not require an accessibility row.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-03-01" name="screen-03-01"></a>03.01 · S03 Settings menu</th>
<th width="33%" align="left"><a id="screen-03-02" name="screen-03-02"></a>03.02 · S03a Camping preferences</th>
<th width="33%" align="left"><a id="screen-03-03" name="screen-03-03"></a>03.03 · S03b Notifications</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/050316a9-4946-486d-94b1-1acfe04d11bc"><img src="https://github.com/user-attachments/assets/050316a9-4946-486d-94b1-1acfe04d11bc" alt="03.01 S03 Settings menu with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ec47b022-08d7-422f-9acc-545b2c5d19b5"><img src="https://github.com/user-attachments/assets/ec47b022-08d7-422f-9acc-545b2c5d19b5" alt="03.02 S03a Camping preferences with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/f56ea477-9563-475c-bc06-ffe6291c487b"><img src="https://github.com/user-attachments/assets/f56ea477-9563-475c-bc06-ffe6291c487b" alt="03.03 S03b Notifications with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Open focused preference, notification, <s>accessibility</s>, account, or policy settings. Accessibility is dropped per <a href="https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback">TA feedback</a>.<br /><br />US 01.10.01, US 01.11.01, WOW 5 (stretch), <s>WOW 6</s></td>
<td width="33%" valign="top">Choose camping tags and amenities used for recommendations; Save returns to the caller.<br /><br />WOW 5 (stretch)</td>
<td width="33%" valign="top">Control notification alerts and inspect Android permission status; inbox history remains available with alerts off.<br /><br />US 01.10.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-03-04" name="screen-03-04"></a><s>03.04 · S03c Accessibility menu</s></th>
<th width="33%" align="left"><a id="screen-03-05" name="screen-03-05"></a><s>03.05 · S03d Color-blind mode</s></th>
<th width="33%" align="left"><a id="screen-03-06" name="screen-03-06"></a><s>03.06 · S03e Text and control sizes</s></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/8aa23eee-0782-4b30-8b44-43177da385e5"><img src="https://github.com/user-attachments/assets/8aa23eee-0782-4b30-8b44-43177da385e5" alt="03.04 S03c Accessibility menu with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/626f8573-9c00-4f3a-b4be-b025b9512f66"><img src="https://github.com/user-attachments/assets/626f8573-9c00-4f3a-b4be-b025b9512f66" alt="03.05 S03d Color-blind mode with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/6f1d4076-4108-4710-b9b9-a2e8f81ac451"><img src="https://github.com/user-attachments/assets/6f1d4076-4108-4710-b9b9-a2e8f81ac451" alt="03.06 S03e Text and control sizes with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top"><s>Open color-blind mode or text/control sizing, with the current settings summarized.<br /><br />WOW 6</s><br />Dropped per <a href="https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback">TA feedback</a>.</td>
<td width="33%" valign="top"><s>Apply color-blind settings with a status preview; labels and icons continue to convey state.<br /><br />WOW 6</s><br />Dropped per <a href="https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback">TA feedback</a>.</td>
<td width="33%" valign="top"><s>Adjust text and control sizes using a preview; the application must respect scaling without clipping actions.<br /><br />WOW 6</s><br />Dropped per <a href="https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback">TA feedback</a>.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-03-07" name="screen-03-07"></a>03.07 · S04 Policies menu</th>
<th width="33%" align="left"><a id="screen-03-08" name="screen-03-08"></a>03.08 · S04a Read policy</th>
<th width="33%" align="left"><a id="screen-03-09" name="screen-03-09"></a>03.09 · S04a Refund policy</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ff8e5f6e-b225-4035-8761-4f41390a5301"><img src="https://github.com/user-attachments/assets/ff8e5f6e-b225-4035-8761-4f41390a5301" alt="03.07 S04 Policies menu with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/f7eddc89-bfeb-405d-88e8-7dba51f07287"><img src="https://github.com/user-attachments/assets/f7eddc89-bfeb-405d-88e8-7dba51f07287" alt="03.08 S04a Read policy with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/08b7b7d1-e309-4c67-97b8-4c3c33b930c0"><img src="https://github.com/user-attachments/assets/08b7b7d1-e309-4c67-97b8-4c3c33b930c0" alt="03.09 S04a Refund policy with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Choose the app guidelines or reservation/refund policy to read.<br /><br />US 01.11.01</td>
<td width="33%" valign="top">Read one policy and return to the actual caller using Back.<br /><br />US 01.11.01</td>
<td width="33%" valign="top">Read the refund policy in the shared policy reader.<br /><br />US 01.11.01</td>
</tr>
</tbody>
</table>
Nearby discovery, review threads, and reactions are selected Final features. The carousel is stretch. <s>Match scores and best-match ordering</s> are dropped per [TA feedback](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback); retain the normal search/results screen and filters.

These are static design references; calendar appearance, header separators, colors, and frame heights are normalized through the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#design-notes).

## Explore & campsite details

Explore or a scanned campsite QR → campsite overview → focused details or a lottery; Back returns to the caller with its search/filter context.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-04-01" name="screen-04-01"></a>04.01 · E01 Explore</th>
<th width="33%" align="left"><a id="screen-04-02" name="screen-04-02"></a>04.02 · E01a Search filters</th>
<th width="33%" align="left"><a id="screen-04-03" name="screen-04-03"></a>04.03 · E02 Campsite overview</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/36be47e7-5033-44d9-a10e-a26469dc5889"><img src="https://github.com/user-attachments/assets/36be47e7-5033-44d9-a10e-a26469dc5889" alt="04.01 E01 Explore with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/2b4e4583-8d88-4964-a1f9-80b5085f5fee"><img src="https://github.com/user-attachments/assets/2b4e4583-8d88-4964-a1f9-80b5085f5fee" alt="04.02 E01a Search filters with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/037c5895-960d-40b2-9202-fa1ddb5dbf7d"><img src="https://github.com/user-attachments/assets/037c5895-960d-40b2-9202-fa1ddb5dbf7d" alt="04.03 E02 Campsite overview with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Browse featured campsites and results, search/filter, switch List/Map, or scan a promotional QR code; a campsite opens its overview.<br /><br />US 01.01.01, US 01.01.04, US 01.12.01, WOW 5 (stretch)</td>
<td width="33%" valign="top">Set location, dates, guests, and optional preferences; Apply or Reset returns to Explore.<br /><br />US 01.01.02</td>
<td width="33%" valign="top">Inspect the campsite summary and open About, Map, Availability, Rules, Reviews, or its relevant lottery.<br /><br />US 01.01.05, US 01.01.06</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-04-04" name="screen-04-04"></a>04.04 · E02a About campsite</th>
<th width="33%" align="left"><a id="screen-04-05" name="screen-04-05"></a>04.05 · E02b Campsite map</th>
<th width="33%" align="left"><a id="screen-04-06" name="screen-04-06"></a>04.06 · E02c Campsite availability</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/50f8eb8b-b66d-44c6-bb3e-f611d5fcf6c9"><img src="https://github.com/user-attachments/assets/50f8eb8b-b66d-44c6-bb3e-f611d5fcf6c9" alt="04.04 E02a About campsite with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ca070340-2d0d-4fe0-b48e-1911f061314e"><img src="https://github.com/user-attachments/assets/ca070340-2d0d-4fe0-b48e-1911f061314e" alt="04.05 E02b Campsite map with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/c82771e5-fc4e-4ac0-8207-6b0037475dfe"><img src="https://github.com/user-attachments/assets/c82771e5-fc4e-4ac0-8207-6b0037475dfe" alt="04.06 E02c Campsite availability with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Read the campsite description, owner, amenities, and tags; Back returns to the overview.<br /><br />US 01.01.05</td>
<td width="33%" valign="top">View the campsite pin and location on a focused map.<br /><br />US 01.01.05, Feature 7</td>
<td width="33%" valign="top">Inspect general offered and booked nights; this read-only calendar does not grant booking eligibility.<br /><br />US 01.01.05, Feature 2</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-04-07" name="screen-04-07"></a>04.07 · E02d Campsite rules</th>
<th width="33%" align="left"><a id="screen-04-08" name="screen-04-08"></a>04.08 · E02 Administrator campsite inspection</th>
<th width="33%" align="left"><a id="screen-04-09" name="screen-04-09"></a>04.09 · E01 Filtered matches</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/d18b8b12-3503-4017-938a-417f0bd3c095"><img src="https://github.com/user-attachments/assets/d18b8b12-3503-4017-938a-417f0bd3c095" alt="04.07 E02d Campsite rules with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/edb0df8d-abf5-404a-9873-94764c94f0ce"><img src="https://github.com/user-attachments/assets/edb0df8d-abf5-404a-9873-94764c94f0ce" alt="04.08 E02 Administrator campsite inspection with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/de3c1fd6-3f9b-492d-9baa-f4e7506166fa"><img src="https://github.com/user-attachments/assets/de3c1fd6-3f9b-492d-9baa-f4e7506166fa" alt="04.09 E01 Filtered matches with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Read the current campsite rules and refund policy.<br /><br />US 01.01.05</td>
<td width="33%" valign="top">Inspect a campsite with moderation actions in place of entrant booking actions.<br /><br />US 03.01.01, US 03.04.01</td>
<td width="33%" valign="top">Review filtered campsite results and <s>match scores</s>; select a result to open its overview. <s>Match badges and best-match sorting</s> are dropped per <a href="https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Part-2-Feedback">TA feedback</a>.<br /><br />US 01.01.01, US 01.01.03, US 01.01.04, US 01.12.01, <s>WOW 2</s></td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-04-10" name="screen-04-10"></a>04.10 · E01 Explore map</th>
<th width="33%" align="left"><a id="screen-04-11" name="screen-04-11"></a>04.11 · E02 No active lottery</th>
<th width="33%" align="left"><a id="screen-04-12" name="screen-04-12"></a>04.12 · E01 No search results</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/a39c6ebb-60cd-4bda-9ae8-2a27945db3d0"><img src="https://github.com/user-attachments/assets/a39c6ebb-60cd-4bda-9ae8-2a27945db3d0" alt="04.10 E01 Explore map with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/8c182c44-89ae-4b58-b841-965a6b0abdcf"><img src="https://github.com/user-attachments/assets/8c182c44-89ae-4b58-b841-965a6b0abdcf" alt="04.11 E02 No active lottery with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/49209ad3-9fd6-46ae-98ba-1facf6549ac6"><img src="https://github.com/user-attachments/assets/49209ad3-9fd6-46ae-98ba-1facf6549ac6" alt="04.12 E01 No search results with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Discover nearby campsites on a map with radius/filter controls and campsite previews.<br /><br />US 01.01.01, US 01.01.04, US 01.12.01, Feature 7, WOW 3</td>
<td width="33%" valign="top">Retain campsite information while explaining that no current lottery can be joined.<br /><br />US 01.01.05, US 01.01.06</td>
<td width="33%" valign="top">Explain that no campsites match and offer filter recovery within Explore.<br /><br />US 01.01.01, US 01.01.02, US 01.01.03</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-04-13" name="screen-04-13"></a>04.13 · E02 Removed campsite</th>
<th width="33%" align="left"><a id="screen-04-14" name="screen-04-14"></a>04.14 · E01 Loading</th>
<th width="33%" align="left"><a id="screen-04-15" name="screen-04-15"></a>04.15 · E02 Missing photo</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/682b4b10-1979-428f-85c3-3966f5d8afd1"><img src="https://github.com/user-attachments/assets/682b4b10-1979-428f-85c3-3966f5d8afd1" alt="04.13 E02 Removed campsite with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/aad8ea02-f251-48d9-ba5b-ba0eaf0a08b3"><img src="https://github.com/user-attachments/assets/aad8ea02-f251-48d9-ba5b-ba0eaf0a08b3" alt="04.14 E01 Loading with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/6e391551-2550-4f11-9e01-d615fb3f1caf"><img src="https://github.com/user-attachments/assets/6e391551-2550-4f11-9e01-d615fb3f1caf" alt="04.15 E02 Missing photo with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Explain that the referenced listing is unavailable and offer a route back to discovery.<br /><br />US 01.01.05, US 03.01.01</td>
<td width="33%" valign="top">Keep Explore search/filter/view controls and navigation visible while results load.<br /><br />US 01.01.01, US 01.01.03</td>
<td width="33%" valign="top">Use the shared missing-image placeholder while keeping campsite information usable.<br /><br />US 01.01.05, US 01.01.06</td>
</tr>
</tbody>
</table>

## Reviews & replies

Campsite → reviews → review thread; the review editor returns to reviews, and reply/reaction actions update the existing thread.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-05-01" name="screen-05-01"></a>05.01 · E03 Ratings and reviews</th>
<th width="33%" align="left"><a id="screen-05-02" name="screen-05-02"></a>05.02 · E04 Review thread</th>
<th width="33%" align="left"><a id="screen-05-03" name="screen-05-03"></a>05.03 · Review editor</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/91a7a8b8-60fc-4bd2-89cf-fa3f9edacc3d"><img src="https://github.com/user-attachments/assets/91a7a8b8-60fc-4bd2-89cf-fa3f9edacc3d" alt="05.01 E03 Ratings and reviews with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e5cada58-6fff-4a61-b1a9-8eda635c3158"><img src="https://github.com/user-attachments/assets/e5cada58-6fff-4a61-b1a9-8eda635c3158" alt="05.02 E04 Review thread with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/699eb18b-2888-4eb6-8f03-3d1ceb532133"><img src="https://github.com/user-attachments/assets/699eb18b-2888-4eb6-8f03-3d1ceb532133" alt="05.03 Review editor with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Read ratings and reviews, react, open a thread, or create/edit the account’s review.<br /><br />US 01.13.01, WOW 4</td>
<td width="33%" valign="top">Read and reply within a review thread, including reply-to context and reactions.<br /><br />WOW 4</td>
<td width="33%" valign="top">Create or update the account’s rating and review, returning to reviews after saving.<br /><br />US 01.13.01</td>
</tr>
</tbody>
</table>
These are static design references; calendar appearance, header separators, colors, and frame heights are normalized through the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#design-notes).

## Entrant lotteries

Campsite or My lotteries → lottery overview → join/leave; a selected entrant may choose dates when booking opens or decline; a booked entry opens its reservation.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-06-01" name="screen-06-01"></a>06.01 · E02e Available lotteries</th>
<th width="33%" align="left"><a id="screen-06-02" name="screen-06-02"></a>06.02 · E05 Lottery overview</th>
<th width="33%" align="left"><a id="screen-06-03" name="screen-06-03"></a>06.03 · E05a Lottery schedule and details</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ac17f9e0-17ff-4779-9813-c36be77fb94c"><img src="https://github.com/user-attachments/assets/ac17f9e0-17ff-4779-9813-c36be77fb94c" alt="06.01 E02e Available lotteries with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/c97e9f3d-5b5b-497c-ae3a-64c3b981ccf8"><img src="https://github.com/user-attachments/assets/c97e9f3d-5b5b-497c-ae3a-64c3b981ccf8" alt="06.02 E05 Lottery overview with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/6778e436-70ca-4290-97e0-f7b796a8e8c8"><img src="https://github.com/user-attachments/assets/6778e436-70ca-4290-97e0-f7b796a8e8c8" alt="06.03 E05a Lottery schedule and details with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Choose among relevant lotteries using stay dates, deadlines, and entry status; selection opens the lottery overview.<br /><br />US 01.01.06</td>
<td width="33%" valign="top">Review the lottery deadline and included campsite context; Join lottery updates this screen after success.<br /><br />US 01.02.01</td>
<td width="33%" valign="top">Read registration and booking windows, maximum winners, and any waitlist capacity.<br /><br />US 01.04.01, US 01.04.02</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-06-04" name="screen-06-04"></a>06.04 · E05b Included campsites</th>
<th width="33%" align="left"><a id="screen-06-05" name="screen-06-05"></a>06.05 · E06 My lotteries</th>
<th width="33%" align="left"><a id="screen-06-06" name="screen-06-06"></a>06.06 · E05 Joined</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/24212cf1-5886-485c-b58b-eef9f6c53e54"><img src="https://github.com/user-attachments/assets/24212cf1-5886-485c-b58b-eef9f6c53e54" alt="06.04 E05b Included campsites with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/1df021fb-c5d2-49e1-a665-893eeed62737"><img src="https://github.com/user-attachments/assets/1df021fb-c5d2-49e1-a665-893eeed62737" alt="06.05 E06 My lotteries with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/735492cc-e177-4600-b59a-e6cf52258cbe"><img src="https://github.com/user-attachments/assets/735492cc-e177-4600-b59a-e6cf52258cbe" alt="06.06 E05 Joined with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Inspect the campsites and stay nights included in the lottery; joining enters the lottery as a whole.<br /><br />US 01.04.02</td>
<td width="33%" valign="top">Browse waiting entries and open a lottery to inspect its current status.<br /><br />US 01.02.01</td>
<td width="33%" valign="top">Shows successful waitlist membership; inspect supporting details or leave through confirmation.<br /><br />US 01.02.01, US 01.02.02</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-06-07" name="screen-06-07"></a>06.07 · E05 Winning opportunity</th>
<th width="33%" align="left"><a id="screen-06-08" name="screen-06-08"></a>06.08 · E06 Lottery history</th>
<th width="33%" align="left"><a id="screen-06-09" name="screen-06-09"></a>06.09 · E05 Upcoming registration</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/9aa1ff36-0a96-473e-83a0-c45f084548cc"><img src="https://github.com/user-attachments/assets/9aa1ff36-0a96-473e-83a0-c45f084548cc" alt="06.07 E05 Winning opportunity with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/290b6595-e9b7-42db-b463-fc1d5e347cc2"><img src="https://github.com/user-attachments/assets/290b6595-e9b7-42db-b463-fc1d5e347cc2" alt="06.08 E06 Lottery history with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/429f8472-7d5e-4d35-af3c-d8155d836d97"><img src="https://github.com/user-attachments/assets/429f8472-7d5e-4d35-af3c-d8155d836d97" alt="06.09 E05 Upcoming registration with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Choose dates when booking is open, or decline the unused opportunity.<br /><br />US 01.04.01, US 01.04.02, US 01.04.03</td>
<td width="33%" valign="top">Review previous lottery outcomes and open the corresponding entry.<br /><br />US 01.04.03</td>
<td width="33%" valign="top">Read when registration opens; joining remains unavailable until that time.<br /><br />US 01.02.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-06-10" name="screen-06-10"></a>06.10 · E05 Not selected</th>
<th width="33%" align="left"><a id="screen-06-11" name="screen-06-11"></a>06.11 · E05 Drawing</th>
<th width="33%" align="left"><a id="screen-06-12" name="screen-06-12"></a>06.12 · E05 Full waitlist</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/9d1d69e5-b618-4678-982d-7133da6d8e01"><img src="https://github.com/user-attachments/assets/9d1d69e5-b618-4678-982d-7133da6d8e01" alt="06.10 E05 Not selected with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/0ca21208-c16b-4a35-b85f-f5ab403050be"><img src="https://github.com/user-attachments/assets/0ca21208-c16b-4a35-b85f-f5ab403050be" alt="06.11 E05 Drawing with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/b3ea98e4-e347-4e0b-b7d7-bb1f6bc7d9cb"><img src="https://github.com/user-attachments/assets/b3ea98e4-e347-4e0b-b7d7-bb1f6bc7d9cb" alt="06.12 E05 Full waitlist with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Read the completed draw outcome without exposing winner-only booking actions.<br /><br />US 01.03.02</td>
<td width="33%" valign="top">Show that the draw is still in progress; keep outcomes pending until completion.<br /><br />Feature 1</td>
<td width="33%" valign="top">Explain that the registration capacity has been reached and joining is unavailable.<br /><br />US 01.02.01, US 02.04.07</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-06-13" name="screen-06-13"></a>06.13 · E05 Selected before booking opens</th>
<th width="33%" align="left"><a id="screen-06-14" name="screen-06-14"></a>06.14 · E05 Expired opportunity</th>
<th width="33%" align="left"><a id="screen-06-15" name="screen-06-15"></a>06.15 · E05 Declined opportunity</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/445131ab-6e31-4339-8a28-e2e34bb15e9f"><img src="https://github.com/user-attachments/assets/445131ab-6e31-4339-8a28-e2e34bb15e9f" alt="06.13 E05 Selected before booking opens with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/14918327-a8d8-41e6-8d2d-15baf55003ec"><img src="https://github.com/user-attachments/assets/14918327-a8d8-41e6-8d2d-15baf55003ec" alt="06.14 E05 Expired opportunity with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/7ee4f27d-5bce-4d67-8e97-07389e4bf0a0"><img src="https://github.com/user-attachments/assets/7ee4f27d-5bce-4d67-8e97-07389e4bf0a0" alt="06.15 E05 Declined opportunity with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Show the winning outcome and booking-opening time before date selection is available.<br /><br />US 01.04.01</td>
<td width="33%" valign="top">Explain that the booking deadline passed and the unused opportunity can no longer reserve.<br /><br />US 01.04.01</td>
<td width="33%" valign="top">Show that the entrant gave up this opportunity; booking remains unavailable.<br /><br />US 01.04.03</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-06-16" name="screen-06-16"></a>06.16 · E05 Leave waitlist confirmation</th>
<th width="33%" align="left"><a id="screen-06-17" name="screen-06-17"></a>06.17 · E05c Decline opportunity confirmation</th>
<th width="33%" align="left"><a id="screen-06-18" name="screen-06-18"></a>06.18 · E05 Registration closed during join</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/bb9eea88-23c6-442c-8d0d-f9ca1f919e56"><img src="https://github.com/user-attachments/assets/bb9eea88-23c6-442c-8d0d-f9ca1f919e56" alt="06.16 E05 Leave waitlist confirmation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/16a93b5e-84e3-496c-93f4-7adcce613061"><img src="https://github.com/user-attachments/assets/16a93b5e-84e3-496c-93f4-7adcce613061" alt="06.17 E05c Decline opportunity confirmation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e7924534-38f2-4b24-ade6-94e3ae1031be"><img src="https://github.com/user-attachments/assets/e7924534-38f2-4b24-ade6-94e3ae1031be" alt="06.18 E05 Registration closed during join with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Confirm withdrawal or keep the existing membership; leaving does not silently rejoin.<br /><br />US 01.02.02</td>
<td width="33%" valign="top">Confirm giving up the unused winning opportunity, or return without declining.<br /><br />US 01.04.03</td>
<td width="33%" valign="top">Explain that registration closed before joining completed; do not show successful membership.<br /><br />US 01.02.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-06-19" name="screen-06-19"></a>06.19 · E05 Booked entry</th>
<th width="33%" align="left"><a id="screen-06-20" name="screen-06-20"></a>06.20 · E05 Cancelled lottery</th>
<th width="33%" align="left"><a id="screen-06-21" name="screen-06-21"></a>06.21 · E05 Withdrawn during registration</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/0fec3f4e-7265-4d8e-bb1a-baf56e465fb2"><img src="https://github.com/user-attachments/assets/0fec3f4e-7265-4d8e-bb1a-baf56e465fb2" alt="06.19 E05 Booked entry with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/b5bf8519-6345-4f18-9d7c-fc6f10be5eb9"><img src="https://github.com/user-attachments/assets/b5bf8519-6345-4f18-9d7c-fc6f10be5eb9" alt="06.20 E05 Cancelled lottery with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/345e9fb9-e1f9-43bf-b269-107e33443259"><img src="https://github.com/user-attachments/assets/345e9fb9-e1f9-43bf-b269-107e33443259" alt="06.21 E05 Withdrawn during registration with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Open the reservation created from this winning opportunity rather than making another booking.<br /><br />US 01.05.01</td>
<td width="33%" valign="top">Read the cancellation state and any affected reservation context; joining/booking is unavailable.<br /><br />US 01.02.01</td>
<td width="33%" valign="top">Show the withdrawn entry and the option to rejoin only while registration is eligible.<br /><br />US 01.02.01, US 01.02.02</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-06-22" name="screen-06-22"></a>06.22 · E06 Action needed</th>
<th width="33%" align="left"></th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/99aab994-616e-42d1-bed4-546a5b455f48"><img src="https://github.com/user-attachments/assets/99aab994-616e-42d1-bed4-546a5b455f48" alt="06.22 E06 Action needed with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"></td>
<td width="33%" valign="top" align="center"></td>
</tr>
<tr>
<td width="33%" valign="top">Find entries requiring a booking decision and open the relevant winning opportunity.<br /><br />US 01.04.01</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>

## Booking flow

Winning opportunity → campsite choice when needed → dates → guests → rules → review → confirmed reservation; conflicts return to dates and changed quotes require reconfirmation.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-07-01" name="screen-07-01"></a>07.01 · E07a Choose campsite</th>
<th width="33%" align="left"><a id="screen-07-02" name="screen-07-02"></a>07.02 · E07b Choose dates</th>
<th width="33%" align="left"><a id="screen-07-03" name="screen-07-03"></a>07.03 · E07c Guests</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/53243a56-8734-4537-9f48-5d485a256e39"><img src="https://github.com/user-attachments/assets/53243a56-8734-4537-9f48-5d485a256e39" alt="07.01 E07a Choose campsite with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/1e5bdf24-105d-4915-a6fa-f43a9d095035"><img src="https://github.com/user-attachments/assets/1e5bdf24-105d-4915-a6fa-f43a9d095035" alt="07.02 E07b Choose dates with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/29d39c8c-9731-47ff-9e61-acdf7d6d8578"><img src="https://github.com/user-attachments/assets/29d39c8c-9731-47ff-9e61-acdf7d6d8578" alt="07.03 E07c Guests with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Choose one campsite offered by the winning opportunity; selection opens date choice.<br /><br />US 01.04.02</td>
<td width="33%" valign="top">Select eligible consecutive nights and review the stay estimate; Next opens guest count.<br /><br />US 01.04.01, US 01.04.02, Feature 2</td>
<td width="33%" valign="top">Choose a guest count within campsite capacity; Next opens the rules and agreement.<br /><br />US 01.04.02</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-07-04" name="screen-07-04"></a>07.04 · E08a Rules and agreement</th>
<th width="33%" align="left"><a id="screen-07-05" name="screen-07-05"></a>07.05 · E08 Review and confirm</th>
<th width="33%" align="left"><a id="screen-07-06" name="screen-07-06"></a>07.06 · E07b No suitable dates</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/9bb6bf87-e008-4c64-98e7-dffb5688eb48"><img src="https://github.com/user-attachments/assets/9bb6bf87-e008-4c64-98e7-dffb5688eb48" alt="07.04 E08a Rules and agreement with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/41b96682-7f6d-43a3-a06a-c9e912301de0"><img src="https://github.com/user-attachments/assets/41b96682-7f6d-43a3-a06a-c9e912301de0" alt="07.05 E08 Review and confirm with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/5a772c22-aee9-4571-ada6-8845121b4ec8"><img src="https://github.com/user-attachments/assets/5a772c22-aee9-4571-ada6-8845121b4ec8" alt="07.06 E07b No suitable dates with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Read and explicitly accept the applicable campsite rules and refund policy before confirmation.<br /><br />US 02.11.01</td>
<td width="33%" valign="top">Review the campsite, dates, guests, accepted terms, and simulated total; successful confirmation opens the reservation.<br /><br />US 01.04.02, US 01.05.01, US 02.11.01</td>
<td width="33%" valign="top">Explain that no suitable eligible stay remains; change the campsite/dates or decline.<br /><br />US 01.04.01, US 01.04.02, US 01.04.03</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-07-07" name="screen-07-07"></a>07.07 · E08 Changed quote</th>
<th width="33%" align="left"><a id="screen-07-08" name="screen-07-08"></a>07.08 · E08 Confirming</th>
<th width="33%" align="left"><a id="screen-07-09" name="screen-07-09"></a>07.09 · E08 Dates taken</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/8d711291-8f98-4584-aa92-5235806309aa"><img src="https://github.com/user-attachments/assets/8d711291-8f98-4584-aa92-5235806309aa" alt="07.07 E08 Changed quote with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/4ff22eeb-66ba-4b5b-9a32-57c46cd94a2b"><img src="https://github.com/user-attachments/assets/4ff22eeb-66ba-4b5b-9a32-57c46cd94a2b" alt="07.08 E08 Confirming with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/50b0a7f6-33a6-49c7-8c2e-6cfc3969dbb5"><img src="https://github.com/user-attachments/assets/50b0a7f6-33a6-49c7-8c2e-6cfc3969dbb5" alt="07.09 E08 Dates taken with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Preserve booking input and require explicit confirmation of the updated total.<br /><br />US 01.05.01</td>
<td width="33%" valign="top">Keep the booking summary visible while confirmation runs and prevent repeated submission.<br /><br />US 01.05.01</td>
<td width="33%" valign="top">Preserve booking facts, explain the date conflict, and return to date selection without charging.<br /><br />US 01.04.01, Feature 2</td>
</tr>
</tbody>
</table>
Reservation maps (WOW 1) and two-way reservation messaging (WOW 7) are selected for Final. Owner sending and entrant reading remain course-required behavior; entrant replies are the selected WOW extension. The Halfway scope is unchanged.

These are static design references; calendar appearance, header separators, colors, and frame heights are normalized through the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#design-notes).

## Reservations & payments

Reservation list or map → reservation detail → payment / accepted terms / conversation; cancellation or rejection returns to updated reservation state.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-08-01" name="screen-08-01"></a>08.01 · E09 My reservations</th>
<th width="33%" align="left"><a id="screen-08-02" name="screen-08-02"></a>08.02 · E10 Reservation overview</th>
<th width="33%" align="left"><a id="screen-08-03" name="screen-08-03"></a>08.03 · E10a Payment and refund</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/6a2a89f9-953e-4b50-92eb-73ade2bf4fbd"><img src="https://github.com/user-attachments/assets/6a2a89f9-953e-4b50-92eb-73ade2bf4fbd" alt="08.01 E09 My reservations with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/8b4dde8c-1400-464c-adff-2339bc895731"><img src="https://github.com/user-attachments/assets/8b4dde8c-1400-464c-adff-2339bc895731" alt="08.02 E10 Reservation overview with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/c039551c-f500-40c3-a1aa-e3a3c3ef4764"><img src="https://github.com/user-attachments/assets/c039551c-f500-40c3-a1aa-e3a3c3ef4764" alt="08.03 E10a Payment and refund with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Browse active reservations and switch List/Map; selecting a stay opens reservation details.<br /><br />US 01.06.01</td>
<td width="33%" valign="top">Owner-facing reservation details identify the entrant and provide messaging, rejection, payment, and accepted-policy actions.<br /><br />US 02.08.01, US 02.12.01</td>
<td width="33%" valign="top">Inspect the simulated payment and export reservation confirmation as CSV.<br /><br />US 01.05.02</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-08-04" name="screen-08-04"></a>08.04 · E10b Accepted rules and policy</th>
<th width="33%" align="left"><a id="screen-08-05" name="screen-08-05"></a>08.05 · O09 Owner reservations</th>
<th width="33%" align="left"><a id="screen-08-06" name="screen-08-06"></a>08.06 · E10a Refunded payment</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/777813d3-63a0-4001-ba5c-4393501364f4"><img src="https://github.com/user-attachments/assets/777813d3-63a0-4001-ba5c-4393501364f4" alt="08.04 E10b Accepted rules and policy with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/f273bf4f-943e-4f3c-ab7a-39588bf0813f"><img src="https://github.com/user-attachments/assets/f273bf4f-943e-4f3c-ab7a-39588bf0813f" alt="08.05 O09 Owner reservations with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ed70ebb4-e5b4-46ec-85b0-77aa8a464a05"><img src="https://github.com/user-attachments/assets/ed70ebb4-e5b4-46ec-85b0-77aa8a464a05" alt="08.06 E10a Refunded payment with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Read the terms accepted for this reservation, preserved independently of later listing edits.<br /><br />US 02.11.01</td>
<td width="33%" valign="top">Browse active owner reservations with campsite filtering and List/Map selection; open a stay for owner actions.<br /><br />US 02.07.01</td>
<td width="33%" valign="top">Shows the simulated refund, its initiator/reason, and cancellation export.<br /><br />US 01.07.02, US 02.08.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-08-07" name="screen-08-07"></a>08.07 · E10 Cancelled reservation</th>
<th width="33%" align="left"><a id="screen-08-08" name="screen-08-08"></a>08.08 · E09 Reservation map</th>
<th width="33%" align="left"><a id="screen-08-09" name="screen-08-09"></a>08.09 · E09 Past reservations</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/1c66782e-46a7-4f30-b04b-52e4458c4150"><img src="https://github.com/user-attachments/assets/1c66782e-46a7-4f30-b04b-52e4458c4150" alt="08.07 E10 Cancelled reservation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/cb304991-8f51-4030-aeac-b1d070c0aad2"><img src="https://github.com/user-attachments/assets/cb304991-8f51-4030-aeac-b1d070c0aad2" alt="08.08 E09 Reservation map with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/4ccde9c6-beb4-42ac-b6e5-d0a942e127d5"><img src="https://github.com/user-attachments/assets/4ccde9c6-beb4-42ac-b6e5-d0a942e127d5" alt="08.09 E09 Past reservations with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Read the cancelled stay and its refund details without offering a second cancellation.<br /><br />US 01.07.01, US 01.07.02</td>
<td width="33%" valign="top">View reservation locations and select a stay to open its details.<br /><br />US 01.06.01, US 01.06.02, WOW 1</td>
<td width="33%" valign="top">Browse completed stays and open historical reservation details.<br /><br />US 01.06.02</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-08-10" name="screen-08-10"></a>08.10 · Reservations Load failure</th>
<th width="33%" align="left"><a id="screen-08-11" name="screen-08-11"></a>08.11 · E10c Cancel reservation confirmation</th>
<th width="33%" align="left"><a id="screen-08-12" name="screen-08-12"></a>08.12 · E10d Reject reservation confirmation</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/5d01a839-9588-478e-b2da-b4a071073ffe"><img src="https://github.com/user-attachments/assets/5d01a839-9588-478e-b2da-b4a071073ffe" alt="08.10 Reservations Load failure with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/12d1a56d-636b-4b18-9dea-58e4f5529c0a"><img src="https://github.com/user-attachments/assets/12d1a56d-636b-4b18-9dea-58e4f5529c0a" alt="08.11 E10c Cancel reservation confirmation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/00071c5d-34bc-4783-9f38-ba2403756d76"><img src="https://github.com/user-attachments/assets/00071c5d-34bc-4783-9f38-ba2403756d76" alt="08.12 E10d Reject reservation confirmation with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Keep the reservation host and selected navigation while offering Retry.<br /><br />US 01.06.01</td>
<td width="33%" valign="top">Confirm cancellation with the full simulated refund; the winning opportunity remains used.<br /><br />US 01.07.01</td>
<td width="33%" valign="top">Owner confirms rejection, optionally supplies a reason, and triggers a full simulated refund.<br /><br />US 02.08.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-08-13" name="screen-08-13"></a>08.13 · E09 Cancelled reservations</th>
<th width="33%" align="left"><a id="screen-08-14" name="screen-08-14"></a>08.14 · O09 Past reservations</th>
<th width="33%" align="left"><a id="screen-08-15" name="screen-08-15"></a>08.15 · O09 Cancelled reservations</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/25ac2bfe-104e-4a01-8e29-f1c7d3dd4677"><img src="https://github.com/user-attachments/assets/25ac2bfe-104e-4a01-8e29-f1c7d3dd4677" alt="08.13 E09 Cancelled reservations with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/57ab2a31-b15e-490e-b106-b414537fb024"><img src="https://github.com/user-attachments/assets/57ab2a31-b15e-490e-b106-b414537fb024" alt="08.14 O09 Past reservations with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ca409386-ce3c-4465-bce0-4dc9eedee2f2"><img src="https://github.com/user-attachments/assets/ca409386-ce3c-4465-bce0-4dc9eedee2f2" alt="08.15 O09 Cancelled reservations with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Browse cancelled stays and open their preserved cancellation and refund history.<br /><br />US 01.07.01, US 01.07.02</td>
<td width="33%" valign="top">Inspect completed owner reservations with the same campsite and List/Map controls.<br /><br />US 02.07.02</td>
<td width="33%" valign="top">Inspect cancelled owner reservations and their refund history.<br /><br />US 02.07.03</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-08-16" name="screen-08-16"></a>08.16 · E10 Entrant confirmed reservation</th>
<th width="33%" align="left"></th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e7a9e2ff-2410-4528-ac49-e792710c7afb"><img src="https://github.com/user-attachments/assets/e7a9e2ff-2410-4528-ac49-e792710c7afb" alt="08.16 E10 Entrant confirmed reservation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"></td>
<td width="33%" valign="top" align="center"></td>
</tr>
<tr>
<td width="33%" valign="top">Read the confirmed stay and open messaging, payment, accepted terms, export, or cancellation.<br /><br />US 01.05.01, US 01.07.01, WOW 7</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>

## Inbox & conversations

Inbox → related lottery / reservation / announcement / conversation; conversation stay headers return to the existing reservation and administrator logs are read-only.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-13-01" name="screen-13-01"></a>13.01 · S05 Inbox</th>
<th width="33%" align="left"><a id="screen-13-02" name="screen-13-02"></a>13.02 · S06 Announcement detail</th>
<th width="33%" align="left"><a id="screen-13-03" name="screen-13-03"></a>13.03 · S06a Event audience</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/6a1d02cf-8003-46c6-ac91-cc169ff3c49e"><img src="https://github.com/user-attachments/assets/6a1d02cf-8003-46c6-ac91-cc169ff3c49e" alt="13.01 S05 Inbox with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ac0289a9-2303-47d3-a97e-b03e069a2c0a"><img src="https://github.com/user-attachments/assets/ac0289a9-2303-47d3-a97e-b03e069a2c0a" alt="13.02 S06 Announcement detail with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/748c32f1-4411-44b5-a3a3-8007a953c7ee"><img src="https://github.com/user-attachments/assets/748c32f1-4411-44b5-a3a3-8007a953c7ee" alt="13.03 S06a Event audience with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Read notification previews; an item opens its lottery, reservation, or announcement.<br /><br />US 01.03.01, US 01.05.01, US 01.05.02</td>
<td width="33%" valign="top">Read an announcement and open the related lottery in entrant context.<br /><br />US 02.10.01</td>
<td width="33%" valign="top">Inspect an event’s audience and available read state; read state does not prove push delivery.<br /><br />US 03.08.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-13-04" name="screen-13-04"></a>13.04 · S07 Reservation conversation</th>
<th width="33%" align="left"><a id="screen-13-05" name="screen-13-05"></a>13.05 · S07 Administrator conversation log</th>
<th width="33%" align="left"><a id="screen-13-06" name="screen-13-06"></a>13.06 · S05 Inbox messages</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/0f951dca-6c7f-4d2b-9799-2a936688b954"><img src="https://github.com/user-attachments/assets/0f951dca-6c7f-4d2b-9799-2a936688b954" alt="13.04 S07 Reservation conversation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/f56d4f29-b09f-46b8-8ca6-c14ec74aa611"><img src="https://github.com/user-attachments/assets/f56d4f29-b09f-46b8-8ca6-c14ec74aa611" alt="13.05 S07 Administrator conversation log with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/916d12ec-f109-4931-a268-1a621a5edd03"><img src="https://github.com/user-attachments/assets/916d12ec-f109-4931-a268-1a621a5edd03" alt="13.06 S05 Inbox messages with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Exchange messages about one reservation; the stay header opens the existing reservation.<br /><br />US 02.12.01, WOW 7</td>
<td width="33%" valign="top">Read a reservation conversation for moderation without a message composer.<br /><br />US 03.12.01</td>
<td width="33%" valign="top">Open an existing reservation conversation from its message preview.<br /><br />WOW 7</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-13-07" name="screen-13-07"></a>13.07 · S05 Empty inbox</th>
<th width="33%" align="left"><a id="screen-13-08" name="screen-13-08"></a>13.08 · S05 Owner inbox</th>
<th width="33%" align="left"><a id="screen-13-09" name="screen-13-09"></a>13.09 · S07 Message send failure</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/1129381f-3d41-41b5-90c8-c74295c1bb11"><img src="https://github.com/user-attachments/assets/1129381f-3d41-41b5-90c8-c74295c1bb11" alt="13.07 S05 Empty inbox with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/937aa961-cf5c-432a-bacc-df95b70c7d51"><img src="https://github.com/user-attachments/assets/937aa961-cf5c-432a-bacc-df95b70c7d51" alt="13.08 S05 Owner inbox with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/29a7a6df-e62b-4341-99c2-6380aa88fb2d"><img src="https://github.com/user-attachments/assets/29a7a6df-e62b-4341-99c2-6380aa88fb2d" alt="13.09 S07 Message send failure with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Show an empty inbox within its normal navigation rather than a load failure.<br /><br />US 01.03.01, WOW 7</td>
<td width="33%" valign="top">Read owner notifications/messages and open the relevant reservation or sent-announcement history.<br /><br />US 02.12.01, US 02.10.02, WOW 7</td>
<td width="33%" valign="top">Retain the unsent message and conversation so the user can retry.<br /><br />US 02.12.01, WOW 7</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-13-10" name="screen-13-10"></a>13.10 · S06 Administrator announcement log</th>
<th width="33%" align="left"><a id="screen-13-11" name="screen-13-11"></a>13.11 · S06 Owner sent announcement</th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e7ee1658-c49c-4649-ab0c-d547f2de5136"><img src="https://github.com/user-attachments/assets/e7ee1658-c49c-4649-ab0c-d547f2de5136" alt="13.10 S06 Administrator announcement log with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/1f893ae4-55d4-4db8-b419-b3743b9ba07e"><img src="https://github.com/user-attachments/assets/1f893ae4-55d4-4db8-b419-b3743b9ba07e" alt="13.11 S06 Owner sent announcement with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"></td>
</tr>
<tr>
<td width="33%" valign="top">Read an event and open its audience/subject inspection without entrant actions.<br /><br />US 03.08.01</td>
<td width="33%" valign="top">Read a sent announcement with its audience context and return to owner lottery management.<br /><br />US 02.10.01, US 02.10.02</td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>
These are static design references; calendar appearance, header separators, colors, and frame heights are normalized through the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#design-notes).

## Owner campsite workspace

My campsites → management → edit / availability / QR / lotteries / reservations / preview; Add campsite starts setup and draft items resume their management flow.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-09-01" name="screen-09-01"></a>09.01 · O01 My campsites</th>
<th width="33%" align="left"><a id="screen-09-02" name="screen-09-02"></a>09.02 · O02 Manage campsite</th>
<th width="33%" align="left"><a id="screen-09-03" name="screen-09-03"></a>09.03 · O02a Edit campsite menu</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/0e1c70be-1c71-45cf-9167-79107de46043"><img src="https://github.com/user-attachments/assets/0e1c70be-1c71-45cf-9167-79107de46043" alt="09.01 O01 My campsites with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/233e084d-2fbe-4150-a317-273fd68e5eea"><img src="https://github.com/user-attachments/assets/233e084d-2fbe-4150-a317-273fd68e5eea" alt="09.02 O02 Manage campsite with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/589e91fc-f547-4172-bd21-e823ed1f493e"><img src="https://github.com/user-attachments/assets/589e91fc-f547-4172-bd21-e823ed1f493e" alt="09.03 O02a Edit campsite menu with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Browse published campsites and use Add campsite to start setup; an item opens its management menu.<br /><br />US 02.03.01</td>
<td width="33%" valign="top">Open campsite editing, availability, promotional QR, lotteries, reservations, or listing preview.<br /><br />US 02.01.04, US 02.01.03, US 02.02.01, US 02.06.01</td>
<td width="33%" valign="top">Open a single campsite section for editing; saved changes return here without repeating setup.<br /><br />US 02.01.03</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-09-04" name="screen-09-04"></a>09.04 · O04 Availability</th>
<th width="33%" align="left"><a id="screen-09-05" name="screen-09-05"></a>09.05 · Promotional QR preview</th>
<th width="33%" align="left"><a id="screen-09-06" name="screen-09-06"></a>09.06 · O02b Remove campsite confirmation</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/551e999e-9729-491f-bd54-0ad1709fecc3"><img src="https://github.com/user-attachments/assets/551e999e-9729-491f-bd54-0ad1709fecc3" alt="09.04 O04 Availability with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/a904d1ef-2ac7-4d95-a563-3cf635191405"><img src="https://github.com/user-attachments/assets/a904d1ef-2ac7-4d95-a563-3cf635191405" alt="09.05 Promotional QR preview with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/8154d787-3768-4869-b4b2-70c630cf7ab2"><img src="https://github.com/user-attachments/assets/8154d787-3768-4869-b4b2-70c630cf7ab2" alt="09.06 O02b Remove campsite confirmation with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Edit offered nights and inspect booked nights; Save preserves availability and a booked stay opens its reservation.<br /><br />US 02.06.01, Feature 2</td>
<td width="33%" valign="top">Preview and share the QR generated from the campsite’s stable identity.<br /><br />US 02.02.01, Feature 3</td>
<td width="33%" valign="top">Confirm campsite removal and the displayed lottery/reservation consequences.<br /><br />US 02.01.03</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-09-07" name="screen-09-07"></a>09.07 · O01 Draft campsites</th>
<th width="33%" align="left"><a id="screen-09-08" name="screen-09-08"></a>09.08 · O04 Partial availability save</th>
<th width="33%" align="left"><a id="screen-09-09" name="screen-09-09"></a>09.09 · O02 Draft campsite management</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/3039c9e3-bb77-489e-a8a5-958c72e57883"><img src="https://github.com/user-attachments/assets/3039c9e3-bb77-489e-a8a5-958c72e57883" alt="09.07 O01 Draft campsites with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/edc6ccb7-5107-4a5d-9a0e-9c2fc1a23d05"><img src="https://github.com/user-attachments/assets/edc6ccb7-5107-4a5d-9a0e-9c2fc1a23d05" alt="09.08 O04 Partial availability save with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/cd206ffd-d353-4776-a18d-903d8ee4f408"><img src="https://github.com/user-attachments/assets/cd206ffd-d353-4776-a18d-903d8ee4f408" alt="09.09 O02 Draft campsite management with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Resume a draft campsite or start another listing with the shared Add campsite action.<br /><br />US 02.03.01, US 02.01.01</td>
<td width="33%" valign="top">Distinguish saved and failed nights and retry remaining changes without losing the selection.<br /><br />US 02.06.01, Feature 2</td>
<td width="33%" valign="top">Resume or edit a draft listing before publication.<br /><br />US 02.01.01, US 02.01.03, US 02.01.04</td>
</tr>
</tbody>
</table>

## Campsite setup

Basics → photo → location → capacity/price → amenities → rules → availability → review; publish opens management and section edits return to their caller.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-10-01" name="screen-10-01"></a>10.01 · O03a Basics</th>
<th width="33%" align="left"><a id="screen-10-02" name="screen-10-02"></a>10.02 · O03b Photo</th>
<th width="33%" align="left"><a id="screen-10-03" name="screen-10-03"></a>10.03 · O03c Location</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/64602eb5-ad53-4fb1-8611-da6cf5ceaa74"><img src="https://github.com/user-attachments/assets/64602eb5-ad53-4fb1-8611-da6cf5ceaa74" alt="10.01 O03a Basics with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/46f198b9-7f87-47c7-81d9-f5b9a2d062a5"><img src="https://github.com/user-attachments/assets/46f198b9-7f87-47c7-81d9-f5b9a2d062a5" alt="10.02 O03b Photo with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/8c742233-027a-4fc8-97cc-9224ae800742"><img src="https://github.com/user-attachments/assets/8c742233-027a-4fc8-97cc-9224ae800742" alt="10.03 O03c Location with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Enter the campsite name and short description, then continue to the optional photo.<br /><br />US 02.01.01, US 02.01.02</td>
<td width="33%" valign="top">Add, change, remove, or skip the promotional photo, then continue to location.<br /><br />US 02.01.01, US 02.01.02, Feature 6</td>
<td width="33%" valign="top">Set the location label, map pin, and timezone, then continue to capacity and price.<br /><br />US 02.01.01, US 02.01.02, Feature 7</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-10-04" name="screen-10-04"></a>10.04 · O03d Capacity and price</th>
<th width="33%" align="left"><a id="screen-10-05" name="screen-10-05"></a>10.05 · O03e Amenities and tags</th>
<th width="33%" align="left"><a id="screen-10-06" name="screen-10-06"></a>10.06 · O03f Rules</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e78842aa-e720-4b85-b48f-a551f4e4c562"><img src="https://github.com/user-attachments/assets/e78842aa-e720-4b85-b48f-a551f4e4c562" alt="10.04 O03d Capacity and price with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/10801fb9-51fa-4f58-a573-aabc97ce9a2e"><img src="https://github.com/user-attachments/assets/10801fb9-51fa-4f58-a573-aabc97ce9a2e" alt="10.05 O03e Amenities and tags with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/366e6b79-040c-4e5f-a689-11a7fcae3c1f"><img src="https://github.com/user-attachments/assets/366e6b79-040c-4e5f-a689-11a7fcae3c1f" alt="10.06 O03f Rules with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Set maximum guests and the nightly CAD price, then continue to amenities.<br /><br />US 02.01.01, US 02.01.02</td>
<td width="33%" valign="top">Select facilities and campsite tags, then continue to rules.<br /><br />US 02.01.01, US 02.01.02</td>
<td width="33%" valign="top">Enter campsite rules and inspect the refund policy, then continue to availability.<br /><br />US 02.01.01, US 02.11.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-10-07" name="screen-10-07"></a>10.07 · O03g Review and publish</th>
<th width="33%" align="left"><a id="screen-10-08" name="screen-10-08"></a>10.08 · O04 Setup availability</th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/f0b8999e-fd53-41f6-bb0f-7c4fe5d06c15"><img src="https://github.com/user-attachments/assets/f0b8999e-fd53-41f6-bb0f-7c4fe5d06c15" alt="10.07 O03g Review and publish with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/4c4e3c81-c4ce-40df-ad20-e3a75da4af89"><img src="https://github.com/user-attachments/assets/4c4e3c81-c4ce-40df-ad20-e3a75da4af89" alt="10.08 O04 Setup availability with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"></td>
</tr>
<tr>
<td width="33%" valign="top">Review section summaries, edit earlier steps, save a valid draft, or publish the campsite.<br /><br />US 02.01.01, US 02.01.02, US 02.01.04</td>
<td width="33%" valign="top">Choose the campsite’s offered nights as setup step seven; Next opens review and publication.<br /><br />US 02.01.01, Feature 2</td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>

## Lottery setup

Basics → campsites/nights → registration window → booking window → winners/capacity → review; the individual allocation calendar returns to campsites/nights.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-11-01" name="screen-11-01"></a>11.01 · O06a Basics</th>
<th width="33%" align="left"><a id="screen-11-02" name="screen-11-02"></a>11.02 · O06b Campsites and nights</th>
<th width="33%" align="left"><a id="screen-11-03" name="screen-11-03"></a>11.03 · O06b1 Allocate nights</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/a090b7c1-2487-48e2-8497-6568cce328b2"><img src="https://github.com/user-attachments/assets/a090b7c1-2487-48e2-8497-6568cce328b2" alt="11.01 O06a Basics with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/707d08a0-a479-425b-8879-bc2140a5c5b5"><img src="https://github.com/user-attachments/assets/707d08a0-a479-425b-8879-bc2140a5c5b5" alt="11.02 O06b Campsites and nights with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/44d570f6-ac65-452d-8382-e8828d9999dd"><img src="https://github.com/user-attachments/assets/44d570f6-ac65-452d-8382-e8828d9999dd" alt="11.03 O06b1 Allocate nights with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Enter a lottery title and description, then choose campsites and nights.<br /><br />US 02.04.01</td>
<td width="33%" valign="top">Choose owned campsites and open each allocation calendar before continuing.<br /><br />US 02.04.01, US 02.04.02</td>
<td width="33%" valign="top">Select offered nights to include from one campsite; Save nights returns to the campsite-allocation list.<br /><br />US 02.04.01, US 02.04.02</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-11-04" name="screen-11-04"></a>11.04 · O06c Registration window</th>
<th width="33%" align="left"><a id="screen-11-05" name="screen-11-05"></a>11.05 · O06d Booking window</th>
<th width="33%" align="left"><a id="screen-11-06" name="screen-11-06"></a>11.06 · O06e Winners and waitlist limit</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/1393d121-c2de-4d93-aed0-bb8a993c18bc"><img src="https://github.com/user-attachments/assets/1393d121-c2de-4d93-aed0-bb8a993c18bc" alt="11.04 O06c Registration window with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/d8e116c5-8775-424a-9eb1-4d8f2ee8dbfd"><img src="https://github.com/user-attachments/assets/d8e116c5-8775-424a-9eb1-4d8f2ee8dbfd" alt="11.05 O06d Booking window with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/84fb3473-a10a-4ca1-bf09-bc13f8ad35fe"><img src="https://github.com/user-attachments/assets/84fb3473-a10a-4ca1-bf09-bc13f8ad35fe" alt="11.06 O06e Winners and waitlist limit with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Choose when entrants may join using registration opening/closing dates and times.<br /><br />US 02.04.03</td>
<td width="33%" valign="top">Choose when winners may reserve, with the registration deadline shown as context.<br /><br />US 02.04.04</td>
<td width="33%" valign="top">Set maximum winners and an optional registration/waitlist capacity, then review the lottery.<br /><br />US 02.04.05, US 02.04.07</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-11-07" name="screen-11-07"></a>11.07 · O06f Review and publish</th>
<th width="33%" align="left"></th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/c87c22d5-43af-4a07-813e-112633e9477e"><img src="https://github.com/user-attachments/assets/c87c22d5-43af-4a07-813e-112633e9477e" alt="11.07 O06f Review and publish with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"></td>
<td width="33%" valign="top" align="center"></td>
</tr>
<tr>
<td width="33%" valign="top">Review configuration, edit sections, save a valid draft, or publish the lottery.<br /><br />US 02.04.01, US 02.04.02, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.07</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>

## Owner lottery workspace

My lotteries → management → configuration / participants / reservations / announcements; composition opens the sent announcement, and booked participants open their reservation.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-12-01" name="screen-12-01"></a>12.01 · O05 My lotteries</th>
<th width="33%" align="left"><a id="screen-12-02" name="screen-12-02"></a>12.02 · O07 Manage lottery</th>
<th width="33%" align="left"><a id="screen-12-03" name="screen-12-03"></a>12.03 · O07a Announcement history</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/0ce502ab-feac-4009-aaa4-5173ee785a75"><img src="https://github.com/user-attachments/assets/0ce502ab-feac-4009-aaa4-5173ee785a75" alt="12.01 O05 My lotteries with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/41f52321-76e3-4baf-9c8a-bda550b9129b"><img src="https://github.com/user-attachments/assets/41f52321-76e3-4baf-9c8a-bda550b9129b" alt="12.02 O07 Manage lottery with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/64e8d8d7-65c0-4120-b704-c6742533de56"><img src="https://github.com/user-attachments/assets/64e8d8d7-65c0-4120-b704-c6742533de56" alt="12.03 O07a Announcement history with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Browse owned lotteries by lifecycle, open management, or create a lottery.<br /><br />US 02.04.01, US 02.04.06</td>
<td width="33%" valign="top">Inspect lottery lifecycle and open configuration, allocations, participants, reservations, or announcements.<br /><br />US 02.04.06, US 02.09.01</td>
<td width="33%" valign="top">Read sent lottery announcements or compose a new one.<br /><br />US 02.10.02</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-12-04" name="screen-12-04"></a>12.04 · O07b Compose announcement</th>
<th width="33%" align="left"><a id="screen-12-05" name="screen-12-05"></a>12.05 · O07c Edit lottery menu</th>
<th width="33%" align="left"><a id="screen-12-06" name="screen-12-06"></a>12.06 · O08 Participants and results</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/37231c41-75e2-406f-9e02-e6a751d48f91"><img src="https://github.com/user-attachments/assets/37231c41-75e2-406f-9e02-e6a751d48f91" alt="12.04 O07b Compose announcement with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/3e6312ad-b9b9-426b-a9c2-acb9c3fba564"><img src="https://github.com/user-attachments/assets/3e6312ad-b9b9-426b-a9c2-acb9c3fba564" alt="12.05 O07c Edit lottery menu with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/fa78ae17-4d03-4390-848a-ec745eecd9f1"><img src="https://github.com/user-attachments/assets/fa78ae17-4d03-4390-848a-ec745eecd9f1" alt="12.06 O08 Participants and results with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Write an announcement for the displayed lottery audience; Send opens the sent announcement after success.<br /><br />US 02.10.01</td>
<td width="33%" valign="top">Open an editable lottery section; frozen settings remain visibly unavailable once registration begins.<br /><br />US 02.04.06</td>
<td width="33%" valign="top">Inspect participants and draw outcomes; a booked participant opens the associated reservation.<br /><br />US 02.05.01, US 02.09.01, Feature 1</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-12-07" name="screen-12-07"></a>12.07 · O07d Cancel lottery confirmation</th>
<th width="33%" align="left"><a id="screen-12-08" name="screen-12-08"></a>12.08 · O07 Manual draw fallback</th>
<th width="33%" align="left"><a id="screen-12-09" name="screen-12-09"></a>12.09 · O07 Drawing in progress</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/51de448d-7328-421a-83e7-f351a95519ca"><img src="https://github.com/user-attachments/assets/51de448d-7328-421a-83e7-f351a95519ca" alt="12.07 O07d Cancel lottery confirmation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/10baa058-ad4f-46bb-990f-18ee2ad65045"><img src="https://github.com/user-attachments/assets/10baa058-ad4f-46bb-990f-18ee2ad65045" alt="12.08 O07 Manual draw fallback with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/12f450fc-57ac-4f73-89f4-7efe45f4fec6"><img src="https://github.com/user-attachments/assets/12f450fc-57ac-4f73-89f4-7efe45f4fec6" alt="12.09 O07 Drawing in progress with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Confirm closure of registration and unused booking opportunities; existing reservations remain.<br /><br />US 02.04.06</td>
<td width="33%" valign="top">Allow the owner to trigger an eligible draw when automatic processing needs a fallback.<br /><br />US 02.05.01, Feature 1</td>
<td width="33%" valign="top">Retain lottery management context and prevent another draw while processing continues.<br /><br />US 02.05.01, Feature 1</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-12-10" name="screen-12-10"></a>12.10 · O08 Waiting participants</th>
<th width="33%" align="left"><a id="screen-12-11" name="screen-12-11"></a>12.11 · O08 Withdrawn participants</th>
<th width="33%" align="left"><a id="screen-12-12" name="screen-12-12"></a>12.12 · O07 Draft lottery management</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/cc29b0eb-6f00-42d2-9932-143fa4c2faa7"><img src="https://github.com/user-attachments/assets/cc29b0eb-6f00-42d2-9932-143fa4c2faa7" alt="12.10 O08 Waiting participants with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e0afd3ac-019d-4005-9919-cd7e9bf38c60"><img src="https://github.com/user-attachments/assets/e0afd3ac-019d-4005-9919-cd7e9bf38c60" alt="12.11 O08 Withdrawn participants with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/df07cb6f-fcbf-4b90-bb27-b260f708e6cc"><img src="https://github.com/user-attachments/assets/df07cb6f-fcbf-4b90-bb27-b260f708e6cc" alt="12.12 O07 Draft lottery management with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Inspect entrants waiting for the draw and their joining information.<br /><br />US 02.09.01</td>
<td width="33%" valign="top">Inspect withdrawn entries separately from current waitlist members and draw outcomes.<br /><br />US 02.09.01</td>
<td width="33%" valign="top">Inspect and finish a draft lottery before publishing it for entrants.<br /><br />US 02.04.01, US 02.04.06</td>
</tr>
</tbody>
</table>
These are static design references; calendar appearance, header separators, colors, and frame heights are normalized through the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#design-notes).

## Administration

Browse campsites / profiles / images → item inspection → removal confirmation when needed; logs open event details or a read-only conversation.

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-14-01" name="screen-14-01"></a>14.01 · A01 Browse and moderate</th>
<th width="33%" align="left"><a id="screen-14-02" name="screen-14-02"></a>14.02 · A02 Profile inspection</th>
<th width="33%" align="left"><a id="screen-14-03" name="screen-14-03"></a>14.03 · A03 Image inspection</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/91faa074-e2f6-492c-a32e-236debed1a26"><img src="https://github.com/user-attachments/assets/91faa074-e2f6-492c-a32e-236debed1a26" alt="14.01 A01 Browse and moderate with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e2a23468-ffaf-4e6c-ac99-97f3d57bc173"><img src="https://github.com/user-attachments/assets/e2a23468-ffaf-4e6c-ac99-97f3d57bc173" alt="14.02 A02 Profile inspection with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/3071af48-7fe4-4409-9b7c-d7bbf6c5abb9"><img src="https://github.com/user-attachments/assets/3071af48-7fe4-4409-9b7c-d7bbf6c5abb9" alt="14.03 A03 Image inspection with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Browse campsites for moderation; selecting a listing opens its administrator overview.<br /><br />US 03.04.01</td>
<td width="33%" valign="top">Inspect profile details, roles, image, and owned campsites before choosing any removal action.<br /><br />US 03.02.01, US 03.05.01, US 03.07.01</td>
<td width="33%" valign="top">Inspect an uploaded image and its parent profile/campsite; removal requires confirmation.<br /><br />US 03.03.01, US 03.06.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-14-04" name="screen-14-04"></a>14.04 · A04 Notification and message logs</th>
<th width="33%" align="left"><a id="screen-14-05" name="screen-14-05"></a>14.05 · A01 Profile browsing</th>
<th width="33%" align="left"><a id="screen-14-06" name="screen-14-06"></a>14.06 · A01 Image browsing</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/b540f2e6-b001-4eb0-aedb-349637604a2b"><img src="https://github.com/user-attachments/assets/b540f2e6-b001-4eb0-aedb-349637604a2b" alt="14.04 A04 Notification and message logs with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/37858a45-0ef9-4460-b7d4-7be2092ad915"><img src="https://github.com/user-attachments/assets/37858a45-0ef9-4460-b7d4-7be2092ad915" alt="14.05 A01 Profile browsing with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/4e3ae2b6-52f8-4fbf-b96e-21f63d1205da"><img src="https://github.com/user-attachments/assets/4e3ae2b6-52f8-4fbf-b96e-21f63d1205da" alt="14.06 A01 Image browsing with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Review notification logs and open event details or audience inspection.<br /><br />US 03.08.01</td>
<td width="33%" valign="top">Search profiles and filter by role before opening profile inspection.<br /><br />US 03.05.01, US 03.07.01</td>
<td width="33%" valign="top">Browse uploaded images and open one for inspection or removal.<br /><br />US 03.06.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-14-07" name="screen-14-07"></a>14.07 · A04 Message logs</th>
<th width="33%" align="left"><a id="screen-14-08" name="screen-14-08"></a>14.08 · A03a Remove image confirmation</th>
<th width="33%" align="left"><a id="screen-14-09" name="screen-14-09"></a>14.09 · A02a Remove account confirmation</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/c35232d0-e74c-4326-a0ed-061277cc28e7"><img src="https://github.com/user-attachments/assets/c35232d0-e74c-4326-a0ed-061277cc28e7" alt="14.07 A04 Message logs with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/66066233-1632-4848-94fd-4f73e78dd11d"><img src="https://github.com/user-attachments/assets/66066233-1632-4848-94fd-4f73e78dd11d" alt="14.08 A03a Remove image confirmation with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/ca18330e-2d1f-4ff2-8984-4e3fd61cebc5"><img src="https://github.com/user-attachments/assets/ca18330e-2d1f-4ff2-8984-4e3fd61cebc5" alt="14.09 A02a Remove account confirmation with screen transitions" width="240" /></a></td>
</tr>
<tr>
<td width="33%" valign="top">Find owner/entrant messages and open a read-only conversation log.<br /><br />US 03.12.01</td>
<td width="33%" valign="top">Confirm image removal while retaining its parent profile or campsite.<br /><br />US 03.03.01</td>
<td width="33%" valign="top">Confirm account removal and the displayed consequences for owned listings and active activity.<br /><br />US 03.02.01, US 03.07.01</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left"><a id="screen-14-10" name="screen-14-10"></a>14.10 · A02 Removed profile recovery</th>
<th width="33%" align="left"></th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><a href="https://github.com/user-attachments/assets/e0118aa2-2d04-4f7e-a5bc-0c69c9511ca6"><img src="https://github.com/user-attachments/assets/e0118aa2-2d04-4f7e-a5bc-0c69c9511ca6" alt="14.10 A02 Removed profile recovery with screen transitions" width="240" /></a></td>
<td width="33%" valign="top" align="center"></td>
<td width="33%" valign="top" align="center"></td>
</tr>
<tr>
<td width="33%" valign="top">Explain that a profile no longer exists and return to moderation browsing.<br /><br />US 03.02.01, US 03.05.01</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>

