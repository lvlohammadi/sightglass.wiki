# Quick start

The first five minutes with Sightglass: the first-run screen, the menu bar item, panels and pinning, the main window, Lens and Search, and where Settings is. It assumes the app is installed; if not, see [[Installation]].

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/hero-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/hero-light.jpg" width="720" alt="Sightglass in the menu bar with its This Mac panel open">
</picture>

## 1. The first-run screen

The first time Sightglass starts, it shows one screen and never again (closing the window counts as done too). It has three parts:

| Part | What it does |
|---|---|
| **Menu bar** | One switch per menu bar item. **This Mac** (the combined item) is on; the module items (CPU, Memory, Network, Disk, Power and heat) are off. Below them, **Glyph only** draws the combined item as the Sightglass glyph alone, for a crowded menu bar. |
| **Connections** | Every connection Sightglass can make to another machine, each with its switch: **Check for updates** (on: `api.github.com`, once a day), **Public address lookup**, **AI provider status pages** and **Codex live limits** (all off). Each is the same switch as the one beside the feature (the Network area, the AI views). |
| **Start** | Closes the screen (Return does the same). |

Everything here can be changed later in Settings. The app asks for permissions (Location for the Wi-Fi network name, Notifications for alerts) only when a feature first needs one, never at launch.

## 2. The menu bar item

By default Sightglass shows **one combined item** in the menu bar. From left to right its cells are:

1. the **Sightglass glyph**, a ring with a liquid line that rises with overall pressure (the highest of CPU, memory pressure and the thermal state). It stays in the menu bar's text colour while all is well, gains an amber dot when something needs a look, and a red triangle when it is critical;
2. **CPU** as one small bar per core, performance cores first, with the total;
3. **memory** as a five-part bar of its composition, with the used share;
4. **network** as a small mirrored graph of the last minute (download above the line, upload below).

A reading Sightglass cannot trust is drawn as a dash or an empty track, never as zero.

Every part of this is configurable: which cells, their styles, labels, colour, spacing, and separate items per module. See [[Menu bar]].

If you cannot see the item, your menu bar may be full and macOS may have hidden it behind the notch, or Sightglass may be turned off under System Settings › Menu Bar › Allow in the Menu Bar. When every Sightglass item is hidden five seconds after launch, a small window says how to bring it back, with **Done** and **Open Menu Bar Settings** (shown once). See [[Troubleshooting and FAQ]].

## 3. Opening a panel

- **Click** the item to open its panel under it. In the combined item, a click opens the panel of the cell under the pointer: the combined cells open the **This Mac** (overview) panel; a module's cells open that module's panel.
- The panel closes when you click anywhere else, press **Esc**, or click the item again. Only one panel that is not pinned is open at a time.
- In the **This Mac** panel, a vitals card opens its module's panel. The header has three buttons: **Edit this panel** (arrange its blocks; see [[Customising the panel]]), **Open the main window**, and **Settings**.
- A module panel's header has two buttons: the pin, and **Open *module* in the main window**.

The panels themselves are described on their own pages, for example [CPU and GPU panel](Panel-CPU-and-GPU) and [Memory panel](Panel-Memory).

## 4. Pinning a panel

Click the **pin** in a panel's header ("Keep this panel open as a floating window"). The panel then:

- stays open when you click elsewhere, and floats above other windows on every Space;
- can be moved by dragging its background;
- comes back where you left it the next time Sightglass starts.

Click the pin again ("Unpin: close this floating panel when you click elsewhere") to make it an ordinary panel. Closing a pinned panel (Esc, or clicking its item) unpins it, and it is not reopened at the next launch. At b109a19 the **This Mac** panel has the same pin button as the module panels.

## 5. The main window

The main window is optional: every area in it is also reachable from a panel. Open it from:

- the item's right-click menu › **Open Sightglass**;
- **Open the main window** in the **This Mac** panel, or the window button in a module panel's header (which opens that module's view);
- launching Sightglass again while it runs (for example from Finder or Spotlight): the running copy brings its window forward instead of starting a second copy.

While the window is open, Sightglass has a Dock icon and appears in the app switcher; when you close it, both go away. The sidebar lists **Overview**, **Timeline**, **Apps**, **Insights**, then under **Work**: **Developer**, **Packages**, **AI**, **Network**, and at the bottom **Alerts**, **Settings** and a card that says **Sampling** or **Paused** and shows Sightglass's own CPU and memory cost. ⌘1 to ⌘9 switch between the nine areas. The button at the top right pauses and resumes recording. See [[Main window]].

## 6. Lens and Search

Two system-wide shortcuts are registered when Sightglass starts (in `AppDelegate` on `main`). They need no Accessibility permission.

| Shortcut | What it opens |
|---|---|
| **⌃⌥⌘L** | **Lens**: a small card over the app in front, with its CPU, memory, energy and network now, its last hour, and whether now is usual for it. Esc, a click elsewhere or the shortcut again closes it. It does not take the front app out of the front. |
| **⌃⌥⌘K** | **Search**: a field and a list over whatever is in front. It finds apps, processes, containers, ports, worktrees, models, findings and actions. ↑ and ↓ choose, Return runs the first action, ⌘Return the second, Esc closes. |

Search also opens with **⌘K** inside the main window and from the item's right-click menu › **Search…**.

Both can be changed in Settings › General › **Shortcuts**: click the combination and type a new one that includes ⌘, ⌥ or ⌃ (Esc cancels, **Reset** restores the default). If another app already holds a combination, macOS refuses it; Settings says "In use by another app" and the previous combination keeps working. See [[Keyboard shortcuts]].

## 7. Settings

Open Settings from the item's right-click menu › **Settings…**, the gear in the **This Mac** panel, or **Settings** in the main window's sidebar (⌘, while the window is in front). The sections are **General**, **Menu bar**, **Appearance**, **Performance**, **Privacy**, **Notifications**, **History** and **About**.

Worth a look in the first five minutes:

- **General › Open at login** to start Sightglass with your Mac (off by default), and **General › Shortcuts** for the Search and Lens shortcuts.
- **Menu bar** to choose the items and how they are drawn, with a live preview.
- **Performance** for the performance mode. **Efficient** (the default) reads what the menu bar shows and little else until a panel opens; **Balanced** and **Detailed** read more and record finer history. See [[Performance modes and own cost]].

Every setting is listed in [[Settings reference]].

## The right-click menu

Right-click (or Control-click) the item for: **Open Sightglass**, **Search…**, **Pause recording** (or **Resume recording**), **Show in menu bar** (a submenu to turn items on and off), **Settings…**, **Open at Login**, **Restart Sightglass** and **Quit Sightglass**.
