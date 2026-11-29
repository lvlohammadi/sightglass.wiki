# Keyboard shortcuts

Every keyboard shortcut Sightglass defines, found by searching the code at 629f15d for `keyboardShortcut`, `onKeyPress`, `keyEquivalent`, `cancelOperation` and the global hot-key registration. Only two are global (they work whichever app is in front); every other one works only in the Sightglass window, panel or menu that has focus.

## Global

Registered at launch in [`AppDelegate.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/AppDelegate.swift) through Carbon's hot-key API ([`Shell/HotKeys/GlobalShortcut.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Shell/HotKeys/GlobalShortcut.swift)). They need no Accessibility or Input Monitoring permission, and the app is woken only when one is pressed.

| Shortcut | Action |
|---|---|
| **⌃⌥⌘K** | Opens or closes **Search**. |
| **⌃⌥⌘L** | Opens or closes **Lens** for the app in front. |

If another app already holds the same combination, macOS refuses the registration and the shortcut does nothing; Sightglass shows no message. The combinations are stored under the defaults keys `shortcut.search` and `shortcut.lens`, but at 629f15d the Settings window has no control to change them.

## Search

| Key | Action |
|---|---|
| ↑ / ↓ | Choose a result |
| Return | Run the selected result's first action |
| ⌘Return | Run its second action |
| Esc | Close Search (it also closes when it loses focus) |

## Lens

| Key | Action |
|---|---|
| Esc | Close the card (a click elsewhere, or ⌃⌥⌘L again, also closes it) |

## Main window

| Shortcut | Action |
|---|---|
| ⌘1 | Overview |
| ⌘2 | Timeline |
| ⌘3 | Apps |
| ⌘4 | Insights |
| ⌘5 | Developer |
| ⌘6 | Packages |
| ⌘7 | AI |
| ⌘8 | Network |
| ⌘9 | Alerts |
| ⌘K | Search |
| ⌘, | Settings |

### Timeline area

When the Timeline graph has focus:

| Key | Action |
|---|---|
| ← / → | Step the playhead back or forward |
| Esc | Release the playhead and clear the selection |

### Alerts area

| Key | Action |
|---|---|
| Return | **Save and replay** in the rule editor |

## Panels

| Key | Where | Action |
|---|---|---|
| Esc | Any panel | Close the panel (a pinned panel too; closing it unpins it) |
| Esc | A graph with the playhead at a past moment | **Now**: back to live |
| Esc | A graph with a stretch selected | Clear the selection |
| Return | **This Mac** panel while editing its layout | **Done** (save the layout) |
| Esc | **This Mac** panel while editing its layout | **Cancel** |
| Esc | A confirmation card (Developer actions) | **Cancel** |

## The menu bar item's menu

These key equivalents are shown beside the items of the right-click menu and work while that menu is open:

| Key | Menu item |
|---|---|
| ⌘K | **Search…** |
| ⌘, | **Settings…** |
| ⌘Q | **Quit Sightglass** |

## Settings window

| Key | Action |
|---|---|
| ↑ / ↓ | Move between sections once the sidebar has focus |

## Dialogs and prompts

Return presses the default button in:

| Where | Default button |
|---|---|
| First-run screen | **Start** |
| A permission prompt beside a feature | **Allow** |
| The update banner in the main window | **Open Release Page** |

## Not built

`docs/DESIGN.md` section 15.2 describes Space to play and pause Rewind; there is no such key handler in the code at 629f15d.

## Related

[[Quick start]] · [[Main window]] · [[Menu bar]] · [[History and Rewind]]
