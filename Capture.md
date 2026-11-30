# Capture

`sightglass capture <file.json>` records a fixture of this Mac's raw readings that the test suite can replay. It exists so that people with other Apple chips can contribute a fixture without sharing anything personal. Everything here is true of `main` at b109a19. The code is [`Sources/SightglassCLI/Capture.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassCLI/Capture.swift) and [`Sources/SightglassEngine/Fixtures/Fixture.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Fixtures/Fixture.swift).

## Running it

```sh
sightglass capture ~/m4-max.json
sightglass capture ~/m4-max.json --interval 5
```

| Option | Meaning |
|---|---|
| `<file.json>` | Required: where to write the fixture (one file) |
| `--interval <s>` | Seconds between the two reads (default 2). The code accepts 0.5 to 60. |

On success it prints the file (with `~`), the chip, the number of processes and the measured time between the reads, for example `Wrote ~/m4-max.json: Apple M4 Max, 640 processes (anonymized), 2.00 s between reads.` A missing file or a bad option is a usage error (exit 64); a failed read or write exits 1.

## What the file holds

A JSON file, pretty-printed with sorted keys so it diffs cleanly:

| Field | Content |
|---|---|
| `version` | Fixture format version (1 at b109a19) |
| `capturedAt` | When it was captured |
| `machine` | Model identifier and name, chip, macOS version, memory size, performance and efficiency core counts, boot time |
| `coreKinds` | Performance or efficiency, per core |
| `elapsedSeconds` | Monotonic seconds between the two reads |
| `reads` | Two reads, each with per-core CPU ticks, the load average, the memory counters, the counters of every network interface (name, display name, kind, bytes in and out) and the process sweep |
| `expected` | The engine's snapshot for exactly these two reads, computed when the file was written |

Each process in the sweep keeps its numbers: process id, parent and responsible process ids, user id, start time, CPU time, memory footprint, disk bytes, energy, wake-ups and thread count.

Not captured: GPU, power, battery, temperatures, fans, disk volumes, ports and the network flows. The fixture covers the CPU, memory, network and process sources only.

## How it is anonymised

Before the file is written:

- Every process name becomes a token such as `c12`.
- Every path (executable and working directory) is split into its folders, and each folder name becomes a token. The same name always gets the same token within one capture, so processes of one app stay one owner.
- These folder names are kept, because the owner classifier reads them: `Applications`, `Contents`, `MacOS`, `Frameworks`, `Resources`, `Versions`, `Helpers`, `XPCServices`, `PlugIns`, `Library`, `System`, `usr`, `bin`, `sbin`, `libexec`, `private`, `var`, `opt`, `homebrew`, `local`, `Users`, `Cellar`, `Current` and `A`.
- Bundle extensions are kept after the token (`.app`, `.appex`, `.framework`, `.xpc`, `.bundle`, `.plugin`, `.kext`, `.systemextension`, `.dylib`, `.xctoolchain`, `.platform`, `.docset`). Anything else after a dot is part of the name and is tokenised with it.
- Command-line arguments are dropped.

So `/Users/dev/Projects/shop/node_modules/.bin/vite` might become `/Users/c3/c4/c5/c6/c7/c8`, and `/Applications/Safari.app/Contents/MacOS/Safari` becomes `/Applications/c1.app/Contents/MacOS/c1`.

What stays readable: the machine details above, interface names and display names (for example `en0`, "Wi-Fi"), user ids, and the counters themselves. Check the file before you share it if any of those matter to you.

## Adding it to the tests

`FixtureReplayTests` replays every `.json` file in `Tests/SightglassEngineTests/Fixtures/replay/` through the sampler. For each fixture it checks that:

- the engine still computes the stored `expected` result (CPU, memory, network rates, owners, owner CPU and the remainder);
- owners plus the remainder add up to the busy cores (within 0.05 cores or 2%);
- every process name is a token and no arguments are present.

Replays read no file on the Mac that runs them, so the result is the same on CI and on any Mac. At b109a19 there is one fixture, `m3-pro.json`.

The command's help says to add the file "under Tests/SightglassEngineTests/Fixtures/"; the replay test reads only the `replay` folder inside it, so put the file in `Fixtures/replay/`.

See also [[Command-line tool]], [[Accuracy]], [[Building from source and contributing]].
