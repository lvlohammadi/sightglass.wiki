# Command-line tool

`sightglass` is the command-line tool that ships with the app. It prints the same figures the app shows, as text tables or as JSON, and reads the app's recorded history. This page lists every command with its options, a short example, the JSON format and the exit codes, as of `main` at b109a19 (after v0.1.0-beta.2; the tool still reports `sightglass 0.1.0-beta.2`). The option tables repeat each command's `--help` text.

## Where the binary is

| Install | Path |
|---|---|
| Release zip (the app bundle) | `Sightglass.app/Contents/Helpers/sightglass` |
| Built from source with `swift build -c release` (`make build`) | `.build/release/sightglass` |
| Built with `swift build` (debug) | `.build/debug/sightglass` |
| Homebrew (`brew install lvlohammadi/tap/sightglass`) | links `Contents/Helpers/sightglass` into Homebrew's `bin` |

To use it from any folder, link it onto your `PATH`, for example:

```sh
ln -s /Applications/Sightglass.app/Contents/Helpers/sightglass /usr/local/bin/sightglass
```

The tool does not need the app to be running. When the app is running, `vitals` and `top` read the sample the app is showing, and say so under the output ("From the running Sightglass app: the sample it shows, taken at … Use --sample to sample here."); in JSON the top-level `source` is `app-live`. Pass `--sample` to sample in the command instead (`source` is `own-sample`). When the app is not running or does not answer, the command samples itself and says so. `top --processes` always samples in the command, because the app lists single processes only while a view shows them. `history`, `receipt`, `insights`, `why` and `alerts` read only recorded history (`insights --folder` also measures folder sizes).

To hand over its sample, the app writes the snapshot it is showing to `~/Library/Application Support/Sightglass/live-snapshot-io.github.lvlohammadi.sightglass.json` (readable only by you), and only when the tool asks. See [[Installation]] and [[Building from source and contributing]].

## Conventions

- A dash (`—`) means the reading is unavailable; it is never shown as zero.
- A leading `≈` marks an estimate.
- CPU figures in `top`, `agents` and `units` are a share of one core (100% = one core busy). `vitals` gives CPU as a share of all cores.
- Disk sizes use decimal units, as Finder does (1 GB = 1,000,000,000 bytes).
- Times are local in text output and ISO 8601 UTC in JSON.

## Global options

These apply to `vitals`, `top` and `ports`. Other commands take the options listed in their own sections. Every command accepts `--help`; every command except `serve` and `capture` accepts `--json`. `vitals --help`, `top --help` and `ports --help` print this top-level help, and a subcommand's own help (`net apps --help`, `ai usage --help`, `why slow --help`) prints its parent's help.

| Option | Meaning |
|---|---|
| `--json` | Machine-readable output |
| `--interval <s>` | Seconds between the two samples a rate needs (0.2 to 60) |
| `--count <n>` | `top`: rows to show (default 12) |
| `--by <key>` | `top`: sort by `cpu`, `memory` or `energy` (default `cpu`) |
| `--worktrees` | `top`: slice by git worktree instead of by owner |
| `--processes` | `top`: one row per process (with its owner) instead of per owner |
| `--sample` | `vitals`, `top`: sample here instead of reading the running app's sample |
| `-h`, `--help` | Show the help |
| `--version` | Show the version (`sightglass 1.0.3`) |

## Commands

| Command | What it shows |
|---|---|
| `vitals` | CPU, memory, GPU, network, disk, power and temperature right now |
| `top` | Who is using the Mac: one row per owner (app, agent, runtime, model server) |
| `ports` | Listening ports and the owner behind each |
| `net` | Network: speed, quality, and what each app and site used |
| `worktrees` | Git worktrees: branch, changes, ahead/behind, merged, size, what runs there |
| `agents` | Running coding agents with their processes, CPU, memory, energy and state |
| `containers` | Containers per runtime, as `docker stats` computes them, and the runtime's cost |
| `units` | Builds, tests, installs, pulls and agent sessions seen while watching |
| `deps` | Dependency and build-output folders in your projects |
| `caches` | Shared package caches and stores, with their clean-up commands (never run) |
| `toolchains` | Installed runtime versions and package managers |
| `updates` | Apps and packages with a newer version, and how to update each (lists only) |
| `ai` | Local models, coding-tool usage and limits, provider status |
| `history` | A recorded range: CPU, memory, power, network, disk, top owners and processes |
| `receipt` | What a worktree or owners cost over a span, beside the span before |
| `insights` | Findings from recorded history: who used what, when, with the numbers |
| `why` | Why is it slow, hot, draining or filling: a cause chain of measured facts |
| `alerts` | Alert rules replayed over recorded history: how often each would have fired |
| `serve` | Prometheus metrics on 127.0.0.1, only when started with `--metrics --port <n>` |
| `capture` | A shareable, anonymised fixture of this Mac's readings for the replay tests |

### vitals

Options: `--interval`, `--sample`, `--json`. `--interval` applies only with `--sample`; on its own
it exits 64, because without `--sample` the figures come from the running app and no interval is
taken.

```sh
sightglass vitals --sample
```

Example output:

```text
Sightglass 1.0.3 · MacBook Pro · M3 Pro · 18 GB · macOS 27.2.1 · up 2 d 4 h

CPU       12%   user 8%  system 4%   load 2.10 2.35 2.40
          performance 18%  efficiency 9%   5 performance + 6 efficiency cores
Memory    62%   11.2 GB of 18 GB   pressure normal   swap 0 bytes
          app 5.1 GB  wired 2.9 GB  compressed 1.8 GB  cached 3.4 GB
GPU       4%   0.6 GB in use   power 0.4 W
Network   ↓ 12 KB/s  ↑ 3.0 KB/s   Wi-Fi (en0)
Disk      494 GB, free 107 GB · ≈ 13 GB more can be purged   read 1.1 MB/s  write 0.4 MB/s
Power     9.5 W   battery 100% · on AC   adapter 68.0 W   health 95% · 120 cycles
Thermal   48 °C   fans — rpm   state nominal
Itself    8 MB (this command, not the app)

Rates measured over 1.00 s. — unavailable, never shown as zero. ≈ estimated.

Sampled by this command over 1.0 s (--sample).
```

The disk line gives the boot volume's size, the space free now, and the space macOS can purge on top of it, marked ≈ (only when there is any). The Disk panel and `insights` use the same wording. In JSON each volume carries `availableBytes` (free plus purgeable, as Finder counts it), `purgeableBytes` and, when the purgeable part is known, `freeBytes` (free now, as `df` counts it).

### top

Options: `--count`, `--by`, `--worktrees`, `--processes`, `--interval`, `--sample`, `--json`.
As with `vitals`, `--interval` without `--sample` exits 64. `--worktrees` ends with a row for what
the listed worktrees leave out, so the rows add up to the machine's total.

```sh
sightglass top --by memory --count 4
```

Example output:

```text
OWNER          KIND                  CPU      MEM   ENERGY    DISK R    DISK W  PROCS  TOP PROCESS
Docker         container runtime     6.0%   3.9 GB    90 mW    0 KB/s    4 KB/s     11  com.apple.Virtualization…
Safari         app                  14.2%   2.1 GB   180 mW   40 KB/s   12 KB/s     18  Safari Web Content
macOS          macOS                 3.1%   2.0 GB    20 mW  1.2 MB/s    8 KB/s    210  WindowServer
Claude Code    agent ×2             22.5%   1.2 GB   410 mW   10 KB/s   30 KB/s     12  node
Other          other                 2.4%   1.6 GB    15 mW   50 KB/s    2 KB/s    150
Other users …  remainder           ≈4.3%        —   ≈3.1 W         —         —    190

busy 52% (0.52 cores) · 80% of CPU activity attributed · 520 processes, 190 not readable without elevated access · window 2.00 s
CPU is a share of one core (100% = one core busy). Rows plus the remainder add up to the machine's total.
Energy per row is CPU energy; the remainder's power includes display, GPU and memory.
```

`--worktrees` groups the same processes by the git worktree they run in; `--processes` lists processes with their owner. The remainder row ("Other users and ended processes") makes the rows add up to the machine's total. Every form of `top`, text and JSON, carries owners, other, the remainder and the busy cores; JSON adds `source`.

### ports

Options: `--json`. Lists listening TCP ports. The app does not record ports; this command reads them when it runs. Ports held by other users' processes are not visible without elevated access.

```sh
sightglass ports
```

Example output:

```text
 PORT  PROTO  SCOPE     ADDRESSES         PID  PROCESS            OWNER        KIND
 3000  tcp    this Mac  127.0.0.1       41210  node               Claude Code  agent
 5432  tcp    this Mac  127.0.0.1, ::1   1108  postgres           postgres     process
 8080  tcp    network   *               52003  com.docker.backend Docker       container runtime
```

### net

Usage: `sightglass net [apps|sites|connections|quality|speedtest|verify] [options]`. See [[Network]] for what is measured.

| Subcommand | What it does |
|---|---|
| (none) | Link, tunnel, rate per interface, top apps and the unattributed remainder |
| `apps` | By app, with each app's sites |
| `sites` | By site, with the apps that used it |
| `connections` | One row per connection (flow) |
| `quality` | Latency, jitter and loss to the router and a target you name; DNS lookup time |
| `speedtest` | Runs the system's `networkQuality` test now (about 15 s; loads the connection) |
| `verify` | Checks the module against `netstat`, `nettop`, `ping` and the system configuration |

| Option | Meaning |
|---|---|
| `--json` | Machine-readable output |
| `--interval <s>` | Seconds between the two samples a rate needs (default 2) |
| `--count <n>` | Rows to show (default 15) |
| `--scope <s>` | `external` (default), `physical`, `tunnel`, `loopback`, `all`, or an interface name |
| `--group-domains` | `net sites`: group host names by registrable domain (marked ≈) |
| `--target <host>` | `net quality`: public target (address or name); none unless given |
| `--rounds <n>` | `net quality`: probe rounds (default 10); `net verify`: windows (default 30) |
| `--every <s>` | `net quality`: seconds between rounds (default 1; the app uses 5) |
| `--dns <host>` | `net quality`: host name whose lookup is timed |
| `--no-router` | `net quality`: do not probe the router |
| `--interface <name>` | `net speedtest`: bind the test to one interface |

Bytes are payload bytes per flow, exact integers in `--json`. Interface counters include headers; the difference is shown as the unattributed remainder.

```sh
sightglass net sites --group-domains --count 10
sightglass net quality --target example.com --rounds 20
sightglass net speedtest
```

### worktrees

Usage: `sightglass worktrees [--folder <path>]... [--exclude <path>]... [--size] [--json]`

| Option | Meaning |
|---|---|
| `--folder <path>` | Also look for repositories in this folder (three levels down); repeatable |
| `--exclude <path>` | Never read repositories or worktrees inside this folder; repeatable |
| `--size` | Measure each worktree's size on disk now (can take a while) |
| `--json` | Machine-readable output |

Without `--folder`, the command looks in the current directory and in the working directories of running processes. A `--folder` or `--exclude` path that does not exist is a usage error (exit 64). See [[Developer tools]].

```sh
sightglass worktrees --folder ~/Developer --size
```

Example output:

```text
WORKTREE     BRANCH        CHANGED  AHEAD  BEHIND  LAST COMMIT  MERGED   SIZE    DERIVED  PROCS  PORTS  CTRS  PATH
project      main                0      0       2  1 h 5 m ago  default  210 MB             1      1     0  ~/Developer/project
project ⋯    feat/search         3      2       0  12 m ago     no       180 MB             2      0     0  ~/Developer/project-search
```

"Behind" is as of the last fetch: Sightglass never fetches.

### agents

Usage: `sightglass agents [--interval <s>] [--json]`

```sh
sightglass agents
```

Example output:

```text
TOOL           PID  STATE       CPU     MEM  ENERGY  PROCS    UPTIME  WORKTREE
Claude Code  41200  ≈working  12.0%  610 MB  300 mW      6  1 h 20 m  ~/Developer/project
Codex        41950  ≈waiting  <0.1%   40 MB    2 mW      2      25 m  —

Window 2.00 s. CPU is a share of one core. State (≈) is an estimate; --json gives its basis.
```

A dash in WORKTREE means the agent does not run inside a worktree. `<0.1%` is a trace of CPU; `0.0%` is exactly zero.

In `--json`, each agent may carry `activitySince`, the time its current state (working or
waiting) began, as ISO 8601. It is left out when the state is inferred from CPU alone, because
then no start time is known.

### containers

Usage: `sightglass containers [--interval <s>] [--json]`

```sh
sightglass containers
```

Example output:

```text
Docker Desktop 29.7.2 · ~/.docker/run/docker.sock · VM 4 CPUs, 8.0 GB
  On the Mac: 6.0% of a core, 3.9 GB, 90 mW, 11 processes
  NAME        STATE    CPU %  MEM USAGE / LIMIT  MEM %  NET I/O        BLOCK I/O     PIDS  RESTARTS  HEALTH   PORTS                   PROJECT
  web-db-1    running  0.40%   140MiB / 7.7GiB   1.78%  1.1MB / 1.2MB  100MB / 50MB    30         0  healthy  0.0.0.0:5432->5432/tcp  web
  web-app-1   exited       —                 —      —  —              —                —         0
```

### units

Usage: `sightglass units [--duration <s>] [--json]`. Watches for `--duration` seconds (1 to 3600, default 10) and lists the units of work seen.

```sh
sightglass units --duration 60
```

Example output:

```text
KIND          UNIT         STATE     DURATION  PROCS  WORKTREE              SHAPE
build         swift build  ended         42 s     35  ~/Developer/project   swift build -c release
agentSession  Claude Code  running   1 h 20 m      6  ~/Developer/project   claude

≈ heuristic match. ≤ end found by a sweep (an upper bound), not by the exit event. --json lists every process.
```

### deps, caches, toolchains, updates

Usage: `sightglass deps|caches|toolchains|updates [options]`. See [[Developer tools]] for the ecosystems and clean-up rules, and [[Updates]] for app updates.

| Command | What it shows |
|---|---|
| `deps` | Dependency and build-output folders in your projects (`node_modules`, `.venv`, `target`, `Pods`…) |
| `caches` | Shared package caches and stores (pnpm store, npm cache, Go module cache…) with clean-up commands |
| `toolchains` | Installed runtime versions (nvm, rustup, pyenv…) and package managers with their versions |
| `updates` | Installed apps and packages with a newer version, and the command or page that updates each. Lists only: nothing is downloaded or installed. |

| Option | Meaning |
|---|---|
| `--json` | Machine-readable output |
| `--root <path>` | `deps`: folder to search (repeatable; default: your home folder without Library) |
| `--with-stores` | `deps`: also measure the package stores the folders link to, and count them together |
| `--no-size` | Do not measure sizes. With `deps --json`, `totalAllocatedBytes` and `totalExclusiveBytes` are left out rather than written as 0 |
| `--cache-file <path>` | Reuse and update measurements saved in this file (default: `~/Library/Application Support/Sightglass/scan-cache.json`) |
| `--refresh` | Measure every folder again instead of reusing saved measurements |
| `--count <n>` | Rows to show in tables (default: all) |
| `--source <name>` | `updates`: `homebrew`, `appstore`, `feed` or `macos` (repeatable; default: all) |
| `--online` | `updates`: also check sources that contact other hosts (App Store: itunes.apple.com; app feeds: each app's own feed host; macOS: Apple's update servers). Without it, only Homebrew is checked, through `brew outdated` as you would run it yourself. |

**Saved sizes.** By default `deps`, `caches` and `toolchains` reuse sizes saved in the cache file, but only for folders whose fingerprint and file-system events show no change. The output says how many sizes were reused and how old they are, and that `--refresh` measures again. When a walk runs in a terminal, progress goes to standard error. A `--root` that does not exist is a usage error (exit 64).

**Updates.** A source left out because it needs `--online` is listed as skipped, "Contacts other hosts; run with --online". The table has the columns SOURCE, NAME, INSTALLED, AVAILABLE, SIZE, RUNNING and UPDATE WITH. The command prints the update command or page for each row and never runs it.

The KiB column is exactly what `du -sk` prints for the same folder. "Exclusive" is what removing the folder alone would free (APFS clones and outside hard links excluded). `caches` prints each tool's clean-up command, or "none:" with the reason; it never runs them.

```sh
sightglass deps --root ~/Developer --count 20
sightglass caches --no-size
sightglass toolchains --json
sightglass updates
sightglass updates --online --source appstore
```

Example output (`caches --no-size`):

```text
ECOSYSTEM   CACHE                SIZE  KiB (du -k)  PATH                 CLEAN-UP
JavaScript  npm download cache      —            —  ~/.npm/_cacache      /opt/homebrew/bin/npm cache clean --force
JavaScript  pnpm metadata cache     —            —  ~/Library/Caches/pnpm  none: pnpm has no command that clears its whole metadata cache; it is rebuilt from the registry
Go          Go build cache          —            —  ~/Library/Caches/go-build  /usr/local/go/bin/go clean -cache
```

### ai

Usage: `sightglass ai [models|usage|status|statusline] [options] [--json]`. See [[AI]].

| Subcommand | What it does |
|---|---|
| (none) | Everything below (provider status only with `--provider` and `--online`) |
| `models` | Local model servers: loaded models, memory, unload timer, the server's own cost |
| `usage` | Claude Code, Codex and Cursor: the plan's limits from each tool's own source, ≈ local log counts (OpenCode is read only by the app's AI views, not by this command) |
| `statusline` | For Claude Code's `statusLine` setting: keeps the plan's limits Claude Code passes in on standard input and prints a short line |
| `status` | Status pages of the providers named with `--provider`, only with `--online` |

| Option | Meaning |
|---|---|
| `--endpoint <kind>@<port>` | Also ask this local server (kind: `ollama`, `lm-studio`, `openai-compatible`); `<kind>@<host>:<port>` with a loopback host also works |
| `--speed-test <model>` | `models`: run one speed test against `<model>` on the first server that lists it |
| `--provider <id>` | `status`: read this provider's public status page (`anthropic`, `openai`, `cursor`, `github`); repeatable |
| `--online` | Allows the provider status connection; the host contacted is printed (off otherwise) |
| `--interval <s>` | `models`: seconds between the two samples a CPU rate needs (0.2 to 60, default 1) |
| `--now <time>` | `usage`: read as if at this ISO 8601 time, so a closed window can be checked by hand |
| `--time-zone <id>` | `usage`: count "today" in this zone (default: the Mac's) |
| `--codex-cli` | `usage`: ask the installed `codex` command for the plan's limits now (Codex contacts its server) |
| `--json` | Machine-readable output |

```sh
sightglass ai models --speed-test llama3.2
sightglass ai usage
sightglass ai status --provider openai --provider github --online
```

`--provider` without `--online` is refused with one line naming the hosts it would contact, for example "Provider status contacts status.openai.com; add --online to allow it".

Example output (`ai usage`, one tool):

```text
Claude Code  source: usage-logs
  limits: Claude Code reports its limits only to a status line; turn on Live limits
  ≈ counted from this Mac's logs (no limit, no countdown)
    5-hour block since 14:05       ≈120 msgs  in 2,000  out 85,000  cache write 400,000  cache read 9,000,000
    today                          ≈310 msgs  in 5,500  out 240,000  cache write 1,100,000  cache read 26,000,000
    last 7 days                    ≈1,400 msgs  in 21,000  out 900,000  cache write 4,800,000  cache read 110,000,000
```

### history

Usage: `sightglass history [--last 1h | --from <ISO8601> --to <ISO8601>] [--step <s>] [--count <n>] [--json] [--db <path>]`

| Option | Meaning |
|---|---|
| `--last <span>` | Range ending now: `s`, `m`, `h` or `d` (30m, 2h, 7d). Default: the last hour |
| `--from`, `--to` | An ISO 8601 range, such as `2026-11-29T08:00:00Z`. `--to` alone is the hour before it. `--last` together with `--from` or `--to` exits 64 |
| `--step <s>` | Seconds per row (1 to 86400, default 60) |
| `--count <n>` | Owners and processes to list (1 to 100, default 8) |
| `--db <path>` | History database (default `~/Library/Application Support/Sightglass/history.sqlite`) |
| `--json` | Machine-readable output |

```sh
sightglass history --last 2h --step 300
```

The owner rows are shares of the machine's core time over the range, and a last row, "Not attributed (other accounts, the kernel, exited processes)", holds the rest, so the rows add up to the core time in the header. The database path is printed with `~`. If there is no database at the path, the command says "No recorded history at … Sightglass records while it runs." and exits 64.

See [[History and Rewind]].

### receipt

Usage: `sightglass receipt (--worktree <path> | --owner <name or key> ...) [--last 1h | --from … --to …] [--json] [--db <path>]`. What a worktree or one or more owners cost over the span, beside the span before. `--owner` is repeatable. `--worktree` needs an existing folder. An owner name that matches nothing recorded, or a span with nothing recorded for it, is an error ("Nothing was recorded for … in …"), never a receipt of 0 s and 0 Wh.

```sh
sightglass receipt --worktree ~/Developer/project --last 1h
sightglass receipt --owner Safari --owner Docker --last 1d
```

See [Receipts, Share and Export](Receipts-Share-and-Export).

### insights, why, alerts

```text
sightglass insights [--lookback <min>] [--folder <path>]... [--at <time>] [--db <path>] [--json]
sightglass why [slow|hot|battery|disk] [--at <time>] [--db <path>] [--json]
sightglass alerts [--rules <file.json>] [--days <n>] [--at <time>] [--db <path>] [--json]
```

| Option | Meaning |
|---|---|
| `--db <path>` | History database (default: the app's, `~/Library/Application Support/Sightglass/history.sqlite`) |
| `--at <time>` | Evaluate as of this ISO 8601 time instead of now |
| `--lookback <min>` | `insights`: minutes of history the rules look back over (default 60) |
| `--folder <path>` | `insights`: measure the worktrees and dependency folders under this folder first, so Idle cost can judge the disk they hold (repeatable; nothing is measured without it) |
| `--rules <file>` | `alerts`: a JSON array of alert rules (default: the built-in example rules) |
| `--days <n>` | `alerts`: days to replay (default 7) |
| `--json` | Machine-readable output |
| `-h`, `--help` | Show this help |

Every finding names who, gives the numbers and the stretch of history behind them. Forecasts and inferences are marked ≈. Nothing is sampled: only recorded history is read, plus the folder sizes `--folder` asks for. An `--folder` that does not exist, or an `alerts --rules` file that is missing or malformed, is a usage error (exit 64).

```sh
sightglass why hot
sightglass insights --lookback 180
sightglass alerts --days 14
```

See [[Insights and Why]] and [[Alerts and notifications]].

### serve

Usage: `sightglass serve --metrics --port <n> [--interval <s>]`

Serves the current figures in the Prometheus text format at `http://127.0.0.1:<n>/metrics`, on the loopback interface only, until stopped (Ctrl-C). Nothing listens unless this runs. Readings that are unavailable are left out, never written as 0.

| Option | Meaning |
|---|---|
| `--metrics` | Required: the only thing `serve` offers |
| `--port <n>` | Required: the port, 1024 to 65535 |
| `--interval <s>` | Seconds between samples (1 to 60, default 5) |

```sh
sightglass serve --metrics --port 9464
```

The metric names and labels are on [[Metrics endpoint]].

### capture

Usage: `sightglass capture <file.json> [--interval <s>]`

Reads the CPU, memory, network and process sources twice, `<s>` seconds apart (default 2), and writes the raw readings and the engine's result to `<file.json>`. Every process name, path and folder is replaced by a token and arguments are dropped, so the file can be shared. The help says to add it under `Tests/SightglassEngineTests/Fixtures/`; the replay tests read `Tests/SightglassEngineTests/Fixtures/replay/`.

| Option | Meaning |
|---|---|
| `<file.json>` | Required: the file to write |
| `--interval <s>` | Seconds between the two reads (default 2; the code accepts 0.5 to 60) |

```sh
sightglass capture ~/fixture.json
```

What the file holds and how it is anonymised: [[Capture]].

## JSON output

Every command except `serve` and `capture` takes `--json`. The output is pretty-printed with sorted keys, and dates are ISO 8601 in UTC with microseconds (`"2026-11-29T05:46:06.123456Z"`). Every reading carries its state, so "unknown" can never be mistaken for zero:

```json
{ "state": "measured", "value": 0.42 }
{ "state": "estimated", "value": 1.5 }
{ "state": "unavailable", "reason": "Needs two samples to see whether it is busy" }
```

Byte counts are exact integers. CPU values in JSON are fractions: in `top` 1.0 is one core fully busy (its JSON carries a `cpuConvention` field saying so), while `vitals` gives a share of all cores.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success (including `--help`) |
| 1 | The command ran but failed (for example, a database that cannot be read, a port that cannot be bound, or a capture that cannot be written) |
| 64 | Usage error: an unknown command or option, a bad value, a folder that does not exist, or no history database at the path. Standard error gets one line with the problem, then "See `sightglass <command> --help`." |

## Related pages

- [[Quick start]]
- [[Developer tools]], [[AI]], [[Network]], [[Updates]]
- [[Metrics endpoint]], [[Capture]]
- [[History and Rewind]], [[Insights and Why]]
- [[Accuracy]]
