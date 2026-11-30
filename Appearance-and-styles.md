# Appearance and styles

How Sightglass looks is set in two places: Settings › **Appearance** (the look of the whole app) and Settings › **Menu bar** (how each menu bar item and cell is drawn). This page covers both, and how the app follows the accessibility settings in System Settings and right-to-left layouts.

<img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/styles.jpg" width="720" alt="The same panel in each style: glass and solid themes in dark and light">

## Settings › Appearance › Look

Five settings, each a segmented control. A change redraws open panels at once; the main window picks it up on its next update.

| Setting | Choices (default first) | Effect |
|---|---|---|
| Theme | **Glass**, Solid | Panels on the system glass, or on the opaque surface with the same 1 pt edge. Under Reduce Transparency the app always uses the surface, whatever this says. |
| Palette | **Spectrum**, Mono, Accent | The resource colours. Spectrum: one hue per resource. Mono: one blue; resources differ in lightness only. Accent: the same as Mono, from your system accent colour. The heat colour, amber and red never change: they mean temperature and attention in every palette. |
| Graphs | **Area**, Line, Bars, Step | Every live graph and sparkline, in panels, cards and the menu bar's Graph cells. Area is a line with a filled area under it; Step holds each sample flat until the next. A graph block in the combined panel can override this ([[Customising the panel]]). |
| Density | **Regular**, Compact | Compact uses less panel padding (10 pt instead of 14) and smaller section gaps (8 pt instead of 12), makes graphs 25% shorter, and shows four owner rows instead of five. Type sizes do not change. |
| Figures | **Standard**, Rounded, Mono | The design of the digits in values, in panels and the menu bar. Labels stay in the system font. All three keep fixed digit widths. |

### Resource colours

| Resource | Spectrum, dark | Spectrum, light |
|---|---|---|
| CPU | `#5AA9FF` | `#1B67D6` |
| GPU | `#B9A0FF` | `#6748D0` |
| Memory | `#4FD1C5` | `#0B837B` |
| Disk | `#F2C14E` | `#8F6400` |
| Network | `#7FD992` | `#197C36` |
| Power | `#FF9F5A` | `#B54F0C` |
| Heat | `#FF8076` | `#C23428` |

Every colour has a dark and a light value and follows the system appearance. The values are in [Look.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Styles/Look.swift) and [Tokens.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Design/Tokens.swift).

## Settings › Menu bar

### Items

The section opens with a live preview of every enabled item, drawn by the same renderer, at the same size and from the same figures as the menu bar. Then one row per item: **Combined**, CPU, Memory, Network, Disk, Power and heat, Developer and AI. Each row has a switch (show it in the menu bar), arrows to move it left or right, and a disclosure arrow that opens its style editor. By default only the combined item is on.

**Glyph only** makes the combined item show only the Sightglass glyph, for a crowded menu bar.

### Metrics and styles

Every item, and every cell of the combined item, draws one **metric** in one **style**.

| Metric (in the editor) | Label drawn | Styles offered (default first) |
|---|---|---|
| Overall | — | Level, Dot |
| CPU | CPU | Value, Graph, Bars, Ring, Level, Dot |
| GPU | GPU | Value, Graph, Ring, Level, Dot |
| Memory | MEM | Value, Graph, Bars, Ring, Segments, Level, Dot |
| Download, Upload | — | Value, Graph, Dot |
| Network | NET | Split, Graph, Dot |
| Free disk | SSD | Value, Bars, Ring, Dot |
| Temperature | TMP | Value, Graph, Dot |
| Power | PWR | Value, Graph, Dot |
| Battery | BAT | Value, Segments, Ring, Dot |
| Agents | AGT | Value |
| AI usage | AI | Value, Ring, Dot |

| Style | Drawing |
|---|---|
| Value | Label and number. |
| Graph | The last minute as a small graph in the app's graph style, with the number beside it. Network draws download above a centre line and upload below. |
| Bars | CPU: one bar per core, performance cores then efficiency cores. Memory and disk: one level bar. |
| Ring | A small ring filled to the value; the number is optional. |
| Split | Download over upload as two small lines of digits. |
| Segments | Memory: a five-part pill of its composition (app, wired, compressed, cached, free). Battery: a battery outline filled to its level, with a bolt while charging. |
| Level | The Sightglass glyph as a gauge: for Overall, the liquid follows overall pressure; for a module, its own figure. |
| Dot | One state mark that steps with the level and changes when something needs a look. |

Which metrics each separate item can show:

| Item | Metrics |
|---|---|
| Combined | all of the above |
| CPU | CPU, GPU |
| Memory | Memory |
| Network | Download, Network, Upload |
| Disk | Free disk |
| Power and heat | Temperature, Power, Battery |
| Developer | Agents |
| AI | AI usage |

A separate item's default style is Value.

### Cell options

Each cell's editor has **Shows** (the metric, when there is a choice), **Style**, and these options:

| Option | Default | Effect |
|---|---|---|
| Label | on | The short label ("CPU", "MEM"). Not offered for Overall. |
| Unit | on | The unit after the number. Not offered for Overall. |
| Number | on | For graphic styles, whether the number is drawn beside the graphic. Offered only where the number is optional (not for Value and Split). |
| Compact | off | A narrower cell. |
| Colour | Alerts | **Mono**: always a template image, tinted by macOS. **Tint**: the graphic in its resource colour, the text in the menu bar's label colour. **Alerts**: a template until something needs a look, then amber or red. |

The combined item has one to four cells, each with its own metric, style and options. **Add cell** adds one (up to four), and each cell has a remove button while there is more than one. The default cells are: the glyph as a Level gauge with no number; CPU as core bars; Memory as segments; Network as a graph without a number. All four are compact and have no label.

Rules that hold for every style: an unavailable reading is a dash, an empty track or a hollow dot, never a zero; an estimate keeps its ≈ and draws its graphic at 60% opacity.

### Layout

| Setting | Choices | Default | Effect |
|---|---|---|---|
| Group | on, off | on | On: every enabled module is a cell of one menu bar item, with Sightglass's own spacing; each cell still opens its own panel. Off: one item per module, with the wider gap macOS puts between items. |
| Gap | Tight (4 pt), Regular (8 pt), Wide (14 pt), or the slider from 0 to 20 pt | Tight | Space between cells. |
| Padding | 0 to 8 pt | 1 pt | Space on each side of a cell's content. |
| Width | Fit value, Widest value | Fit value | Fit value is the tightest; digits are tabular, so a one-digit change moves the cells to its right by at most one digit. Widest value never moves, and is wider most of the time. |
| Labels | Off, Short, Icon | Short | No labels, the short text label, or the metric's SF Symbol. |
| Refresh | 1 s, 2 s, 5 s | 2 s | How often the menu bar items redraw. In Efficient mode they redraw at most every 3 s whatever this says. Panels always update every second, and recording is not affected. See [[Performance modes and own cost]]. |

**Reset styles** puts the combined item's cells, every item's style and the layout back to their defaults.

The panel and module-panel settings in the same section are on [[Customising the panel]]. Every style setting is kept in the app's defaults and is carried by **Export…** in Settings › General ([[Settings reference]]).

## Accessibility settings

Sightglass reads the display settings in System Settings › Accessibility › Display:

| System setting | What Sightglass does |
|---|---|
| Reduce Transparency | No glass anywhere: panels use the opaque surface, as with the Solid theme. The Theme control's tooltip says so while it is on. |
| Increase Contrast | Translucent colours are drawn stronger: faint lines about twice as strong, secondary text close to full opacity. |
| Reduce Motion | The menu bar glyph's wave holds still (a gentle, fixed wave). Eased animations, symbol bounces and the hover lift are off. The disk panel's tank meniscus stands still, and the charging band on the battery ring does not move. |

Other accessibility work: VoiceOver labels and values on controls, rows and graphs; Move up and Move down actions in the panel layout editor. See [DESIGN.md §11](https://github.com/lvlohammadi/sightglass/blob/main/docs/DESIGN.md).

## Right-to-left

Every user-visible string goes through the String Catalog (`Localizable.xcstrings`), and the layouts are built to mirror for right-to-left languages. The app's `--render` gallery draws the combined, CPU, Memory, Network, Disk and Power and heat panels and every Settings section laid out right to left, so the mirrored layouts can be checked as images ([RightToLeftGallery.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Window/Settings/RightToLeftGallery.swift)). Two things stay left to right on purpose: a figure and its unit ("78%", "2.8 KB/s") read as one token, and the Rewind playback buttons keep their order, as media controls do. At b109a19 the one String Catalog also holds the engine's and modules' "unavailable" reasons (written with `String(localized:bundle: .sightglass)`), so a dash's reason can be translated too. It holds English only: there is no second language. Insights sentences, which are built from fragments, and the command-line tool's output are not localisable yet ([docs/localisation.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/localisation.md)).

## Where it lives

- The look: `Look` ([Styles/Look.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Styles/Look.swift)), read through `Tokens`, so no view picks a colour of its own.
- Menu bar styles: [Styles/MenuBarStyle.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Styles/MenuBarStyle.swift) and [Styles/MenuBarLayout.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Styles/MenuBarLayout.swift).
- Persistence: `StyleSettings` ([Styles/AppSettings+Appearance.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Styles/AppSettings%2BAppearance.swift)).
- Accessibility: [Window/Settings/Accessibility.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Window/Settings/Accessibility.swift).
- Design: [DESIGN.md §16](https://github.com/lvlohammadi/sightglass/blob/main/docs/DESIGN.md).
