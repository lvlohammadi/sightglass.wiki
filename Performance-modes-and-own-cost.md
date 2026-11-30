# Performance modes and own cost

How much Sightglass reads, how often, and what that costs the Mac. This page covers the three performance modes, the automatic step toward Efficient on battery or under heat, the per-module update rates, the menu bar refresh, and the measured cost of the app itself with the method and the commit each figure was taken at.

## The three modes

**Settings › Performance › Performance** has three choices: **Efficient** (the default), **Balanced** and **Detailed**. The mode decides how often each feed is read while nothing on screen needs it. Anything an open panel or the main window shows is always read at full rate, whatever the mode.

The text the app shows under each choice (from `PerformanceModeInfo`):

| Mode | What Settings says |
|---|---|
| Efficient | Reads what the menu bar shows; the rest every 10 to 30 s. History has 10-second points until a panel opens. |
| Balanced | Reads everything every 2 s and apps every 10 s. History has 2-second points. |
| Detailed | Reads everything every second and apps every 5 s. History has 1-second points. |

The decision is made in one place, `PerformancePolicy.plan(mode:power:demand:)` in [Sources/SightglassEngine/Engine/PerformancePolicy.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Engine/PerformancePolicy.swift). It is a pure function of the mode, the power state and what is on screen, and returns an interval for every feed. `PerformanceController` (in `Sources/SightglassUI/Models`) gathers those inputs and hands the engine a new plan when one changes.

### What each mode reads, and how often

Intervals in seconds, as in the code at b109a19:

| Feed | Efficient | Balanced | Detailed | While a panel or the window shows it |
|---|---|---|---|---|
| CPU, memory, network | 10 (or the menu bar refresh, if the menu bar shows it) | 2 | 1 | 1 |
| GPU, disk activity | 10 | 2 | 1 | 1 |
| Sensors (temperatures, fans, own cost), battery and system power | 30 | 10 | 5 | 5 |
| Process sweep and attribution | 30 | 10 | 5 | 2 |
| Disk space | 120 | 60 | 30 | 30 |

Rules the policy applies on top of the table:

- **Menu bar values** are read at the menu bar's own refresh, never slower than the mode's rate. Temperatures and power in the menu bar are read at most every 5 s (the SMC read is the engine's most expensive one), processes at most every 10 s and disk space at most every 30 s.
- **A view opens:** its feeds go to full rate at once (the engine restarts its wait, so a 30 s sleep does not delay the panel), and stay at full rate for 10 s after it closes (`PerformanceController.linger`), so closing and reopening a panel does not start its rates from nothing.
- **Thread counts** are read only while a view lists them (the CPU panel and the main window), and then on every third process sweep.
- **Cluster frequency** (the IOReport counter, about nine times the cost of the rest of the fast sample) is read only while the CPU panel or the CPU view in the main window is on screen.

Outside the policy, two readers run on their own clocks: the network module reads per-app traffic every 10 seconds while history recording is on and no network view is open, to record it per owner ([[Network]]); and the alert rules are checked against recorded history ([[Alerts and notifications]]).
- **Wake-ups:** a slower feed that would fall due before the next wake-up is read on the current one, so the engine wakes only at the pace of its fastest feed. Nothing is read early. Wake-ups may be spread by a timer tolerance: 25% in Efficient with only the menu bar, 15% in the other modes, 10% while a view is open.
- **Gaps:** after the Mac sleeps or the app pauses, a feed whose last read is too old starts a new window instead of averaging across the gap.

The in-memory hour of history is kept on a one-second grid whatever the mode; a point read less often covers several seconds, and graphs say so ("10-second points before …") rather than drawing coarse points as if they were read every second. See [[History and Rewind]].

## Power and heat: stepping toward Efficient

The mode in effect moves one step toward Efficient (Detailed → Balanced, Balanced → Efficient) when any of these holds (`PowerConditions` in `PerformancePolicy.swift`):

- the Mac is on battery;
- Low Power Mode is on;
- `ProcessInfo.thermalState` is serious or critical.

The controller re-plans when macOS reports a power-state or thermal-state change. While the mode is stepped down, Settings shows a line under the picker: "*Mode* while on battery, in Low Power Mode or under heat". Efficient stays Efficient.

## Per-module update rates

**Settings › Performance › Update rate** has one row per module: **CPU**, **Memory**, **GPU**, **Network**, **Disk**, **Power and heat**, **Apps and processes**. Each offers **Auto** or 1, 2, 5, 10 or 30 s.

| Choice | Effect |
|---|---|
| Auto (default) | The performance mode decides. |
| A number | The module is read at most that often. |

A number can only slow a module down, never read it faster than the mode would (`UpdateRates.apply` takes the larger of the two intervals). It applies to every reading of that module, including while its panel is open. Disk covers both disk activity and disk space; Power and heat covers the sensors and the battery feed.

## Menu bar refresh

**Settings › Menu bar › Layout › Refresh** offers 1 s, 2 s and 5 s. The default is **2 s** (`AppSettings.defaultMenuBarRefresh`). In Efficient mode the items redraw at most every **3 s**, whatever the setting (`AppSettings.efficientMenuBarRefresh`, an owner decision recorded in the PRD). In Balanced and Detailed the setting applies as chosen.

Within that limit an item is redrawn only when what it shows has changed. Opening or closing a panel, a change of health state, a change of tone (a value needing attention) or of charging state redraws it at once. Panels and the main window always update every second, and the setting does not change sampling for panels or what is recorded.

**Glyph only** (Settings › Menu bar › Items) turns the combined item into the Sightglass glyph alone, which changes only when the health state changes.

## What Sightglass itself costs

The PRD sets a budget for the app's own use of the machine and asks that each release publish its figures with the method. The full record, with every run, is [docs/overhead.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/overhead.md).

### Method

- **CPU:** the change in the process's CPU time (user + system, from `ps`) divided by wall time, as a share of one core. 1% is one hundredth of one core averaged over the run.
- **Memory:** the physical footprint from `footprint(1)` (the figure Activity Monitor shows), read every 10 s; the tables give the peak.
- Runs start 15 to 20 s after launch, so start-up work is not counted.
- Each run used a renamed copy of the app with its own bundle identifier and preferences, started by path and stopped by its process id.
- Tool: `scripts/measure-overhead.sh [--pid <pid>] <seconds> [label]`. `sightglass-verify measure --pid <pid> --seconds 300` (see [[Accuracy]]) reads the same figures with `proc_pid_rusage`.
- Where the time goes was found with `sample(1)` and the Time Profiler (`xcrun xctrace`).
- Machine: one Apple M3 Pro MacBook Pro (11 cores, 18 GB, macOS 27.2.1), on AC power, with other apps running. No other chip has been measured.

### Figures for 1.0.2

Five minutes per run of the 1.0.2 build, 2026-11-30, default settings, with a private history file, **on a Mac in use** (music playing, about one core, and another copy of Sightglass running; load 3.3–4.1). These are the figures in the v1.0.2 release notes:

| What is open | Runs | CPU, share of one core | Footprint peak | Budget | Verdict |
|---|---|---|---|---|---|
| Menu bar only | 2 | **0.56%** (0.51 and 0.62%) | 23–38 MB | 0.5%, 80 MB | **CPU over**, memory within |
| CPU panel pinned | 1 | **3.03%** | 45 MB | 2%, 120 MB | **CPU over**, memory within |
| Main window on Overview | 1 | **11.2%** (8.2% on a quiet Mac, one run before the release with the same fixes) | 122 MB | 5%, 200 MB | **CPU over**, memory within |

What 1.0.2 changed: the Overview's owner table compares the text each cell shows (and each bar to the pixel) instead of raw readings, so it is no longer laid out again every second; the per-app network lookup keeps one process classifier instead of making a fresh one (about 75 ms) on every sweep; the saved per-site network history (about 12 MB in memory) loads on the first read of the network instead of at launch, so the idle footprint after three minutes went from 55 MB to 22 MB; the history pruning's orphan check no longer reads the whole usage table twice.

Open: with the Overview's table, cards, cores and sidebar footer all hidden, the window still costs about 4.3% of one core, not yet broken down. The menu bar's per-minute work (sampler tick, history roll-ups, the status item, SMC and tunnel reads) is not reduced further; SMC keys are still read for every sensor, not only those shown. The cost with background network recording on is not measured.

### Figures for 1.0.1

Five minutes per run at commit **7ce595d**, 2026-11-30, default settings (Efficient; background network and quality recording off), each copy recording to its own private history file (a copy of a real 38 MB one). These were the figures in the v1.0.1 release notes:

| What is open | Runs | CPU, share of one core: median (range) | Footprint peak | Budget | Verdict |
|---|---|---|---|---|---|
| Menu bar only | 3 | **0.59%** (0.57–0.71%) | 117 MB (115–121) | 0.5%, 80 MB | **over** (CPU and memory) |
| CPU panel pinned | 2 | **3.12%** (3.10–3.14%) | 138 MB | 2%, 120 MB | **over** (CPU and memory) |
| Main window on Overview | 2 | **11.6%** (11.5–11.7%) | 158 MB | 5%, 200 MB | **CPU over**, memory within |

All three are over their CPU budgets. The cost with background network recording on is not measured.

### Figures published with 1.0.0 (superseded)

**These were measured while a second copy of the app recorded the same history file, which inflates them.** The 1.0.1 figures above replace them; they are kept here as published.

Five minutes per run at commit **94248b5**, 2026-11-30, default settings (Efficient; background network and quality recording off), with `scripts/measure-overhead.sh --pid --budget`. Each run started with the 1-minute load average under 3 or after waiting. These were the figures in the v1.0.0 release notes:

| What is open | Runs | CPU, share of one core: median (range) | Footprint peak: median (range) | Budget | Verdict |
|---|---|---|---|---|---|
| Menu bar only | 3 | **0.83%** (0.79–0.85%) | 86 MB (85–87) | 0.5%, 80 MB | **over** (CPU and memory) |
| CPU panel pinned | 3 | **4.50%** (4.27–4.51%) | 131 MB (95–132) | 2%, 120 MB | **over** (CPU and memory) |
| Main window on Overview | 1 | **11.9%** | 152 MB | 5%, 200 MB | **CPU over**, memory within |
| Menu bar only, background network recording on | 0 | not measured | | | |

The measuring was cut short to release: the window rests on one run, and the cost with background network recording on was not measured (the switch's own help says about 0.4% of one core). Against 461aede, before the menu-bar fixes in this release, the menu bar's memory peak no longer passes 100 MB and holds at about 86 MB, but its CPU figure did not move; that work (the sampler's tick, the history recorder's minute, AppKit re-rendering the status item) was not re-profiled after the fixes. The pinned panel's cost is SwiftUI's rendering of its per-second sections, with no cheap fix; the window's is the Overview's live sections. Every run: [docs/overhead.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/overhead.md).

### Figures for 0.1.0-beta.2

Five minutes per state at commit **0b35681**, 2026-11-29 (the figures in the v0.1.0-beta.2 release notes):

| What is open | CPU, share of one core | Footprint, peak | Budget | Verdict |
|---|---|---|---|---|
| Menu bar only, Efficient (default) | **0.21%** | 21 MB | 0.5%, 40 MB | within |
| Menu bar only, Balanced | 0.75% | 21 MB | none set | |
| CPU panel, pinned on screen | **3.45%** | 44 MB | 2%, 120 MB | **CPU over budget** in this run |
| Main window (Overview) on screen | **4.79%** | 62 MB | 5%, 200 MB | within, close to the limit |

The commits after 0b35681 in that pre-release were not re-measured.

Between the two releases: a change, merged as pull request #34 (`perf/cpu-panel-cost`), gave each panel section only the values it displays and made the sections `Equatable` views. Measured over 180 s, the CPU panel went from 3.86% (before, at d6da55d) to 3.42% (after). Two runs on a busy Mac cannot separate that difference from load. What remains is the work of the values that change every second (gauge, bars, core cells, graphs), which SwiftUI rebuilds and Core Animation commits once a second, plus about 0.9% of a core for the engine.

On 2026-11-30 three more 180 s runs of the pinned CPU panel in Efficient mode, while other builds and tests ran on the same Mac, gave 1.86% (`main` at 629f15d, 43 MB peak, load average 8.6 at start), 2.03% and 3.46% (an experimental branch that drew the gauges, bars, core map and graphs as one Core Graphics bitmap each; it showed no measurable gain, raised the footprint and was not kept). So the panel's figure ranged from 1.86% to 3.46% of one core across runs on a busy Mac; the runs for 1.0.1 and 1.0.2 above put it at 3.12% and 3.03%, over the 2% budget. The process sweep plus owner aggregation costs about 0.2 to 0.4% of a core every 2 s; it already caches each process's name, path, arguments and responsible process. The remaining option named in docs/overhead.md, a slower panel refresh in Efficient mode, has not been taken.

### Earlier figures

| Build | Menu bar only | CPU panel | Main window | Source |
|---|---|---|---|---|
| 0.1.0-beta.1 (ca7bb87) | 0.50% (Efficient), 2.18% (Balanced) | 4.37% | 3.38% | docs/overhead.md |
| Mode runs (c17c7cd) | Efficient 0.28%, Balanced 0.62%, Detailed 0.79% | 2.41% (Efficient) | 1.94% (Efficient) | docs/overhead.md, "Performance modes" |

Settings › Performance shows one figure per mode under the picker, with where it was measured: "Measured at 1.0.2: 0.56% of one core with only the menu bar" (Efficient), 0.75% at 0.1.0-beta.2 (Balanced), and 0.79% at c17c7cd (Detailed). Only Efficient was re-measured for 1.0.2. They come from one table, `measured` in [`Sources/SightglassUI/Models/PerformanceModeInfo.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Models/PerformanceModeInfo.swift); docs/overhead.md names it, and after a release is measured that table gets its figures and release name. A mode that was not re-measured keeps its older figure and commit.

The engine on its own, counted on its thread for one simulated minute (`TickBudgetTests`, menu bar showing CPU, memory and network): Efficient 35 ms, Balanced 58 ms, Detailed 98 ms, that is 0.06%, 0.10% and 0.16% of a core. The rest of each mode's cost is the main thread drawing what changed.

Two recordings run with no view open only when switched on, both off by default in 1.0: **Record network usage in the background** and **Record internet quality in the background** (Settings › History › Background recording, and the same group in Settings › Privacy). Off, per-app network use and internet quality are recorded only while a Network panel or window is open.

Recording history to SQLite added about 0.2 points of CPU and 5 MB of footprint in one five-minute Efficient run (build 9599155).

### Not measured yet

On battery power, with Low Power Mode on, energy over a run, and any chip other than M3 Pro.

## Why the menu bar costs what it does

On macOS 27.2, AppKit re-renders a status item into the menu bar's replicas every time it changes, then commits a Core Animation transaction: about 12 ms of main-thread time per change. A minimal AppKit app that does nothing but change one status item's title once a second measured 1.17% of one core (1.18% for an image), the same method as above. That floor is above the 0.5% budget before anything is sampled, so no menu bar item that shows a value changing every second can meet the budget on this macOS.

What Sightglass does about it:

- The item is rasterised once per change into one template image and handed to AppKit.
- It is redrawn only when what it shows changes, and at most once per refresh interval (3 s in Efficient).
- The default refresh is 2 s, and 5 s or **Glyph only** are offered for a lower cost.
- Each cell's own drawing is small: 17 to 174 µs per redraw depending on the style (`MenuBarCostTests`), against AppKit's 12 ms.

The 0.21% Efficient figure at 0b35681 (0.1.0-beta.2) came after the module monitors were made lazy: before that, the history recorder built every module at launch and the network monitor opened its per-connection feed at once, so it ran in every state.

See also [[Accuracy]], [[Menu bar]], [[Settings reference]].
