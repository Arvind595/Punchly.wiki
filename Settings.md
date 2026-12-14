# Punchly Settings

This guide covers Punchly v44. Check the version number next to the app name if a control or behavior differs.

Open **Settings** in the desktop navigation or under **More** on mobile. Settings are saved to the current browser profile. Use **Export settings** to copy them to another device, or **Export backup** to include attendance records.

## First launch

On a new profile or after a successful reset, Punchly opens the welcome screen. Annual leave defaults stay in memory until you finish or skip setup. Skipping saves the defaults or imported preferences. Existing profiles keep their settings.

## Appearance

| Setting | What it controls |
|---|---|
| App theme | **Match device** follows the operating system’s light and dark preference. The light themes are Periwinkle, Ocean, Mint, Peach, Berry, Marigold, Champagne, and Lavender. The dark themes are Midnight, Lagoon, Ember, Graphite, and Forest. The AMOLED group includes Lavender, Blue, Teal, Rose, Amber, and Silver. The default is Periwinkle. |
| Font | Choose System, Manrope, Arial, Trebuchet MS, Georgia, Courier New, Times New Roman, Calibri, Playpen Sans, Nunito, Comic Neue, Itim, Mali, Delius, Handlee, Fredoka, or Sora. Punchly defaults to Manrope. Bundled fonts work offline, and system font choices use the fonts available on your device. |
| Compact mode | On by default. Reduces secondary detail around Punch and Today, and shows only the attendance legend colors used in the selected month. Turn it off to see the full legend and expanded detail. Use **Show shift details** in Today to expand the editor while keeping Compact mode on. |
| Mobile haptics | On by default. Uses short vibrations for presses on supported touch devices. Browser and device settings control vibration availability. |
| Sound effects | On by default. Plays cues for actions such as punching, saving, and errors. Browsers generally require a tap or key press before allowing audio. Device alerts use separate permission. |
| SFX volume | Adjusts app audio from 0% to 100%. The default is 70%. |
| Typing sounds | Off by default. Adds a typing cue when in-app audio is enabled. |
| Motion | Follows your device’s reduced-motion setting automatically. |

## Profile

| Setting or action | What it controls |
|---|---|
| Display name | Appears in the app and on reports. A blank profile can use a device name until you enter your own. Punchly may prompt for a name before exporting a report. |
| Employee ID, employee email, role, department | Optional details used in report headers. They are stored in this browser and included in settings exports and backups. |
| Profile icon | Choose Fox, Whale, Fern, Coffee, Orbit, or Initials. Initials come from your display name. |
| Choose photo | Pick a JPEG, PNG, or WebP up to 5 MB. Use zoom and horizontal or vertical positioning to crop it, then choose **Use photo**. Punchly saves a small local JPEG thumbnail. |
| Remove photo | Returns to the selected profile icon. |
| Save profile | Applies the name, employee details, and icon. |
| Delete profile | Clears the saved profile and photo after confirmation. Attendance records and other preferences stay in the browser. |

## Tracking defaults

| Setting | What it controls |
|---|---|
| Daily work target | The full-day net working time. The default is 8h 20m and excludes lunch. A half day uses half the target, rounded up to the next minute when needed. |
| Lunch limit | The expected lunch length in minutes. The default is 45. It helps estimate checkout and flag long breaks. |
| Always deduct at least the lunch limit on full days | On by default. With a 45-minute limit, a 30-minute break deducts 45 minutes and a 60-minute break deducts 60. Turn it off to deduct actual break time on full days. Half days have no lunch deduction. New and unfinished shifts use the current setting, while saved completed shifts keep their recorded policy. |
| Time format | Choose 12 hour or 24 hour for clock labels. The default is 12 hour. |
| Starting history range | The initial range for History and Statistics. Choose This week, This month, This year, or All time. The default is This week. Change the range on either page for a specific review. |
| Default workdays | Monday through Saturday are selected by default. A selected Sunday is a normal workday unless it is a named holiday or recorded as leave or holiday. The first and third Saturdays stay scheduled holidays. Use **Work this holiday** on an off day to start a shift deliberately. Workdays also affect the missing-punch statistics and timed reminders. |
| Save preferences | Applies these settings to the app. |

## Reminders and Android mini timer

| Setting or action | What it controls |
|---|---|
| Punch in | A daily reminder to start work when a punch is due. Leave it blank to turn it off. |
| Lunch out and lunch return | Separate times for the two lunch punches on applicable shifts. Leave either blank to turn that reminder off. |
| Punch out | A reminder to end an active shift. Leave it blank to turn it off. |
| When the work target is reached | An alert when recorded work reaches the daily target. It is off by default. |
| Show timer in notifications | On Android, shows the active shift in the system notification panel with the current state, estimated target out, and time remaining. It is off by default. The **Show timer in notifications** button on Punch can enable it and post an active shift again after dismissal. |
| Target-out reminder | On by default for the Android timer. Alerts once when the active shift reaches the target. |
| Overtime notification | Off by default. Alerts once when the Android timer enters overtime. |
| Enable device alerts | Requests browser notification permission. If blocked, allow Punchly through the browser’s site settings and Android’s notification settings. On Android, tapping a timer notification returns to Punch. The system can keep the notification visible when minimized, and updates can pause if the browser suspends the app. |
| Save reminders | Applies the reminder times and timer options. Timed reminders follow Default workdays. |

## Desktop mini timer

| Setting | What it controls |
|---|---|
| Always on top | On by default. Tries to open the timer in a floating window on supported desktop browsers. Turn it off to bring the timer back into Punchly. |
| Opacity | Sets the timer display from 50% to 100%. The default is 100%. Use **Save opacity** to apply the change. |

Open **Mini timer** in the desktop toolbar. It follows your app theme and shows the current shift state, worked time, target out, and countdown or overtime. Click the timer heading to return to Punch.

## Data and backups

### Storage usage

**Storage usage** in **Settings → Data & backups** shows two figures.

- **Punchly saved data** measures the encoded size of Punchly’s local browser data, including records, drafts, preferences, and the saved profile.
- **Site storage estimate** is the browser’s estimate for the site. It can include cached offline files and data from other apps on the same origin.

Downloaded files and folder backups are outside these measurements. The site estimate is unavailable in browsers that cannot report it.

| Action | What it does |
|---|---|
| Export backup | Creates a compact JSON file with attendance, drafts, change logs and preferences. Choose optional password protection and keep the password for restore. The timestamp records file handoff. Verify the file was saved. |
| Export settings | Downloads preferences and profile details without the attendance history. |
| Import backup | Reads a Punchly JSON file. **Merge** keeps your local shift or draft on overlapping dates. Review the preview before importing. A saved shift from the file cannot overwrite an active local draft. **Replace** restores the records and preferences from the file. A settings-only import applies preferences while keeping records. |
| Download recovery data | Available when Punchly detects storage problems or a pending restore. It downloads the original saved data for recovery. |
| Restore recovery copy | Restores the temporary pre-import copy when available. Use it to recover from an interrupted restore. |
| Reset Punchly | Clears local records, drafts, profile, and preferences. Includes any pending recovery copy. Review the steps below first. |

### Backup size and conflicts

Manual and weekly folder backups share a **10 MiB** limit on the compact JSON before encryption. An encrypted file can be larger on disk. Punchly stops oversized exports before delivery and keeps the previous backup timestamp. Keep your existing backup, save reports for reference, and try a smaller profile photo before retrying.

For example, if you punched in at **10:30 AM** and a backup has a **9 AM–6 PM** shift for that date, **Merge** keeps 10:30 AM. Exporting and restoring the merged data keeps that punch. Choose **Replace** only when you want the file to replace local data.

### Before resetting

1. In **Data & backups**, choose **Reset Punchly**. Save a backup first. If a previous restore was interrupted, choose **Download recovery copy** to preserve the pending snapshot. Keep this file private.
2. Type `CONFIRM` and review the final Yes or No prompt. Choose **No** to keep your records.
3. After **Yes**, Punchly checks that the configured backup folder is disconnected before clearing local data. A failed disconnect stops the reset. A successful reset removes the pending recovery copy and returns to setup. Files already saved in your folder remain on disk.

Punchly reminds you about backups after a week with no recent backup or reminder. Clearing browser storage or switching profiles can make local records unavailable. Attendance is stored on the device and does not sync automatically.

## Install, updates, and support

| Setting or action | What it does |
|---|---|
| Install Punchly | Opens the browser's install prompt when available, or explains where to find the install command. The hosted app supports offline caching after a successful online visit. |
| Desktop shortcuts | Alt+1 records morning in, Alt+2 lunch out, Alt+3 lunch return, and Alt+4 evening out. Use **Undo** within 12 seconds. Switching app tabs or checking for updates keeps the original deadline. |
| What’s New | Shows the five latest releases. After a version increase, the release dialog shows the version transition and current highlights. |
| Update ready | Choose **Reload** when convenient. A new build can keep the same version number. Same-version updates skip the release popup. If the offline update is still preparing, retry shortly. |
| About and help | Explains Punchly’s features, privacy, open-source license, and the app’s basic workflows. Hosted traffic totals describe the website and are separate from your attendance data. |
| Report an issue or Request a feature | Opens an email draft for you to review and send. The optional device and browser details help diagnose the issue. |
| Invite a friend | Shares or copies the public install link. |

### Device and app usage

Open **Settings → About & help** for Punchly v44’s usage readings.

| Reading | What it measures |
| --- | --- |
| Device | The model or general device label available to the browser. |
| Average RAM estimate | The mean of available JavaScript heap samples, taken when Punchly enters the foreground and every five seconds while visible. The browser can report heap memory shared with other tabs. |
| Average CPU proxy | The share of foreground session time spent in this page’s main-thread tasks that run for at least 50 ms. This is a browser estimate of app activity. |

The averages cover the current page session. Sampling pauses while the page is hidden, and reloading starts a new session. Unsupported readings show as unavailable. Samples stay in page memory.

[Storage and device implementation notes](https://github.com/Arvind595/Punchly/blob/main/docs/HANDOFF.md#storage-and-device-diagnostics)

Visit the [Punchly repository](https://github.com/Arvind595/Punchly) for the full user guide and change history.
