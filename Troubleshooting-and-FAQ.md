# Troubleshooting and FAQ

Problems people meet with Sightglass 0.1.0-beta.2 and `main` at df6fc92, what causes them and what to do. At the end: where to find diagnostic information, how to reset settings, and how to report a bug.

## The menu bar item does not appear

macOS decides what the menu bar shows. Check, in this order:

1. **System Settings › Menu Bar › Allow in the Menu Bar**: Sightglass must be turned on there.
2. **A full menu bar.** On a Mac with a notch, macOS hides items that do not fit behind it, or behind its overflow control. Hold ⌘ and drag other items aside, or make Sightglass narrower in Settings › Menu bar: turn on **Glyph only**, keep **Group** on, choose the **Tight** gap, or turn module items off. See [[Menu bar]].
3. **Is it running?** Launching it again (from Finder or Spotlight) opens its main window if it is running.

Five seconds after launch Sightglass checks its status items once. If every one of them is hidden (a visible one is still a way back in), it shows a small window, "Sightglass is hidden from the menu bar", with three steps (open System Settings › Menu Bar; under Allow in the Menu Bar, turn on Sightglass; if the menu bar is full, hold ⌘ and drag other items aside) and two buttons, **Done** and **Open Menu Bar Settings**. It is shown only once (the defaults key `menuBarGuide.shown`); delete that key to see it again.

To reach its panels while the item is hidden, launch it with a panel open:

```bash
open /Applications/Sightglass.app --args --open cpu
```

(`--open` takes `overview`, `cpu`, `memory`, `network`, `disk`, `power`, `developer` or `ai`.) A panel whose item is hidden opens at its normal size, under another visible Sightglass item or at the top right of the main screen.

To see what macOS reports about each status item, quit Sightglass and start it from Terminal with `--debug-status`; two seconds after start it prints each item's visibility and frame:

```bash
/Applications/Sightglass.app/Contents/MacOS/Sightglass --debug-status
```

## macOS says the app is damaged, cannot be opened, or could not be verified

Expected for a copy downloaded in a browser. Releases are signed ad hoc and not notarised, because the project has no paid Apple Developer membership, so Gatekeeper cannot check the app. A browser marks the download with a quarantine flag, and on the first open macOS shows one of these:

- On macOS 15 and later, including macOS 27, for a quarantined ad-hoc app: **“Sightglass” Not Opened**, "Apple could not verify “Sightglass” is free of malware that may harm your Mac or compromise your privacy.", with **Done** and **Move to Bin**.
- On some downloads, or when the quarantined copy's signature is broken (for example, the zip was unpacked with a tool that drops extended attributes): "“Sightglass” is damaged and can’t be opened. You should move it to the Bin."

Click **Done** (not **Move to Bin**), then approve it once per downloaded version:

1. Open **System Settings › Privacy & Security**.
2. Scroll down to **Security**, where it says "“Sightglass” was blocked to protect your Mac."
3. Click **Open Anyway** and confirm with your password or Touch ID.
4. In the dialog that follows, click **Open Anyway** again.

If that does not work, remove the download flag in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Sightglass.app
```

This removes the quarantine attribute, the mark that tells Gatekeeper the app came from the internet, so macOS stops asking. Do it only for a copy whose zip you checked against `SHA256SUMS.txt` from the release page ([[Installation]] shows how). If the "damaged" message stays after that, unzip the release again with Finder or `ditto -x -k`, which keep the signature intact.

A copy installed with Homebrew, built from source (`make app`), or downloaded with `curl` carries no quarantine flag and opens without any of this. See [[Installation]].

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

Its own cost depends on what is open and on the performance mode. Measured on my M3 Pro at 0b35681 for 0.1.0-beta.2 (`docs/overhead.md`):

| What is open | CPU, share of one core | Footprint | Budget |
|---|---|---|---|
| Menu bar only, Efficient (default) | 0.21% | 21 MB | 0.5% |
| Menu bar only, Balanced | 0.75% | 21 MB | — |
| CPU panel, pinned and on screen | 3.45% | 44 MB | 2% (over in this run; later runs on a busy Mac gave 1.86% to 3.46%, so it is being re-measured) |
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

Sightglass logs errors and state changes (not measurements, app or process names, paths or addresses) to macOS's unified log, under the subsystem `io.github.lvlohammadi.sightglass`. Each part of the app has its own category: `app`, `engine`, `history`, `stores`, `menu-bar`, `settings`, `permissions`, `updates` and `helper` ([`Log.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Core/Log.swift)). There is no log file of its own. To read it:

```bash
log show --predicate 'subsystem == "io.github.lvlohammadi.sightglass"' --last 1h
```

or open **Console**, start streaming, and search for the subsystem. Values that are not always safe are logged as private, so the system redacts them.

**Settings › About › Copy diagnostics** puts on the clipboard what a bug report needs: the version, build and commit, the macOS version, the chip, the app's state (performance mode, menu bar items and refresh, Open at login, update check, privileged helper, refused shortcuts) and the app's log entries from the last hour of the running copy. Home-folder paths are shortened to `~`. Paste it into the issue.

Other sources:

- **Crash reports**: macOS writes them; open **Console › Crash Reports** and look for Sightglass, and attach the report to an issue. Releases do not publish debug symbols; a copy you build yourself has them in `build/dSYMs` (see [[Building from source and contributing]]).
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

Another app probably holds the same combination (⌃⌥⌘K or ⌃⌥⌘L); macOS gives it to whichever registered first. Settings › General › **Shortcuts** then shows "In use by another app: choose another" under that shortcut. Click the combination and type another one (with ⌘, ⌥ or ⌃); a combination that another app holds is refused and the previous one is kept. Search is still available from the item's right-click menu › **Search…** and with ⌘K in the main window. See [[Keyboard shortcuts]].

## No update was offered

The check runs once a day and only while its switch is on (Settings › General › **Check for updates once a day**). It shows a banner in the main window and a line in Settings › General; there is no notification. **Check Now** asks at once. A stable install is offered stable releases only; a pre-release install is offered pre-releases too. Sightglass never downloads or installs an update; see [[Installation]].

## Report a bug

Use **Settings › About › Report a problem**, or open an issue at https://github.com/lvlohammadi/sightglass/issues. **Copy diagnostics**, beside it, copies the version, the app's state and its recent log for pasting into the report (see [Where are the logs?](#where-are-the-logs)). The repository has two forms:

| Form | Asks for |
|---|---|
| **Bug report** | What happened (and, for a wrong figure, what you compared it with: Activity Monitor, `top`, a tool's own command); how to reproduce it, with real output (`sightglass … --json`) or a screenshot; the output of `sightglass --version` and whether you built, downloaded or used Homebrew; your Mac and macOS version; for a crash, the report from Console › Crash Reports, with anything private removed. |
| **Feature request** | The question you want answered about your Mac, what you have in mind, and what you use today. |

Blank issues are turned off. **Security problems** go privately through the repository's Security tab (**Report a vulnerability**), as `SECURITY.md` describes, not in a public issue.
