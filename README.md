# Windows IT Administration Scripts

Eight Windows batch utilities for everyday IT administration (diagnostics, network checks, log review and reporting), each **reviewed line by line, executed on a Windows 11 host, and documented with redacted screenshots and findings**.

> **Full write-up:** [`docs/Windows_Admin_Scripts_Report.pdf`](docs/Windows_Admin_Scripts_Report.pdf) (13 pages: method, evidence, 15 findings, lessons learned)

**Author:** Inibehe Sylvester Udokang, cybersecurity professional

---

## Results at a glance

| Metric | Result |
|---|---|
| Scripts reviewed | 8 |
| Executed on a Windows 11 host with evidence | 7 |
| Findings | 15 (1 high, 6 medium, 4 low, 4 info) |
| Malicious behaviour found | None |

Testing confirmed most of the code-review findings. For example, RAM was reported as `8103.1 GB` on an 8 GB laptop, the health log's disk section came out empty, and the dashboard's HTML report rendered with stray `^` characters.

## The scripts

| # | Script | What it does | Admin needed | Status |
|---|---|---|---|---|
| 01 | `admin_menu.bat` | Menu: flush DNS, list active connections, clean temp files | Option 1 | Options 1 and 2 tested |
| 02 | `audit.bat` | System performance audit (OS, CPU, RAM, disk, uptime) to a TXT report and CSV | No | Tested |
| 03 | `Browser_Extension___Wallet_Injector_Auditor.bat` | Lists installed Chrome extension IDs for manual review | No | Reviewed, run pending |
| 04 | `health_monitor_script.bat` | Disk space, DHCP/DNS service state and last 5 system errors to a log | No | Tested |
| 05 | `sys_info.bat` | Host name, user, architecture and IPv4 snapshot | No | Tested |
| 06 | `SysAdmin_Dashboard.bat` | Seven-option dashboard: audit, ARP device list, HTML report, remote actions, operations log | Remote actions | Options 1, 2, 4, 6 tested |
| 07 | `Windows_Event_Log_Brute-Force_Detector.bat` | Shows recent failed logons (Event ID 4625) | Yes | Tested |
| 08 | `Active_Port___Process_Auditor.bat` | Maps listening TCP ports to the owning process | No | Tested |

All scripts are read-only except `admin_menu.bat` option 3 (deletes files in your temp folder) and `SysAdmin_Dashboard.bat` option 5 (remote probe and forced restart).

## Screenshots

| Script | Evidence |
|---|---|
| admin_menu | ![DNS flush](docs/screenshots/01-admin-menu-flush-dns.png) |
| audit | ![Audit](docs/screenshots/02-performance-audit-complete.png) |
| sys_info | ![System info](docs/screenshots/05-system-info.png) |
| Dashboard | ![HTML report](docs/screenshots/06-dashboard-html-report.png) |
| Failed logon | ![Failed logons](docs/screenshots/07-failed-logon-auditor.png) |
| Ports | ![Ports](docs/screenshots/08-port-process-auditor.png) |

All screenshots are redacted: grey bars cover hostnames, usernames, IP and MAC addresses.

## Usage

**Requirements:** Windows 10 or 11, Command Prompt or PowerShell. Some scripts call PowerShell, which ships with Windows.

1. Download or clone this repository.
2. Open the script in a text editor and read it before running. You should do this with any script you download.
3. Double-click the `.bat` file, or run it from a terminal.
4. For scripts marked **Admin needed**, right-click and choose **Run as administrator**.

Reports and logs are written to `C:\ITAutomation\` (dashboard and audit) or to the current folder (health monitor).

## Known issues

These are documented in the report and are listed here so nobody is surprised.

| ID | Severity | Script | Issue |
|---|---|---|---|
| F-01 | High | Dashboard | The remote-restart confirmation reads its answer before the prompt, so it cannot be trusted, and nothing stops the target being the local PC. **Not executed by design.** |
| F-02 | Medium | admin_menu | Option 3 uses an unquoted `%TEMP%`. Run `echo %TEMP%` first; if the path contains spaces, don't use option 3. |
| F-05 | Medium | audit | RAM is shown in MB but labelled GB. |
| F-06 | Medium | health_monitor | Disk section is empty because `wmic` is deprecated and missing on current Windows 11. |
| F-08 | Medium | Failed logon | The `findstr` filter matches far more lines than intended and shows no timestamps. |

See the PDF for all 15 findings with suggested fixes.

## Safety and privacy

- Use these scripts **only on systems you own or are authorized to manage**.
- Output files contain your hostname, username, IP and MAC addresses and event details. **Do not commit generated reports or logs** (the `.gitignore` excludes them).
- Failed-logon output can include mistyped passwords in the account-name field. Treat it as sensitive.
- The dashboard writes PowerShell helper files and runs them with `-ExecutionPolicy Bypass`. Some security tools may flag this pattern.

## Repository layout

```
.
├── README.md
├── LICENSE
├── .gitignore
├── scripts/                 # the eight .bat files
└── docs/
    ├── Windows_Admin_Scripts_Report.pdf
    └── screenshots/         # redacted evidence only
```

## What I learned

- Escape `&`, `|`, `<`, `>` and `^` in `echo` text, and quote paths that may contain spaces.
- Variables inside `( )` blocks expand before the block runs; use labels or delayed expansion.
- Prefer PowerShell CIM over deprecated `wmic`, and check units before labelling values.
- An audit trail is only useful if every action is logged, so verify that it is.
- Test confirmation prompts, and guard destructive actions against hitting your own machine.

## Roadmap

- [ ] Capture remaining evidence (browser extension run, health monitor console, dashboard options 3 and 7, admin_menu options 3 and 4)
- [ ] Apply the suggested fixes and publish `v2` scripts
- [ ] Re-run each script to confirm the fixes

## License

MIT. See [`LICENSE`](LICENSE).
