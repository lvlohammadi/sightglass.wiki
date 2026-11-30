# Privacy and permissions

Every connection Sightglass can make to another machine, what turns each one on or off, the system permissions it may ask for and when, and what it keeps on disk, as of release 1.0.2 and `main` at fd226b7. There is no telemetry, no analytics, no crash upload and no server run by the project.

## Outbound connections

| Connection | Default | Where it goes | When | Switch |
|---|---|---|---|---|
| Update check | **on** | `api.github.com` (this repository's releases) | once a day at most, and on **Check Now** | **Check for updates** (Settings › Privacy › Connections and the first-run screen), the same switch as **Check for updates once a day** in Settings › General › Start |
| Public address lookup | off | the service you choose: ipinfo.io, ipapi.co, ifconfig.co, or a URL you type that answers JSON | when a service is chosen, and when the Network window's card appears if the last answer is over 10 minutes old | **Public address lookup** (Settings › Privacy › Connections and the first-run screen), the same switch as the one in the Network area's "Public address" card |
| AI provider status pages | off | the public status pages of Anthropic, OpenAI, Cursor and GitHub (Copilot) | every 5 minutes while on | **AI provider status pages** (Settings › Privacy › Connections and the first-run screen), the same switch as **Provider status** in the AI panel |
| Codex live limits | off | Sightglass runs the installed `codex` command; Codex contacts its own service | every 5 minutes while on | **Codex live limits** (Settings › Privacy › Connections, the first-run screen, and Settings › Privacy › Coding tools), the same switch as **Live limits** on the Codex card in the AI views |
| Claude Code live limits | off | none from Sightglass: Claude Code passes its limits to Sightglass's status-line command after each response | after each Claude Code response | **Claude Code live limits**, in Settings › Privacy › Coding tools and as **Live limits** on the Claude Code card in the AI views |
| Public quality target (ICMP echo) | off | the address or name you enter | every quality round, while a network view is open | **Public target**, in the main window's Network area |
| Speed test | runs only when started | Apple's servers, through macOS's `networkQuality` tool; loads the connection for about 15 s | on demand only | the speed test button in the Network panel or window |
| Router probe (ICMP echo) | on while a network view is open | the router (default gateway) only | one round every few seconds while the Network panel or window is open; with **Record internet quality in the background** on (off by default), one round every 60, 30 or 15 s by mode, paused in Low Power Mode | closing the view stops it, unless background recording is on (Settings › History) |
| DNS lookup timing | off | your DNS servers, for the host you name | with each probe round, once a host is set | **DNS test host**, in the Network window |
| App updates: Homebrew | off | none from Sightglass; `brew outdated` may let Homebrew refresh its index from formulae.brew.sh | at most every 6 hours, and on **Check now** | **App updates: Homebrew** (Settings › Privacy › Connections), the same switch as on the Packages area's Updates card; see [[Updates]] |
| App updates: App Store | off | itunes.apple.com, with each App Store app's bundle identifier and your region only | as above | **App updates: App Store** |
| App updates: apps' own feeds | off | each app's own update feed host (Sparkle), one request per app | as above | **App updates: apps' own feeds** |
| App updates: macOS | off | Apple's software update servers, through `softwareupdate --list` | as above | **App updates: macOS** |
| Finding wording | off | a model server on this Mac only (loopback) | when a finding is shown, while on | **Word findings with a local model** (Settings › Privacy › Connections and › Findings) |
| Local model servers | on | loopback only (`127.0.0.1`, `localhost`, `::1`), including the `/metrics` page of a llama.cpp or vLLM server | while the AI views read them | endpoints can be added and removed; any non-loopback host is refused |
| Container runtimes | on | the runtime's local Unix socket (for example Docker's) | while a developer view reads them | none; nothing leaves the Mac |
| Kubernetes | on when `kubectl` is installed and a context is set | only an API server on this Mac; a remote context is named and never queried | when the Developer area opens, then once a minute while it is open | none; see [[Kubernetes]] |

Details:

- **Update check.** It sends a request with the user agent `Sightglass` and no other identifier, over an ephemeral session. It downloads and installs nothing: it shows that a newer release exists and opens its page.
- **Public address lookup.** Off until you turn it on and choose a service; nothing is called before a service is chosen. The address, place and operator it returns are shown as estimates.
- **Provider status.** A second switch, **Notify on provider incidents**, posts a notification once per incident.
- **Claude Code live limits.** Turning it on adds Sightglass as the `statusLine` command in Claude Code's own settings file, `~/.claude/settings.json`; turning it off removes it. Claude Code then hands its plan's five-hour and seven-day windows to that command, which keeps only those two windows. Without the switch, limits come from each tool's own local files, once you have allowed Sightglass to read them (see [Coding-tool files](#coding-tool-files)).
- **Codex live limits.** The `codex` command reports the plan's limits from Codex's own service; Sightglass does not contact that service itself.
- **Router probe.** Unprivileged ICMP echo through a datagram socket, to tell a slow local link from a slow internet connection.
- **App Store lookups.** Each request is `itunes.apple.com/lookup` with the app's bundle identifier, `entity=macSoftware` and the country from your region settings (`us` when none is set). The switch's own description says "bundle identifiers only"; the country is sent too. After the first 20 apps the requests are spaced out.
- **Things that make no connection.** Settings sync writes a file to a folder you choose and sends nothing itself; any copying between Macs is done by your own sync service ([[Settings sync]]). Bluetooth device batteries are read from IOKit and `system_profiler` ([[Bluetooth batteries]]); drive health from the internal SSD's health log ([[Drive health]]). Shortcuts and Spotlight actions answer from the running app ([[Shortcuts and Spotlight]]).
- **Metrics endpoint.** `sightglass serve --metrics --port <n>` listens on `127.0.0.1` only, and only while that command runs; the app never starts it ([[Metrics endpoint]]).
- **Public quality target.** The same probe sent to an address or name you enter in the Network area, so a drop past the router can be seen. Off until you enter one; remembered across launches. The command-line tool probes a public target only when given `sightglass net quality --target <host>`.

**The Privacy › Connections list.** Settings › Privacy › Connections, and the first-run screen, list nine switches with where each goes: **Check for updates** ("api.github.com, once a day"), **Public address lookup** ("the lookup service you choose"), **AI provider status pages** ("status.openai.com, status.claude.com, …"), **Codex live limits** ("Codex's server, through the codex command"), **Word findings with a local model** ("a model server on this Mac only (localhost); nothing leaves this Mac") and the four **App updates** sources: Homebrew, App Store, apps' own feeds and macOS. Each is the one stored value for that connection ([`OutboundConnections.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Shell/FirstRun/OutboundConnections.swift)); the feature reads it before each call, and the switches in the Network area, the AI panel and Settings › General change the same value. Only **Check for updates** is on by default.

| Switch | Defaults key |
|---|---|
| Check for updates | `outbound.updateCheck` |
| Public address lookup | `outbound.publicAddress` |
| AI provider status pages | `ai.providerStatus.on.v1` |
| Codex live limits | `ai.codexCLI.on.v1` |
| App updates: Homebrew, App Store, apps' own feeds, macOS | `outbound.appUpdatesHomebrew`, `outbound.appUpdatesAppStore`, `outbound.appUpdatesFeeds`, `outbound.appUpdatesMacOS` |

## Coding-tool files

The AI views read each coding tool's own data on this Mac (Claude Code, Codex, Cursor and OpenCode) for plan limits and token counts. For OpenCode this means running `opencode stats --json` with `--standalone`, so OpenCode's background service is not left running. Nothing from them is sent anywhere, but they are another program's files, so Sightglass asks first, per tool:

- The AI views show one compact card, "Read usage files · On this Mac only", with a small switch for each tool found; the full sentence is in the tooltip. A tool gets its own card only after its switch is on. Until you allow it, none of that tool's files are opened; Sightglass only checks whether the tool is installed.
- Settings › Privacy › **Coding tools** has a switch per tool, **Read *tool*'s usage files** ("On this Mac only; nothing is sent"), with the live-limit switches for Claude Code and Codex under it.
- The answers are stored under `ai.localFiles.claude-code.v1`, `ai.localFiles.codex.v1`, `ai.localFiles.cursor.v1` and `ai.localFiles.opencode.v1`.
- `sightglass ai usage` reads the files when you run it: running the command is the request.

## What never leaves the Mac

- Measurements, history, process and owner lists, and settings.
- Site names seen in network traffic. Per-site detail is kept in memory for the time chosen under **Site history** in the Network window (Off, 24 h, 7 days or 30 days; 24 h by default; remembered across launches), and can be cleared with **Clear sites**. While history recording is on, the per-app and per-site traffic is also saved on this Mac, in `network-traffic.json` (see below), with the Site history choice applied before each save. Apps can be excluded from per-site detail; their bytes are still counted under one "Excluded apps" row.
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

No Bluetooth permission is asked: device batteries are read without IOBluetooth. Shortcuts and Spotlight actions need no entitlement. Reading drive health needs no elevated rights.

The [[Optional helper]] is not a permission but an install: it runs only after you approve macOS's administrator prompt.

## What is stored on disk

| What | Where | Notes |
|---|---|---|
| Settings | the app's defaults, domain `io.github.lvlohammadi.sightglass` | Settings › General › Settings file exports and imports them (window positions, pinned panels, permission answers, first-run state, the last update check and the sync keys stay out) |
| Synced settings | `Sightglass Settings.plist` in the folder you choose | Only with Settings › General › **Sync** on (off by default). The same contents as an export, plus a random identifier for this Mac (`sync.machine`, so a Mac never applies its own file) and when it was written. It holds every setting that is not per-Mac, including folder paths, the public quality target and the DNS test host, so it goes wherever your sync service copies that folder. See [[Settings sync]] |
| Live sample for the CLI | `~/Library/Application Support/Sightglass/live-snapshot-io.github.lvlohammadi.sightglass.json` | Written only when `sightglass vitals` or `top` asks the running app for its sample; readable only by you; holds what `sightglass vitals --json` prints |
| Size cache | `~/Library/Application Support/Sightglass/scan-cache.json` | Written by `sightglass deps`, `caches` and `toolchains` (or the file given with `--cache-file`): saved folder sizes, reused while a folder is unchanged |
| History | `~/Library/Application Support/Sightglass/history.sqlite`, with its `-wal` and `-shm` files | Vitals and per-owner use. Settings › History › On disk: **Keep** 7, 30, 90 (default) or 365 days, and **Largest file** 50 MB to 1,000 MB (200 MB by default); changes apply at the next launch |
| Network traffic | `~/Library/Application Support/Sightglass/network-traffic.json` | Per-app and per-site traffic totals, so they survive a restart. Saved every five minutes while history recording is on; site detail follows the **Site history** choice |
| Single-instance lock | `~/Library/Application Support/Sightglass/instance.lock` | Held while the app runs |
| Claude Code limits | `~/Library/Application Support/Sightglass/claude-rate-limits.json` | Only with Claude Code live limits on: the two limit windows and when they were written |
| Claude Code's settings | `~/.claude/settings.json` (Claude Code's file) | Changed only when you turn Claude Code live limits on or off: the `statusLine` entry |
| Helper files | see [[Optional helper]] | Only when you install it |
| Fixture | the file you name | Only when you run `sightglass capture`; anonymised, see [[Capture]] |

See also [[Network]], [[AI]], [[Alerts and notifications]], [[Settings reference]], [[Settings sync]], [[Metrics endpoint]], [[Kubernetes]].
