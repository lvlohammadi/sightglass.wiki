# Panel: CPU and GPU

The CPU panel opens from the CPU item in the menu bar (or a CPU card in the combined panel). It shows how busy the processor is, core by core, who is using it, and the GPU's load. This page goes through it section by section and says where every figure comes from.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-cpu-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-cpu-light.jpg" width="420" alt="The CPU and GPU panel">
</picture>

## Layout

From top to bottom:

1. **Header**: the module icon, "CPU", and a subtitle with the chip and its core layout, for example "M3 Pro · 5 performance + 6 efficiency". Two buttons on the right: the pin (keep the panel open as a floating window, see [[Customising the panel]]) and "Open CPU in the main window".
2. **Headline** (always shown): an arc gauge with the CPU total in the middle and the busy-core count under it, and three bars beside it: **User**, **System** and **Idle**.
3. Optional sections, in this order by default: **Graph**, **Cores**, **Facts**, **Apps and processes** (titled "Using the CPU"), **GPU**. Each can be hidden or moved in Settings › Menu bar › Module panels ([[Customising the panel]]).
4. **Footer**: the range control (Live, 1 h, 6 h, 24 h, 7 d) and the own-cost line "Sightglass itself: … CPU · …".

Section titles are drawn in capitals on screen; this page spells them as the source does.

## Headline

- The gauge shows the CPU total as a share of **all** cores (100% = every core busy). A small tick on the arc marks the highest total in the last hour (from the engine's in-memory history); its tooltip reads "Peak in the last hour: …%".
- Under the number, the total as busy cores, for example "3.9 of 11". Its tooltip explains the per-app scale chosen in Settings › General › Figures › **CPU per app**: "Share of one core (Activity Monitor)" (default) or "Share of the whole Mac".
- What the hero shows depends on the range: **Live** shows now; **1 h** shows the average of the hour, or the moment under a pinned playhead; **6 h**, **24 h** and **7 d** show the average of the recorded range. With nothing recorded it shows a dash with "Nothing recorded in this range yet".
- **User**, **System** and **Idle** are shares of all core ticks over the same interval as the total. User includes "nice" time.

## Graph

- **Live**: the last two minutes, one point per second, drawn from the engine's in-memory history. A shaded band, "Usual for this hour on this Mac", shows the usual range for that hour once history has been recorded.
- **1 h**: the last hour stacked by owner (each app's share of the total), with one activity strip per owner under it. Click to pin a moment; **Now** (or Esc) returns to the present.
- **6 h, 24 h, 7 d**: drawn from the recorded history on disk (`history.sqlite`, see [[History and Rewind]]). While it loads the graph says "Reading history…".
- On the Live and recorded graphs, hovering moves a playhead, a click pins it ("At …" with **Now** under the graph), and a drag selects a stretch. A selection offers a share button ("Share this moment"), **JSON** and **CSV** export, and **Timeline** ([Receipts, Share and Export](Receipts-Share-and-Export)).

## Cores

One cell per core, performance cores first (in the CPU hue), then efficiency cores (in the memory hue), with a wider gap between the two clusters. Each cell fills from the bottom to that core's load. The title line carries the cluster averages, "P …% · E …%".

Cluster frequency is read only while the CPU panel or the CPU view in the main window is on screen: the IOReport counter costs about nine times the rest of the fast sample, so the view asks the engine for it when it appears and releases it when it closes. The readings go to the core map (its frequency line under each cluster) and to the **Cluster frequency** row in the facts. At b109a19 the cluster averages' tooltip reads "Average load of the performance and efficiency cores. The line under each cluster is its frequency, read from IOReport while this panel is open."

## Facts

A key–value card:

| Row | Shows |
|---|---|
| Load 1 · 5 · 15 min | The three load averages, two decimals. |
| Processes · threads | All processes, and threads of your own processes (tooltip: "Threads are counted for your own processes; other users' processes need the optional helper."). A dash until the second process sample. |
| Temperature · thermal state | The CPU temperature and macOS's thermal state (nominal, fair, serious, critical). |
| Cluster frequency | "P 3.84 · E 2.66 GHz": the average running frequency of the performance and efficiency clusters, two decimals; a dash ("Not read yet") until the first reading. Read only while this view is open (tooltip says so). |
| Uptime | Time since boot. |

## Using the CPU

The owner list, titled **Using the CPU**, with a unit hint, an **Apps | Processes** switch and **All ›** (opens the CPU view in the main window).

The unit hint is a small capsule in the section header: **% of 1 core** or **% of the Mac**. Clicking it switches between the two; it is the same choice as Settings › General › Figures › **CPU per app**. Its tooltip says that rows in shares of one core can add up past 100%, while the headline is a share of the whole Mac. When the header has no room (a wider figure face, a narrow panel), the hint is left out so the title does not wrap.

- **Apps**: up to five rows (four in Compact density). Each row is an owner (an app with its helpers, a coding agent, a container runtime, macOS services) with its CPU figure, a share bar and, on Live, a one-minute trend. Clicking a row opens it in place to its busiest processes.
- Under the rows, "N more apps" carries the owners the list leaves out, and **Kernel and other accounts** carries the rest: CPU used by processes Sightglass cannot read without elevated access (WindowServer, Spotlight, the kernel). It is the measured total minus every listed owner, not a guess. Its thin track shows its share of the machine's total.
- **Processes**: one row per process, with the same remainder row. On a pinned moment or a selected stretch, the rows come from the recorded per-process history.
- On **1 h**, app rows rank owners by their average over the hour, or at the pinned moment.

Owner CPU is a share of **one core** by default (100% = one core fully busy, as Activity Monitor), or of the whole Mac if chosen in Settings › General › Figures.

## GPU

A small card: an arc gauge of GPU use with its last-hour peak tick, "GPU", the utilisation, the GPU's memory in use, and a sparkline over the chosen range. The gauge's tooltip says "macOS reports GPU use for the whole machine, not per app."

## Figures

| Figure | Meaning | Source |
|---|---|---|
| CPU total | % of all cores, whole percent. Estimate (≈) when a core's counter reset during the interval; dash ("Waiting for a second sample") on the first sample. | Per-core ticks from `host_processor_info`: (user + nice + system) ÷ all ticks, between two reads. Read every second while a panel shows it. `SystemCPUSource`, `CPUCalculator` |
| Busy cores | Total × logical core count, one decimal. | Same ticks. |
| User, System, Idle | Shares of all ticks in the same interval; user includes nice. | Same ticks. |
| Peak tick | Highest total in the last hour. | Engine's in-memory history (3,600 samples). |
| Core load | % of that core. P and E averages are the plain mean of the cluster's cores; an average is an estimate if one of its cores was skipped. | Same ticks, one core. Core kinds from `IODeviceTree:/cpus` `cluster-type`. |
| Load average | Runnable threads over 1, 5 and 15 minutes. | `getloadavg` |
| Processes · threads | Counts at the last process sweep; threads only for your own processes. | `proc_listallpids`, `proc_pid_rusage` (`SystemProcessSource`) |
| Temperature | °C, mean of every performance-core and efficiency-core sensor, whole degree. Estimate (≈) on chips other than M3 Pro, whose sensor keys were not checked on hardware. | SMC `Tp*`, `Te*` keys (`SystemThermalSource`) |
| Thermal state | nominal, fair, serious, critical. | `ProcessInfo.thermalState` |
| Uptime | Time since boot. | `kern.boottime` |
| Owner CPU | % of one core (or of all cores, by setting); one decimal below 100%, whole from 100%. Measured between two process sweeps: every 2 s while a view is open. | `proc_pid_rusage` user + system time, converted with `mach_timebase_info`. |
| Kernel and other accounts | Machine total minus the listed rows; always an estimate; unavailable when the rows exceed the total. About 30% of processes (root and other accounts) cannot be read without the [[Optional helper]]. | Calculated by the engine's attribution. |
| GPU use | % of the GPU, whole percent, for the whole machine. The window is from the previous read of the counter by any process to this one, so another monitor reading it shortens the window. | IOAccelerator `PerformanceStatistics`, "Device Utilization %" (`SystemGPUSource`) |
| GPU memory | Binary units (1 GB = 2³⁰ bytes). | IOAccelerator `PerformanceStatistics`, "In use system memory". |

There is no CPU power row: IOReport's CPU energy channels are frozen on macOS 27 ([capabilities](https://github.com/lvlohammadi/sightglass/blob/main/docs/capabilities.md)), so the row was dropped rather than shown as a permanent dash.

**Chips other than M3 Pro.** Only the M3 Pro is a verified chip (`ChipVerification.verifiedChips`). On any other chip every reading from a private source is shown as an estimate (≈), never as measured: SMC temperatures, fans and system power, IOReport cluster frequency and GPU power, and the GPU driver's use and memory. Public counters (CPU ticks, memory statistics, interface and disk counters, per-process usage) stay measured.

Definitions of every number are in [docs/ARCHITECTURE.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/ARCHITECTURE.md#definitions-of-every-number) and in code in `FigureDefinition.all`. See also [[Accuracy]].

## Own cost

The CPU panel is the dearest panel to keep open, and in 1.0.2 it is **over its CPU budget**. The budget for an open panel is 2% of one core ([PRD §9](https://github.com/lvlohammadi/sightglass/blob/main/docs/PRD.md)). Measured on an M3 Pro ([docs/overhead.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/overhead.md)):

| Build | CPU panel pinned on screen | Verdict |
|---|---|---|
| v1.0.2, five minutes, 1 run, private history file, Mac in use | 3.03% of one core, 45 MB peak | over the 2% CPU budget, memory within |
| v1.0.1 (7ce595d), five minutes, 2 runs, private history file | 3.12% of one core (3.10–3.14%), 138 MB peak | over the 2% and 120 MB budget |
| v1.0.0 (94248b5), as published; a second copy shared the history file, so inflated | 4.50% of one core, 131 MB peak | superseded by 1.0.1 |
| v0.1.0-beta.2 (0b35681), five minutes | 3.45% of one core, 44 MB peak footprint | over the 2% budget |
| Before `perf/cpu-panel-cost` (d6da55d), 180 s | 3.86% of one core | over |
| After `perf/cpu-panel-cost` (merged in 629f15d), 180 s | 3.42% of one core | still over |
| `main` (629f15d), Efficient, 180 s, busy Mac (load average 8.6 at start), 2026-11-30 | 1.86% of one core, 43 MB peak | under, on this run |

Later runs of the same panel on the same busy Mac (other builds and tests running), including an experimental branch that was not kept, ranged from 1.86% to 3.46% of one core. Load on the Mac moves the figure more than the changes did, so the panel is being re-measured on a quiet Mac with three runs per build before it is called over or under the 2% budget.

The `perf/cpu-panel-cost` change made each section compare its displayed values and skip redrawing when they did not change. About 11% came off, which two runs on a busy Mac cannot separate from load. What remains is the work of figures that change every second (gauge, bars, eleven core cells, the graph, the GPU line) plus about 0.9% of a core for the engine. Hiding sections you do not need ([[Customising the panel]]) removes their views. See [[Performance modes and own cost]].

The footer line "Sightglass itself" shows the app's own CPU (share of one core) and memory footprint, live.
