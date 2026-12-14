# How Punchly calculates time

The examples use the default **8h 20m** full-day target and **45-minute** lunch limit. **Always deduct** is the setting labeled **Always deduct at least the lunch limit on full days**. This guide covers v44.

[Developer and tester commands](https://github.com/Arvind595/Punchly/wiki/Developer-and-tester-commands) · [Settings reference](https://github.com/Arvind595/Punchly/wiki/Settings) · [Shift calculator source](https://github.com/Arvind595/Punchly/blob/main/js/shift.js)

## Dates, punches, and targets

Punchly keeps one saved daily record per local shift-start date, plus any draft edits for that date. A punch is stored as a 24-hour `HH:MM` string. `Shift.parseTime` converts it to `60 × hour + minute`. For example, `09:00` is 540, and `13:30` is 810. The 12-hour display setting changes formatting. Audit timestamps record when a punch was entered or edited and are stored as UTC ISO timestamps.

| Day type | Punches and target |
|---|---|
| Full day | Start and end, with an optional lunch-out and lunch-return pair. Uses the full-day target, including a shift-specific override if one was set. |
| Half day | Start and end only. The target is the full-day target divided by two and rounded up to the next minute. `08:20` becomes `04:10`. `08:21` becomes `04:11`. |
| Leave or Holiday | Explicit day-off entries have no active punches, zero work, and zero target. |
| Scheduled weekend or named holiday | An unworked day is a holiday. A shift recorded for it uses the normal full-day or half-day calculation and can be marked **Worked on holiday**. |

The holiday file supplies the approved named holidays for each configured year. First and third Saturdays are scheduled holidays. A Sunday is a holiday when it is outside Default workdays, unless a named holiday already applies. Optional leave is a calendar designation. It becomes leave only when recorded or reserved as leave. Birthday artwork affects appearance only.

### Overnight shifts and validation

Punches are read in start → lunch out → lunch return → end order. When a clock time is earlier than the previous punch in that sequence, Punchly advances it by 1,440 minutes relative to the shift's start date. So a `06:00` checkout after a `22:00` start becomes `30:00` for duration math. The shift is still grouped under the start date. Next-day checkout is indicated with `+1d` where applicable.

Punchly requires a start before other punches, lunch out before lunch return, and lunch return before ending a shift whose lunch is open. A shift must be shorter than 24 hours. A recorded work segment above 18 hours is rejected. Equal adjacent punch times contribute zero elapsed minutes for that interval. Duration is based on the entered local wall-clock times. A daylight-saving clock change does not add a separate elapsed-time adjustment.

## Worked time and lunch

A finished shift with a lunch pair has two work segments.

```text
first work segment  = lunch out − start
second work segment = end − lunch return
recorded lunch     = lunch return − lunch out
work before any extra deduction = first segment + second segment
```

For a finished shift without lunch punches, the work before any extra deduction is `end − start`. A half day uses that same equation and never deducts lunch. While a shift is open, Punchly also includes minutes worked in the current active segment when the current clock is valid for the shift. Time between lunch-out and lunch-return stays outside the work segments.

| Lunch setting | Deduction |
|---|---|
| **Always deduct** enabled | Deduct the greater of the configured minimum and the recorded break. Since the work segments already exclude the recorded break, Punchly subtracts only `max(0, minimum − recorded break)` from their sum. With no lunch punches, the recorded break is treated as zero for this rule. |
| **Always deduct** disabled | Deduct the recorded break only. A completed shift with no lunch punches has zero lunch deduction. |

Punchly floors net work at zero. With the minimum enabled, a live shift reserves the unused part of the minimum from the first punch onward. For example, two hours of elapsed work before lunch display as **1h 15m** with a 45-minute minimum. During open lunch, elapsed break time updates the reserve. Once lunch reaches 45 minutes, each additional minute of lunch pushes the estimated checkout a minute later.

### Estimated checkout, remaining work, and overtime

- **With minimum lunch**. `Estimated checkout = start + net target + max(minimum lunch, actual or elapsed lunch)`. Before lunch, the estimate uses the configured minimum.
- **Without minimum lunch**. Before lunch and while still below target, an open full-day shift may estimate checkout using the configured lunch limit. After a lunch pair is recorded, if pre-lunch work was below target, checkout uses `lunch return + target − pre-lunch work`. During an open lunch it projects return at the later of `lunch out + lunch limit` and the current time. If the target was already achieved before lunch, the target-out time is `start + target`.
- **Half day**. `Estimated checkout = start + half-day target`.
- **Remaining work** is `max(0, target − net work)`. **Overtime** is `max(0, net work − target)` for a positive target. A completed record meets target when its net minutes reach the positive target. A live shift can reach target before checkout.

### Worked examples

Start at **09:00** with an **8h 20m** net target and a **45m** lunch setting. Assume all times are on the same date.

| Lunch taken | Always deduct | Checkout to meet target | Work at 18:05 |
|---|---|---:|---:|
| 13:00–13:30, 30m | On | 18:05 | 8h 20m |
| 13:00–14:00, 60m | On | 18:20 | 8h 05m |
| No lunch punches | On | 18:05 | 8h 20m |
| 13:00–13:30, 30m | Off | 17:50 | 8h 35m, including 15m overtime |

For the first row, the clock span is 545 minutes. Lunch out and return first remove 30 minutes. The minimum then removes the remaining 15 minutes, leaving 500 minutes. A half day starting at 09:00 meets its 4h 10m target at 13:10. For a cross-midnight example, **22:00 → 06:00** with a recorded **00:30–01:00** break gives **7h 15m** net with the 45-minute minimum and **7h 30m** with the minimum disabled.

## Undo a punch

After a guided punch or a **Now** action, select **Undo** within 12 seconds to restore the previous draft and saved shift. Undoing a checkout reopens the shift if it was open before. Switching tabs inside Punchly or checking for updates keeps the original deadline. A newer punch replaces the previous action. If another edit has changed the shift, review it in **Today**.

## How results are saved and shown

- **Today and Punch** use the same shift calculator. Drafts preserve entered punches between visits. A completed record stores its target, total, overtime, lunch duration, lunch deduction, and available lunch policy fields. Changing a default affects new and unfinished shifts. Completed records use the saved totals and policy. For older completed records without a minimum-lunch flag, the app uses the original actual-lunch rule.
- **Week** covers Monday through today on the device’s local calendar. It sums the entries' available work minutes, including valid work on open shifts and drafts. A shift that ends after midnight remains in its start-date week.
- **History** includes archived weekly reports and daily records, with search and attendance filters. Archived weekly reports keep their original totals. Their stored totals are not added again to Statistics.
- **Reports** can use **History search and filters** or their own period. A period export includes applicable saved entries, drafts, and derived named holidays. Timesheet formats use record totals and the selected change-log option. A PNG work chart uses completed shifts for the chosen export scope. Full JSON backups retain the audit log.
- **Import** validates structure and duplicate dates before writing. It recalculates completed daily records from their punches and saved policy. Open records and legacy weekly reports keep their recorded values. Merge protects dates with a local daily record or draft, even when the incoming checkout is newer. The preview counts these conflicts before you choose. Weekly archives use their record IDs. Replace uses a temporary recovery copy and verifies the result after writing.

[Storage and import source](https://github.com/Arvind595/Punchly/blob/main/js/storage.js) · [Report source](https://github.com/Arvind595/Punchly/blob/main/js/export.js)

## Statistics

Statistics classifies each calendar date in scope. A valid completed shift with punches is **Worked** or **Half day**. Punches with an incomplete or invalid shift fall under **Incomplete**. Leave and unworked holidays get their own categories. An empty scheduled workday is **No punch**. Other empty dates are **Day off**. A draft with all required punches and a valid checkout can qualify as completed for Statistics. Future dates are excluded from the metrics.

| Metric | Calculation |
|---|---|
| Total worked | Sum net minutes across completed full and half shifts. |
| Average per completed shift | Divide total worked by the number of completed shifts and round to the nearest minute. Each completed half day counts as one shift in the denominator. |
| Overtime | Sum positive minutes above each completed shift's valid target. Below-target shifts do not cancel overtime on other days. |
| Target achievement | Completed shifts meeting target ÷ completed shifts with a finite, positive target. The main KPI rounds the result to a whole percent. An explicit zero target is excluded. |
| Attendance breakdown | Count dates by status. Each segment or pie slice shows that category's share of dates, regardless of minutes worked. |
| Work insights | Find the longest and shortest completed shifts and the highest positive overtime day. Best and worst weeks use Monday-based totals from completed shifts inside the selected period. |

For example, one 500-minute shift meets a 500-minute target, a 250-minute half day meets a 250-minute target, and a 540-minute shift exceeds a 500-minute target. One other shift is still open. Statistics shows **21h 30m** worked, **7h 10m** average over three shifts, **40m** overtime, and **100%** target achievement. The open shift appears under **Incomplete**.

### Periods, charts, and comparisons

| Range | Chart buckets | Previous period |
|---|---|---|
| This week | One slot per day, Monday through Sunday. | The same weekdays through the matching day of the previous week. |
| This month | One slot per calendar day of the month. | The prior month through the matching day number, capped at its last day. |
| This year | January through December, one slot per month. | The prior year through the matching month and day. February 29 maps to February 28 in a non-leap year. |
| All time | Monthly totals, switching to yearly totals when the selection spans more than 24 calendar months. | No previous equivalent period. |
| Custom dates | Both dates count. Up to 31 days groups by day. Longer ranges group by month, switching to years beyond 24 calendar months. | The immediately preceding range of equal length when it fits the supported calendar. |

Future chart slots are empty. Past dates with no completed work contribute zero to totals. On daily charts, the seven-day trend averages completed shifts in the seven calendar days ending at each point. The chart can use completed shifts from before the selected start to seed that trend. Comparison values are **current minus previous**. Target-achievement changes are shown in percentage points, so 75% versus 60% is **+15 pp**. [Statistics source](https://github.com/Arvind595/Punchly/blob/main/js/statistics.js)

## Leave quotas and comp-off

Casual and sick leave start a new year at six days each. Unused earned leave carries forward, and previous years’ quotas and records remain available. You can update earned leave in quarter-day increments. A full-day entry uses 1 day and a half-day entry uses 0.5. Saved leave and future reservations count toward the quota. Scheduled calendar holidays are excluded, including any older reservation created for one. Uncategorized leave is tracked separately. An exceeded allowance displays the excess as **over quota**.

Comp-off is calculated from saved, completed holiday work against the **full-day target saved with the shift**. With a full-day target of 8h 20m, under 4h 10m earns zero, 4h 10m through 8h 19m earns 0.5 days, and 8h 20m or more earns 1 day. Work uses the same net minutes after lunch deductions as the timesheet.

Credits carry across years. Each comp-off leave date uses 1 day, or 0.5 for half-day leave, from the oldest credit that is still valid on the leave date. The expiry setting is optional. Use 0 to keep credits until used, or enter a number of calendar days from the earning date. For example, 1 day earned in December and 0.5 days reserved in January leaves 0.5 available when the credit is still valid. Dates uses the displayed year and Statistics uses the selected period’s end year.

## Mini timer and reminders

The mini timer uses the same net-work and estimated-checkout calculations. It computes elapsed minutes from the current local clock and the shift date each time it refreshes. The countdown displays `max(0, (checkout minute − current minute) × 60 − current seconds)`. Once the target is met while working, it displays seconds beyond target. The first minute is labeled **Target reached**, then **Overtime**. An open lunch shows **Lunch**. The app refreshes from the clock when it regains focus, so a stalled screen interval does not get added to worked time.

Scheduled punch reminders use the configured workday and punch state. A due check can fire during the scheduled minute or the following five minutes. Punchly keeps claim keys to avoid repeat alerts. Target reminders use the shift's target and net-work result. Android notifications use the browser's current snapshot, so updates depend on the app being allowed to run. Backup reminders use a seven-day interval since the latest recorded export or reminder and require data worth backing up. [Mini timer source](https://github.com/Arvind595/Punchly/blob/main/js/mini-timer.js) · [Reminder source](https://github.com/Arvind595/Punchly/blob/main/js/reminders.js)
