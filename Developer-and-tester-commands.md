# Developer and tester commands

Run app commands from the Punchly repository root. Use Node.js 24 or later and Git. Python is needed only for the optional static-server command. On Windows PowerShell, use `npm.cmd` in place of `npm` if script execution blocks `npm.ps1`.

[Settings reference](https://github.com/Arvind595/Punchly/wiki/Settings) · [Calculation guide](https://github.com/Arvind595/Punchly/wiki/How-Punchly-calculates-time) · [Maintainer handoff](https://github.com/Arvind595/Punchly/blob/main/docs/HANDOFF.md)

## Set up and run

| Command | Use |
|---|---|
| `git clone https://github.com/Arvind595/Punchly.git` | Create a fresh source checkout. |
| `cd Punchly` | Enter the repository. |
| `git status --short --branch` | Check the branch and see local changes before editing or publishing. |
| `node --version` and `npm --version` | Confirm the runtime and package manager. |
| `npm ci` | Install the exact versions in the lockfile. Run this in a fresh checkout or when dependencies are missing. |
| `python -m http.server 8000 --bind 127.0.0.1` | Serve the current checkout on [localhost:8000](http://127.0.0.1:8000/). On Windows, `py -m http.server 8000 --bind 127.0.0.1` also works when the Python launcher is installed. Stop with Ctrl+C. |
| `npm run preview:date -- 25-12-2026 18:00` | Launch a separate localhost preview starting at 6 PM on Christmas Day. Open the printed URL. |

Opening `index.html` directly gives a quick browser-only check. Use localhost or HTTPS for installation, offline caching, and browser permission tests.

## Test with a different date

```sh
npm run preview:date -- 24-11-2026 09:05
npm run preview:date -- 25-12-2026 18:00
npm run preview:date -- 2027-03-26
```

The preview accepts `DD-MM-YYYY` or `YYYY-MM-DD` and an optional 24-hour `HH:MM` time. The default time is `09:00`. The displayed clock runs forward from the chosen start. Each process chooses its own localhost port, so a new preview normally starts with separate browser data. Export a fixture backup if you want to move a test shift between previews.

- **November 24** is useful for the large Statistics fixture and its open draft.
- **December 25** checks the named holiday, **Work this holiday**, and the evening artwork.
- **March 26, 2027** checks the Good Friday optional-leave entry in the bundled holiday file.
- **Birthday artwork** uses the same date preview. Set the preview profile's birthday to the chosen month and day, then open Punch. Verify the appropriate `morning.webp`, `afternoon.webp`, `evening.webp`, or `night.webp` when that artwork is available.

Use synthetic records in the preview. Use a separate browser profile or origin for fixture imports, **Replace**, and reset tests. [Synthetic backups and expected cases](https://github.com/Arvind595/Punchly/tree/main/test-data)

## Run checks

| Command | What it does |
|---|---|
| `npm test` | Run the Node regression suite. |
| `npm run test:browser` | Launch installed Chrome in an isolated profile and mobile viewport. Test fresh setup, skip, reload, punch, tab change, update check, Undo, and reset with pending recovery data. |
| `npm run preflight` | Run type checks, build, release synchronization, Node and browser tests, release verification and local link checks. This writes generated files. |
| `node --test tests/lunch-policy.test.mjs tests/statistics.test.mjs` | Run the work target, lunch, and Statistics tests. |
| `node --test tests/holidays.test.mjs tests/service-worker.test.mjs` | Check calendar parsing, artwork selection, and offline behavior. |
| `node --test tests/storage-recovery.test.mjs tests/export-roundtrip.test.mjs tests/export-change-logs.test.mjs` | Check backup validation, recovery, and report exports. |
| `node --test tests/reminders.test.mjs tests/mini-timer.test.mjs tests/mobile-timer.test.mjs` | Check reminder permission, duplicate alerts, countdowns, and Android notification state. |
| `node --test --test-name-pattern="overnight" tests/*.test.mjs` | Select matching test cases by name. |
| `npm run typecheck` | Check the TypeScript sound code and preview, then run the JavaScript checks. |
| `npm run typecheck:js` | Keep strict checks on the original modules and check all browser scripts, the Excel worker and the service worker with their respective types. HTML IDs and sound declarations are generated under `node_modules/.cache`. |
| `npm run build` | Regenerate the checked-in UISFX browser bundle at `vendor/punchly-sounds.js`. |
| `npm run format` | Apply the repo's Prettier settings to the sound source, its test file, and `package.json`. This command writes files. |
| `npm run release:sync` | Regenerate release metadata after changing app files, holiday configuration, or artwork. |
| `npm run release:check` | Verify generated files, vendor integrity, asset limits and the holiday calendar. |
| `npm run links:check` | Check local paths and HTML anchors from the files covered by the link checker. |
| `npm run links:check -- --external` | Include public links in the check. Requires network access. |
| `git diff --check` | Find whitespace errors in the working changes. |
| `git log -5 --oneline` | Find recent commit IDs for release notes or deployment verification. |

The browser test uses Playwright Core and a temporary localhost server. Run `npm ci` first. Installed Chrome is the default. For Edge in PowerShell, set `$env:PUNCHLY_BROWSER = 'msedge'` before testing. A simulated viewport cannot verify Android notifications or iOS background suspension.

## Prepare a release

For a numbered release, set the version in `release.json`. For a maintenance build, keep the current version. Record user-visible changes in `CHANGELOG.md`. The commands below regenerate the HTML markers, asset URLs, worker, `version.json` and `deployment-manifest.json` before testing.

```sh
npm ci
npm run typecheck
npm run build
npm run release:sync
npm test
npm run test:browser
npm run release:check
npm run links:check
git diff --check
```

Review the generated changes before committing. A clean-check run uses `release:check` to detect stale files. If it reports generated files as stale, run `release:sync` in development and include the regenerated files in the change.

| Command | Use |
|---|---|
| `npm run release:notes` | Print release notes from commits since the latest tag. In a checkout without tags, it uses up to 20 recent non-merge commits. |
| `npm run release:notes -- 1425471` | Generate notes from a specific starting commit. Substitute the relevant tag or commit for your release. |
| `npm run release:notes > generated-changelog.md` | Save generated notes to a file for review. |

After publishing, check **Project checks**, the **Pages build and deployment** run, and the version shown by the live app. The Project checks run archives a `punchly-site-<commit>` artifact for pushes to `main`. Record the last Pages commit that passes the live smoke test so it can be used for rollback. [GitHub Actions](https://github.com/Arvind595/Punchly/actions) · [Live app](https://arvind595.github.io/Punchly/)

## Verify a maintenance build

The app version and build ID answer different questions. For the [December 14 v44 fixes](https://github.com/Arvind595/Punchly/blob/main/docs/developer-changelog/v35-v44.md#v44-maintenance), the version was `44` and the tested build was `bdf635ee8297`. Later v44 builds may have different IDs.

```sh
node -p "JSON.stringify(require('./version.json'))"
curl -fsS https://arvind595.github.io/Punchly/version.json
```

Compare both fields after deployment. To check the currently open page, run the following in its DevTools console.

```js
document.querySelector('meta[name="punchly-build"]').content
```

A different build with the same version offers **Reload**. A controlled page waits for the matching service worker. The worker verifies both markers before caching the page. The release highlights dialog appears only on version changes. An older v44 installation that predates build IDs may need closing and reopening online to pick up the first update.

## Browser and deployment checks

- **Shift math**. Try the 30-minute and 60-minute lunch examples from the calculation guide. Repeat with minimum lunch disabled, then save a completed shift and change the default. Check that the saved shift still shows its saved calculation.
- **Draft conflict**. In an isolated profile, punch in at 10:30 AM. Merge a synthetic backup with a completed 9 AM–6 PM shift on the same date. Check that the preview preserves the date. Export, then Replace in another test profile. The draft should still show 10:30 AM.
- **Draft cache**. Open two tabs on the same preview origin. Save a draft in one and confirm the other reads the new punch. Writes, restore, recovery, reset and cross-tab storage events invalidate cached drafts. Failed writes must leave the previous punch intact.
- **Reset**. Check that a pending recovery snapshot can be downloaded before confirmation. A failed folder disconnect must stop reset. After a successful reset, verify setup opens and the recovery copy is gone.
- **Overnight and Undo**. Record or import an overnight shift, reload between punches, and check the next-day checkout label. Switch to Week and check for updates within 12 seconds. Undo an accidental checkout and confirm the shift reopens. Two rapid taps on the Punch dial should record at most one punch.
- **Stats and reports**. Import the large test fixture, try weekly, monthly, yearly, all-time, and custom ranges, and compare charts with exported CSV or Excel. Check that an open shift can change Week while staying out of the completed Statistics totals. Toggle **Include change logs** before exporting.
- **Calendar**. Try a scheduled Sunday, a Sunday enabled in Default workdays, a first or third Saturday, a named holiday, and an optional holiday. Test how a holiday with punches is reported. Verify you cannot reserve leave on a calendar holiday. Export .ics with the weekend checkbox off and on, and check that the optional weekend series use recurrence rules.
- **Storage and offline**. Export plain JSON and verify Merge and Replace in a test profile. Try a malformed or duplicate-date file and check that existing records survive. Also test an encrypted export with both correct and incorrect passwords. In an isolated folder, verify that encryption persists across a browser reload and the ninth managed backup rotates out the oldest one. Load the localhost or hosted app online once, then reload offline and verify records and core views.
- **Updates and notifications**. Check that an available update offers **Reload** and leaves the current view open. Test notification permissions in the browser and on the device. Android's notification timer may stop updating when the browser suspends Punchly.
- **Responsive layout**. Test desktop and a narrow mobile viewport, and enable reduced motion. Check Settings navigation, the mobile More menu, long History entries, and trackpad or touch chart interactions.

Optional read-only inspection in DevTools on the app's top-level frame. Use a test profile.

```js
PunchlyStorage.diagnostics()
PunchlyStorage.getHistory().length
PunchlyStorage.getDaily('2026-11-24')
PunchlyStorage.lastBackup()
```

For the live public analytics, fetch the aggregate endpoint. On Windows PowerShell use `curl.exe`.

```sh
curl -fsS https://punchly-traffic.punchly-traffic.workers.dev/stats
```

The Cloudflare setup guide documents the maintainer-only Worker commands, secret names, and deployment process. [Web Analytics setup](https://github.com/Arvind595/Punchly/blob/main/docs/WEB-ANALYTICS.md)
