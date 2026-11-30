# Settings sync

Settings › General › **Sync** keeps your Sightglass settings in a folder you choose, so that two Macs can share them. Use a folder that a sync service already copies between your Macs. Sightglass itself sends nothing: there is no iCloud entitlement and no server. It is off by default. This page is true of `main` at b109a19.

**Not tried between two Macs.** Sync was tested between two separate settings domains through a temporary folder on one Mac. It has not been tried between two real Macs through a sync service.

Source: [`Window/Settings/SettingsSync.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Window/Settings/SettingsSync.swift).

## Turning it on

1. Open Settings › General and turn on **Sync settings through a folder**.
2. Choose a folder ("Choose a folder your Macs share, for example one a sync service keeps up to date.") and click **Sync Here**.

If the folder already holds settings from another Mac, they are applied and Settings offers **Restart**. Otherwise this Mac's settings are written there.

While sync is on, the group shows the **Folder** (with **Change…**) and a status line:

| Status | Meaning |
|---|---|
| Waiting for the first change | On, nothing written yet in this run |
| Written *time ago* | This Mac wrote the file |
| Settings from another Mac were applied. Restart to use them. | With a **Restart** button |
| *an error* | Writing or reading failed, for example "The folder cannot be read" |

Turning the switch off stops watching the folder and forgets it. The file stays in the folder.

## The file

The file is `Sightglass Settings.plist` in the chosen folder, in the same format as Settings › General › **Export…**, plus two fields: an identifier for the Mac that wrote it and when it was written.

What only means something on one Mac stays out, as in Export: window frames and other window state, pinned panels and their positions, permission answers, the first-run flag, the last update check, and the sync settings themselves. See [[Settings reference]] for the keys.

## How it works

- **Writing.** After a change of settings, the file is written two seconds later, so dragging a slider writes once. It is written only when the settings differ from what was last written.
- **Reading.** Sightglass watches the folder, since sync services replace the file. When the file changes and was written by another Mac with different values, those values are applied.
- **A Mac never applies its own file.** Each Mac has a random identifier, kept under `sync.machine`, and skips a file it wrote.
- **The last writer wins.** There is no merging. A key that another Mac reset to its default is not removed here.
- **Restart.** The app reads most settings at launch, so settings from another Mac take effect after a restart, which Settings offers.
- At launch, if sync was on, the folder is read first and then watched.

The chosen folder is kept under `sync.folder` in this Mac's defaults. Sync does not run in the demo mode or while rendering screenshots.

## Related

[[Settings reference]] · [[Privacy and permissions]] · [[Installation]] (files Sightglass keeps)
