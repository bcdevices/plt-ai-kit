# pltutil Release Notes

Changes per version, newest first. Use these when an installed pltutil rejects an option or behaves differently than documented.

## pltutil v0.8

Source: `releases/pltutil/0.8/`

**pltutil v0.8.1**

Released 2026-12-09.

Added:

- pltutil report get accepts -report-save-dir, which saves the report as report-<UUID>.json in that directory, as the upload flow already does with -wait-report.
- pltutil report list shows one page of a project's reports that match a filter, with paging and -sort.
- pltutil report titles lists the test plan titles with a report in a date range, for use with -test-plan-title.
- pltutil report stats prints one page of raw chart rows (timestamp, pass/fail and failure step).
- pltutil report stats -summarize reads every report that matches the filter and prints throughput, yield and failure analysis as tables, per UTC day as well as overall. -jsonp prints the same numbers as one line of JSON.
- pltutil report stats -summarize -group day|week|month groups the per-period tables by UTC day, ISO week or calendar month.

**pltutil v0.8.0**

Released 2026-12-08.

Added:

- pltutil -h lists every subcommand with a one-line summary.

Fixed:

- Builds now report their version.

## pltutil v0.7

Source: `releases/pltutil/0.7/`

**pltutil v0.7.9**

Released 2026-12-04.

Added:

- Subcommands for the PLTcloud v3 API. Each has its own options and -jsonp. The existing upload options are unchanged. See Subcommands.

   - api-version and whoami: show the API version, and the organizations and projects your token can see.
   - release create|list|get|archive|restore, and release upload as another name for the existing upload. release create records a release from assets already in the project.
   - asset upload|register|list|url|archive|restore.
   - group list|create|update|delete|assign-plt|assign-release.
   - plt list|get|errors|reports|job|edit|remove|activate|activation-status|assign-group|clear-target. plt clear-target does the same as -clear-plt. plt activate activates an existing PLT by its activation code; it does not create one.
   - project get|create|update|delete|me.
   - report get|recent: read test reports for a release or a PLT.
   - debug-key, serial-settings, webhook, org, upgrade-request and system-constraints list.

- Organization commands take -o ORG or PLTCLOUD_ORG_UUID. If you belong to one organization, it is used by default.
- Project commands take -p or PLTCLOUD_PROJECT_UUID.
- Destructive commands, such as remove, delete, archive and plt job -op reset|update, ask for confirmation on a terminal. Without a terminal they refuse unless --yes is given.
- Webhook secrets and activation codes are read from files (-token-file, -header-value-file, -code-file), so they do not appear on the command line.
- The API token can be stored in a per-host token file, used when neither -t nor PLTCLOUD_API_TOKEN is set. See Token file.
- api-version and whoami print a WARN: line on stderr when the server's API version differs from the one this build was made for. The exit code is not changed.

**pltutil v0.7.8**

Released 2026-11-16.

Added:

- -reboot with -a makes auto-deploy restart the whole PLT. Without it, only the test controller is restarted.

**pltutil v0.7.7**

Released 2026-11-03.

Added:

- pltutil is now also published for macOS (x86-64)

Changed:

- macOS binaries are now signed with a Developer ID certificate and notarized by Apple.

**pltutil v0.7.6**

Released 2026-10-31.

Added:

- pltutil is now also published for macOS (ARM64) and Microsoft Windows (x86-64), and as a .zip package for generic Linux (x86-64 and ARM64).

**pltutil v0.7.5**

Released 2026-10-30.

Added:

- -pltserial and -pltmodel with -a deploy the release to one PLT instead of a deployment group. Both options must be given together, and need -f and -a.
- -clear-plt clears the direct release target of the PLT given by -pltserial and -pltmodel, so it falls back to its deployment group release. This can downgrade the PLT to an older group release. It uploads nothing.

Changed:

- -pltserial is zero-padded to 5 digits, so -pltserial 6 targets the PLT with serial number 00006.
- -pltserial and -pltmodel no longer require -wait-report. They still limit the reports that -wait-report waits for.
- -a is rejected before any network call unless it is given with -d, or with -pltserial and -pltmodel.
- -wait-report is now a flag that turns the wait on, and no longer takes a duration. The deadline moved to -wait-timeout (default 10 minutes).
- -wait-report long-polls the reports API instead of polling every 30 seconds, and starts before the deploy call, so a report that arrives right after deploy is caught.

Removed:

- -report-poll, which is no longer needed now that the wait is a long poll.

**pltutil v0.7.4**

Released 2026-10-28.

Added:

- -jsonp prints log lines and the -wait-report summary as JSON objects, for integration with coding agents and other tools.

Changed:

- Renamed the CLI tool to pltutil (was pltcloud). Update scripts and CI pipelines to call pltutil and install the pltutil package. See Renamed from pltcloud.
- Renamed the -model option to -pltmodel and the -serial option to -pltserial.

**pltutil v0.7.3**

Released 2026-10-26.

Added:

- -wait-report waits for the first new test report on the release, then prints it and exits.
- -report-save-dir saves the report as JSON.

**pltutil v0.7.2**

Released 2026-10-23.

Added:

- Release binaries for Linux, Windows, and macOS.
- Read the API token from PLTCLOUD_API_TOKEN when -t is not provided.

Changed:

- Upgrade the Go toolchain from 1.23 to 1.26.
- Upgrade golang.org/x/oauth2 from v0.24.0 to v0.37.0.

**pltutil v0.7.1**

Released 2025-06-05.

Added:

- -report-policy specifies report controls in a JSON or YAML file, and includes the policy file in uploads.

**pltutil v0.7.0**

Released 2025-04-04.

Added:

- -repeat deploys a release to a deployment group and automatically repeats test execution until failure.
