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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/df0f207f-8fd8-4ec2-b1e0-c725a0160ec4" alt="E09 My reservations" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/7f7adde3-47f3-418f-b512-76bed4115963" alt="E10 Reservation overview" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/96454144-41bb-43cc-b2b8-17ae796729f6" alt="E10a Payment and refund" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/578c0e23-5764-4742-9e42-1430e053bbdb" alt="E10b Accepted rules and policy" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/096e3f45-2a71-4c09-b49c-e825f3c64376" alt="O09 Owner reservations" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/13ca4a21-8e36-431e-9e02-44eb01d5dfd1" alt="E10a Refunded payment" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/47beb117-0a9f-4752-a91a-cd34fc14fa95" alt="E10 Cancelled reservation" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/2f0bed25-1363-4971-ad13-586093481dda" alt="E09 Reservation map" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/79221823-538e-4b8a-b0ff-eb7bf0fd134c" alt="E09 Past reservations" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/54a68e14-5376-4c7f-b2ef-ec5465e37908" alt="Reservations Load failure" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/8a286af8-8706-4344-8d79-353628058422" alt="E10c Cancel reservation confirmation" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/df4ccf00-9c7a-4268-8f10-45405807e017" alt="E10d Reject reservation confirmation" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/db8ceed0-e02d-40db-ae16-ade55b8195a6" alt="E09 Cancelled reservations" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/708cdaec-c01d-4736-889e-ec635e804b80" alt="O09 Past reservations" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/8fb52f7b-3e10-4ba5-b1a2-5bbdcbed9547" alt="O09 Cancelled reservations" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/fbadd1eb-b5ed-40a0-a4ba-e4da3a774c6d" alt="E10 Entrant confirmed reservation" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/058cacd9-d210-4df2-85bd-8e57ba4ef123" alt="S05 Inbox" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/facd1789-c486-4fae-b720-c316744a1056" alt="S06 Announcement detail" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/209dd978-1237-492f-a832-c49b55f0c749" alt="S06a Event audience" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/a28ae005-4298-4dc5-94b0-5a9c6c0d6a14" alt="S07 Reservation conversation" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/2b20bf65-caae-461e-b1b6-ac0d611c5e3d" alt="S07 Administrator conversation log" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/42248757-ded5-4aed-964d-ed844f904ebe" alt="S05 Inbox messages" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/7008ab1f-ddd9-4172-bd38-c13b0c90b8c6" alt="S05 Empty inbox" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/d0df0dd4-bddd-4af7-bcf9-9ea9552c7518" alt="S05 Owner inbox" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/b6914ea6-5f63-4232-98c1-1a196911e29b" alt="S07 Message send failure" width="200" /></td>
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
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/7f46f2ed-266e-47d3-8a07-ec847b6888cf" alt="S06 Administrator announcement log" width="200" /></td>
<td width="33%" valign="top" align="center"><img src="https://github.com/user-attachments/assets/18237ab5-cbc1-46f7-8a8e-4e521f975a40" alt="S06 Owner sent announcement" width="200" /></td>
<td width="33%" valign="top"></td>
</tr>
<tr>
<td width="33%" valign="top">Read an event and open its audience/subject inspection without entrant actions.</td>
<td width="33%" valign="top">Read a sent announcement with its audience context and return to owner lottery management.</td>
<td width="33%" valign="top"></td>
</tr>
</tbody>
</table>
