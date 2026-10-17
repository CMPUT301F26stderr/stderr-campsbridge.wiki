Use the shared component reference below together with Material 3 controls and ordinary Compose layouts; individual generated screens are content/flow references, not independent visual systems.

- Use one semantic theme: white main surfaces, Inter typography, brand green `#00874A`, supporting dark green `#006E3B`, dark text `#18231D`, and one restrained error/destructive role with reference `#A83836`; validate accessible foreground/background pairings.
- Keep the resting app bar and content on the same white surface without a permanent title divider or contrasting header band; use dividers between meaningful list rows or sections.
- Reuse themed actions, fields, selection controls, navigation, summaries, statuses, dialogs, feedback, and progress components when appearance or behavior repeats, without forcing a complex universal wrapper.
- Ordinary controls do not require custom Canvas drawing; maps, images, QR content, and scanner/system surfaces use specialist integrations.
- Calendar drawings are illustrative: use Material date/range/time pickers for ordinary input, and prototype one shared Compose availability calendar for read-only, offering, allocation, and booking modes.
- Every app screen occupies its available viewport; short E05 upcoming/joined exports do not prescribe a short window, and content may scroll for smaller windows, keyboards, or enlarged text.
- Preserve state through failure, prevent duplicate submissions, and confirm success only after the underlying operation succeeds; accessibility and runtime behavior still require implementation checks.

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
