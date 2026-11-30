# Insights and Why

Insights are fixed rules run over recorded history ([[History and Rewind]]). Each finding names who or what it is about, gives the numbers, and points at the stretch of history behind them; "Why" answers four questions with a chain of measured facts. Nothing is sampled for either: they read what was recorded, plus the folder sizes the app's Developer and Packages views last measured (or that `--folder` asks the command to measure). This page lists every rule with its thresholds, the "normal for this Mac" baselines, the cause chains, where they appear in the app, and the `insights` and `why` commands, as of commit b109a19 on `main` (after v0.1.0-beta.2). Source: [Sources/SightglassInsights](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassInsights).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-insights-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-insights-light.jpg" width="720" alt="The Insights area">
</picture>

## How a finding works

- A finding has a **rule**, a **severity** (info, warning or critical), a **subject** (an owner, a worktree, a system series, the startup disk, or "This Mac"), one sentence with the numbers, the facts behind them, the stretch during which the condition held, and where to look in history.
- It is reproducible: the same history and the same evaluation time give the same finding with the same identity, numbers and text.
- Forecasts and inferences (**Possible leak**, **Disk filling**, and any share of system power) are marked as estimates, shown with ≈.
- Across evaluations, findings are kept in a ledger so that one episode is one finding: it opens once, keeps its identity while the condition continues (two episodes of the same rule and subject less than 3 minutes apart are one), resolves when the condition ends, and stays dismissed when you dismiss it until its episode ends. A later episode is a new finding. Resolved and dismissed findings are dropped 7 days after their episode ended.
- A rule that cannot judge (its series was never recorded, or too little was) produces no finding and says why instead.

## The rules

By default the rules look back over the last hour; three use their own windows. "Share of one core" means 100% is one core fully busy.

| Rule (chip) | Fires when | Severity | Window |
|---|---|---|---|
| **Sustained CPU** | One owner is above 80% of one core in every minute for at least 10 minutes. Gives its average, the busiest minute and its share of all busy CPU | warning | lookback |
| **Memory pressure** | Memory pressure is at warning or critical (lulls shorter than 5 minutes are one episode). When the onset is known, names launches (of owners holding 512 MB or more at onset) and the largest owner growth of 512 MB or more in the 10 minutes before; otherwise says it may have begun before recording | critical at critical pressure, else warning | lookback |
| **Swap growth** | Swap in use rose by 1 GB or more from its lowest to its highest minute | warning | lookback |
| **Possible leak** | One owner's memory grew by 512 MB or more along a line that fits well (R² ≥ 0.8), with at least 6 five-minute points and at least 80% of steps not shrinking. macOS's own services are excluded. An inference, so an estimate | warning | last 2 hours |
| **Thermal throttling** | Thermal state was serious or critical (stretches less than 5 minutes apart merged). Gives the hottest CPU temperature and the top three energy users of that stretch | critical at critical, else warning | lookback |
| **Battery drain** | Charge fell by 5 points or more over at least 10 minutes without rising. Gives the rate, system power and the owners that used the most energy with their share of system power | warning at 20 points an hour or faster, else info | lookback |
| **Disk filling** | Free space on the startup disk fell by 2 GB or more along a line that fits (R² ≥ 0.7) and, at that rate, runs out within 30 days. Needs 3 hours of free-space history first. A forecast, so an estimate | critical within a day, warning within a week, else info | last 6 hours |
| **Network traffic** | One owner moved 70% or more of the traffic of all owners, with at least 100 MB in all | info | lookback |
| **Idle cost** | A container runtime or model server held 512 MB or more for the last 30 minutes while using at most 1% of one core (needs 90% of those 30 minutes recorded); or a worktree or dependency folder holds 1 GB or more on disk with no activity (see below) | info | last 30 minutes |
| **Connection drops** | The Mac had no network connection for 30 seconds or more, one or more times | warning at 3 or more drops, else info | lookback |
| **Poor internet quality** | For 10 minutes or more of one-minute steps, loss to your public target was 5% or more, or its round trip 150 ms or more. Read from the recorded probe rounds, so it needs a public target set in the Network area ([[Network]]) | warning when the stretch's average loss is 20% or more, else info | lookback |

Notes at b109a19:

- **Network traffic** reads the per-owner network bytes the app records once a minute while history recording is on ([[Network]]). They cover only your own processes' flows. For a stretch with none recorded, the rule says "No per-owner network traffic is recorded (this macOS does not report it without elevated access)."
- **Idle cost** has a disk part: a worktree or dependency folder (`node_modules`, `.venv`, `target` …) of 1 GB or more with no activity. A worktree's activity is its processes and its last commit; a dependency folder's is the processes of the worktree it sits in and its own last use. In the app the sizes are the ones the Developer store and the Packages area last measured; on the command line, `sightglass insights --folder <path>` (repeatable) measures the worktrees and dependency folders under that folder first. A size that was not measured is left out, never counted as zero.
- How finely series are recorded follows the performance mode. In Efficient mode owners are recorded every 30 seconds and fans every 30 seconds, so short events are seen coarsely ([[Performance modes and own cost]]).

The thresholds are fixed in code (`InsightThresholds` in [Configuration.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassInsights/Model/Configuration.swift)); the only setting is whether each rule is on.

## Normal for this Mac

The history module keeps a baseline per hour of the day: the median and the lower and upper quartiles of that hour's level over the last 7 days. A band exists only when at least 4 past hours at that hour of the day were recorded. It is used in two ways:

- **Usual range band** behind the CPU, Memory and Network panel graphs and the Timeline's CPU and Memory lanes ("Usual for this hour on this Mac", "band: usual here").
- **Marks** in the Apps area's inspector for the selected owner's memory and CPU: the average of the last 15 minutes is marked, for example "2.1× its usual memory", when it is above the band's upper quartile and at least 1.5× the median. When there is not enough history at this hour, a line says so ("Not enough history at this hour of day: 2 of 4 hours.").

The baselines are part of the recorded history, so they start empty and fill as Sightglass runs at different hours.

## Why: cause chains

Four questions, each answered by explicit rules over the recent past. A chain reads left to right, effect first, each link caused by the next: for example "fans 4,100 rpm ← CPU 91 °C ← Safari 114% of a core over 10 m". Each link is a measured fact with its number and time. When the data does not support another link the chain stops and says why: not enough was recorded, there is no problem to explain, or no single cause stands out.

| Question | Looks back | How the chain is built |
|---|---|---|
| **Why is it slow?** | 10 minutes | Memory pressure first (with swap growth, then the largest memory owner if it holds 25% or more of memory in use); else the CPU if 80% or more of all cores were busy; else thermal throttling; then the owner that did 25% or more of the CPU work. Otherwise "No measured cause…" with the figures |
| **Why is it hot?** | 10 minutes | Fan speed, then the hottest CPU temperature; hot means 80 °C or more, or a thermal state of fair or worse; then the owner that did 25% or more of the CPU work. Otherwise "Not hot: …" |
| **Why is the battery draining?** | 30 minutes | The fall in charge (1 point or more counts as draining), then system power, then the owner that drew 15% or more of system power |
| **Why is the disk filling?** | 6 hours | Free space and how much was lost (1 GB or more counts as filling), then the bytes written, then the owner that wrote 25% or more of them |

The slow, hot and battery chains need at least half of their window recorded before they say anything; the disk chain needs 30 minutes of free-space history.

## In the app

### Insights area

In the main window ([[Main window]]), **Insights** has three parts:

- **Why**: four buttons, one per question. Each answer appears as a row of chips; clicking a chip opens its stretch in the Timeline. Hovering a chip shows its numbers.
- **Findings**: one card per finding with the subject ("This Mac", "Startup disk", an owner or worktree), the rule chip coloured by severity, "estimate" when it is one, its status ("open since 14:02", "resolved 14:30", "dismissed"), the sentence, up to four facts, when it held, a small graph of the evidence, **Show in Timeline** and, for an open one, **Dismiss**. **Show resolved** (on by default) also lists resolved and dismissed findings. With none: "No findings in the last hour."
- **Rules**: **Notify for critical findings** (on by default; see [[Alerts and notifications]]), then a switch for each rule. A rule that could not judge shows why under its switch. Switched-off rules are not shown and do not notify.

The findings are evaluated when the area opens and then every five minutes while it, or a panel's findings line, is on screen; nothing is evaluated for display while no view shows them.

### Elsewhere

- **Panels**: the Disk panel shows open **Disk filling** and **Idle cost** findings, and the Memory detail view shows **Possible leak**, **Memory pressure** and **Swap growth** (at most three, most severe first). Clicking one opens its stretch in the Timeline.
- **Why?** in the combined panel's **Sightglass itself** block opens the Why control and answers "Why is it slow?" and "Why is it hot?" afresh each time.
- **Search** lists findings and opens Insights.
- **Battery impact** in the Power and heat panel is computed from the live figures (system power, the battery's own time estimate and each owner's power), not by these rules. See [Power and heat panel](Panel-Power-and-heat).

## The `insights` command

```
sightglass insights [--lookback <min>] [--folder <path>]... [--at <time>] [--db <path>] [--json]
```

| Option | Default | Meaning |
|---|---|---|
| `--lookback <min>` | 60 | Minutes the rules look back over (5 to 1440). The leak, disk and idle rules keep their own windows |
| `--folder <path>` | none | Measure the worktrees and dependency folders under this folder now, so Idle cost can judge the disk they hold. Repeatable; nothing is measured without it |
| `--at <time>` | now | Evaluate as of this ISO 8601 time, for example `2026-11-29T07:30:00Z` |
| `--db <path>` | the app's file | Read another history file |
| `--json` | | The whole report: `evaluatedAt`, `findings`, `notes`, `chains`, `normal`, `batteryImpact`, `cost` |

It runs every rule (rule switches in the app do not apply) with a fresh ledger, so every finding shows as open or resolved, never dismissed. The text output starts with "Insights as of *time* (last 1 h; *n* findings)". Each finding is a line with severity, rule, subject, status and "estimate" where it applies, then the sentence, each fact with its time or stretch, the evidence stretch and series, and the finding's `id`. **Not judged:** lists rules that could not judge and why. The last line is the cost: history queries, wall time and process CPU time.

## The `why` command

```
sightglass why [slow|hot|battery|disk] [--at <time>] [--db <path>] [--json]
```

With no question it answers all four; name one or more to answer only those. For each: the question and the window read, the chain as one line, then each link with its facts, and the kind of stop (`notEnoughData`, `noProblem` or `notSupported`) when the chain stops. `--json` gives the same report shape as `insights`, with `chains` filled in.

Both commands open the history file read-only and never sample. Exit status: 0 on success, 1 when there is no history file or an error, 64 for a wrong option. See [[Command-line tool]].
