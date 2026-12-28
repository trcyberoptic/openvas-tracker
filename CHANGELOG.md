# Changelog

User-facing changes per release. The release workflow publishes the section of the tagged version as the GitHub release notes and fails if it is missing.

## v2.4.7 - 2026-12-28

### Security
- **es-toolkit updated to 1.54.0** (was 1.45.1). Fixes GHSA-mc5p-3gj7-h877 / CVE-2026-144776 (high): code injection through a crafted template string passed to the `template` function. The tracker was not exposed: es-toolkit is only a dependency of the chart library Recharts, which does not use that function. The update closes the open Dependabot alert.

### Upgrade
- No database migration and no configuration change.

## v2.4.6 - 2026-12-21

### Security
- **The .deb package installs its files as root.** Up to v2.4.5 the package was built without `--root-owner-group`, so the binary `/usr/local/bin/openvas-tracker`, the systemd unit `/lib/systemd/system/openvas-tracker.service` and `/usr/share/openvas-tracker/` belonged to uid 1001, the build user. On most Debian systems uid 1001 is the second human account, and that account could replace the binary or the unit and so gain root. Installing this release fixes the files, and the package now also resets `/usr/share/openvas-tracker/` to root, because dpkg leaves the owner of an existing directory unchanged.
- **Vite updated to 8.4.4** (was 8.3.5). Fixes GHSA-p4f5-76q4-ffq7 (critical): a Vite development server reachable over the network allowed remote code execution. This only affects `npm run dev` with the dev server exposed to the network; the released package contains no Vite and no dev server. Vite also builds the bundled web interface, which now comes from Rolldown 1.5.1 instead of 1.2.15.

### Upgrade
- No database migration and no configuration change. To check an existing install before upgrading: `dpkg -L openvas-tracker | xargs stat -c '%u %n' | grep '^1001'`.

## v2.4.5 - 2026-12-15

### Security
- **Built with Go 1.26.12.** With Go 1.26.10, govulncheck found six Go standard library advisories reachable from the tracker's code. Among them: crafted `Content-Type` or `Content-Disposition` headers could cause excessive memory allocations when the server parses form or multipart requests (GO-2026-7037, GO-2026-7039), and an HTTP/1 server could crash from a header race when a request body exceeds its size limit (GO-2026-6859). With 1.26.12 govulncheck reports no vulnerabilities.
- `golang.org/x/net` updated to v0.64.0 and `golang.org/x/crypto` to v0.60.0 (GO-2026-7051, GO-2026-7052).
- **React Router updated to 8.5.1** (was 8.3.0). Fixes seven advisories, three of them high, among them a ReDoS in route matching (GHSA-x8j4-g9rr-8j87). Most of them concern server-side rendering or React Router's framework mode; the tracker only uses client-side routing in the browser.
- The frontend build tools use `cross-spawn` 7.1.2, `minimatch` 11.0.10 and `zod` 4.6.7. They only run during development and the release build and are not part of the shipped app.

### Upgrade
- No database migration and no configuration change.

## v2.4.4 - 2026-11-10

### Security
- **Excel library excelize updated to v2.11.1.** This release fixes 16 advisories, among them GHSA-fq3v-74gv-27gm (high: a crafted workbook can hang the process or exhaust its memory). All of them need a crafted workbook as input. The tracker only writes new workbooks for the Excel report and never opens an uploaded one, so it was not exposed. The update closes the open Dependabot alert.

### Upgrade
- No database migration and no configuration change.

## v2.4.3 - 2026-11-05

### Security
- **Web framework Echo updated to v4.16.3.** Fixes 12 advisories, among them a critical one (rejected WebSocket upgrades could bypass route-level access checks, GHSA-cxf3-9h37-7rr8) and unbounded memory use when decompressing request bodies (GHSA-h7wr-284f-5qvc). The tracker already sets its own client-IP rule (`X-Forwarded-For` only from a proxy on the same host), so the changed IP and scheme defaults in this Echo release do not change its behavior.
- **Built with Go 1.26.10.** Go 1.26.9 still trusted a set of compromised intermediate certificates (GO-2026-6809). This matters wherever the tracker verifies TLS certificates: LDAP over `ldaps://`, the mail relay and the GitHub release check.
- `golang.org/x/net` updated to v0.62.0 (two HTML parser fixes, not reachable from the tracker's code).
- The frontend build tools use `minimatch` 11.0.4 (denial of service via crafted glob patterns, GHSA-g3hv-75wg-m249). This only affects linting during development; minimatch is not part of the shipped app.

### Upgrade
- No database migration and no configuration change.

## v2.4.2 - 2026-11-05

### Fixed
- **Scan Comparison only compares runs of the same GVM task.** With several scan tasks (e.g. one for `10.9.1.0/24` at 21:00 and one for `10.10.0.0/20` at 22:00), the page preselected the 21:00 scan as "previous" for the 22:00 scan, so almost every finding showed up as "host not scanned". The tracker now stores the GVM task with each OpenVAS import and shows the task name in the scan name (`OPENVAS Import <task> <start time>`). "Previous Scan" lists only older scans of the same task.

### Upgrade
- Database migration 027 runs automatically on startup.
- Scans imported before this version have no task. They are compared only with each other until they are assigned one; the next run of each task starts a new series.

## v2.4.1 - 2026-10-23

### Fixed
- **Scans that ran no vulnerability tests are no longer imported.** When the Greenbone scanner fails to load its tests (seen on 2026-10-22 after a restart of `ospd-openvas`), GVM still finishes the scan as "Done", but the report holds nothing except one "Hostname Determination Reporting" result per host. The tracker imported such a report like a normal scan, so every open ticket on the scanned hosts counted as "not found any more" and moved to `pending_resolution` - after three such scans they would have been closed as fixed. The tracker now rejects a report whose results all come from a single test (HTTP 400, logged as `import rejected: ...`). The fetch script skips it with a warning and continues with the other reports.

### Known limits
- A report that was filtered down to a single test before a manual upload is rejected as well.

## v2.4.0 - 2026-10-19

### Changed
- **Reports from all scan tasks are imported.** Every GVM alert now imports each task's latest finished report that the tracker doesn't have yet, oldest first. Before, an alert imported only the report with the newest start time, so with several tasks running at the same time a report could be skipped without notice ([#52](https://github.com/trcyberoptic/openvas-tracker/issues/52)).
- **No double imports.** The tracker stores the GVM report ID with each scan and answers a repeated upload of the same report with `409 Conflict`.
- **Outdated reports are skipped.** A report that ended before the newest imported one is not imported, so old results can't reopen tickets that newer scans already closed.
- Greenbone feed versions are now updated on every alert, also when there was no new report.

### Upgrade
- Database migration 026 runs automatically on startup.
- The fetch script is not part of the .deb. After installing the package, copy `deploy/openvas-tracker-fetch-latest` to `/usr/local/bin/` (`deploy/install.sh` does this). The new script needs this tracker version, so update the tracker first.

### Known limits
- Only each task's last finished report is considered. If a task finishes again before its previous report was imported, the older report is skipped.
