Reservation maps (WOW 1) and two-way reservation messaging (WOW 7) are selected for Final. Owner sending and entrant reading remain course-required behavior; entrant replies are the selected WOW extension. The Halfway scope is unchanged.

These are static design references; calendar appearance, header separators, colors, and frame heights are normalized through the [shared UI conventions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/01-Conventions).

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
