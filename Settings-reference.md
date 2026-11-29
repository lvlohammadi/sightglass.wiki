# Settings reference

Every control in the Settings window, section by section, with its default and its effect, as of `main` at 629f15d. The last column gives the key in the defaults domain `io.github.lvlohammadi.sightglass`, for scripting or for resetting one setting.

Open Settings from the menu bar item's right-click menu › **Settings…**, the gear in the **This Mac** panel, or **Settings** in the main window's sidebar (⌘,). The window ("Sightglass Settings") has a sidebar of sections; ↑ and ↓ move between them once the sidebar has focus. Its minimum size is 700 × 480 pt.

Sources: [`Window/Settings/SettingsWindow.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Window/Settings/SettingsWindow.swift), [`Window/SettingsView.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Window/SettingsView.swift), [`AppSettings.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/AppSettings.swift), [`Styles/`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassUI/Styles), [`Shell/`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassUI/Shell).

## General

| Group | Setting | Default | Effect | Key |
|---|---|---|---|---|
| Start | **Open at login** | off | Registers the app as a login item with macOS's own service. The switch always shows what macOS reports. When macOS wants approval, **Allow in Login Items…** opens System Settings; when the app is not run from its bundle, the switch is disabled with "Available when Sightglass runs from Applications". | none (kept by macOS) |
| Start | **Check for updates once a day** | on | Asks `api.github.com` once a day whether a newer release exists. It never downloads anything. Under the switch: when it last asked ("Never checked", "Up to date, checked …", or "*tag* is available") and **Check Now**. Same switch as Privacy › **Check for updates**. | `outbound.updateCheck` |
| Figures | **CPU per app** | Share of one core (Activity Monitor) | How each app's CPU is shown: **Share of one core (Activity Monitor)** (100% = one core busy, as Activity Monitor) or **Share of the whole Mac** (divided by the number of cores). | `cpuScale` |
| Settings file | **Move settings to another Mac**: **Export…**, **Import…** | — | Export writes every setting to a property list ("Sightglass Settings.plist"). What only means something on this Mac stays out: window frames, pinned panel positions, permission answers, the first-run flag and the last update check. Import writes the file's settings and offers **Restart**, since settings are read at launch. A file from a newer format is refused. | — |

## Menu bar

The section has a live preview of the enabled items at the top. Details of every option are on [[Menu bar]].

| Group | Setting | Default | Effect | Key |
|---|---|---|---|---|
| Items | One row per item: switch, move left and right, style editor | Combined on; CPU, Memory, Network, Disk, Power and heat off | Which items are shown and in what order. The last item that is on cannot be turned off. | `menuBarItems` |
| Items | Style editor of the combined item: one to four cells, **Add cell** | Overall as Level; CPU as Bars; Memory as Segments; Network as Graph | Each cell's metric, style, **Label**, **Unit**, **Number**, **Compact** and colour (**Mono**, **Tint**, **Alerts**). | `menuBar.combined.v1` |
| Items | Style editor of a module item | the module's first metric, style Value, colour Alerts | As above, for that item. | `menuBar.modules.v1` |
| Items | **Glyph only** | off | The combined item shows only the Sightglass glyph. | `glyphOnly` |
| Layout | **Group** | on | One status item for every module, or one per module. | `menuBar.layout.v1` |
| Layout | **Gap** | Tight (4 pt) | Tight 4, Regular 8, Wide 14 pt, or 0 to 20 pt on the slider. | `menuBar.layout.v1` |
| Layout | **Padding** | 1 pt | 0 to 8 pt on each side of a cell's content. | `menuBar.layout.v1` |
| Layout | **Width** | Fit value | **Fit value** or **Widest value**. | `menuBar.layout.v1` |
| Layout | **Labels** | Short | **Off**, **Short** or **Icon**. | `menuBar.layout.v1` |
| Layout | **Refresh** | 2 s | 1 s, 2 s or 5 s between redraws of the items. In the Efficient performance mode at least 3 s is used. Panels still update every second; recording is not affected. | `menuBarRefresh` |
| Layout | **Reset styles** | — | Cells, module item styles and layout back to their defaults. | — |
| Panel | The combined panel's blocks, beside a live preview; **Reset to default** | today's Overview panel | Which blocks the **This Mac** panel shows and in what order. See [[Customising the panel]]. | `panel.layout.v1` |
| Module panels | For **CPU**, **Memory**, **Disk** and **Power and heat**: each section's checkbox and up and down arrows; **Reset panels to default** | every section shown, in the standard order | Hides and reorders a module panel's sections. CPU: Graph, Cores, Facts, Apps and processes, GPU. Memory: Graph, Facts, Apps and processes. Disk: Volumes, Activity, Apps and processes. Power and heat: Battery, Graph, Temperatures, Apps and processes. **Reset panels to default** also resets the Panel group's layout. | `panel.sections.v1` |

## Appearance

The **Look** group applies to the whole app. See [[Appearance and styles]].

| Setting | Choices | Default | Effect | Key |
|---|---|---|---|---|
| **Theme** | **Glass**, **Solid** | Glass | Panels on the system glass, or on an opaque surface. With Reduce Transparency on in System Settings, panels always use the opaque surface. | `appearance.look.v1` |
| **Palette** | **Spectrum**, **Mono**, **Accent** | Spectrum | Spectrum: one hue per resource. Mono: one blue; resources differ in lightness. Accent: the same, from your system accent colour. | `appearance.look.v1` |
| **Graphs** | **Area**, **Line**, **Bars**, **Step** | Area | The style of every live graph and sparkline. | `appearance.look.v1` |
| **Density** | **Regular**, **Compact** | Regular | Compact uses smaller panel padding and section gaps, shorter graphs and four owner rows instead of five. Type sizes do not change. | `appearance.look.v1` |
| **Figures** | **Standard**, **Rounded**, **Mono** | Standard | The design of the digits in values. All three keep fixed widths. | `appearance.look.v1` |

## Performance

See [[Performance modes and own cost]].

| Setting | Choices | Default | Effect | Key |
|---|---|---|---|---|
| **Performance** (mode) | **Efficient**, **Balanced**, **Detailed** | Efficient | Efficient: "Reads what the menu bar shows; the rest every 10 to 30 s. History has 10-second points until a panel opens." Balanced: "Reads everything every 2 s and apps every 10 s. History has 2-second points." Detailed: "Reads everything every second and apps every 5 s. History has 1-second points." On battery, in Low Power Mode or under thermal pressure the app uses the next quieter mode and says so under the picker. | `performanceMode` |
| **Update rate**: **CPU**, **Memory**, **GPU**, **Network**, **Disk**, **Power and heat**, **Apps and processes** | **Auto**, 1 s, 2 s, 5 s, 10 s, 30 s | Auto for each | Auto leaves the interval to the performance mode. A number is the shortest interval for that module: it can only slow a module down, never read it faster than the mode does. | `updateRate.cpu`, `updateRate.memory`, `updateRate.gpu`, `updateRate.network`, `updateRate.disk`, `updateRate.power`, `updateRate.processes` |

Under the mode picker the window shows the measured cost of the chosen mode with only the menu bar ("Measured: … of one core with only the menu bar"): 0.28% Efficient, 0.62% Balanced, 0.79% Detailed, from the five-minute runs of 2026-11-29 in `docs/overhead.md`.

## Privacy

The section starts with "No telemetry. Nothing else leaves this Mac." See [[Privacy and permissions]].

| Group | Setting | Default | Effect | Key |
|---|---|---|---|---|
| Connections | **Check for updates** | on | `api.github.com`, once a day. Same switch as General › Check for updates once a day. | `outbound.updateCheck` |
| Connections | **Public address lookup** | off | Lets the Network views look up this Mac's public address, at the lookup service you choose. | `outbound.publicAddress` |
| Connections | **AI provider status pages** | off | Lets the AI views read providers' public status pages (status.openai.com, status.claude.com, …). | `outbound.providerStatus` |
| Connections | **Coding-tool limits** | off | Lets coding-tool usage ask each tool's own service, after sign-in. | `outbound.codingToolLimits` |
| Permissions | **Wi-Fi network name** | not asked | macOS shows the network name only to apps with Location access; Sightglass does not read your location. Shows **Allow** (not asked yet), **Allowed**, or **Open System Settings** (refused). | kept by macOS |
| Privileged helper | **Status** and **Administrator**: **Install…**, **Update…**, **Remove…** | not installed | Installs or removes the optional read-only root helper, through macOS's administrator prompt. Works only from the app in a bundle ("Install and remove work from the app in Applications."). The project has never installed it itself; see [[Optional helper]]. | — |

## Notifications

| Group | Setting | Default | Effect | Key |
|---|---|---|---|---|
| Permission | **Alerts** | not asked | The Notifications permission, used for alerts. **Allow**, **Allowed**, or **Open System Settings**. The alert rules themselves are set in the main window's Alerts area; see [[Alerts and notifications]]. | kept by macOS |

## History

The history file is `~/Library/Application Support/Sightglass/history.sqlite`. "Changes apply at the next launch." See [[History and Rewind]].

| Group | Setting | Choices | Default | Effect | Key |
|---|---|---|---|---|---|
| On disk | **Keep** | 7, 30, 90, 365 days | 90 days | How long the coarsest history tier is kept. | `history.retentionDays` |
| On disk | **Largest file** | 50 MB, 100 MB, 200 MB, 500 MB, 1 GB | 200 MB | When the file reaches this size, the oldest history is dropped first. | `history.capMB` |
| On disk | **Now** | — | — | The file's size on disk now (with its log), and **Show in Finder**. | — |

## About

| Row | Shows |
|---|---|
| **Version** | The version, for example `0.1.0-beta.2` |
| **Build** | The build number and the commit it was built from |
| **Licence** | MIT |
| **Source code**, **Report a problem** | Links to the repository and to its issues |

## Not in the Settings window

Some choices are kept in the same defaults domain but set elsewhere:

| What | Where it is set | Key |
|---|---|---|
| The first-run screen has been shown | The first-run screen | `firstRun.completed` |
| A "Not now" answer to a permission prompt | The prompt beside the feature | `permission.declined.location`, `permission.declined.notifications` |
| Which panels are pinned, and where | The pin in a panel's header | `pinnedPanels`, `pinnedPanel.<module>.topLeft` |
| When the update check last asked | Automatic | `updates.lastCheck` |
| The Search and Lens shortcuts (default ⌃⌥⌘K and ⌃⌥⌘L) | No control at 629f15d | `shortcut.search`, `shortcut.lens` |

To put every setting back to its default, quit Sightglass and run `defaults delete io.github.lvlohammadi.sightglass`; see [[Troubleshooting and FAQ]].
