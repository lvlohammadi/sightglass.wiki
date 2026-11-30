# Menu bar

Everything about Sightglass's menu bar items: the combined item and the per-module items, grouped or separate items, spacing, width and labels, the refresh rate, glyph only, the editor for each cell, the right-click menu, and what to do when macOS hides the item. All of it is set in Settings › **Menu bar**, which draws a live preview of the items with the same renderer the menu bar uses.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/menu-bar-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/menu-bar-light.jpg" alt="Sightglass items in the menu bar">
</picture>

Sources: [`Sources/SightglassUI/MenuBar/`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassUI/MenuBar), [`Styles/`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassUI/Styles), [`Window/SettingsView.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Window/SettingsView.swift), and sections 6 and 16 of [`docs/DESIGN.md`](https://github.com/lvlohammadi/sightglass/blob/main/docs/DESIGN.md).

## Items

Settings › Menu bar › **Items** lists every item with a switch to show it, arrows to move it left or right, and a disclosure arrow that opens its style editor.

| Item (as Settings lists it) | On by default | What it can show | Opens |
|---|---|---|---|
| **Combined** | yes | One to four cells, each any metric (see below) | The **This Mac** (overview) panel |
| **CPU** | no | CPU or GPU | The CPU and GPU panel |
| **Memory** | no | Memory | The Memory panel |
| **Network** | no | Download, Network (download and upload), or Upload | The Network panel |
| **Disk** | no | Free disk (the start-up volume) | The Disk panel |
| **Power and heat** | no | Temperature, Power or Battery | The Power and heat panel |
| **Developer** | no | Agents: the number of running coding-agent sessions (`AGT 3`), with `!` in the warning tone when one waits for you (`AGT 3!`) | The Developer panel |
| **AI** | no | AI usage: the used share of the coding-tool limit nearest to running out (`AI 81%`), when one is known, current (read in the last 15 minutes) and not yet reset; else the number of running coding agents (`AI 2`); else no figure | The AI panel |

A module item's first metric is its default, drawn in the **Value** style (label and number, for example `CPU 23%`).

You cannot turn off the last item that is on: without one there would be no way back into the app. Items can also be turned on and off from the right-click menu › **Show in menu bar**.

### The combined item

The combined item is made of one to four **cells**. By default:

| Cell | Metric | Style | Options |
|---|---|---|---|
| 1 | Overall | Level (the Sightglass glyph) | no label, no unit, no number |
| 2 | CPU | Bars (one bar per core, performance cores first) | no label, compact, number shown |
| 3 | Memory | Segments (app, wired, compressed, cached, free) | no label, compact, number shown |
| 4 | Network | Graph (download above the line, upload below) | no label, no number, compact |

**Add cell** (up to four) adds the first metric not already shown, in this order: CPU, Memory, Download, Upload, GPU, Temperature, Power, Battery, Free disk. The minus button removes a cell (one must remain).

The glyph is a gauge: its liquid line sits low when the Mac is idle and rises with overall pressure, the highest of CPU, memory pressure and the thermal state. An amber dot cuts into the ring when something needs a look; a red triangle when it is critical.

### Glyph only

Settings › Menu bar › Items › **Glyph only** (off by default) draws the combined item as its first Level cell alone, for a crowded menu bar. It is also on the first-run screen. Measured in `docs/overhead.md` (before performance modes were added): 0.38% of one core for the glyph-only item, against 0.98% for the combined item at a 2 s refresh.

## Layout: grouped or separate items

Settings › Menu bar › **Layout**:

| Setting | Choices | Default | Effect |
|---|---|---|---|
| **Group** | on, off | on | On: every enabled item is drawn as cells of **one** status item, with Sightglass's own spacing; a click still opens the panel of the cell under the pointer, and an open module's cells carry the open highlight. Off: one status item per module, with the wider gap macOS puts between items. |
| **Gap** | Tight (4 pt), Regular (8 pt), Wide (14 pt), or the slider from 0 to 20 pt ("Custom" when it matches no preset) | Tight, 4 pt | Space between cells. |
| **Padding** | slider from 0 to 8 pt | 1 pt | Space on each side of a cell's content. |
| **Width** | **Fit value**, **Widest value** | Fit value | Fit value is the tightest: each cell is as wide as what it shows now; digits are tabular, so a one-digit change moves the cells to its right by at most one digit. Widest value never moves: each cell keeps room for its widest value, so it is wider most of the time. |
| **Labels** | **Off**, **Short**, **Icon** | Short | Off removes every cell's label. Short draws the text label (CPU, MEM, NET, SSD, TMP, PWR, BAT). Icon draws the metric's SF Symbol in its place. |
| **Refresh** | 1 s, 2 s, 5 s | 2 s | How often values in the items are redrawn. See below. |

**Reset styles** puts the combined cells, the module items' styles and the layout back to their defaults. It does not change which items are on.

### Refresh

On macOS 27.2 AppKit spends about 12 ms redrawing a status item each time it changes, so an item that changes every second costs about 1% of one core before anything is measured (`docs/overhead.md`). Hence the 2 s default and the 5 s choice.

- In the **Efficient** performance mode the items redraw at most every **3 s**, whatever is chosen here (a 5 s choice stays 5 s).
- Opening or closing a panel, or a value starting or stopping to need attention, redraws at once.
- Panels and the main window still update every second; what is recorded to history is not affected.

## Cell editor

Click the disclosure arrow beside an item to open its editor. The combined item shows one editor per cell, numbered; a module item shows one.

| Control | Choices | Default |
|---|---|---|
| Metric (shown when the item offers more than one) | Overall, CPU, GPU, Memory, Download, Upload, Network, Free disk, Temperature, Power, Battery, Agents, AI usage (the combined item); a module item offers only its own metrics | — |
| Style | The styles the metric supports (table below) | The metric's first style |
| **Label** | checkbox | on |
| **Unit** | checkbox | on |
| **Number** | checkbox, only for graphic styles (not Value or Split) | on |
| **Compact** | checkbox: the narrower form | off |
| Colour | **Mono**, **Tint**, **Alerts** | Alerts |

For the Overall metric only **Compact** and the colour apply.

**Colour:** Mono is always a template image, tinted by macOS for the menu bar. Tint draws the graphic in its resource's hue and the text in the menu bar's label colour. Alerts stays a template until something needs a look, then takes amber or red.

### Styles per metric

| Metric | Styles (default first) |
|---|---|
| Overall | Level, Dot |
| CPU | Value, Graph, Bars, Ring, Level, Dot |
| GPU | Value, Graph, Ring, Level, Dot |
| Memory | Value, Graph, Bars, Ring, Segments, Level, Dot |
| Download, Upload | Value, Graph, Dot |
| Network | Split, Graph, Dot |
| Free disk | Value, Bars, Ring, Dot |
| Temperature | Value, Graph, Dot |
| Power | Value, Graph, Dot |
| Battery | Value, Segments, Ring, Dot |
| Agents | Value |
| AI usage | Value, Ring, Dot |

| Style | Drawing |
|---|---|
| **Value** | Label and number. |
| **Graph** | A sparkline of the last minute with the number beside it. Network draws a mirrored graph: download above the centre line, upload below. |
| **Bars** | CPU: one bar per core, performance cores then efficiency cores. Memory and Free disk: one level bar. |
| **Ring** | A small ring filled to the value; the number is optional. |
| **Split** | Download over upload as two small lines of digits. |
| **Segments** | Memory: a five-part pill of its composition (app, wired, compressed, cached, free). Battery: a battery outline filled to its level, with a bolt while charging. |
| **Level** | The Sightglass glyph as a gauge: for Overall it follows overall pressure; for a module, its own figure. |
| **Dot** | One state mark: a dot whose fill steps with the level, amber when it needs a look, a red triangle when critical. |

An unavailable reading is a dash (Value), an empty track (Graph, Bars, Ring, Segments, Level) or a hollow dot (Dot), never something that reads as zero. An estimate keeps its ≈ in the number. Graph cells keep only the last 60 samples of their metric in memory.

### When a value needs attention

A cell is marked as needing a look (amber) or critical (red) when:

| Metric | Amber | Red |
|---|---|---|
| Memory | memory pressure is at warning | memory pressure is critical |
| Temperature | the thermal state is serious | the thermal state is critical |
| Free disk | less than 10% of the start-up volume is free | less than 5% is free |
| Battery | below 10% and not charging | — |
| Agents | a session waits for you | — |
| AI usage | a limit is 75% used or more | a limit is 90% used or more |

While an enabled AI provider's status page reports an incident or degraded service, the AI usage cell adds "!" in the warning tone; a cell already red stays red. VoiceOver adds ", AI provider incident". Provider status is off by default, and the mark uses only the statuses the AI views already hold ([[AI]]).

The Agents and AI usage figures come from the developer store (and, for AI usage, the AI store's latest read), not from the system snapshot. While a cell shows either, the developer store is kept reading; the AI store is not started by the menu bar (it would probe model servers every 5 seconds), so AI usage shows a limit only after the AI panel or area has read one. Until the stores have read once, the cell shows a dash.

## The right-click menu

Right-click (or Control-click) any Sightglass item:

| Menu item | What it does |
|---|---|
| **Open Sightglass** | Opens the main window on Overview. |
| **Search…** | Opens Search (the global shortcut is ⌃⌥⌘K). |
| **Pause recording** / **Resume recording** | Stops or restarts sampling, and so recording. |
| **Show in menu bar** › *item* | Turns each item on or off. The submenu names them **Combined item (overview)**, **CPU and GPU**, **Memory**, **Network**, **Disk**, **Power and heat** (and **Developer**, **AI** when they are listed). |
| **Settings…** | Opens the Settings window. |
| **Open at Login** | Starts Sightglass when you log in, through macOS's login items. Ticked when on; unavailable when the app does not run from its bundle. |
| **Restart Sightglass** | Quits and opens the app again. |
| **Quit Sightglass** | Quits. |

## Order and position

Within Sightglass, the order of items (or of the groups of cells, when grouped) follows the **Items** list; use its left and right arrows. Where the item sits among other apps' items is up to macOS: hold ⌘ and drag it.

## When macOS hides the item

macOS has the final say over what the menu bar shows. An item can be missing because:

- **System Settings › Menu Bar › Allow in the Menu Bar** has Sightglass turned off; turn it on there;
- the menu bar is full, so macOS hides items behind the notch or its overflow control. Hold ⌘ and drag other items aside, or make Sightglass narrower: turn on **Group**, choose **Tight** gap, turn on **Glyph only**, or turn off module items.

Five seconds after launch Sightglass checks its status items once. If every one of them is hidden (a visible one is still a way back in), it shows a small window, "Sightglass is hidden from the menu bar", with three steps (open System Settings › Menu Bar; under Allow in the Menu Bar, turn on Sightglass; if the menu bar is full, hold ⌘ and drag other items aside) and two buttons, **Done** and **Open Menu Bar Settings**. It is shown only once (the defaults key `menuBarGuide.shown`); delete that key to see it again.

If an item is behind the overflow control, its panel still opens at its normal size: under another visible Sightglass item, or at the top right of the main screen. To reach the app without the item, launch it with a panel open:

```bash
open /Applications/Sightglass.app --args --open cpu
```

(`--open` takes `overview`, `cpu`, `memory`, `network`, `disk`, `power`, `developer` or `ai`.) Launching the app a second time while it runs opens its main window, from which Settings is one click away. See [[Troubleshooting and FAQ]].

## VoiceOver

VoiceOver reads each item as one sentence of its values, updated with the drawing.

## Related

[[Quick start]] · [[Appearance and styles]] · [[Performance modes and own cost]] · [[Settings reference]] · [[Customising the panel]]
