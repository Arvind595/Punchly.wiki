# Exporting PDF timesheets

In Punchly v44, open **Export**, choose the date range, then select **Export file → PDF**. Use the download icon in **History** to export the records matched by its current search and filters. **Custom dates** include both endpoints. Turn **Include change logs** on if the report should include recorded timestamps and edit history. Choose **Download locally** or **Share with an app** once the file is ready.

## PDF layout

- The first A4 page summarizes the selected export scope and totals and shows saved profile details. The profile and summary appear once, on this page.
- The remaining pages list shifts, attendance status, punches, and any notes or included change logs. Date-based exports can also show scheduled workdays through today with missing punches.
- Every page has a numbered footer and shows your employee ID at the top right when one is saved in **Settings → Profile**. The employee ID uses the same type size as the footer.
- Punchly renders the report at 300 DPI. It uses Times New Roman when available on the device.

## Leave codes

| Code | Leave category |
| --- | --- |
| CL | Casual leave |
| SL | Sick leave |
| EL | Earned leave |
| CM | Comp-off |
| NA | Uncategorized leave |

[Punchly v44 release notes](https://github.com/Arvind595/Punchly/blob/main/CHANGELOG.md#v44) · [PDF implementation](https://github.com/Arvind595/Punchly/blob/0e916c4/js/export.js#L462)
