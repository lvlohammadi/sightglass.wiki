# History and Rewind

Sightglass keeps two kinds of history: the last hour in memory, and up to a year on disk in a SQLite file it records while it runs. This page covers what is recorded, how long it is kept and how large the file may grow, how history appears in every panel and the Timeline, Rewind, per-process history, the `history` command and the History settings. Everything here is as of commit b109a19 on `main` (after v0.1.0-beta.2).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-timeline-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-timeline-light.jpg" width="720" alt="The Timeline area">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/feature-rewind-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/feature-rewind-light.jpg" width="420" alt="Rewind">
</picture>

## The hour in memory

The engine keeps one hour of every vitals series on a one-second grid (3,600 points per series in ring buffers, a fixed amount of memory). The grid follows the engine's clock, not the read rate: in a performance mode that reads every 10 seconds, one read fills ten points, and the graph says so ("10-second points before 10:42") instead of drawing them as if read every second. Per-owner history is one frame per process sweep. The app copies this hour only while a panel or the window is open. ([docs/ARCHITECTURE.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/ARCHITECTURE.md), "History".)

A panel's **Live** and **1 h** ranges come from this hour. Longer ranges come from the file on disk.

## What is recorded on disk

The recorder writes every snapshot the sampler publishes, in its own task at utility priority. It starts at launch (unless the app is started with `--no-history`) and records:

- **System vitals**: CPU total, user and system, each core, memory used and its parts (app, wired, compressed, cached), swap, memory pressure, network in and out, disk read and write, GPU use and GPU memory, system power (as energy), battery charge, CPU and GPU temperature, thermal pressure, free and total space on the startup disk, the fastest fan, whether the Mac has a network connection, whether it runs on battery, and Sightglass's own CPU, memory and energy.
- **Per owner** (app, agent session, container runtime, model server): CPU time, energy, disk read, disk write and memory, from the engine's snapshots. Network bytes received and sent per owner are written separately, once a minute, from the network module's per-app traffic (your own processes' flows only; see [[Network]]).
- **Per worktree**: CPU time, energy and memory, with processes outside any worktree as their own slice.
- **Per process**: CPU time and memory for the busiest processes (see [Per-process history](#per-process-history)).
- **Internet quality**: one probe round every 60 s in Efficient, 30 s in Balanced and 15 s in Detailed, paused in Low Power Mode. `quality.router` and `quality.internet` hold round trips in microseconds; `quality.loss` is 0 or 1 per round to the public target, so a bucket's average is the loss fraction. The router is always probed (it is local); the public target only when you set one in the Network area. See [[Network]].
- **Markers**: internet drops (written once a drop ends, with its length and whether the router answered), app launches, thermal-state changes, CPU spikes (a sample at 80% or more of all cores and at least 40 points above the average of the previous 60 samples; at most one a minute), wall-clock changes and alert firings ([[Alerts and notifications]]).
- **Gaps**: stretches with no samples, with the reason (asleep, paused, not running, sampling stalled, clock moved forward). Graphs leave a gap empty and never join across it.

How finely a series is recorded depends on how often the engine reads it, which the performance mode decides ([[Performance modes and own cost]]):

| Mode | Vitals | Owners | Disk space | Connectivity | Fans and system power |
|---|---|---|---|---|---|
| Efficient (default) | every 10 s (menu bar values at its refresh) | every 30 s | every 2 min | every 10 s | every 30 s |
| Balanced | every 2 s | every 10 s | every 1 min | every 2 s | every 10 s |
| Detailed | every second | every 5 s | every 30 s | every second | every 5 s |

(From `RecordedHistoryStore.recordedSeries` in [Stores.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Models/Stores.swift). While a panel or the window shows a feed, it is read at full rate.)

## Tiers and retention

Data thins with age. It lives in the finest tier while it is young, is then summed into the next tier, and so on; data older than the last tier is dropped. Each width divides the next, so a coarse bucket is the exact sum of the finer ones: totals are never lost by thinning, only detail.

| Tier | System vitals | Per owner, worktree and process |
|---|---|---|
| 1 | 1 s, kept 1 hour | 5 s, kept 1 hour |
| 2 | 10 s, kept 24 hours | 1 min, kept 24 hours |
| 3 | 1 min, kept 7 days | 5 min, kept 7 days |
| 4 | 15 min, kept 90 days (default) | 1 h, kept 90 days (default) |

The **Keep** setting changes how long the coarsest tier keeps data (7, 30, 90 or 365 days). With 7 days the fourth tier is dropped and the 1-minute (vitals) and 5-minute (owners) tiers are the last. Retention is measured back from the newest stored sample, not from the clock at the time of maintenance.

Per owner, each interval keeps the top 10 owners by name for each measure; the rest are summed into "other", so the total stays exact.

## The file

| Property | Value |
|---|---|
| Location | `~/Library/Application Support/Sightglass/history.sqlite` (with `-wal` and `-shm` beside it). The released app's copies and the command-line tool share it; a copy with any other bundle identifier (a test or measurement copy) records to its own `history-<identifier>.sqlite` |
| Journal | write-ahead log, truncated back to 4 MB after each checkpoint |
| Flush | samples are summed in memory and written in one transaction at least every **5 seconds** of sample time; a crash loses at most that much |
| On quit | the recorder flushes what it holds (the app waits up to 2 seconds) |
| Maintenance | about once a minute: roll-ups into coarser tiers, dropping expired data, the size cap |
| Integrity | `quick_check` when the app opens the file; a damaged file is moved aside as `history.damaged.sqlite` (replacing an older copy) and a fresh file is started |

### Two copies of the app

Added in 1.0.1, after the 1.0.0 verifier found a short-lived process recorded with 0.0 s of CPU time: a copy from before the recorder lock (the 0.1.0 pre-releases) and a newer copy writing one file numbered owners separately, and the newer copy pruned rows the older one still used.

- **A second writer is noticed.** Maintenance sees owners numbered by another copy, stops pruning and numbers after them. Pruning checks inside its transaction that no kept row loses its owner, and prunes nothing if one would.
- **A copy refuses to record while an older, lock-less copy runs.** History then reads "*name* is also running and records the same history in an older way. Quit it to record here."
- **Orphaned rows are removed once.** Rows already left without an owner are deleted once at start and counted; nothing says whose they were, so they cannot be restored.
- **Test copies use their own file**, as in the table above; `scripts/measure-overhead.sh` refuses to measure a copy that has the main file open.

### When the file is full

The **Largest file** setting (default 200 MB) caps the database's used size. When it is exceeded, maintenance first sums the oldest fine-grained data into the next tier early, tier by tier (detail is lost, totals are not), and only then drops the oldest data of the last tier, an eighth of what is left at a time, until it is under the cap. Free pages are given back to the file system when a quarter of the file is free.

On an M3 Pro at build 9599155, five minutes of recording in Efficient mode wrote 4.4 MB, most of it the write-ahead log that maintenance folds in, and added about 0.2 points of CPU and 5 MB to the app ([docs/overhead.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/overhead.md)).

## History in every panel

The CPU, Memory, Network, Disk and Power and heat panels share the same history controls (DESIGN.md 7.1.1):

- **Range**: Live, 1 h, 6 h, 24 h, 7 d. Live and 1 h come from the hour in memory; 6 h, 24 h and 7 d are read from the file. A recorded range with nothing behind it says so in its graph.
- **Playhead**: hovering over a graph moves the playhead and the panel shows that moment. A click pins it ("At *time*" with **Now** to go back); a second click lets it follow the pointer again.
- **Stretch selection**: dragging across a graph selects a stretch. A bar under the graph then shows the span with **Share this moment**, **JSON** and **CSV** (export of the stretch, one row per step), **Timeline** (opens the stretch in the Timeline) and a button to clear the selection (Esc).
- **Processes at a past moment**: when the CPU or Memory panel's list shows processes, a pinned moment, a selected stretch or a range other than Live makes it list the processes recorded then, labelled as a recorded top list (the store keeps the busiest ten per interval, not every process).
- **Usual range band**: the CPU, Memory and Network graphs draw a band behind the line, "Usual for this hour on this Mac": the lower and upper quartile of that hour of the day over the last 7 days, with the median. It appears only once at least 4 past hours exist at that hour of the day. See [[Insights and Why]].

## Timeline

The main window's Timeline shows recorded history as stacked lanes (CPU, Memory, Energy, Network, Temperature) over 1 h to 90 d, with a playhead, stretch selection, events and export. See [[Main window]].

## Rewind

Rewind replays the last hour of recorded history. It is in the combined panel's **Sightglass itself** block (part of the default layout) and at the top of the Timeline.

| Control | What it does |
|---|---|
| Play (**Play the last hour**) / Pause | Plays from the start of the hour ending when you pressed play |
| **Replay speed** | ×30 (default) or ×120 |
| **Step back** / **Step forward** | One recorded frame back or forward, and pauses |
| The track | Click or drag to jump to that point of the hour |

While the control has keyboard focus (click it or Tab to it), Space plays and pauses (with nothing loaded it loads the hour first) and ← and → step one recorded frame, paused.

While it plays it shows the clock time of the playhead and how far it is from the end, then the machine at that moment: **CPU**, **Memory**, **Power**, **Down** (download rate) and the three busiest owners by CPU. A moment with nothing recorded shows a dash; an hour with no history shows "No history recorded yet".

Rewind reads history a page (five minutes) at a time, never one query per frame, and its 10 Hz pacing task exists only while it plays, so a stopped Rewind costs nothing. Closing the panel or leaving the Timeline stops it.

### Queries not yet shown in the app

The history library has three queries that no view or command uses at b109a19: `ownerTimeline` (the top owners per step over any range, plus "other", the total, a lowest-to-highest band and the gaps), `summary(of:cores:owners:)` (average and peak cores, core-minutes, Wh and the leading owners over a stretch), and, in the network module, `TrafficHistory.periods` (use by app and by site for today, this week and this month). The Timeline's selected-stretch figures come from its own summary, not from these.

## Per-process history

Besides owners, the recorder stores single processes: the engine lists the top 200 processes by CPU in each sweep, and the store keeps the busiest per interval by CPU and by memory. Processes are identified by pid and name, with the owner they were charged to. Totals over processes are the totals of the listed processes, not of the machine; owner figures are the machine-wide ones.

Per-process history shows in the panels' recorded process lists (above) and in `sightglass history`. `sightglass top --processes` shows the current sample, not history.

## The `history` command

```
sightglass history [--last 1h | --from <ISO8601> --to <ISO8601>] [--step <s>] [--count <n>] [--json] [--db <path>]
```

| Option | Default | Meaning |
|---|---|---|
| `--last` | `1h` | A length back from now: a number with `s`, `m`, `h` or `d` (`30m`, `2h`, `7d`) |
| `--from`, `--to` | | An ISO 8601 range (`--to` defaults to now) |
| `--step` | 60 | Seconds per row of the JSON export (1 to 86400) |
| `--count` | 8 | Owners and processes to list (1 to 100) |
| `--json` | | Machine-readable output |
| `--db` | the app's file | Read another history file |

The text output gives the database path (with `~` for your home folder) and, for the range: CPU (average, peak and when, core time), Memory (average, peak), Power (average, watt-hours), Network (in, out), Disk (read, written), CPU temperature (average, peak); **Owners by CPU time** with core time and share of the machine's core time, plus a row "Not attributed (other accounts, the kernel, exited processes)" for the rest, so the rows add up to the core time in the header; **Processes by CPU time (the busiest are recorded)**; and **Not recorded:** with the first five gaps and their reasons. A dash means not recorded; a leading ≈ marks an estimate. Times are local in text and ISO 8601 UTC in JSON. The JSON adds a per-step export of the series and owners.

The command opens the file read-only and never samples. With no file it says "No recorded history at *path*. Sightglass records while it runs." `vitals` and `top` do not read the history file: they ask the running app for the sample it shows, and sample on their own when it does not answer (or with `--sample`). See [[Command-line tool]].

## History settings

Settings › **History** › **On disk**:

| Setting | Choices | Default | Effect |
|---|---|---|---|
| **Keep** | 7, 30, 90, 365 days | 90 days | How long the coarsest tier keeps data |
| **Largest file** | 50 MB, 100 MB, 200 MB, 500 MB, 1 GB | 200 MB | The size cap described above |
| **Now** | | | The file's current size (with its log), and **Show in Finder** |

"Changes apply at the next launch." Both are read when the recorder starts.

Moving **Keep** to or from 7 days changes the file's tier widths (the fourth tier is added or removed). At the next launch the store moves the existing rows to the new tiers in one transaction instead of starting a new file: a width that stays only changes its tier number, a width that goes is summed into the next coarser one, and rows of a width coarser than every new tier (data older than the shorter retention keeps) are dropped, as that retention would drop them. Switching between 30, 90 and 365 days keeps the widths and the file.

The history file is not part of the settings export ([Receipts, Share and Export](Receipts-Share-and-Export)). See also [[Settings reference]] and [[Privacy and permissions]]: the file stays on this Mac.
