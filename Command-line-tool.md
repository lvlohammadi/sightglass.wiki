# Command-line tool

`sightglass` is the command-line tool that ships with the app. It prints the same figures the app shows, as text tables or as JSON, and reads the app's recorded history. This page lists every command with its options, a short example, the JSON format and the exit codes, as of `main` at df6fc92 (after v0.1.0-beta.2).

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

The tool does not need the app to be running. When the app is recording, `vitals` and `top` read its history instead of sampling (pass `--sample` to sample anyway); `history`, `receipt`, `insights`, `why` and `alerts` read only recorded history (`insights --folder` also measures folder sizes). See [[Installation]] and [[Building from source and contributing]].

## Conventions

- A dash (`—`) means the reading is unavailable; it is never shown as zero.
- A leading `≈` marks an estimate.
- CPU figures in `top`, `agents` and `units` are a share of one core (100% = one core busy). `vitals` gives CPU as a share of all cores.
- Disk sizes use decimal units, as Finder does (1 GB = 1,000,000,000 bytes).
- Times are local in text output and ISO 8601 UTC in JSON.

## Global options

These apply to `vitals`, `top` and `ports`. Other commands take the options listed in their own sections; every command accepts `--json` and `--help`.

| Option | Meaning |
|---|---|
| `--json` | Machine-readable output |
| `--interval <s>` | Seconds between the two samples a rate needs (0.2 to 60) |
| `--count <n>` | `top`: rows to show (default 12) |
| `--by <key>` | `top`: sort by `cpu`, `memory` or `energy` (default `cpu`) |
| `--worktrees` | `top`: slice by git worktree instead of by owner |
| `--processes` | `top`: one row per process (with its owner) instead of per owner |
| `--sample` | `vitals`, `top`: sample here even while the app is recording (otherwise its history is read) |
| `-h`, `--help` | Show the help |
| `--version` | Show the version (`sightglass 0.1.0-beta.2`) |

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
| `ai` | Local models, coding-tool usage and limits, provider status |
| `history` | A recorded range: CPU, memory, power, network, disk, top owners and processes |
| `receipt` | What a worktree or owners cost over a span, beside the span before |
| `insights` | Findings from recorded history: who used what, when, with the numbers |
| `why` | Why is it slow, hot, draining or filling: a cause chain of measured facts |
| `alerts` | Alert rules replayed over recorded history: how often each would have fired |

### vitals

Options: `--interval`, `--sample`, `--json`.

```sh
sightglass vitals --sample
```

Example output:

```text
Sightglass 0.1.0-beta.2 · MacBook Pro · M3 Pro · 18 GB · macOS 27.2.1 · up 2 d 4 h

CPU       12%   user 8%  system 4%   load 2.10 2.35 2.40
          performance 18%  efficiency 9%   5 performance + 6 efficiency cores
Memory    62%   11.2 GB of 18 GB   pressure normal   swap 0 bytes
          app 5.1 GB  wired 2.9 GB  compressed 1.8 GB  cached 3.4 GB
GPU       4%   0.6 GB in use
Network   ↓ 12 KB/s  ↑ 3.0 KB/s   Wi-Fi (en0)
Disk      120 GB free of 494 GB   read 1.1 MB/s  write 0.4 MB/s
Power     9.5 W   battery 100% · on AC   adapter 68.0 W   health 95% · 120 cycles
Thermal   48 °C   fans — rpm   state nominal
Itself    8 MB (this command, not the app)

Rates measured over 1.00 s. — unavailable, never shown as zero. ≈ estimated.

Sampled by this command over 1.0 s (--sample).
```

### top

Options: `--count`, `--by`, `--worktrees`, `--processes`, `--interval`, `--sample`, `--json`.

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
```

`--worktrees` groups the same processes by the git worktree they run in; `--processes` lists processes with their owner. The output ends with a remainder row so the rows add up to the machine's total.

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

Without `--folder`, the command looks in the current directory and in the working directories of running processes. See [[Developer tools]].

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
Claude Code  41200  ≈working  12.0%  610 MB  0.30 W      6  1 h 20 m  ~/Developer/project
Codex        41950  ≈waiting  <0.1%   40 MB  0.00 W      2      25 m  ~/Developer/project-search
```

### containers

Usage: `sightglass containers [--interval <s>] [--json]`

```sh
sightglass containers
```

Example output:

```text
Docker Desktop 29.7.2 · ~/.docker/run/docker.sock · VM 4 CPUs, 8.0 GB
  On the Mac: 6.0% of a core, 3.9 GB, 0.09 W, 11 processes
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

### deps, caches, toolchains

Usage: `sightglass deps|caches|toolchains [options]`. See [[Developer tools]] for the ecosystems and clean-up rules.

| Option | Meaning |
|---|---|
| `--json` | Machine-readable output |
| `--root <path>` | `deps`: folder to search (repeatable; default: your home folder without Library) |
| `--with-stores` | `deps`: also measure the package stores the folders link to, and count them together |
| `--no-size` | Do not measure sizes |
| `--cache-file <path>` | Reuse and update measurements saved in this file |
| `--count <n>` | Rows to show in tables (default: all) |

The KiB column is exactly what `du -sk` prints for the same folder. "Exclusive" is what removing the folder alone would free (APFS clones and outside hard links excluded). `caches` prints each tool's clean-up command, or "none:" with the reason; it never runs them.

```sh
sightglass deps --root ~/Developer --count 20
sightglass caches --no-size
sightglass toolchains --json
```

Example output (`caches --no-size`):

```text
ECOSYSTEM   CACHE                SIZE  KiB (du -k)  PATH                 CLEAN-UP
JavaScript  npm download cache      —            —  ~/.npm/_cacache      /opt/homebrew/bin/npm cache clean --force
JavaScript  pnpm metadata cache     —            —  ~/Library/Caches/pnpm  none: pnpm has no command that clears its whole metadata cache; it is rebuilt from the registry
Go          Go build cache          —            —  ~/Library/Caches/go-build  /usr/local/go/bin/go clean -cache
```

### ai

Usage: `sightglass ai [models|usage|status] [options] [--json]`. See [[AI]].

| Subcommand | What it does |
|---|---|
| (none) | Everything below (provider status only with `--provider`) |
| `models` | Local model servers: loaded models, memory, unload timer, the server's own cost |
| `usage` | Claude Code, Codex and Cursor: the plan's limits from each tool's own source, ≈ local log counts |
| `statusline` | For Claude Code's `statusLine` setting: keeps the plan's limits Claude Code passes in on standard input and prints a short line |
| `status` | Status pages of the providers named with `--provider` (none is contacted otherwise) |

| Option | Meaning |
|---|---|
| `--endpoint <kind>@<port>` | Also ask this local server (kind: `ollama`, `lm-studio`, `openai-compatible`); `<kind>@<host>:<port>` with a loopback host also works |
| `--speed-test <model>` | `models`: run one speed test against `<model>` on the first server that lists it |
| `--provider <id>` | `status`: read this provider's public status page (`anthropic`, `openai`, `cursor`, `github`); repeatable |
| `--interval <s>` | `models`: seconds between the two samples a CPU rate needs (0.2 to 60, default 1) |
| `--now <time>` | `usage`: read as if at this ISO 8601 time, so a closed window can be checked by hand |
| `--time-zone <id>` | `usage`: count "today" in this zone (default: the Mac's) |
| `--codex-cli` | `usage`: ask the installed `codex` command for the plan's limits now (Codex contacts its server) |
| `--json` | Machine-readable output |

```sh
sightglass ai models --speed-test llama3.2
sightglass ai usage
sightglass ai status --provider openai --provider github
```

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
| `--from`, `--to` | An ISO 8601 range, such as `2026-11-29T08:00:00Z` |
| `--step <s>` | Seconds per row (1 to 86400, default 60) |
| `--count <n>` | Owners and processes to list (1 to 100, default 8) |
| `--db <path>` | History database (default `~/Library/Application Support/Sightglass/history.sqlite`) |
| `--json` | Machine-readable output |

```sh
sightglass history --last 2h --step 300
```

See [[History and Rewind]].

### receipt

Usage: `sightglass receipt (--worktree <path> | --owner <name or key> ...) [--last 1h | --from … --to …] [--json] [--db <path>]`. What a worktree or one or more owners cost over the span, beside the span before. `--owner` is repeatable.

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
| `--db <path>` | History database (default: the app's) |
| `--at <time>` | Evaluate as of this ISO 8601 time instead of now |
| `--lookback <min>` | `insights`: minutes of history the rules look back over (default 60) |
| `--folder <path>` | `insights`: measure the worktrees and dependency folders under this folder first, so Idle cost can judge the disk they hold (repeatable; nothing is measured without it) |
| `--rules <file>` | `alerts`: a JSON array of alert rules (default: the built-in example rules) |
| `--days <n>` | `alerts`: days to replay (default 7) |
| `--json` | Machine-readable output |

Every finding names who, gives the numbers and the stretch of history behind them. Forecasts and inferences are marked ≈. Nothing is sampled: only recorded history is read.

```sh
sightglass why hot
sightglass insights --lookback 180
sightglass alerts --days 14
```

See [[Insights and Why]] and [[Alerts and notifications]].

## JSON output

Every command takes `--json`. The output is pretty-printed with sorted keys, and dates are ISO 8601 in UTC with microseconds (`"2026-11-29T05:46:06.123456Z"`). Every reading carries its state, so "unknown" can never be mistaken for zero:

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
| 1 | The command ran but failed (for example, no recorded history at the database path) |
| 64 | Usage error: an unknown command or option, or a bad value. The usage text follows the message on standard error. |

## Related pages

- [[Quick start]]
- [[Developer tools]], [[AI]], [[Network]]
- [[History and Rewind]], [[Insights and Why]]
- [[Accuracy]]
