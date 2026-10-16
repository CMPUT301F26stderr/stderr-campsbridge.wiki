These are static design references; calendar appearance, header separators, colors, and frame heights are normalized through the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/01-Conventions).

## Reservations & payments

Reservation list or map → reservation detail → payment / accepted terms / conversation; cancellation or rejection returns to updated reservation state.

Requirements: US 01.05.01–01.07.02, 02.07.01–02.08.01; WOW 1.

<table>
<tbody>
<tr>
<th width="33%" align="left">E09 My reservations</th>
<th width="33%" align="left">E10 Reservation overview</th>
<th width="33%" align="left">E10a Payment and refund</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/865b2b3a-fdf2-42fc-9c6f-0b1c1fc45136" alt="E09 My reservations" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/99887fa3-9865-43e0-947a-d9e7c05da450" alt="E10 Reservation overview" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/e9f4b4e7-e4ae-4b75-b8df-5de296224938" alt="E10a Payment and refund" width="200" /></td>
</tr>
<tr>
<td width="33%" valign="top">Browse active reservations and switch List/Map; selecting a stay opens reservation details.</td>
<td width="33%" valign="top">Owner-facing reservation details identify the entrant and provide messaging, rejection, payment, and accepted-policy actions.</td>
<td width="33%" valign="top">Inspect the simulated payment and export reservation confirmation as CSV.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left">E10b Accepted rules and policy</th>
<th width="33%" align="left">O09 Owner reservations</th>
<th width="33%" align="left">E10a Refunded payment</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/2fa6c887-30b5-4aa2-a1b6-f4e1d3b7c359" alt="E10b Accepted rules and policy" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/081fab2e-f37c-4c8e-a300-3ff0dbcfd4ef" alt="O09 Owner reservations" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/3549d1f6-7277-49a1-842b-d51c2653556a" alt="E10a Refunded payment" width="200" /></td>
</tr>
<tr>
<td width="33%" valign="top">Read the terms accepted for this reservation, preserved independently of later listing edits.</td>
<td width="33%" valign="top">Browse active owner reservations with campsite filtering and List/Map selection; open a stay for owner actions.</td>
<td width="33%" valign="top">Shows the simulated refund, its initiator/reason, and cancellation export.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left">E10 Cancelled reservation</th>
<th width="33%" align="left">E09 Reservation map</th>
<th width="33%" align="left">E09 Past reservations</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/b184663f-8735-40ff-85ca-8e6f1e7e6ea8" alt="E10 Cancelled reservation" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/302a6f3c-36f1-405e-84fc-30e6ae96317e" alt="E09 Reservation map" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/e5ade5fe-0126-4b33-97eb-31c89c1bc5c9" alt="E09 Past reservations" width="200" /></td>
</tr>
<tr>
<td width="33%" valign="top">Read the cancelled stay and its refund details without offering a second cancellation.</td>
<td width="33%" valign="top">View reservation locations and select a stay to open its details.</td>
<td width="33%" valign="top">Browse completed stays and open historical reservation details.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left">Reservations Load failure</th>
<th width="33%" align="left">E10c Cancel reservation confirmation</th>
<th width="33%" align="left">E10d Reject reservation confirmation</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/4ba47dab-6541-479f-864e-4c2c0a853584" alt="Reservations Load failure" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/d72f9b8e-1dc5-47e5-9dcd-5614a1145462" alt="E10c Cancel reservation confirmation" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/043586d6-fa31-4574-8366-5d16034d5a70" alt="E10d Reject reservation confirmation" width="200" /></td>
</tr>
<tr>
<td width="33%" valign="top">Keep the reservation host and selected navigation while offering Retry.</td>
<td width="33%" valign="top">Confirm cancellation with the full simulated refund; the winning opportunity remains used.</td>
<td width="33%" valign="top">Owner confirms rejection, optionally supplies a reason, and triggers a full simulated refund.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left">E09 Cancelled reservations</th>
<th width="33%" align="left">O09 Past reservations</th>
<th width="33%" align="left">O09 Cancelled reservations</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/884e8f98-8cf8-4d07-9b3d-f0d95826057b" alt="E09 Cancelled reservations" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/4d5ec7e3-f273-4fa6-8cbf-751cd05e2a55" alt="O09 Past reservations" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/fdcc2d09-0687-4b5b-89a0-046935e3011a" alt="O09 Cancelled reservations" width="200" /></td>
</tr>
<tr>
<td width="33%" valign="top">Browse cancelled stays and open their preserved cancellation and refund history.</td>
<td width="33%" valign="top">Inspect completed owner reservations with the same campsite and List/Map controls.</td>
<td width="33%" valign="top">Inspect cancelled owner reservations and their refund history.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left">E10 Entrant confirmed reservation</th>
<th width="33%" align="left"></th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/d5aeddbe-14fd-4317-8f98-df21bb26d137" alt="E10 Entrant confirmed reservation" width="200" /></td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
<tr>
<td width="33%" valign="top">Read the confirmed stay and open messaging, payment, accepted terms, export, or cancellation.</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>

## Inbox & conversations

Inbox → related lottery / reservation / announcement / conversation; conversation stay headers return to the existing reservation and administrator logs are read-only.

Requirements: US 01.03.01–01.03.02, 01.05.01–01.05.02, 01.07.02, 02.10.01–02.10.02, 02.12.01, 03.08.01, 03.12.01; WOW 7.

<table>
<tbody>
<tr>
<th width="33%" align="left">S05 Inbox</th>
<th width="33%" align="left">S06 Announcement detail</th>
<th width="33%" align="left">S06a Event audience</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/2dfb41eb-11f6-4ead-8d11-f001e537fd7b" alt="S05 Inbox" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/73bd3bda-dfb2-45c5-9294-1e0351ee08a3" alt="S06 Announcement detail" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/7ae2f5aa-5d7b-42a7-89ca-a5751e9b342f" alt="S06a Event audience" width="200" /></td>
</tr>
<tr>
<td width="33%" valign="top">Read notification previews; an item opens its lottery, reservation, or announcement.</td>
<td width="33%" valign="top">Read an announcement and open the related lottery in entrant context.</td>
<td width="33%" valign="top">Inspect an event’s audience and available read state; read state does not prove push delivery.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left">S07 Reservation conversation</th>
<th width="33%" align="left">S07 Administrator conversation log</th>
<th width="33%" align="left">S05 Inbox messages</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/76d1cdfd-e47e-4ec9-bfb3-2aa2ed169a73" alt="S07 Reservation conversation" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/49fdb622-4117-481c-bad5-63a3aca0e3b3" alt="S07 Administrator conversation log" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/9bff256d-8c50-4394-beb6-1742a5be18bf" alt="S05 Inbox messages" width="200" /></td>
</tr>
<tr>
<td width="33%" valign="top">Exchange messages about one reservation; the stay header opens the existing reservation.</td>
<td width="33%" valign="top">Read a reservation conversation for moderation without a message composer.</td>
<td width="33%" valign="top">Open an existing reservation conversation from its message preview.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left">S05 Empty inbox</th>
<th width="33%" align="left">S05 Owner inbox</th>
<th width="33%" align="left">S07 Message send failure</th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/12076a53-ea4e-4a0f-92f6-b0e195ef49f5" alt="S05 Empty inbox" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/a213bb4e-1b99-45c0-8eca-d41306147600" alt="S05 Owner inbox" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/e54f1a46-ae80-4ba8-b862-41f532c29eb5" alt="S07 Message send failure" width="200" /></td>
</tr>
<tr>
<td width="33%" valign="top">Show an empty inbox within its normal navigation rather than a load failure.</td>
<td width="33%" valign="top">Read owner notifications/messages and open the relevant reservation or sent-announcement history.</td>
<td width="33%" valign="top">Retain the unsent message and conversation so the user can retry.</td>
</tr>
</tbody>
</table>

<br />

<table>
<tbody>
<tr>
<th width="33%" align="left">S06 Administrator announcement log</th>
<th width="33%" align="left">S06 Owner sent announcement</th>
<th width="33%" align="left"></th>
</tr>
<tr>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/153aa67f-45d8-4118-ae3b-87b3693eec96" alt="S06 Administrator announcement log" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/e4a6f5bf-37bd-4d17-8446-4d1339b462bf" alt="S06 Owner sent announcement" width="200" /></td>
<td width="33%" valign="top"></td>
</tr>
<tr>
<td width="33%" valign="top">Read an event and open its audience/subject inspection without entrant actions.</td>
<td width="33%" valign="top">Read a sent announcement with its audience context and return to owner lottery management.</td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>
