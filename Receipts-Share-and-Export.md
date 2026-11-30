# Receipts, Share and Export

Four ways to take figures out of Sightglass: receipts (what a piece of work, a worktree or some owners cost over a span, beside the span before), Share (an image or JSON of a stretch or a receipt), the Timeline's export of a selected stretch as JSON or CSV, and the export and import of settings. Nothing here uploads anything: every file is written only where you choose. As of commit b109a19 on `main`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/feature-receipt-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/feature-receipt-light.jpg" width="420" alt="A receipt">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/feature-share-card-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/feature-share-card-light.jpg" width="420" alt="A Share card">
</picture>

## Receipts

A receipt totals what something cost over a span from the exact integer sums in recorded history ([[History and Rewind]]), and puts the same figures for an earlier span beside it.

| Figure | From |
|---|---|
| Duration | the span's length |
| Core time | CPU time of the subject's processes |
| Peak memory | the highest memory of the subject's processes |
| Energy | the CPU energy the kernel charged to them, in Wh |
| Transferred | network in plus out |
| Written | bytes written to disk |

- **Transferred** for owners comes from the per-app network traffic the app records each minute while history recording is on (see [[Network]]); spans recorded before that, or while recording was off, have none. Worktree receipts have no Transferred figure: network traffic is recorded per owner, not per worktree, so it is a dash there.
- A figure gets ≈ when part of the subject may have been folded into "other" in some interval (the store keeps the top 10 owners by name per interval), so the figure is a lower bound.
- A receipt only counts recorded time; a span with nothing recorded says "No history recorded for this span".

### In the app: Recent work

The Developer panel shows **Recent work**: receipt cards for the last two finished work units (builds, tests, installs, pulls, agent sessions, simulator runs) that ran in a git worktree. Each card shows **This run** and **Previous**, where Previous is the last earlier unit of the same kind if one is known, otherwise the span of the same length just before. A chip gives the change in core time ("+12% core time vs previous") or **No previous run**. The figures are charged to the whole worktree over the unit's span, so anything else that ran there is counted too; they always carry ≈ for that reason. Each card has **Share this moment** (see below).

The Developer area in the main window lists finished units too, under **Builds, tests and installs**, with the same recorded receipt beside the previous similar run (same kind, worktree and command shape, or tool).

### The `receipt` command

```
sightglass receipt (--worktree <path> | --owner <name or key> ...) [--last 1h | --from … --to …] [--json] [--db <path>]
```

| Option | Meaning |
|---|---|
| `--worktree <path>` | The processes whose working directory is inside this worktree |
| `--owner <name or key>` | An owner by name or key, as recorded; repeat it to add owners together. The first recorded owner that matches is used; no match is an error |
| `--last` | A length back from now, such as `30m`, `2h`, `7d` (default `1h`) |
| `--from`, `--to` | An ISO 8601 range instead |
| `--json` | Machine-readable: exact sums (core-nanoseconds, nanojoules, bytes), the amount possibly in "other" for each, the previous span's figures, peak memory |
| `--db` | Read another history file |

`--worktree` must name a folder that exists ("No folder at …"). A span in which nothing was recorded for the worktree or owners is an error ("Nothing was recorded for …"), not a receipt of zeros. Both exit with code 64.

The text output is a table of Duration, Core time, Peak memory, Energy, Transferred and Written, with columns **THIS SPAN** and **SPAN BEFORE** (the span of the same length immediately before), then how much of the span was recorded. At b109a19 that last line always ends "Per-app network is not reported on this macOS.", even when owner traffic was recorded; the Transferred row is the figure to read. For example:

```
sightglass receipt --worktree ~/Developer/project --last 2h
```

See [[Command-line tool]].

## Share

**Share this moment** (the share icon) writes a stretch of history as a picture or as JSON. It appears:

- in the Timeline, beside Rewind: it shares the selected stretch, else the visible range, else the last hour;
- in a panel's selection bar, after dragging across a graph: it shares that stretch;
- on a receipt card: it shares the receipt's figures (no graph).

The popover has **Hide app names** (owners become "Owner 1", "Owner 2"… and keep their rank and share), **Image…** and **JSON…**. Each asks where to save; the file name is "Sightglass *yyyy-MM-dd HH.mm*.png" or ".json". The image is drawn at 2× in the app's current light or dark appearance.

What a stretch's moment holds:

| Part | Content |
|---|---|
| CPU | about 120 steps of CPU as a share of all cores (average, minimum, maximum per step) |
| Who used the CPU | the top 5 owners by CPU time with share and core-seconds, and "Other" |
| Figures | **CPU average**, **CPU peak**, **Core time**, **Energy** (Wh), **Memory peak**; estimated ones are marked |
| Gaps | stretches with nothing recorded |

The JSON uses the same fields (`title`, `start`, `end`, `cpu`, `owners`, `figures`, `gaps`), with ISO 8601 dates. A range with nothing recorded says "No history recorded in this range".

## Timeline export (JSON or CSV)

A selected stretch can be exported with one row per step and every lane's average:

- in the Timeline: drag across the lanes, then **Export** › **JSON…** or **CSV…** in **Selected stretch**;
- in a panel: drag across a graph, then **JSON** or **CSV** in the bar under it. The panel uses the Timeline's own export, on the smallest Timeline range that holds the stretch, cut to the stretch.

The step is the Timeline range's step: 10 s for 1 h, 1 min for 6 h, 5 min for 24 h, 30 min for 7 d, 3 h for 30 d, 12 h for 90 d. Where history keeps less detail the steps are coarser, and `seconds` says how long each row is.

| Column | Unit |
|---|---|
| `start` | ISO 8601, UTC (as the command-line tool writes times) |
| `seconds` | length of the step |
| `cpu_cores` | busy cores |
| `memory_bytes` | memory used |
| `swap_bytes` | swap used |
| `power_watts` | system power |
| `network_bytes_per_second` | network in plus out |
| `cpu_temperature_celsius` | CPU temperature |

A step with no value for a column is empty in CSV and `null` in JSON, never 0. The JSON wraps the rows with `start`, `end`, `step_seconds` and a `note` ("Averages per step; null where nothing was recorded."). The file name is "Sightglass *yyyy-MM-dd HH.mm*.csv" or ".json".

For a range from the command line, `sightglass history --json` gives a per-step export too ([[History and Rewind]]).

## Settings export and import

Settings › **General** › **Settings file** › **Move settings to another Mac**: **Export…** and **Import…**.

- **Export…** writes every choice the app keeps in its defaults as a property list ("Sightglass Settings.plist"). This includes alert rules and Insights rule switches, which are kept in the same defaults.
- What only means something on this Mac stays out, and an import never overwrites it: window frames, panel positions and pinned panels, permission answers, first-run state, the last update check, and the sync settings.
- **Import…** reads such a file, writes its settings, and offers to restart ("Settings imported", "Sightglass restarts to use them.", **Restart** or **Later**), since the app reads its settings at launch. A file that is not a Sightglass export, or that a newer Sightglass wrote, is refused with that reason.
- The history file is not part of the export.

To keep the same file up to date in a folder your Macs share, use Settings › General › **Sync** instead; see [[Settings sync]].

See [[Settings reference]].
