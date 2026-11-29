# Architecture overview

How Sightglass is put together: the Swift package's targets and what each owns, how data flows from macOS to the menu bar, the concurrency model, the sampling tiers, and where to start when adding a metric, an integration or a panel. The detailed reference is [docs/ARCHITECTURE.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/ARCHITECTURE.md); the step-by-step guide for changes is [AGENTS.md](https://github.com/lvlohammadi/sightglass/blob/main/AGENTS.md).

## Build model

One Swift package, [Package.swift](https://github.com/lvlohammadi/sightglass/blob/main/Package.swift), with no external dependencies and no Xcode project. `scripts/make-app.sh` wraps the built products into `build/Sightglass.app` (see [[Building from source and contributing]]). Every target uses the Swift 6 language mode with strict concurrency. A separate package in `Verification/` holds the accuracy verifier (see [[Accuracy]]).

## Targets

| Target | Kind | Owns | Depends on |
|---|---|---|---|
| `CSightglassPrivate` | C | Declarations for the few private system interfaces: the read-only SMC call, HID temperature services, IOReport, the responsible-process call | IOKit, CoreFoundation, IOReport |
| `SightglassEngine` | library | Samplers behind protocols, the `Sampler` actor, attribution (owners, worktrees, remainder), formatting rules, figure definitions, the performance policy. No UI imports | `CSightglassPrivate`, `SightglassHelperKit` |
| `SightglassHistory` | library | The SQLite history store: durable history of vitals and per-owner use, in tiers | `SightglassEngine` |
| `SightglassDeveloper` | library | Git worktrees, coding-agent sessions, container runtimes | `SightglassEngine` |
| `SightglassNetwork` | library | Per-flow traffic by app and site, quality probes, speed test, link, tunnel (VPN), public address | `SightglassEngine` |
| `SightglassPackages` | library | Package managers, shared caches, dependency folders, runtime versions | `SightglassEngine` |
| `SightglassAI` | library | Local model servers, coding-tool usage and limits, provider status | `SightglassEngine`, `SightglassDeveloper` |
| `SightglassInsights` | library | Findings, alert rules, "why" cause chains, baseline marks and battery impact, as deterministic rules over recorded history | `SightglassEngine`, `SightglassHistory` |
| `SightglassHelperKit` | library | The privileged helper's protocol, socket and caller checks, shared by the engine and the helper | Security |
| `sightglass-helper` | executable | The optional root daemon ([[Optional helper]]) | `SightglassHelperKit` |
| `SightglassCLI` | library | Argument parsing and text and JSON output for the `sightglass` tool | the engine and every module library |
| `sightglass` | executable | The command-line tool's entry point | `SightglassCLI` |
| `SightglassUI` | library | Status items, panels, the main window, settings, view models, design tokens (`Design/Tokens.swift`). A library so it can be tested without launching the app | the engine, every module library, AppKit, SwiftUI |
| `SightglassApp` | executable | The menu bar app's entry point only | `SightglassUI` |
| `sightglass-history-bench` | executable | A benchmark of the history store | `SightglassHistory` |

Each test target pairs with one module (`SightglassEngineTests`, `SightglassUITests`, `SightglassModelsTests`, `SightglassHistoryTests`, `SightglassNetworkTests` and so on).

## Data flow

```
system interfaces ──► sources (one per subsystem: a protocol and a System… implementation)
                          │ raw cumulative counters, never rates
                          ▼
                   Sampler (actor, off the main thread)
                          │ calculators turn two readings into rates over measured time
                          │ attribution turns two process sweeps into owners + remainder
                          ▼
                   Snapshot (value type, one per tick) ──► AsyncStream (newest only)
                          │                                     │
                          ▼                                     ▼
                   history ring buffers              AppModel (@MainActor, @Observable)
                   (1 h at 1 s, in memory)                    │
                                                ┌──────────────┼──────────────┐
                                                ▼              ▼              ▼
                                         status items       panels       main window
```

- **Sources** read the system and return cumulative counters (`CoreTicks`, `MemoryCounters`, `InterfaceCounters`, per-disk `DiskIOSnapshot`, `ProcessSweep`). Each has a protocol, so tests replace it.
- **Calculators** (`CPUCalculator`, `MemoryCalculator`, `NetworkCalculator`, `DiskIOCalculator`) turn two readings and the measured elapsed time into `Reading` values. A first sample, a counter that went backwards or a zero interval gives "unavailable", never 0.
- **Attribution.** `OwnerClassifier` gives every readable process exactly one owner (container runtime, then model server, then agent session, then the app macOS holds responsible). `OwnerAggregator` turns two sweeps into per-owner rates. `Remainder` is the machine's total minus the rows. `WorktreeResolver` slices the same processes by git worktree. When the optional helper is installed, `HelperProcessSource` adds the processes of root and other accounts to each sweep.
- **The app** keeps little of its own: the latest snapshot, owner lists ordered by `BandedRanking`, and a copy of the history while a panel or window is open. Longer history comes from `SightglassHistory` through a protocol.
- **The menu bar item** is rasterised once per change into a template image and redrawn only when what it shows changes, at most once per refresh interval (see [[Performance modes and own cost]]).

## Concurrency

- `Sampler` is an actor. One task at utility priority sleeps until the next feed is due, reads the due feeds, publishes one snapshot and repeats. The snapshot stream keeps only the newest value.
- Rates use `CLOCK_UPTIME_RAW` (monotonic; stops during sleep, as the counters do).
- System sources are `Sendable`. The few that hold handles or caches keep them behind a `Mutex`; IOKit handles are wrapped and released on deinit.
- `AppModel` and everything in `SightglassUI` run on the main actor. Views read the model through Observation.
- Snapshots are value types: nothing is shared mutably across the actor boundary.

## Sampling tiers

What is read, and how often, is decided in one pure function, `PerformancePolicy.plan(mode:power:demand:)`. It returns a `SamplingPlan` with an interval per feed; a feed with no interval is not read. `PerformanceController` (in `SightglassUI/Models`) gathers the mode, the power state and what is on screen, and applies per-module minimums from Settings (`UpdateRates`).

| Feed | Efficient | Balanced | Detailed | While a view shows it |
|---|---|---|---|---|
| CPU, memory, network | menu bar refresh if shown there, else 10 s | 2 s | 1 s | 1 s |
| GPU, disk activity | 10 s | 2 s | 1 s | 1 s |
| Sensors, battery and system power | 30 s | 10 s | 5 s | 5 s |
| Process sweep and attribution | 30 s | 10 s | 5 s | 2 s |
| Disk space | 120 s | 60 s | 30 s | 30 s |

On battery, in Low Power Mode or under serious thermal pressure, the mode in effect steps once toward Efficient. Details: [[Performance modes and own cost]].

## How to add things

A summary of AGENTS.md, "How to add things"; read the full text before starting.

**A metric source**

1. Add the raw counter type and a protocol in `Samplers/Sources.swift`; the source returns cumulative counters, never rates.
2. Implement `System…Source` in `Samplers/System/`; anything that fails returns `.unavailable` with a reason a person can read.
3. Add a pure calculator from two readings and the elapsed time to `Reading`s, tested with edge cases (first sample, reset, zero interval).
4. Wire it into `EngineSources` and the right tier in `Sampler`; add its figure to `FigureDefinition.all` and `docs/ARCHITECTURE.md`.
5. Add a row to `docs/capabilities.md` with what was measured on which Mac.

**An integration adapter** (container runtime, package manager, model server, coding tool)

1. Define a protocol; the real adapter reads local files or sockets, read-only.
2. Add a fixture double that replays captured output; tests never touch the real home folder.
3. An integration that is not installed costs nothing: detect it once, then stop.

**A panel**

1. Follow `docs/DESIGN.md` section 7.1 (header, hero, graph, breakdown, facts, owners, footer) and section 12 (at most one sentence of prose: the finding).
2. Build it on `PanelFrame`, with every colour, radius and type size from `Tokens`.
3. Draw graphs as shapes (`Sparkline`, `SeriesLine`), never a SwiftUI `Canvas` and never a looping animation.
4. Put formatting in a tested view-model function, not in the view body.
5. Render it with `--render`, look at it in light and dark, and go through the checklist in `docs/DESIGN.md` section 14.

See also [[Building from source and contributing]], [[Accuracy]].
