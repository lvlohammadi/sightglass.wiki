# Customising the panel

The combined item's panel is a list of blocks you choose, size and arrange. The module panels let you hide and reorder their sections. Any panel, the combined one included, can be pinned as a floating window. This page covers all three.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-layout-edit-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-layout-edit-light.jpg" width="420" alt="Editing the This Mac panel layout">
</picture>

## The combined panel

The combined menu bar item opens the panel headed "This Mac". Its content is a layout of up to **16 blocks**. The default layout is:

1. CPU, Memory, GPU and Network summary cards, small, two to a row.
2. The essentials line: "Temperature, power, battery, disk".
3. Apps by CPU.
4. "Sightglass itself": Rewind, the app's own cost and Why.

With no saved layout, the panel shows this default.

### Editing in the panel

Click **Edit this panel** in the panel's header (the slider icon beside "Open the main window" and "Settings"). The blocks turn into an editor:

- Each row has a drag handle ("Drag to reorder"), the block's symbol and title, a size control (**S**, **M**, **L**) where the block offers sizes, an options button for graphs and owner lists, and a red remove button.
- **Add** opens a picker grouped by module, then **General**. The counter beside it shows "N of 16"; Add is disabled at 16. A new block goes above the "Sightglass itself" block when that block is last.
- **Done** (Return) saves the layout. **Cancel** (Esc) discards the changes. **Reset to default** puts the default layout in the editor; it is saved only when you press Done.
- With VoiceOver, each row offers the actions "Move up" and "Move down".

### Blocks

| Block | In the picker | Options | Sizes |
|---|---|---|---|
| Module summary: CPU, GPU, Memory, Network, Disk, Power and heat, Developer, AI | "Summary card" under each module | — | S, M, L |
| Graph | "Graph: …" under its module, for example "Graph: CPU use" | **Series**, **Style**, **Range** | S, M, L |
| Owner list | "Top apps" or "Top processes" under CPU and Memory; "Top apps" under Network and Power and heat | **By** (CPU, Memory, Network, Energy), **Show** (Apps or Processes; not for Network), rows (3 to 10) | one size |
| Facts | "Facts" under each module | — | one size |
| Current finding | General | — | one size |
| Internet quality | General | — | one size |
| Device batteries | General | — | one size |
| Temperature, power, battery, disk | General | — | one size |
| Sightglass itself | General | — | one size |

- **Graph series**: CPU use, GPU use, Memory in use, Swap, Download, Upload, Disk reads, Disk writes, System power, CPU temperature. **Style**: "As in Appearance" (follows [[Appearance and styles]]), Area, Line, Bars or Step. **Range**: Live, 1 h, 6 h, 24 h or 7 d.
- **Sizes**: two **S** summary or graph blocks next to each other share a row; everything else takes the full width. A graph is 40, 60 or 96 pt tall for S, M and L. An **L** summary card has a taller graph.
- A summary card opens its module's panel in place when clicked. The Developer and AI summaries show the CPU of agents and container runtimes, or of model servers, from the owner rows the engine already has.
- **Facts** blocks show a few key–value rows for the module, for example "Load 1 · 5 · 15 min", "Processes" and "Uptime" for CPU, or "Agents", "Worktrees" and "Container runtimes" for Developer.
- **Current finding** shows the most urgent open finding, or "Nothing needs a look" ([[Insights and Why]]).

### What a layout costs

Only the blocks in the layout exist as views, so a block you remove reads nothing. Some blocks start a feed while they are on screen and stop it when the panel closes:

| Block | Starts while shown |
|---|---|
| Graph on 6 h, 24 h or 7 d | Loads its series from the recorded history. |
| Owner list showing processes | The engine's per-process list. |
| Apps by Network, Network facts, Internet quality | The network probe and per-app traffic feed. |
| Device batteries | The Bluetooth battery read, once a minute ([[Bluetooth batteries]]). |
| Developer facts | The Developer store (worktrees, agents, containers). |
| AI facts | The AI store (coding tools, model servers). |
| Current finding | The insights report. |

Summary cards, the essentials line and the own-cost line read only the snapshot the panel already has. See [[Performance modes and own cost]].

### Editing in Settings

Settings › Menu bar › **Panel** holds the same editor beside a live preview of the panel at about three quarters of its size, drawn from the running app's figures, and **Reset to default** (which saves at once). The layout is stored with the other style settings, so **Export…** in Settings › General › Settings file carries it to another Mac ([[Settings reference]]).

## Module panel sections

Settings › Menu bar › **Module panels** lists every module panel. Each section has a checkbox (shown or hidden) and up and down arrows to move it. The panel's headline figure is not a section and always shows.

| Panel | Sections, default order |
|---|---|
| CPU | Graph, Cores, Facts, Apps and processes, GPU |
| Memory | Graph, Facts, Apps and processes |
| Disk | Volumes, Activity, Apps and processes, Drive health |
| Power and heat | Battery, Graph, Temperatures, Apps and processes, Device batteries (hidden by default) |
| Network | Graph, Quality and speed, Apps and processes, Usage, Facts, Interfaces |
| Developer | Agents, Worktrees, Containers, Listening ports |
| AI | Coding tools, Local models, Model servers, Agents, Provider status |

Device batteries is the only section that starts hidden. A section added in a later version appears at the end of its list, shown unless it is one that starts hidden. In the Developer panel, the Reclaim space and app-update rows, the Agents and containers graph and Recent work are not sections and always show.

**Reset panels to default** resets the module panels' sections **and** the combined panel's layout.

Hiding a section removes its views from the panel. The CPU panel is over its own-cost budget (3.45% of one core at v0.1.0-beta.2, 0b35681, against 2%; see [CPU and GPU panel](Panel-CPU-and-GPU)); the effect of hiding sections on that figure has not been measured.

## Pinning a panel

Every panel, the combined **This Mac** panel included, has a pin button in its header ("Keep this panel open as a floating window").

| Behaviour | Unpinned (default) | Pinned |
|---|---|---|
| Closes when you click elsewhere | Yes | No |
| Opening another panel closes it | Yes | No |
| Can be moved | No | Yes, drag its background |
| Shows on every Space and over full-screen apps | Yes | Yes |
| Esc (while the panel has keyboard focus) | Closes it | Closes it, and it is no longer pinned |

- A pinned panel becomes a floating window that stays above ordinary windows. It remembers where you left it. Pinning a panel again puts it back at its last place, if that place is still on a screen.
- Panels that were pinned when Sightglass quit open again, pinned, at the next launch (unless the app was started with `--open`). Closing a pinned panel forgets that it was pinned; its last place is kept for the next pin.
- Click the pin again ("Unpin: close this floating panel when you click elsewhere") to make it an ordinary panel.
- A panel opens 8 pt under its menu bar item, centred on it and inside the screen, with its header visible. If macOS has hidden the item behind the notch or the menu bar's overflow, the panel opens at the top right of the main screen. A panel taller than the screen is limited to it and scrolls.

Source: [PanelLayout.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Styles/PanelLayout.swift), [PanelLayoutEditor.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Panel/PanelLayoutEditor.swift), [PanelCoordinator.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Panel/PanelCoordinator.swift), [PinnedPanelMemory.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Shell/PinnedPanels/PinnedPanelMemory.swift); design in [DESIGN.md §16.7](https://github.com/lvlohammadi/sightglass/blob/main/docs/DESIGN.md).
