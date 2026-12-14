Welcome to the Punchly wiki. The v44 guides cover the [new PDF timesheet](https://github.com/Arvind595/Punchly/wiki/Exporting-PDF-timesheets), [storage usage](https://github.com/Arvind595/Punchly/wiki/Settings#storage-usage), and [device and app usage](https://github.com/Arvind595/Punchly/wiki/Settings#device-and-app-usage).

## v44 maintenance update

The [December 14 maintenance build](https://github.com/Arvind595/Punchly/commit/9d394ac) keeps the app at **v44**. Existing records and backups need no conversion.

| What changed | Where to look |
| --- | --- |
| Clean profiles and reset profiles see the welcome screen. | [First launch](https://github.com/Arvind595/Punchly/wiki/Settings#first-launch) |
| Undo stays available for 12 seconds across app tabs and update checks. | [Correct a punch](https://github.com/Arvind595/Punchly/wiki/How-Punchly-calculates-time#undo-a-punch) |
| Merge protects active drafts. Backups use compact JSON and check the restore limit before delivery. | [Data and backups](https://github.com/Arvind595/Punchly/wiki/Settings#data-and-backups) |
| Reset removes pending recovery data and checks that the backup folder has disconnected. | [Before resetting](https://github.com/Arvind595/Punchly/wiki/Settings#before-resetting) |
| Punchly can offer an update even when the version still reads v44. | [Build verification](https://github.com/Arvind595/Punchly/wiki/Developer-and-tester-commands#verify-a-maintenance-build) |

Developers can find the draft cache, expanded type checks and automated Chrome test in the [maintenance changelog](https://github.com/Arvind595/Punchly/blob/main/docs/developer-changelog/v35-v44.md#v44-maintenance).

## Guides

- [Settings reference](https://github.com/Arvind595/Punchly/wiki/Settings)
- [Developer and tester commands](https://github.com/Arvind595/Punchly/wiki/Developer-and-tester-commands)
- [How Punchly calculates time](https://github.com/Arvind595/Punchly/wiki/How-Punchly-calculates-time)
