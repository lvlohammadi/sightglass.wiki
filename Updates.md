# Updates

Two different things are called updates in Sightglass: the check for a newer **Sightglass** (on by default, see [[Privacy and permissions]]), and **app updates**: the Packages area telling you when an installed app or package has a newer version. This page is about app updates.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-packages-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-packages-light.jpg" width="720" alt="The Packages area in the main window">
</picture>

## Sources

App updates are off until you turn on a source, in Settings › Privacy › Connections or on the card in the Packages area's Updates section. Each source has its own switch:

| Source | What Sightglass runs or asks | What leaves the Mac | Defaults key |
|---|---|---|---|
| **Homebrew** | `brew outdated` | Homebrew itself may refresh its index from formulae.brew.sh; nothing about your installed packages is sent | `outbound.appUpdatesHomebrew` |
| **App Store** | asks itunes.apple.com about each App Store app | each app's bundle identifier and your region only | `outbound.appUpdatesAppStore` |
| **Apps' own feeds** | fetches the update feed each app names in its Info.plist (Sparkle) | one request per app, to that app's feed host | `outbound.appUpdatesFeeds` |
| **macOS** | `softwareupdate --list` | a request to Apple's software update servers | `outbound.appUpdatesMacOS` |

## What a row shows

The installed and the available version, the source, the download size when the source gives one, and when it was checked. A dash means the version could not be read, with the reason on hover. A version that is the same or older is never shown as an update.

## Updating

Nothing is downloaded or installed without your click. **Update…** first shows exactly what will happen:

- Homebrew: the `brew upgrade` command, with its output shown below as it runs;
- App Store: the app's App Store page, or `mas upgrade` if you have mas installed;
- apps with their own updater: the app itself is opened;
- macOS: Software Update in System Settings.

Apps that are running are pointed out before anything happens.

## When it checks

With at least one source on, Sightglass checks at most every six hours and whenever you press **Check now**, at background priority. On battery in Efficient mode it does not check by itself; **Check now** still works. Turn on **Notify me when updates are found** (defaults key `updates.notify`) for a notification when an automatic check finds something new.

## Command line

`sightglass updates` lists the same updates with the command or page for each. It checks Homebrew only unless you add `--online`, and it never runs an update. See [[Command-line tool]].
