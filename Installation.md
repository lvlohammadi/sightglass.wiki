# Installation

How to install Sightglass with Homebrew, from a release zip or from source, how to update, and how to remove the app and every file it keeps. Everything here is true of release v1.0.2 and `main` at fd226b7.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/hero-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/hero-light.jpg" width="720" alt="Sightglass in the menu bar with its This Mac panel open">
</picture>

## Requirements

| Requirement | Detail |
|---|---|
| Mac | Apple silicon (the app is built for `arm64` only) |
| macOS | 27 or later (`platforms: [.macOS(.v27)]` in `Package.swift`) |
| To build from source | The Swift 6.4 toolchain. The Xcode Command Line Tools are enough; Xcode adds the layered app icon (see below) |

## With Homebrew

```bash
brew install lvlohammadi/tap/sightglass
```

The formula is published in the tap [lvlohammadi/homebrew-tap](https://github.com/lvlohammadi/homebrew-tap). Its one source is [`Packaging/sightglass.rb`](https://github.com/lvlohammadi/sightglass/blob/main/Packaging/sightglass.rb) in the repository; the tap's `Formula/sightglass.rb` is an unchanged copy of it (see [[Release process]]). It downloads the tagged source of the current release (v1.0.2, build 489), builds it with `scripts/make-app.sh --disable-sandbox --no-launch` (about two minutes), installs `Sightglass.app` in its keg and links `sightglass` into Homebrew's `bin`. Homebrew 7 loads formulae from other taps only once they are trusted; installing by the full name, as above, trusts that one formula (`brew trust --formula lvlohammadi/tap/sightglass` does the same, `brew untrust` undoes it). After a plain `brew tap lvlohammadi/tap`, `brew install sightglass` is refused until the formula is trusted.

| What | Where |
|---|---|
| The app | `$(brew --prefix)/opt/sightglass/Sightglass.app` |
| The command-line tool | `sightglass`, on your `PATH` |

To find the app in Launchpad and Spotlight, link it into Applications:

```bash
ln -sf "$(brew --prefix)/opt/sightglass/Sightglass.app" /Applications/Sightglass.app
```

This is a symbolic link into Homebrew's Cellar, not a copy. Because it goes through `opt/sightglass`, it follows `brew upgrade` to the new version. After `brew uninstall sightglass` it points at nothing; remove it with `rm /Applications/Sightglass.app`.

A copy built on your Mac carries no quarantine flag, so it opens without the approval described below. It is a formula, not a cask, for that reason: Sightglass is signed ad hoc and not notarised, and since Homebrew 5 a cask of the prebuilt zip would arrive quarantined.

Verified on 2026-11-30 for v1.0.0 (the formula is now at v1.0.2, which was not re-run) from the public tap with Homebrew 7.0.13: `brew fetch --build-from-source`, `brew audit --strict --online` and `brew style` pass, and `brew install --dry-run` would install `sightglass 1.0.0`. The full install was last run for 0.1.0-beta.2 (2026-11-29: install, `brew test`, audit and style pass).

## From a release zip

Releases are on the [releases page](https://github.com/lvlohammadi/sightglass/releases). The current one is **v1.0.2** (2026-11-30, build 489, commit 47e21a5), with two files:

| File | What it is |
|---|---|
| `Sightglass-1.0.2.zip` | The app, `Sightglass.app`, zipped with `ditto` so its signature survives |
| `SHA256SUMS.txt` | The SHA-256 checksum of the zip |

Releases no longer carry a `-dSYMs.zip` of debug symbols: it held the build machine's home path, so it was removed from both pre-releases.

### Fastest: with curl

```bash
curl -fLO https://github.com/lvlohammadi/sightglass/releases/download/v1.0.2/Sightglass-1.0.2.zip
ditto -x -k Sightglass-1.0.2.zip /Applications
open /Applications/Sightglass.app
```

A file downloaded with `curl` carries no quarantine flag, so macOS opens the app without the steps below (checked on the v0.1.0-beta.2 zip: no `com.apple.quarantine` attribute after `ditto`; the 1.0.x zips are made the same way).

### Check the download (optional)

In the folder where you saved the files:

```bash
grep ' Sightglass-1.0.2.zip$' SHA256SUMS.txt | shasum -a 256 -c
```

It prints `Sightglass-1.0.2.zip: OK` when the zip matches. You can also compare by eye: `shasum -a 256 Sightglass-1.0.2.zip` must print the value in `SHA256SUMS.txt`. For v1.0.2 the release notes give `d72be741e741abf4c0b1cf418249eced93393d0e5a9e77c33332ef054d060960`.

### Install and open it the first time

Sightglass is signed **ad hoc** and is **not notarised**, because the project has no paid Apple Developer membership. macOS therefore cannot vouch for a copy downloaded in a browser, and the first open needs your approval once per downloaded version.

1. Open the zip and move **Sightglass** to your Applications folder.
2. Open Sightglass. On macOS 15 and later macOS shows "“Sightglass” Not Opened" ("Apple could not verify “Sightglass” is free of malware…"). Click **Done**, not **Move to Bin**.
3. Open **System Settings › Privacy & Security** and scroll down to **Security**, where it says "“Sightglass” was blocked to protect your Mac." Click **Open Anyway**, confirm with your password or Touch ID, then click **Open Anyway** again in the dialog that follows.

If you prefer Terminal, removing the quarantine attribute (the download flag) has the same effect as step 3. Do it only for a copy whose zip you checked against `SHA256SUMS.txt`:

```bash
xattr -dr com.apple.quarantine /Applications/Sightglass.app
```

Then open the app normally. If macOS says the app "is damaged and can’t be opened", or step 3 does not work, see [macOS says the app is damaged, cannot be opened, or could not be verified](Troubleshooting-and-FAQ#macos-says-the-app-is-damaged-cannot-be-opened-or-could-not-be-verified). On the first launch you see one screen, then the app lives in the menu bar; see [[Quick start]].

Because every build has its own ad-hoc identity, macOS may ask again for permissions (such as Location, used only for the Wi-Fi network name) after you install a new version. See [[Troubleshooting and FAQ]].

## Build from source

A copy built on your own Mac opens without the approval above. Three commands:

```bash
git clone https://github.com/lvlohammadi/sightglass.git
cd sightglass
make app                       # build/Sightglass.app, signed and checked
cp -R build/Sightglass.app /Applications/
```

To build a specific release, run `git checkout v1.0.2` after `cd sightglass`.

### What `make app` does

`make app` runs [`scripts/make-app.sh`](https://github.com/lvlohammadi/sightglass/blob/main/scripts/make-app.sh). It:

1. Builds three products in release mode for `arm64`: the app (`SightglassApp`), the command-line tool (`sightglass`) and the optional privileged helper (`sightglass-helper`).
2. Assembles `build/Sightglass.app`:

   | Path in the bundle | Contents |
   |---|---|
   | `Contents/MacOS/Sightglass` | The app |
   | `Contents/Helpers/sightglass` | The command-line tool (see [[Command-line tool]]) |
   | `Contents/Helpers/sightglass-helper` | The optional privileged helper, not installed (see [[Optional helper]]) |
   | `Contents/Resources/helper/` | `install-helper.sh` and `remove-helper.sh` |
   | `Contents/Resources/LICENSE` | The licence |
   | `Contents/Info.plist` | Filled from `Packaging/Info.plist` with the version, build number and commit |

3. Writes debug symbols to `build/dSYMs/` for local use and strips them from the binaries. Source paths compiled into the binaries are mapped to `Sources/…` with `-file-prefix-map`, so they do not carry the build folder's location.
4. Adds the app icon and compiles the String Catalog when it can (see the next section).
5. Signs everything ad hoc with the hardened runtime and checks the signature, the single entitlement (Location) and the Info.plist keys.
6. **Launches the built app once** for five seconds (with `--no-single-instance --no-history`, so it neither touches a running copy nor writes history), then quits it. This step needs a logged-in desktop session. To skip it, run `scripts/make-app.sh --no-launch` instead of `make app`.

`scripts/make-app.sh` also takes `--output <dir>` (where to put the app and its dSYMs; default `build`) and `--disable-sandbox` (for builds that already run in a sandbox, such as Homebrew).

To build only the command-line tool: `swift build -c release --product sightglass` (the result is `.build/release/sightglass`).

### Command Line Tools or Xcode

The app works the same either way. Two build steps depend on tools that only Xcode has:

| Step | With Xcode | With the Command Line Tools only |
|---|---|---|
| App icon | `actool` compiles `Packaging/AppIcon.icon` into `Assets.car` (the layered icon with light, dark and tinted appearances) and `AppIcon.icns` | `Packaging/flatten-icon.swift` draws a flat `AppIcon.icns` of the light appearance |
| String Catalog | `xcstringstool` compiles `Localizable.xcstrings` into `<lang>.lproj` folders in the bundle | Not compiled; the English text in the code is shown |

In 1.0.2 the String Catalog contains English only, so the text you see is the same in both cases.

## Updating

Sightglass never downloads or installs anything by itself.

**How you find out.** Once a day Sightglass asks `api.github.com` whether a newer release exists (the switch is **Check for updates once a day** in Settings › General, on by default; the same switch is **Check for updates** in Settings › Privacy). When one exists:

- the main window shows a banner at the top, "Sightglass *version* is available", with the start of its release notes and two buttons, **Later** and **Open Release Page**;
- Settings › General shows "*tag* is available" under the switch.

There is no notification. **Check Now** in Settings › General asks at once. A pre-release install (such as 0.1.0-beta.2) is offered pre-releases too, so it is offered 1.0.2; a stable install such as 1.0.0 is offered stable releases only. The check sends no identifier beyond the user agent `Sightglass`.

**To update a downloaded copy:** quit Sightglass (right-click its menu bar item › **Quit Sightglass**), download the new zip, replace `/Applications/Sightglass.app` with the new one, and approve the first open again as above (it is needed once per downloaded version).

**To update a copy built from source:**

```bash
cd sightglass
git pull
make app
cp -R build/Sightglass.app /Applications/   # after quitting the running copy
```

Your settings and recorded history are kept across updates, downgrades and reinstalls: they live outside the app bundle (see below), so replacing the app, moving it to the Bin and installing it again, or switching between the downloaded and the Homebrew copy (same bundle identifier) keeps them. Only deleting the files under [Uninstalling](#uninstalling) removes them.

From 1.0.4, a setting stored by another version is read field by field: a choice a newer version added falls back to its default alone, an option this version does not know is left out alone, and the stored value is kept aside under `<setting>.unreadable` in the defaults domain for a later version to read. Settings whose stored form changes are converted once, at launch, before anything reads them; an older copy opened afterwards does not undo that. An imported settings file or a synced folder written by an older version is converted the same way on the next launch.

## Uninstalling

1. **Before deleting the app**, undo what Sightglass set up outside its own files, if you turned any of it on:
   - **Optional helper**: if you installed it, open Settings › Privacy › Privileged helper and click **Remove…** (macOS asks for an administrator password). The remove script is inside the app bundle, so do this first. By hand: `sudo "/Applications/Sightglass.app/Contents/Resources/helper/remove-helper.sh"`. See [[Optional helper]].
   - **Start at login**: turn off **Open at Login** in the menu bar item's right-click menu (or **Open at login** in Settings › General).
   - **Claude Code live limits**: if you turned on **Live limits** for Claude Code (in the AI panel or Settings › Privacy › Coding tools), turn it off there. It added Sightglass as the `statusLine` in `~/.claude/settings.json`; turning the switch off removes only that entry.
2. **Quit** Sightglass: right-click its menu bar item › **Quit Sightglass**.
3. **Delete the app**: move `/Applications/Sightglass.app` to the Bin.
4. **Delete the files it keeps:**

   ```bash
   rm -rf ~/Library/Application\ Support/Sightglass
   defaults delete io.github.lvlohammadi.sightglass
   ```

   | What | Where |
   |---|---|
   | Recorded history (SQLite) | `~/Library/Application Support/Sightglass/history.sqlite`, with its `history.sqlite-wal` and `history.sqlite-shm`; a copy with another bundle identifier (a test or measurement copy) records to `history-<identifier>.sqlite` instead |
   | A damaged history file, if one was ever found and moved aside | `~/Library/Application Support/Sightglass/history.damaged.sqlite` (and its `-wal`, `-shm`) |
   | Single-instance lock | `~/Library/Application Support/Sightglass/instance.lock` (a copy with another bundle identifier uses `instance-<identifier>.lock`) |
   | Per-app and per-site network traffic totals (written while history recording is on) | `~/Library/Application Support/Sightglass/network-traffic.json` |
   | Claude Code limits relayed by the status line (only if Live limits was on) | `~/Library/Application Support/Sightglass/claude-rate-limits.json` |
   | The sample the app hands to `sightglass vitals` and `top` (written only when the command asks) | `~/Library/Application Support/Sightglass/live-snapshot-<bundle identifier>.json` |
   | Folder sizes saved by `sightglass deps`, `caches` and `toolchains` (unless `--cache-file` names another file) | `~/Library/Application Support/Sightglass/scan-cache.json` |
   | Every setting, window position, pinned panel, first-run flag and last update check | The defaults domain `io.github.lvlohammadi.sightglass` (`defaults delete` removes it) |

   Files you saved yourself (settings exports, shared PNG or JSON, Timeline exports) stay wherever you saved them. If you turned on settings sync, `Sightglass Settings.plist` stays in the folder you chose; delete it there ([[Settings sync]]).
5. **Homebrew**: `brew uninstall sightglass`, then remove the link in Applications if you made one (`rm /Applications/Sightglass.app`).

macOS keeps its own record of the permissions you gave (Location, Notifications); those are listed and changed in System Settings, not in Sightglass's files.
