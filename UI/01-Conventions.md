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
