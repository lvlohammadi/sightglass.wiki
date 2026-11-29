# Troubleshooting and FAQ

Problems people meet with Sightglass 0.1.0-beta.2 and `main` at 629f15d, what causes them and what to do. At the end: where to find diagnostic information, how to reset settings, and how to report a bug.

## The menu bar item does not appear

macOS decides what the menu bar shows. Check, in this order:

1. **System Settings › Menu Bar › Allow in the Menu Bar**: Sightglass must be turned on there.
2. **A full menu bar.** On a Mac with a notch, macOS hides items that do not fit behind it, or behind its overflow control. Hold ⌘ and drag other items aside, or make Sightglass narrower in Settings › Menu bar: turn on **Glyph only**, keep **Group** on, choose the **Tight** gap, or turn module items off. See [[Menu bar]].
3. **Is it running?** Launching it again (from Finder or Spotlight) opens its main window if it is running.

Sightglass does not detect a hidden item by itself at 629f15d. To reach its panels while the item is hidden, launch it with a panel open:

```bash
open /Applications/Sightglass.app --args --open cpu
```

(`--open` takes `overview`, `cpu`, `memory`, `network`, `disk`, `power`, `developer` or `ai`.) A panel whose item is hidden opens at its normal size, under another visible Sightglass item or at the top right of the main screen.

To see what macOS reports about each status item, quit Sightglass and start it from Terminal with `--debug-status`; two seconds after start it prints each item's visibility and frame:

```bash
/Applications/Sightglass.app/Contents/MacOS/Sightglass --debug-status
```

## "macOS could not verify" Sightglass on first open

Expected for a downloaded copy. Releases are signed ad hoc and not notarised (the project has no Apple Developer ID, by choice), so macOS cannot check the app. Approve it once per downloaded version:

1. Click **Done** in the message.
2. Open **System Settings › Privacy & Security**, scroll to the message about Sightglass, click **Open Anyway** and confirm.

Or remove the quarantine attribute: `xattr -dr com.apple.quarantine /Applications/Sightglass.app`. Check the download against `SHA256SUMS.txt` first if you like. A copy you build yourself (`make app`) opens without this step. See [[Installation]].

## macOS asks for permissions again after an update

Each build is signed ad hoc, so each has its own code identity, and macOS may treat a new version as a different app. It may ask again for Location (used only to read the Wi-Fi network's name) or Notifications (used for alerts). Answer again, or change them in Settings › Privacy and Settings › Notifications, which show each permission's state and **Open System Settings** when it was refused.

If you chose **Not now** in a permission prompt, Sightglass does not ask again by itself: the feature shows a dash with the reason. Use **Allow** in Settings to ask.

If **Open at Login** stops working after an update, check **System Settings › General › Login Items**; Settings › General shows **Allow in Login Items…** when macOS wants approval.

## Why do I see dashes (—)?

A dash means the reading is **unavailable**. Sightglass never shows an unavailable reading as zero. Hover over the dash to see the reason. Common ones, from the engine's code:

| Reason shown | Why |
|---|---|
| "Waiting for a second sample" | A rate (network, disk, CPU) needs two samples; the first moments after launch or after a panel opens have only one. |
| "Not read yet" | The figure has not been read yet. |
| "This Mac has no battery" | Battery figures on a desktop Mac. |
| "No power adapter is connected", "On AC power", "On battery" | The figure does not apply in the current power state. |
| "This Mac did not report its total power draw" | macOS gave no system power figure. |
| "The GPU did not report its utilisation" | The GPU counters were not available. |
| "macOS did not report a memory pressure level" | No pressure level from macOS. |
| "The counter was reset during this interval" | A counter went backwards between two samples. |

In the menu bar, an unavailable reading is a dash in a Value cell, an empty track in graphic styles and a hollow dot in the Dot style.

Separately, the apps lists end with a **System (not readable)** remainder row: processes of root and other accounts cannot be read without elevated access, so their share is counted as one remainder. The optional privileged helper measures them instead; it is off by default and the project has never installed it. See [[Optional helper]] and [[Accuracy]].

## Sightglass itself uses too much CPU

Its own cost depends on what is open and on the performance mode. Measured on the owner's M3 Pro at 0b35681 for 0.1.0-beta.2 (`docs/overhead.md`):

| What is open | CPU, share of one core | Footprint | Budget |
|---|---|---|---|
| Menu bar only, Efficient (default) | 0.21% | 21 MB | 0.5% |
| Menu bar only, Balanced | 0.75% | 21 MB | — |
| CPU panel, pinned and on screen | 3.45% | 44 MB | 2% (**over budget**) |
| Main window (Overview) | 4.79% | 62 MB | 5% |

What lowers it:

- **Settings › Performance › Efficient.** It reads what the menu bar shows and little else until a panel opens. On battery, in Low Power Mode or under thermal pressure the app already steps one mode quieter by itself.
- **Settings › Menu bar › Refresh: 5 s.** On macOS 27.2 each redraw of a menu bar item costs about 12 ms in AppKit, so a value redrawn every second costs about 1% of a core.
- **Glyph only** (0.38% of one core, measured before performance modes, `docs/overhead.md`).
- **Settings › Performance › Update rate**: a slower minimum per module.
- **Close panels you do not need**, especially a pinned CPU panel, and the main window: a closed window is released, not kept in the background.

The main window's sidebar shows the app's own cost now ("Own cost … CPU · …"). See [[Performance modes and own cost]].

## Two copies seem to be running

Only one copy runs per bundle identifier. The first copy holds a lock file, `~/Library/Application Support/Sightglass/instance.lock`; a second launch asks the first to bring its main window forward and exits. This also covers a copy in `build/` beside one in `/Applications`: they share the identifier, so only one runs.

You can still see two items when:

- **Group** is off in Settings › Menu bar: each enabled module then has its own item. That is one app with several items.
- A copy with a **different bundle identifier** (a measurement or test build) runs beside the normal one; it uses its own lock file, `instance-<identifier>.lock`.
- A copy was started with `--no-single-instance` (the build script's launch check does this for five seconds).

The command-line tool `sightglass` is a separate program and does not count as a copy of the app.

## Where are the logs?

Sightglass writes no log file and no log messages at 629f15d. What exists:

- **Crash reports**: macOS writes them; open **Console › Crash Reports** and look for Sightglass. Each release ships a `…-dSYMs.zip` for reading them.
- **The command-line tool** for figures: `sightglass vitals --json`, `sightglass top --json` and `sightglass --version`. The tool is inside the app at `/Applications/Sightglass.app/Contents/Helpers/sightglass`. See [[Command-line tool]].
- **`--debug-status`** for menu bar visibility (above).
- **Settings › About** for the version, build number and commit.

## How do I reset settings?

All settings: quit Sightglass, then

```bash
defaults delete io.github.lvlohammadi.sightglass
```

At the next launch everything is at its default and the first-run screen appears again. Recorded history is not touched; to remove it too, delete `~/Library/Application Support/Sightglass/history.sqlite` and its `-wal` and `-shm` files while the app is not running.

Partial resets inside the app: Settings › Menu bar › **Reset styles** (menu bar cells and layout), **Reset to default** (the This Mac panel's layout), **Reset panels to default** (module panel sections and the This Mac panel's layout). One setting: `defaults delete io.github.lvlohammadi.sightglass <key>`, with the key from [[Settings reference]].

## The Search or Lens shortcut does nothing

Another app probably holds the same combination (⌃⌥⌘K or ⌃⌥⌘L); macOS gives it to whichever registered first, and Sightglass shows no message. At 629f15d there is no control to change the combinations. Search is still available from the item's right-click menu › **Search…** and with ⌘K in the main window. See [[Keyboard shortcuts]].

## No update was offered

The check runs once a day and only while its switch is on (Settings › General › **Check for updates once a day**). It shows a banner in the main window and a line in Settings › General; there is no notification. **Check Now** asks at once. A stable install is offered stable releases only; a pre-release install is offered pre-releases too. Sightglass never downloads or installs an update; see [[Installation]].

## Report a bug

Use **Settings › About › Report a problem**, or open an issue at https://github.com/lvlohammadi/sightglass/issues. The repository has two forms:

| Form | Asks for |
|---|---|
| **Bug report** | What happened (and, for a wrong figure, what you compared it with: Activity Monitor, `top`, a tool's own command); how to reproduce it, with real output (`sightglass … --json`) or a screenshot; the output of `sightglass --version` and whether you built, downloaded or used Homebrew; your Mac and macOS version; for a crash, the report from Console › Crash Reports, with anything private removed. |
| **Feature request** | The question you want answered about your Mac, what you have in mind, and what you use today. |

Blank issues are turned off. **Security problems** go privately through the repository's Security tab (**Report a vulnerability**), as `SECURITY.md` describes, not in a public issue.
