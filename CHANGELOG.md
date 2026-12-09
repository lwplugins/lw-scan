# Changelog

## [1.4.8] - 2026-12-09

### Changed
- Tested up to WordPress 7.2.
- Development dependencies updated for open security advisories (build tooling only; the plugin code and the admin build are unchanged).

## [1.4.7] - 2026-10-03

### Fixed
- The admin Docs link now opens the plugin's page on docs.lwplugins.com, in Hungarian for Hungarian admin users.

## [1.4.6] - 2026-09-26

### Changed
- Requires WordPress 6.6: the React settings screen needs the react-jsx-runtime script that WordPress registers from 6.6.
- The LW Plugins overview page is now a searchable table showing each LW plugin's status and version, with one-click activation for installed plugins; it always uses the newest version shipped by any active LW plugin.

### Fixed
- LW Site Manager's MCP server now lists this plugin's abilities (they were only reachable through REST).

## [1.4.5] - 2026-09-25

### Changed
- E-mail notifications are off by default on a new install; switch them on from the Notifications tab or with `wp lw-scan notify enable`. A site that was already mailing keeps doing so, including an older install that never saved the setting.

## [1.4.4] - 2026-09-25

### Fixed
- Newly published vulnerabilities could take up to a day to show up: each plugin's, theme's and core's vulnerability list was cached for 24 hours. The cache now lasts one hour, matching the backend's hourly sync.
- Starting a scan by hand (Scan tab, WP-CLI or the Site Manager ability) now drops the cached vulnerability lists first, so a manual scan always checks against the latest data. Scheduled scans keep using the hourly cache.
- A vulnerability finding's details showed the Wordfence Intelligence copyright notice but not the license text the record is shared under, which the license requires every copy to include. The details now show the notice and the license verbatim from the record, with a link to the license terms. The record link is now labelled "Vulnerability record".
- `wp lw-scan findings` and `wp lw-scan run` now carry the Wordfence Intelligence attribution for vulnerability findings: JSON rows get `reference`, `copyright`, `license` and `license_url` fields; table and CSV rows get a `reference` column, and the copyright notice and license text are printed once after the output (after a table on STDOUT, after CSV on STDERR so the CSV still parses).
- The notification e-mail's line for a vulnerability no longer quotes the vulnerability record's title. It now names the package, the installed version and the version to update to ("Elementor Website Builder 4.3.0: known vulnerability, update to 4.3.2", or "no fixed version yet"), and points to the Findings tab for details and sources. The e-mail carries no third-party record or license text.

## [1.4.3] - 2026-09-25

### Fixed
- Notices from themes and other plugins (for example a theme's purchase-code or recommended-plugins notice) showed above the LW Scan screen when no other LW plugin was active. They are now kept off every LW Plugins screen, whatever their markup.

## [1.4.2] - 2026-09-24

### Added
- Hungarian (hu_HU) translation, and a fresh `lw-scan.pot` template covering the React admin.

### Fixed
- The React admin now loads its translations from the plugin's own `languages/` folder, so it is no longer left in English.
- The Health tab's checks list and the Scan tab's live feed show label, detail and status in aligned columns instead of running together.
- The status badges in the checks list are translatable (OK, Warning, Critical, Info) instead of the raw status code.

## [1.4.1] - 2026-09-24

### Fixed
- The admin screen fills the whole content area again: it no longer sits inside the core `.wrap` box, whose margins kept it off the screen edges.

## [1.4.0] - 2026-09-24

### Added
- A new admin interface built with WordPress's own React components: a side navigation, a top bar with Save (and Cmd/Ctrl+S), loading placeholders instead of blank pages, and a layout that works on phones.
- The Scan tab follows a running scan live (phases, progress, time left, findings so far) and starts, stops and resumes without page reloads.
- The Findings tab loads page by page from the server with filter chips (with counts), search, per-row and bulk actions, and a details window with the matched code.
- A confirmation before rebuilding the file index.
- A REST API (`lw-scan/v1`, administrators only) behind the new interface.

### Fixed
- Saving the Settings tab no longer empties the notification recipients, and saving the Notifications tab no longer empties the excluded paths.

### Changed
- The admin notice is off by default; switch it on from the Notifications tab. A site that already saved the setting keeps what it chose.
- `wp lw-scan notify` has a one-line description in `wp help`.

### Removed
- The classic admin screens and their AJAX and admin-post handlers. Links to the old `?tab=` addresses keep working.

## [1.3.0] - 2026-09-20

### Added
- A Notifications tab: the e-mail switch (Off / New alerts only / New alerts + review items), the recipients, a per-e-mail item cap (10 / 20 / 50 / All), the admin notice and a "Send a test e-mail" button.
- `wp lw-scan notify` WP-CLI command — `status`, `enable`, `disable`, `level`, `recipients`, `limit` and `test`.

### Changed
- E-mail can be switched off entirely. Off stops the failure-streak warning too.
- A new-findings e-mail lists at most 20 items by default and links to the Findings tab for the rest; the subject still carries the true total.
- The first completed scan on a site is a baseline: it records what is already there and sends no e-mail. A site that has scanned before keeps mailing exactly as it did.
- The recipients field says which address is used when it is left empty.
- The notification settings moved off the Settings tab onto the new one.

## [1.2.1] - 2026-09-19

### Changed
- The distributed ZIP no longer carries Composer's generated autoloader or the install-time `composer/installers` package — the plugin now ships its own small PSR-4 autoloader. Composer installs are unaffected.

## [1.2.0] - 2026-09-19

### Added
- `wp lw-scan endpoint` WP-CLI command — `url`, `enable`, `disable`, `rotate`, `ttl` and `status` for the status endpoint from the terminal.

## [1.1.0] - 2026-09-19

### Added
- A Status tab and a secret-keyed, read-only status endpoint (`/wp-json/lw-scan/v1/status/<key>`) that publishes the `lw_scan` status check for external monitoring, on by default.

## [1.0.0] - 2026-09-17

### Added
- File scanning with a compact signature pack — hash, literal and regex layers, with the content type detected from the file itself.
- Signatures arrive as a compact pack built by the signature service; scanning keeps them in about 6 MB of memory (4 MB for the pack, 2 MB more once a finding has to be named).
- Optional PHP heuristic layer for obfuscation, dynamic execution and disguised uploaders.
- Integrity checking against the official wordpress.org checksums, so unmodified core, plugin and theme files skip the expensive layers.
- Database scanning of options, posts, post meta, user meta, users and database triggers.
- Vulnerability matching for installed plugins, themes and WordPress core.
- Scheduled scans (hourly, daily, weekly) with catch-up for missed schedules, and a resumable, budget-aware runner.
- Admin screen with Scan, Findings, Settings and Health tabs, live progress and acknowledge / ignore / reopen actions.
- Email notification and admin notice for new alerts, plus a failure-streak warning for scheduled scans.
- WP-CLI commands: run, status, findings, ack, ignore, reopen, bundle, index, stop.
- Four `lw-scan/*` abilities for the WordPress Abilities API and an `lw_scan` HelloPack status check.
- Uninstall removes the options, the scan tables and the `wp-content/lw-scan` directory.
