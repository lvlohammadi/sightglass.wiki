# Shortcuts and Spotlight

Sightglass offers five actions to the Shortcuts app, Spotlight and Siri, through Apple's App Intents. They are defined in [`Sources/SightglassApp/Intents.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassApp/Intents.swift). This page is true of `main` at b109a19.

**Not seen in the Shortcuts app yet.** The actions have not been tried in the Shortcuts app, in Spotlight or with Siri. That needs the built app registered with macOS (run from Applications), which has not been done. What is checked: the packaged app's App Intents metadata lists the five actions.

## The actions

Each action runs inside the app and answers from the figures the running app already holds, through [`IntentBridge`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Shell/Intents/IntentBridge.swift). A Shortcut never measures anything of its own.

| Action | Parameter | Returns or does |
|---|---|---|
| **Get Mac Vitals** | none | Text: CPU, memory used of total with the memory pressure, GPU and network down and up rates, for example "CPU 32%, memory 12.5 GB of 18 GB (normal pressure), GPU 22%, network ↓ 307 KB/s ↑ 51 KB/s". A figure Sightglass cannot read is left out, never given as zero. With none readable it says "No figure could be read." |
| **Who Is Using the Mac** | **Number of apps**, 1 to 20, default 5 | A list of the apps using the most CPU now, one line each with CPU and memory, for example "Xcode 83% CPU, 2.1 GB". CPU is a share of one core, as in Activity Monitor. |
| **Open Sightglass Panel** | **Panel**, default **This Mac** | Opens that panel under its menu bar item. The choices are This Mac, CPU and GPU, Memory, Network, Disk, Power and heat, Developer and AI. |
| **Rewind the Mac** | **Minutes ago**, 0 to 60, default 10 | Opens the main window's Timeline with Rewind moved to that moment of the last hour, without playing. See [[History and Rewind]]. |
| **Show App Updates** | none | Opens the Packages area of the main window, whose Updates section lists newer versions. See [[Updates]]. |

When the app has no sample yet, the two reading actions wait up to 5 seconds for the first one. After that they fail with "Sightglass has not measured anything yet. Try again in a few seconds." If the app is not running they fail with "Sightglass is not running."

## Spotlight and Siri phrases

Each phrase names the app, as App Intents requires. `Sightglass` stands for the app's name.

| Action | Short title | Phrases |
|---|---|---|
| Get Mac Vitals | Vitals | "Get vitals from Sightglass", "How is my Mac in Sightglass" |
| Who Is Using the Mac | Who Is Using the Mac | "Who is using my Mac in Sightglass" |
| Open Sightglass Panel | Open Panel | "Open a Sightglass panel", "Open *panel* in Sightglass" |
| Rewind the Mac | Rewind | "Rewind my Mac in Sightglass" |
| Show App Updates | App Updates | "Show app updates in Sightglass" |

## Packaging

Shortcuts and Spotlight find the actions through `Contents/Resources/Metadata.appintents` in the app bundle. Xcode writes that folder with its `appintentsmetadataprocessor` tool. Sightglass builds with SwiftPM, so `scripts/make-app.sh` runs the same tool on SwiftPM's build output and copies the folder into the bundle. It prints the action names it found. Without Xcode's tool the step is skipped with a message, and the app has no actions in Shortcuts. No entitlement is needed. See [[Building from source and contributing]].

## Related

[[Keyboard shortcuts]] (the app's own global shortcuts, a different thing) · [[Main window]] · [[Customising the panel]]
