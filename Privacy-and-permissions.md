# Privacy and permissions

Every connection Sightglass can make to another machine, what turns each one on or off, the system permissions it may ask for and when, and what it keeps on disk. There is no telemetry, no analytics, no crash upload and no server run by the project.

## Outbound connections

| Connection | Default | Where it goes | When | Switch |
|---|---|---|---|---|
| Update check | **on** | `api.github.com` (this repository's releases) | once a day at most, and on **Check Now** | **Check for updates once a day**, in Settings › General › Start and on the first-run screen |
| Public address lookup | off | the service you choose: ipinfo.io, ipapi.co, ifconfig.co, or a URL you type that answers JSON | when a service is chosen, and when the Network window's card appears if the last answer is over 10 minutes old | **Public address lookup**, in the main window's Network area, "Public address" |
| AI provider status pages | off | the public status pages of Anthropic, OpenAI, Cursor and GitHub (Copilot) | every 5 minutes while on | **Provider status**, in the AI panel |
| Coding-tool limits, Codex | off | Sightglass runs the installed `codex` command; Codex contacts its own service | every 5 minutes while on | **Codex live limits**, in the AI panel |
| Coding-tool limits, Claude Code | off | none from Sightglass: Claude Code passes its limits to Sightglass's status-line command after each response | after each Claude Code response | **Claude Code live limits**, in the AI panel |
| Speed test | runs only when started | Apple's servers, through macOS's `networkQuality` tool; loads the connection for about 15 s | on demand only | the speed test button in the Network panel or window |
| Router probe (ICMP echo) | on while a network view is open | the router (default gateway) only | one round every few seconds, only while the Network panel or window is open | none; closing the view stops it |
| DNS lookup timing | off | your DNS servers, for the host you name | with each probe round, once a host is set | **DNS test host**, in the Network window |
| Local model servers | on | loopback only (`127.0.0.1`, `localhost`, `::1`) | while the AI views read them | endpoints can be added and removed; any non-loopback host is refused |

Details:

- **Update check.** It sends a request with the user agent `Sightglass` and no other identifier, over an ephemeral session. It downloads and installs nothing: it shows that a newer release exists and opens its page.
- **Public address lookup.** Off until you turn it on and choose a service; nothing is called before a service is chosen. The address, place and operator it returns are shown as estimates.
- **Provider status.** A second switch, **Notify on provider incidents**, posts a notification once per incident.
- **Claude Code live limits.** Turning it on adds Sightglass as the `statusLine` command in Claude Code's own settings file, `~/.claude/settings.json`; turning it off removes it. Claude Code then hands its plan's five-hour and seven-day windows to that command, which keeps only those two windows. Without the switch, limits come from each tool's own local files.
- **Codex live limits.** The `codex` command reports the plan's limits from Codex's own service; Sightglass does not contact that service itself.
- **Router probe.** Unprivileged ICMP echo through a datagram socket, to tell a slow local link from a slow internet connection. The app sends no probe to any public target; the command-line tool does so only when given `sightglass net quality --target <host>`.

**The Privacy › Connections list.** Settings › Privacy › Connections, and the first-run screen, list four switches: **Check for updates**, **Public address lookup**, **AI provider status pages** and **Coding-tool limits**. In the code at 629f15d only **Check for updates** is read by the feature it names. The other three switches in that list are stored but not consulted; the switches that actually start and stop those connections are the ones in the table above (the Network window and the AI panel). All of those are off by default.

## What never leaves the Mac

- Measurements, history, process and owner lists, and settings.
- Site names seen in network traffic. Per-site detail is kept in memory for the time chosen under **Site history** in the Network window (Off, 24 h, 7 days or 30 days; 24 h by default, and at 629f15d the choice returns to 24 h on relaunch), and can be cleared with **Clear sites**. Apps can be excluded from per-site detail; their bytes are still counted under one "Excluded apps" row.
- Nothing is written to hardware: temperatures and fans are read only.

## Permissions

Each permission is asked when a feature first needs it, never at launch. The in-app prompt explains why and offers **Not now** and **Allow**; **Allow** brings up macOS's own prompt. "Not now" is remembered, and the feature shows a dash with the reason instead. A refused permission shows **Open System Settings**.

| Permission | Why | When it is asked | Where its state is shown |
|---|---|---|---|
| Location | macOS gives the Wi-Fi network's name (SSID) only to apps with Location access. Sightglass never starts location updates and does not read, keep or send your location. | In the Network panel, above the Wi-Fi details | Settings › Privacy › Permissions, row **Wi-Fi network name** |
| Notifications | To tell you when something needs attention: alert rules, critical findings, provider incidents | When an alert rule is turned on (the Alerts view), or the first time a notification is posted | Settings › Notifications › Permission, row **Alerts** |
| Local Network | To measure how quickly the router answers | By macOS, when Sightglass first sends to the local network; there is no in-app prompt | System Settings |

The texts macOS shows come from the app's `Info.plist`:

- Location: "Sightglass shows the name of the Wi-Fi network you are on, and macOS only gives that name to apps with Location access. Sightglass does not read, keep or send your location."
- Local Network: "Sightglass measures how quickly your router answers, to tell a slow Wi-Fi or Ethernet link from a slow internet connection. It sends nothing else on your network."

The app carries one entitlement, `com.apple.security.personal-information.location`, which the hardened runtime requires for the Location prompt. It is not sandboxed: it reads the process table, IOKit services and local files that a sandboxed app cannot. Other processes are read through public, unprivileged calls (`proc_pid_rusage`, `sysctl`).

Because the app is signed ad hoc, macOS may ask for permissions again after an update.

The [[Optional helper]] is not a permission but an install: it runs only after you approve macOS's administrator prompt.

## What is stored on disk

| What | Where | Notes |
|---|---|---|
| Settings | the app's defaults, domain `io.github.lvlohammadi.sightglass` | Settings › General › Settings file exports and imports them (window positions, permission answers, first-run state and the last update check stay out) |
| History | `~/Library/Application Support/Sightglass/history.sqlite`, with its `-wal` and `-shm` files | Vitals and per-owner use. Settings › History › On disk: **Keep** 7, 30, 90 (default) or 365 days, and **Largest file** 50 MB to 1,000 MB (200 MB by default); changes apply at the next launch |
| Single-instance lock | `~/Library/Application Support/Sightglass/instance.lock` | Held while the app runs |
| Claude Code limits | `~/Library/Application Support/Sightglass/claude-rate-limits.json` | Only with Claude Code live limits on: the two limit windows and when they were written |
| Claude Code's settings | `~/.claude/settings.json` (Claude Code's file) | Changed only when you turn Claude Code live limits on or off: the `statusLine` entry |
| Helper files | see [[Optional helper]] | Only when you install it |

See also [[Network]], [[AI]], [[Alerts and notifications]], [[Settings reference]].
