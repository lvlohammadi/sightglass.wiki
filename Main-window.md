# Main window

The main window is the larger view of Sightglass: a sidebar of areas and the selected area beside it. It is secondary to the menu bar; every system area in it is also reachable from a panel. This page covers how to open it, the sidebar, and what each area and detail view shows, as of commit b109a19 on `main` (after v0.1.0-beta.2).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-overview-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-overview-light.jpg" width="720" alt="The main window on its Overview area">
</picture>

## Opening the window

| Way | What opens |
|---|---|
| Right-click (or Control-click) any Sightglass menu bar item › **Open Sightglass** | Overview |
| The window button in a panel's header (**Open the main window** in the combined panel, **Open *module* in the main window** in a module panel) | The matching area: Overview, CPU, Memory, Network, Disk, Power and heat, Developer or AI |
| The search palette: **Open *area*** | That area |
| Opening the app again while it runs (for example from Finder or Launchpad) | Overview |
| Starting the app with the `--window` argument | Overview |
| A finding's **Show in Timeline**, a Why chip, or a panel stretch's **Timeline** button | Timeline, on that stretch |

The window opens at 1360 × 900 points the first time, can be made no smaller than 980 × 640, and remembers its frame. While it is open Sightglass shows in the Dock and the app switcher; when it closes the Dock icon goes away again and the window's views are released, so a closed window costs nothing. A minimised window stops counting as a viewer (the engine then samples as if it were closed) until it comes back.

Own cost of the open window (Overview on screen): 4.79% of one core and 62 MB footprint, five minutes on an M3 Pro at commit 0b35681, against a budget of 5% ([docs/overhead.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/overhead.md)). See [[Performance modes and own cost]].

## Layout

### Sidebar

| Group | Areas | Shortcut |
|---|---|---|
| (top) | Overview, Timeline, Apps, Insights | ⌘1, ⌘2, ⌘3, ⌘4 |
| **Work** | Developer, Packages, AI, Network | ⌘5, ⌘6, ⌘7, ⌘8 |
| (bottom) | Alerts | ⌘9 |

Above the areas is a **Search** field marked ⌘K. It looks like a field and opens the same search as ⌘K, where typing happens. Below the areas are **Settings** (⌘,) and a recording card. The card shows **Sampling** with a pulsing dot, or **Paused**, and the app's own cost now: "Own cost *n*% CPU · *size*".

CPU, Memory, Disk and Power and heat are areas too, but they are not in the sidebar: they open from the Overview cards, from a panel's window button, or from search. Every area is available; at b109a19 there is no "Later" chip in the code.

### Toolbar

From left to right:

- **Back** and **Forward** (⌘[ and ⌘]) move through the areas you visited in this window, up to 50 back. Choosing a new area clears Forward.
- On the CPU, Memory, Disk, Power and heat and Network views, a breadcrumb: "Overview" as a link ("Back to Overview"), then "›" and the area's name. Other areas show only their name.
- On the Disk and Power and heat views, the range control (Live, 1 h, 6 h, 24 h, 7 d), which their graphs follow.
- Amber chips for what is out of the ordinary: **Recording paused** and **On battery**.
- A chip with the Mac's model, chip and memory.
- A button that pauses or resumes sampling (**Pause recording** / **Resume recording**, the same as the menu bar item's right-click menu). While paused nothing is sampled, so nothing is recorded to history for that stretch; it shows as a gap.

### Keyboard and focus

Sidebar rows, the sidebar search field, Apps table rows, Insights finding cards and Alerts rules join the Tab order. A focused one draws a 2 pt ring in the accent colour, and Return or Space does what a click does. See [[Keyboard shortcuts]].

⌘K inside the window opens search, whatever has focus. When a newer release exists and update checks are on, a banner appears at the top of the content.

## Overview

- **Six cards**: CPU (with the 1-minute load average), GPU (with GPU memory in use), Memory (with pressure, and used of total), Disk (write rate, with free space on the startup disk), Network (download rate, with the primary interface name) and Power (system power, with CPU temperature). Each has a sparkline of the last 120 points. Clicking a card opens its area: CPU and GPU open CPU, Memory opens Memory, Disk opens Disk, Network opens Network, Power opens Power and heat.
- **Resolution note.** When the graphs include points coarser than one second (because the performance mode reads less often), a line says so; outside Detailed mode it has a **Keep every second** link that switches the performance mode to Detailed.
- **Using your Mac now**: the top ten owners with CPU, Memory, Energy, Disk and Network columns, and a last row, **System (not readable)**, for what no row accounts for, so the CPU column adds up to the busy cores. A switch changes it to **By worktree** (worktree, what runs there, CPU, memory). The footer says how many cores are busy and how many processes are not readable.
- **Cores**: one bar per core, with performance and efficiency counts and each cluster's average.

## Detail views

### CPU

Total, User, System and Idle; load averages (1, 5, 15 min); processes and threads; uptime. A stacked graph of user and system CPU with a range control, noting that it is "Sampled every second over the true elapsed time" and what 100% means on this Mac. A card per core (performance cores first), **Who is using the CPU** (top 12 owners with CPU, Threads, CPU time and Wakeups / s) and **Power and heat** (CPU temperature, thermal pressure, system power, fans). CPU power is a dash: macOS 27 does not report it to apps on these chips; energy per app still works. See [CPU and GPU panel](Panel-CPU-and-GPU).

### Memory

The Memory panel at full height, and under it **Pressure, last hour**: memory in use over the last hour with soft bands behind it where recorded pressure was warning (amber) or critical (red). Beside them: the memory findings (**Possible leak**, **Memory pressure**, **Swap growth**, at most three open ones); **Holding memory**, the top 14 owners by footprint with Memory, CPU and Energy; and **What would free memory**, each way with its estimated size marked ≈ (stop an idle container runtime or model server, quit one of the largest apps, and cached files macOS frees on its own). Its tooltip says these are estimates: memory shared between apps is counted in each, and macOS decides what it reclaims. See [Memory panel](Panel-Memory).

### Disk

Follows the toolbar's range. **Reading and writing**: read and write rates now, with a graph of recorded reads and writes over the range. **Volumes**: a table with each volume's free space of its capacity, used and purgeable space, and a **Startup** chip, in Finder's decimal units. Beside them, the disk findings and **Who reads and writes**: the top 12 owners with Disk, CPU and Memory. See [Disk panel](Panel-Disk).

### Power and heat

Follows the toolbar's range. Two graph cards, **System power** and **CPU temperature**, each with its figure now. **Battery** (charge, power source, time remaining or to full, health, cycles, adapter; "This Mac has no battery." otherwise) and **Heat** (thermal state, fans). **Who uses the energy**: the top 12 owners with Energy, CPU and Memory, with the remainder, followed by the battery-cost entry. See [Power and heat panel](Panel-Power-and-heat).

## Timeline

Stacked lanes on one time axis, read from recorded history only while the area is open and only for the visible range.

- **Range**: 1 h, 6 h, 24 h, 7 d, 30 d, 90 d. **Previous period** (on by default) draws the same range one period earlier as a dashed line on the CPU lane (not for 90 d).
- **Lanes**: CPU (the top owners stacked, in cores), Memory (with swap), Energy (system power), Network (in plus out, with out shaded) and Temperature (CPU). Gaps (asleep, not running, paused, clock changes) are hatched, never joined. The CPU and Memory lanes carry the usual-range band ("band: usual here"). A lane whose history is coarser than the step asked for says "step *n*".
- **Playhead**: hover moves it; a click pins it; ← and → move it one step; Esc releases it and clears the selection; **Now** returns to following the pointer.
- **At the playhead**: who was using the CPU in that step, busiest first.
- **Selected stretch** (drag across the lanes): CPU average, Peak, Core-time, Energy, Network and Hottest, the peak time, and which owner led. Its **Export** menu saves the stretch as JSON or CSV (see [Receipts, Share and Export](Receipts-Share-and-Export)).
- **Events in range**: app launches, thermal-state changes, clock changes, CPU spikes, findings and alert firings (named by the alert's notification title), newest first (up to 12); clicking one moves the playhead there.
- **Rewind** and **Share this moment** sit above the lanes. See [[History and Rewind]].

The open Timeline reloads every 10 seconds or every step, whichever is longer.

## Apps

The owner table with live figures, an **Apps** | **Processes** switch, a filter field, and an inspector.

- **Apps**: one row per owner with CPU, Memory, Energy, Disk, Network and GPU. Network is the owner's received plus sent rate from the per-app traffic feed, which runs while this view is visible; an owner with no flows used none. The owner column keeps at least 150 pt; when the table and inspector do not both fit side by side, the inspector moves below the table. Click a column header (Owner, CPU, Memory, Energy, Disk) to sort. Per-app GPU is a dash: it is not available on this Mac; the total is the GPU's own figure.
- **Processes**: one row per process with its owner, CPU, Memory and Energy, measured over a 2-second window. Processes of other users are not readable without elevated access (see [[Optional helper]]).
- **Inspector** for the selected owner: four small graphs of the last hour, one value per minute (CPU, Memory, Energy, Disk writes), from recorded history; marks such as "2.1× its usual memory" when history supports them (see [[Insights and Why]]); its processes; what it belongs to; and **Quit *name*…** for an app, which asks for confirmation and then asks the app to quit as the Dock does (unsaved work prompts as usual).

## Insights

The **Why** questions, finding cards and the rule list. See [[Insights and Why]].

## Alerts

The alert rules, a sentence-style editor, each rule's 7-day replay and a notification preview. See [[Alerts and notifications]].

## Developer

Worktrees, coding agents, containers grouped by Compose project with each runtime's cost on the Mac, listening ports (open in the browser, copy the URL, quit the owning process), runtime disk use (images, volumes, build cache, reclaimable) and **Builds, tests and installs** with a card for each finished one. Selecting a worktree or a container shows its detail on the right, with guarded actions (remove a worktree, stop or restart a container, a log tail). Every destructive action asks for confirmation first. Each finished unit's card is a receipt read from recorded history (core time, peak memory, energy, bytes), beside the previous similar run, as in the Developer panel's **Recent work** (see [Receipts, Share and Export](Receipts-Share-and-Export)). The folders searched for worktrees are set in Settings › General › **Scan folders**. See [[Developer tools]].

## Packages

**Packages and toolchains**: the total size in caches, dependency folders and toolchains split by language, with any install running now; package managers and shared caches; dependency folders, which can be selected and cleaned (**Clean selected (*size*)…**, with confirmation); version-managed toolchains, each with its manager's uninstall command where one exists (tick them and **Uninstall selected…**, with confirmation; never the default toolchain); and two suggestion switches (dependency folders unused for 90 days; toolchains unused for 90 days that are not the default). **Refresh** measures again. See [[Developer tools]].

## AI

The AI panel's sections at window width (coding tools and their limits, local models, model server endpoints, running agents, provider status) and a **Tokens** section with each tool's own daily count where its command gives it and the counts from this Mac's logs as estimates. See [[AI]] and [AI panel](Panel-AI).

## Network

A traffic explorer with three views (Apps, Sites, Connections) over Live, Today, Week or Month, with **Group by domain** for sites; quality and speed cards (with a speed test); usage; interfaces; link and VPN; public address; a **Public target** and a **DNS test host** for the quality probe; and the privacy controls (remembered across launches). See [[Network]] and [Network panel](Panel-Network).
