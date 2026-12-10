# pltutil Subcommands

Subcommands that manage PLTcloud resources: releases, assets, deployment groups, PLTs, projects, test reports, debug keys, serial numbers, webhooks and organizations. Common behavior, then each subcommand's usage.

## pltutil CLI

Source: `pltutil/`

pltutil is the PLTcloud command line tool. It uploads files as a project release and can trigger deployment and test plan execution on the PLTs in a deployment group, or on a single PLT. Its subcommands manage releases, assets, deployment groups, PLTs, projects, reports and organizations. Run it from a terminal, a CI pipeline (`pltcloud/continuous-integration/`), or a coding agent.

See the release notes (`releases/pltutil/`) for all changes between versions.

Not bundled; see Renamed from pltcloud (`pltutil/#renamed-from-pltcloud`), Download (`pltutil/#download`), Authentication (`pltutil/#authentication`), Usage (`pltutil/#usage`).

**Subcommands**

Since v0.7.9, pltutil also manages PLTcloud resources through the PLTcloud v3 API. Put the subcommand name first, such as pltutil whoami -o ORG. Any other first word runs the upload options described above, which are unchanged. Run pltutil SUBCOMMAND -h for a subcommand's options.

```text
pltutil api-version
pltutil whoami [-o ORG]
pltutil release upload [upload options]        (same as pltutil [upload options])
pltutil release create -p PROJECT -v VERSION --asset UUID [--asset UUID ...] [-d DESC] [--draft]
pltutil release list|get|archive|restore ...
pltutil asset upload|register|list|url|archive|restore -p PROJECT ...
pltutil group list|create|update|delete|assign-plt|assign-release [-o ORG] ...
pltutil plt list|get|errors|reports|job|edit|remove|activate|activation-status|assign-group|clear-target [-o ORG] ...
pltutil project get|create|update|delete|me ...
pltutil report get UUID -p PROJECT [-report-save-dir DIR]
pltutil report recent -p PROJECT (-release RELEASE_UUID | -pltmodel M -pltserial S) [-since MINUTES] [-wait SECONDS]
pltutil report list -p PROJECT [filters] [-sort COLUMN] [-offset N] [-limit N]
pltutil report titles -p PROJECT [-kind KIND] [date range]
pltutil report stats -p PROJECT [filters] [-summarize [-group day|week|month]] [-offset N] [-limit N]
pltutil debug-key list|get|create|archive|restore -p PROJECT ...
pltutil serial-settings get|update -p PROJECT ...
pltutil webhook get|update|test|test-saved -p PROJECT ...
pltutil org create -name NAME [-hostname HOST]
pltutil org users|add-user|edit-user|assign-team|usage|pass-fail [-o ORG] ...
pltutil upgrade-request inbox|create|decide|withdraw [-o ORG] ...
pltutil system-constraints list [-all]
```

**Common behavior**

- Project: project commands take -p PROJECT_UUID, or PLTCLOUD_PROJECT_UUID when -p is not given.
- Organization: organization commands take -o ORG, then PLTCLOUD_ORG_UUID. If neither is set and you belong to exactly one organization, it is used. Otherwise the command stops and lists your organizations.
- PLTs are named with -pltmodel and -pltserial. A numeric serial is zero-padded to 5 digits.
- Confirmation: destructive commands, such as remove, delete, archive, and plt job -op reset|update, ask for confirmation on a terminal. Without a terminal, such as in CI, they refuse unless --yes is given.
- Secrets are read from files, such as -token-file, -header-value-file and -code-file, so they stay off the command line. Each file must be readable only by you.
- Output: -jsonp prints JSON instead of tables.
- Exit codes: 0 on success, 1 on error. A server error shows its HTTP code and description, such as API error (HTTP 403, forbidden): ....
- Roles: most project commands need Administrator or Manager on the project. Users without access get a "not found" error.

> **WARNING:** Some commands change what PLTs run without asking for confirmation: group assign-release, group assign-plt, plt assign-group, plt clear-target, and plt job -op reboot. Check the target before running them.

**Account and API version**

api-version prints the API version the server serves. whoami lists the organizations your token can see, with your roles, and the projects you are on. can manage marks projects where you are Administrator or Manager.

```console
$ pltutil api-version
API version 3.0.0
$ pltutil whoami
Organizations:
  Example Org (11111111-1111-1111-1111-111111111111) roles: administrator [default]
Projects:
  Example Org / Line 1 (33333333-3333-3333-3333-333333333333) can manage
```

Both print a WARN: line on stderr when the server's API version differs from the one this build of pltutil was made for. The exit code is not changed.

**Releases and assets**

release create records a release from assets that are already in the project. It uploads nothing and does not deploy. Give each asset with --asset UUID, from asset upload or asset register. --draft creates a draft, which cannot be deployed. A published release archives the published release with the same version.

```console
$ pltutil asset upload -p "${PROJECT_UUID}" -f firmware-1.2.3.hex -d "Firmware 1.2.3"
Asset 5a0c5e70-52a4-4409-a607-56288097de14: firmware-1.2.3.hex, status published
$ pltutil release create -p "${PROJECT_UUID}" -v 1.2.3 --asset 5a0c5e70-52a4-4409-a607-56288097de14
Release 7f79f49a-7178-4288-82d2-9572a4ba91b1: version 1.2.3, status published
$ pltutil group assign-release -d "${DPG_UUID}" --release 7f79f49a-7178-4288-82d2-9572a4ba91b1
Deployment group VIRTUAL (8b3c064b-...) now uses release 7f79f49a-... (version 1.2.3)
```

- release list shows up to 100 releases, filtered by -status published|draft|archived or -v VERSION. release get shows one release.
- release archive and release restore archive and restore a release. Restore fails if another published release has the same version.
- asset upload names the asset after the file's base name, and archives any published asset with that name. --type is element (the default) or eda_file.
- asset register registers a file already uploaded with a presign, by --uuid and --file.
- asset list lists published assets. asset url prints a download link that expires in one hour.
- asset archive and asset restore archive and restore an asset. The file is kept in storage.

**Deployment groups**

- group list lists the organization's deployment groups, with PLT counts and release versions.
- group create -name NAME [-description TEXT] and group update -d GROUP_UUID -name NAME create and rename groups. group delete -d GROUP_UUID deletes one.
- group assign-release -d GROUP_UUID --release RELEASE_UUID sets the group's release. The release must be published.
- group assign-plt -d GROUP_UUID -pltmodel M -pltserial S moves a PLT into the group.

**PLTs**

- plt list lists the organization's PLTs. plt get shows one PLT and its first errors.
- plt errors pages through error summaries (-offset, -limit).
- plt reports lists test reports from -from to -to (UTC days, default the last 7 days, at most 90 days).
- plt job -op reboot|reset|update queues a device job. The output means queued, not finished.
- plt edit -name NAME sets the display name.
- plt remove removes the PLT from the organization.
- plt assign-group -d GROUP_UUID moves the PLT into a group, and clears its direct release target.
- plt clear-target clears the direct release target, the same as -clear-plt.
- plt activate -code CODE -d GROUP_UUID activates an existing PLT into the organization with its activation code, and assigns it to the group. Use -code-file to keep the code off the command line. A PLT in another organization is removed from it. For a PLT that enrolled with the device-code flow, the command prints a link: open it in a browser, sign in, and approve the activation. Follow progress with plt activation-status [-wait SECONDS].

```console
$ pltutil plt list
MODEL    SERIAL  NAME            CONNECTED  LAST SEEN         RELEASE
plt-106  00006   plt-106-00006   false      2026-07-21 23:40  a5ef6f00-db66-4cb2-95ef-2a63bb903345
$ pltutil plt job -pltmodel plt-106 -pltserial 6 -op reboot
Queued reboot for PLT 00006 (plt-106) at 2026-12-04 10:00:00Z. Queued is not the same as done.
```

**Projects**

- project get shows a project's settings. project me lists your projects across all organizations.
- project create -name NAME [-description TEXT] creates a project. Organization Administrator only.
- project update changes only the options given. -store-and-forward and -background-submit turn a setting on, and =false turns it off. -system-constraint must be an active range from system-constraints list.
- project delete deletes the project immediately.

**Test reports**

- report get UUID prints one report as JSON. -report-save-dir DIR also saves it as report-UUID.json in DIR, created if needed.
- report recent lists recent reports, newest first, for -release RELEASE_UUID or for one PLT (-pltmodel and -pltserial). -since sets the window in minutes (1 to 1440, default 10). -wait holds the request up to 25 seconds for a matching report.
- report list shows one page of a project's reports that match the filters. -sort takes a column and asc or desc, such as -sort "timestamp asc" (default timestamp desc). -offset and -limit page through the results (-limit 1 to 100, default 50).
- report titles lists the test plan titles that have a report in a date range. Use one of them with -test-plan-title in report list or report stats.
- report stats prints one page of raw chart rows: timestamp, pass/fail and failure step. -summarize reads every report that matches the filters and prints throughput, yield and failure analysis as tables, per UTC day and overall. -group day|week|month (default day) groups the per-period tables by UTC day, ISO week or calendar month; the overall figures are the same for every grouping. Summarizing a large project takes a while, and progress goes to stderr. -jsonp prints the summary as one line of JSON.

**Report filters**

report list and report stats take the same filters:

- -pass-fail PASS|FAIL and -test-plan-title TITLE (exact match).
- -key dut_id|serial_number|ble_mac|mcu_id|* with -value TEXT searches one field for text.
- -pltmodel M -pltserial S limits the results to one PLT.
- Date range, with one -kind: all; lastN (the default, no time limit); newerThan with -last such as 7d, 12h, 30m or 90s; olderThan with -after, such as 30d; or between with -from and -until (YYYY-MM-DD, UTC days). Flags that the chosen kind does not use are an error.

```console
$ pltutil report recent -p "${PROJECT_UUID}" -pltmodel plt-106 -pltserial 6 -since 1440
TIMESTAMP             RESULT  MODEL    SERIAL     PLT    TEST PLAN        REPORT
2026-12-04 06:41:49Z  PASS    plt-106  (unknown)  00006  Basic test plan  8dcdcab8-c704-43f3-acb3-c67c6ff069e1

$ pltutil report stats -p "${PROJECT_UUID}" -kind between -from 2026-12-01 -until 2026-12-07 -summarize -group week
```

**Debug keys**

debug-key list|get|create|archive|restore manages the project's debug keys. debug-key create -f FILE [-d DESC] uploads and publishes a key, and archives any published asset or key with the same name. debug-key list takes -status published|archived|all.

**Serial numbers and webhooks**

- serial-settings get shows the serial number scheme. serial-settings update changes only the options given: -scheme monotonic|webhook, and for monotonic, -start, -end, -next, -length and -date-prefix.
- webhook get shows the webhook URL and whether secrets are stored, never the secrets.
- webhook update changes the webhook. The project's scheme must be webhook. Secrets come from -token-file and -header-value-file.
- webhook test calls a webhook with the settings given, storing nothing. webhook test-saved calls the saved webhook. Both take -payload or -payload-file.

**Organizations**

- org create -name NAME [-hostname HOST] creates an organization with you as Administrator. It creates no project.
- org users lists members (-offset, -limit). Administrators see all members.
- org add-user -email EMAIL -team administrator|manager|viewer adds a user. Administrator only.
- org edit-user -user UUID -name NAME -timezone ZONE sets a user's name and IANA timezone. Both are required.
- org assign-team -user UUID -team ... moves a user to a team. Administrator only.
- org usage shows reports per UTC day. org pass-fail shows pass, fail and incomplete counts per day and test plan, optionally for one PLT with -model and -serial. Both take -from and -to (default the last 7 days, at most 90 days).
- upgrade-request create -role manager|administrator -note TEXT asks for a higher role. upgrade-request withdraw -id ID withdraws it. Administrators use upgrade-request inbox and upgrade-request decide -id ID -decision approve|reject.
- system-constraints list [-all] lists the system constraints a project can use.

Not bundled; see Command-line options (`pltutil/#command-line-options`).
