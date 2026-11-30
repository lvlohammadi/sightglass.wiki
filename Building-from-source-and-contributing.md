# Building from source and contributing

How to build Sightglass and its app bundle, run the tests, render screenshots, keep the String Catalog current, what CI checks, and the rules a contribution keeps. The full rules for people and coding agents are in [AGENTS.md](https://github.com/lvlohammadi/sightglass/blob/main/AGENTS.md) and [CONTRIBUTING.md](https://github.com/lvlohammadi/sightglass/blob/main/CONTRIBUTING.md).

## Requirements

| Need | Notes |
|---|---|
| Apple silicon Mac | The app is built for `arm64` only |
| macOS 27 or later | `Package.swift` sets `platforms: [.macOS(.v27)]` |
| Swift 6.4 toolchain | The Command Line Tools are enough. Xcode (27.2 is what the project is developed with) adds the layered app icon and compiles the String Catalog |

There is no Xcode project: `Package.swift` is the one build description, and `swift build` and `swift test` are the source of truth. The package has no external dependencies.

What the Command Line Tools alone cannot do: compile the layered icon (`Packaging/flatten-icon.swift` draws a flat icon instead), compile the String Catalog (the app then shows English only), and run `scripts/update-strings.sh`.

## Build

```bash
git clone https://github.com/lvlohammadi/sightglass.git
cd sightglass
swift build                                   # debug build of everything; must finish with zero warnings
swift build -c release --product sightglass   # the command-line tool, .build/release/sightglass
make app                                      # build/Sightglass.app, ad-hoc signed, checked and launched once
```

Products in `Package.swift`: `SightglassEngine` (library), `sightglass` (command-line tool), `sightglass-helper` ([[Optional helper]]) and `SightglassApp` (the menu bar app; named apart from the tool because "Sightglass" and "sightglass" are the same path on a case-insensitive disk). There is also a `sightglass-history-bench` executable target for the history store.

## `scripts/make-app.sh`

Builds `build/Sightglass.app` from the checkout:

1. release builds (`-c release --arch arm64`) of `SightglassApp`, `sightglass` and `sightglass-helper`;
2. the bundle: the app as `Contents/MacOS/Sightglass`, the tool and the helper in `Contents/Helpers`, the helper's install and remove scripts in `Contents/Resources/helper`, `LICENSE`;
3. dSYMs beside the bundle (`build/dSYMs`), for reading crash reports of your own build, then symbols stripped from the binaries; source paths are mapped to `Sources/…` with `-file-prefix-map`, so the binaries do not carry the checkout's location;
4. `Info.plist` from `Packaging/Info.plist`, with the version, build number and commit from `scripts/version.sh`;
5. the app icon: compiled with `actool` when Xcode is present, otherwise drawn flat;
6. the String Catalog compiled with `xcstringstool` when Xcode is present;
7. an ad-hoc signature with the hardened runtime (inner code first, then the bundle, with the one Location entitlement);
8. checks: the signature verifies, its flags are ad hoc plus runtime, exactly one entitlement, the key `Info.plist` values, the architecture, and `--version` of the tool and the helper;
9. unless `--no-launch`, a launch check: the app is started directly (with `--no-single-instance --no-history`), must stay up for 5 s, and is then asked to quit.

| Option | Effect |
|---|---|
| `--no-launch` | Skip the launch check (for builds without a logged-in desktop session) |
| `--output <dir>` | Where to put `Sightglass.app` and its dSYMs (default `build`). The dSYMs are for local use; releases do not publish them |
| `--disable-sandbox` | Passed to `swift build`, for builds that already run in a sandbox (Homebrew) |

## Tests

```bash
./scripts/test.sh                        # all tests
./scripts/test.sh --filter Attribution   # one suite (any swift test option passes through)
./scripts/test.sh --tsan                 # under Thread Sanitizer
```

- Tests use Swift Testing (`import Testing`), one test target per module.
- `scripts/test.sh` wraps `swift test`. With the Command Line Tools alone, the build sometimes fails to find the Swift Testing macro plugin ("plugin for module 'TestingMacros' not found") and passes when repeated; the wrapper retries only on that error, up to six attempts, and passes every other result through.
- `--tsan` adds `--sanitize=thread --scratch-path .build/tsan` (a separate build folder; about three times slower).
- **`SIGHTGLASS_LIVE=1`** turns on the tests that read this Mac's real files or processes. Without it they are skipped, and tests never touch your home folder.
- `SIGHTGLASS_WRITE_DEFINITIONS=1 swift test --filter DefinitionsTests` rewrites the definitions table in `docs/ARCHITECTURE.md` from `FigureDefinition.all`.

## Make targets

From the [Makefile](https://github.com/lvlohammadi/sightglass/blob/main/Makefile):

| Target | Runs |
|---|---|
| `make build` | `swift build -c release` |
| `make test` | `./scripts/test.sh` |
| `make app` | `./scripts/make-app.sh` |
| `make run` | `make app`, then `open build/Sightglass.app` |
| `make render` | builds `SightglassApp` (debug) and runs it with `--render $(SCREENSHOTS)`; `SCREENSHOTS` defaults to `build/screenshots` |
| `make icon` | `./scripts/render-icon.sh build/icon`: every appearance and size of the icon |
| `make release-dry-run` | `./scripts/release.sh --dry-run` (see [[Release process]]) |
| `make clean` | removes `.build` and `build` |

## Rendering screens

```bash
make render
# or
swift build --product SightglassApp && .build/debug/SightglassApp --render <folder>
```

`--render <folder>` starts the engine with live data, draws every panel offscreen in dark and light, plus the menu bar items and the views other files register for the gallery, writes them as PNGs, and exits. It uses its own defaults suite (`sightglass.render`) and draws the default styles, not the styles chosen on that Mac. It waits about 14 s for two process sweeps and some history before drawing.

Adding `--gallery` waits about a minute (so the menu bar graphs and owner trends are full) and also writes the menu bar style gallery, the panel gallery and the views marked gallery-only.

## Strings

Every user-visible string is localised through the String Catalog, `Sources/SightglassUI/Resources/Localizable.xcstrings`, whose keys are the English text.

```bash
scripts/update-strings.sh          # add new strings, mark unused ones stale, keep translations
scripts/update-strings.sh --check  # fail if the catalog is out of date (CI)
```

Both need Xcode (`xcstringstool`). The catalog is excluded from the Swift package build; `scripts/make-app.sh` compiles it into the app bundle.

## Continuous integration

[.github/workflows/ci.yml](https://github.com/lvlohammadi/sightglass/blob/main/.github/workflows/ci.yml) runs on pull requests to `main`, on pushes to `main` and by hand, skipping changes that touch only Markdown, `docs/`, `LICENSE` or the issue templates. The runner image is `xcode-27` (macOS 27 on Apple silicon) with Xcode 27.2 selected.

| Job | Steps |
|---|---|
| **Build and test** | `swift build --build-tests`, failing if the log has any warning; `scripts/update-strings.sh --check` (a warning, not a failure); `swift test` |
| **Thread Sanitizer** (after the first job) | `swift test --sanitize=thread --scratch-path .build/tsan` |
| **App bundle** (after the first job) | `scripts/make-app.sh` with the launch check, a check that the layered icon (`Assets.car`) was built, then the app (`Sightglass-<version>-<build>.zip`) and its dSYMs (`…-dSYMs.zip`) zipped and uploaded as one workflow artifact kept 14 days. This is a CI artifact for checking a build, not a release file |

**Tests skipped on the hosted runner:** `SightglassNetworkTests.LiveFlowSourceTests`. Both tests move real bytes over loopback TCP, reading on a task that blocks in `accept`/`recv` on the cooperative thread pool; on a 3-core runner the pool has no thread free for the reader, so one test overflows its listen backlog and the process dies of `SIGPIPE`, and the other blocks forever. They still run with `./scripts/test.sh` on a developer's Mac.

## Contribution rules

From CONTRIBUTING.md and AGENTS.md:

- **Never show a number you cannot stand behind.** A source that fails returns `.unavailable(reason)`: never zero, never a guess. Every figure is measured, estimated (≈) or unavailable.
- **One owner per process**; rows plus the remainder add up to the measured total.
- **Rates use measured elapsed time** from a monotonic clock; round only at display, half up; never sum rounded values.
- **Units:** memory binary, disk space decimal, rates decimal. Every figure is defined once in `FigureDefinition.all` and listed in `docs/ARCHITECTURE.md`.
- **The engine has no UI imports.** `SightglassEngine` builds without AppKit or SwiftUI; views never call system interfaces directly.
- **No new outbound network call** without a switch in Settings that is off by default and a line in the privacy section of the README.
- **Nothing writes to hardware**, and nothing is deleted or stopped without the user confirming a command they can read first. Clean-up runs only through each tool's own commands.
- **Menu bar first:** every module is usable from its own status item and panel; the main window is never required.
- **The budget wins:** see [[Performance modes and own cost]].
- Swift 6 language mode with strict concurrency; no `@unchecked Sendable` without a comment that says why it is safe.

Before opening a pull request:

- One topic per pull request, small commits whose messages say why.
- `swift build` with no warnings and `./scripts/test.sh` passing.
- Changing a screen: `make render`, look at it in light and dark, go through the checklist in `docs/DESIGN.md` section 14. Change the design document first when the design changes.
- Changing a figure: update `FigureDefinition.all` and `docs/ARCHITECTURE.md`, and add a row to `docs/capabilities.md` saying what was measured on which Mac.
- Add a line under `[Unreleased]` in `CHANGELOG.md` for anything a user would notice.
- Do not commit build output (`.build/`, `build/`), screenshots the README does not use, scratch files, working notes or plans, or anything generated by a tool.

How to add a metric source, an integration adapter or a panel is described step by step in AGENTS.md ("How to add things"); a summary is in [[Architecture overview]].

## Issue and pull request templates

| Template | Asks for |
|---|---|
| **Bug report** (label `bug`) | What happened (for a wrong figure, what it was compared with), how to reproduce with real output, the output of `sightglass --version` and how it was installed, Mac and macOS, and a crash report or log if any |
| **Feature request** (label `enhancement`) | The question you want answered, what you have in mind (where it would appear, where the data could come from), what you use today |
| Security problem | Not a public issue: report it privately through GitHub's security advisories, as `SECURITY.md` describes |
| **Pull request** | What and why; how it was checked, with real command output; a checklist: zero warnings and tests passing, no unavailable reading shown or summed as zero, no new network call (or off by default and listed), figures defined and screens checked, a CHANGELOG line |

Blank issues are turned off.

See also [[Installation]], [[Architecture overview]], [[Release process]].
