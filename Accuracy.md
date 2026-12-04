# Accuracy

How Sightglass decides what a number means, how it marks a number it cannot fully stand behind, and how its figures are checked against macOS's own tools. The last sections give the results of the independent verifier for 1.0.3, 1.0.2, 1.0.1, 1.0.0 and 0.1.0-beta.2, including the checks that fail.

## Three value states

Every figure is a `Reading` ([Sources/SightglassEngine/Core/Reading.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Core/Reading.swift)) in one of three states:

| State | Shown as | Meaning |
|---|---|---|
| Measured | the value | Read directly from the system over a known window. |
| Estimated | the value with a leading **≈** | Derived or best-effort. |
| Unavailable | a dash (**—**) | No trustworthy value. The reason is shown on hover and read by VoiceOver. |

An unavailable reading is never shown, encoded or summed as zero. A first sample of a rate, a counter that went backwards, or a zero interval gives "unavailable", not 0. A sum with a missing or estimated part is itself an estimate. The command-line tool follows the same rules; its help ends with "A dash (—) means the reading is unavailable; it is never shown as zero. A leading ≈ marks an estimate."

Examples of estimates: the remainder row, the VPN state, battery health when System Settings' figure cannot be read, the "other" part of memory, and system power when the SMC fails and the battery gauge's 60-second average is used instead.

## Rates over measured time

A rate (CPU, network, disk, per-process CPU and energy) is a counter's change divided by the **measured** elapsed time between two reads of `CLOCK_UPTIME_RAW`, never by the nominal interval. That clock is monotonic and stops while the Mac sleeps, as the counters do. Sources return cumulative counters only; separate calculators turn two readings into a rate.

Which window a figure covers depends on what is on screen and on the performance mode (1 s while a panel shows it; otherwise as [[Performance modes and own cost]] describes). GPU use is the exception: the driver's figure covers the time since the counter was last read by any process, so another monitor reading it shortens Sightglass's window.

## Rounding

- Values are rounded half up, at display only. Nothing is summed from rounded values.
- A measured value above zero never prints as zero: below the last digit shown it reads "<1", "<0.1" or "<1 mW".
- Per-owner CPU has one decimal below 100% and is whole from 100%.

## Units

| Kind | Unit | Matches |
|---|---|---|
| Memory | binary (1 GB = 2³⁰ bytes) | Activity Monitor |
| Disk space | decimal (1 GB = 10⁹ bytes) | Finder |
| Rates (network, disk) | decimal bytes per second | network tools |
| CPU total | % of all cores (100% = every core busy) | |
| CPU per owner or process | % of one core (100% = one core busy), or % of all cores by setting | Activity Monitor |

One formatter per kind (`Format.bytes`, `Format.diskBytes`, `Format.rate`) serves the text output, the panels and the menu bar. JSON carries raw bytes, shares as fractions (1.0 = 100%), and dates in ISO 8601, UTC, with microseconds.

Every figure is defined once in code, `FigureDefinition.all` in [Sources/SightglassEngine/Core/Definitions.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Core/Definitions.swift): unit and base, window, clock, rounding and source. The table in [docs/ARCHITECTURE.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/ARCHITECTURE.md) ("Definitions of every number") is generated from it, and a test fails if the two differ.

## One owner per process, and the remainder

Every readable process has exactly one owner: a container runtime, then a model server, then a coding-agent session, then the app macOS holds responsible for it (helpers are folded into their app while it runs). The **remainder** row is the machine's measured total minus the sum of the rows, so rows plus remainder add up to the total. It covers processes of other accounts and of macOS that this user cannot read, and processes that ended during the window. The remainder is always an estimate, and it is unavailable when the rows add up to more than the total.

In `sightglass top --json`, owners and the remainder are a share of one core, and the output states the convention (`cpuConvention`, `busyCores`, `coreCount`), so rows plus remainder add up to `busyCores`. The optional privileged helper, when installed, measures root's and other accounts' processes instead of leaving them in the remainder; see [[Optional helper]].

## The verifier: `sightglass-verify`

[`Verification/`](https://github.com/lvlohammadi/sightglass/tree/main/Verification) is a separate Swift package (it depends on the main package by path, so the product's `Package.swift` is untouched). Its tool runs the release `sightglass` binary with `--json` and, in the same seconds, reads macOS's own tools, then prints for every number the Sightglass value, the reference, the difference, the tolerance and whether it passes.

### What it compares

| Area | Reference |
|---|---|
| CPU (total, user, system, idle, each core, clusters) | `host_processor_info` read every 10 ms in the verifier and interpolated to Sightglass's window; `top -l 2` (for context only) |
| Load average | `sysctl vm.loadavg` before and after |
| Memory (used, app, wired, compressed, cached, free, pressure, swap, paging) | `vm_stat` and `sysctl` before and after, with Activity Monitor's definitions |
| Per process (CPU, footprint) | `ps` CPU time, `footprint -p`, `vmmap --summary`, `proc_pid_rusage` of the verifier's own load processes |
| Per owner (CPU sum, coverage, energy) | host busy cores over the same window, `top -stats power` |
| Disk (total, free, purgeable, read and write rates) | `df -k`, Foundation volume keys, `IOBlockStorageDriver` every 10 ms; `iostat` and `ioreg` for context |
| Network (per-interface totals and rates, route, DNS, VPN) | interface counters every 10 ms; `netstat -ib`; `route -n get default`, `scutil --dns`, `scutil --nwi`, `netstat -rn` |
| GPU (utilisation, memory) | `IOAccelerator PerformanceStatistics` read around the sample, and through `ioreg` |
| Battery | `pmset -g batt`, `pmset -g ac`, `ioreg AppleSmartBattery`, `system_profiler SPPowerDataType` |
| Temperatures, fans | no unprivileged reference exists: internal consistency, plausible range, stability and a rise under load only |
| Listening ports | `lsof -nP -iTCP -sTCP:LISTEN` |
| Machine | `sysctl`, `sw_vers` |
| Text output | the JSON from a run in the same window |

Each check runs over rounds with the Mac as it is ("idle") and rounds under load that the verifier makes itself: busy child processes, memory held resident, uncached writes to a temporary folder, and a loopback TCP transfer. A check **passes** when at least 90% of its rounds (27 of 30) are inside the tolerance and the median difference is too. Rows whose reference covers a different window (`top`'s own samples, `iostat`, before-and-after deltas, the battery gauge's average) are marked **info** and never decide pass or fail. The tolerances and the reasons for each are in [docs/accuracy-audit.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/accuracy-audit.md); for example ±2 points for CPU against interpolated ticks, ±max(2%, 200 B/s) for network rates against the same counters, and ±5% for per-process footprint.

### How to run it

```bash
swift build -c release --product sightglass        # in the repository root
cd Verification
swift build -c release
.build/release/sightglass-verify --markdown results.md --evidence evidence.txt
```

| Option | Default | Effect |
|---|---|---|
| `--sightglass <path>` | `../.build/release/sightglass` | The binary checked |
| `--idle <n>` | 30 | Rounds with the Mac as it is |
| `--load <n>` | 30 | Rounds under load (0 skips load) |
| `--cpu-workers <n>` | 4 | Busy child processes during load |
| `--memory <MiB>` | 1024 | Memory held during load |
| `--disk <MiB/s>` | 40 | Writes to a temporary folder during load |
| `--loopback <MiB/s>` | 50 | Loopback transfer during load |
| `--markdown <file>`, `--evidence <file>` | none | Also write the results table and the evidence notes |

A full run took about 75 minutes on a busy M3 Pro (each round waits for the command and the reference readings); `--idle 3 --load 3` is a quick look. The exit status is 0 when every check passes, 1 when any fails, 64 on a usage error. It needs no `sudo`, installs nothing, and writes only inside a temporary folder that it deletes at the end. Each load process exits when the verifier goes away, and after 30 minutes or 4 minutes per load round plus 10, whichever is longer; before this, 30 load rounds on a busy Mac outlived the 30-minute limit and the last rounds were measured without their load (the missing-value failures at 1.0.3). If a load process stops early, the load phase ends there with a note.

`sightglass-verify measure --pid <pid> [--seconds 300]` measures a running process's CPU time, energy, wakeups and footprint every 10 s: the own-cost check described in [[Performance modes and own cost]].

## After 1.0.4: efficiency-cluster frequency

The `cpu.efficiencyFrequencyHz` failure at 1.0.3 (17 of 23 rounds) was the reference, not the reading. The reference was one background-priority child's cycles, which equal the cluster's frequency only while that child keeps the cluster busy; on a busy Mac the cluster also ran other work, at other frequencies, while the child waited, and Sightglass's cluster average read 1–5% under it. The verifier now runs one background child per efficiency core: 10 of 10 rounds inside ±5% at load 11 (worst +2.7%). History checks with nothing recorded in the span are skipped with a note instead of failing.

## Results at 1.0.3

One full run with default rounds of the 1.0.3 build, 2026-12-04, on a Mac in use (load 6.6 at the start, 2.4 at the end), the measured copy recording its own history file: **270 of 273 checks pass.**

| Check | What happened |
|---|---|
| `cpu.efficiencyFrequencyHz` (load) | 17 of 23 rounds inside ±5%. |
| `process footprintBytes (memory child)` (load) | 23 of 30. Every compared round is inside tolerance (worst +0.1 MiB); the other rounds lack one value. |
| `net apps: loopback receive rate of the app holding the load child` (load) | 21 of 30, as above (worst +27 KB/s). |

The two checks that failed at 1.0.2 (GPU utilisation over its window, recorded core-seconds) pass. The verifier now waits 45 s before reading a history span, counts the memory child once per round, and notes a round's missing value.

## Results at 1.0.2

One full run with default rounds of the 1.0.2 build, 2026-11-30, on a Mac in use (load 3.9 at the start, 7.4 at the end), the measured copy recording its own history file as the only recorder: **270 of 273 checks pass.**

| Check | What happened |
|---|---|
| `gpu.utilization (over the stated window)`, idle | 26 of 30 rounds inside ±5 points; 27 are needed. |
| `gpu.utilization (over the stated window)`, load | As above, 26 of 30. |
| `history: load child core-seconds` (load) | 34.4 s recorded against 39.4 s, 4 of 8 rounds inside ±10%. |

The per-process CPU check that failed at 1.0.1 now compares over Sightglass's own window (processes read every 10 ms) instead of `ps` over the whole command, and passes. The Disk line's purgeable figure is read with its unit.

## Results at 1.0.1

One full run with default rounds at commit **7ce595d**, 2026-11-30, with an installed 1.0.0 copy as the only recorder: **271 of 272 checks pass.** The history check that failed at 1.0.0 (`history: load child core-seconds`, the recorded CPU time of short-lived child processes) now passes.

| Check | What happened |
|---|---|
| `process cpu (each process ≥ 1%)` (idle) | 179 of 204 process rounds within ±2 points of `ps` over a longer window; the rule needs 90%. Median difference +0.30 points, worst −7.6 points. |

## Results at 1.0.0

One full run with default rounds (30 idle, 30 load) of the release `sightglass` at commit **94248b5**, 2026-11-30, starting at a load average of 3.0: **271 of 272 checks pass.** There was one run only, so whether the failure reproduces is not known.

| Check | What happened |
|---|---|
| `history: load child core-seconds` (load) | The recorded history held **0.0 s** of a short-lived busy child process's CPU time against 40.0 s from `proc_pid_rusage`; 0 of 8 rounds inside ±10%. In two runs at 461aede it held 33.6 s (4 of 8). The history's handling of process instances changed in 1.0.0 (looked up on demand, pruned with their data), which is the first place to look. The cause was two copies of the app recording one file (see [[History and Rewind]], "Two copies of the app"); fixed in 1.0.1. |

The cluster frequency and swap growth checks, which failed at 461aede, pass after their fixes. Every check is listed in [docs/accuracy-audit.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/accuracy-audit.md).

## Results at 0.1.0-beta.2

A full run with default rounds (30 idle, 30 load) at commit **6ab6552**, 2026-11-29, on an M3 Pro with other apps running: **240 of 243 checks pass.** The commits after 6ab6552 in the release change how coding-tool usage is read and the Insights model, not the engine or the verifier.

The three failures are all in the load phase, each with 25 of 30 rounds inside tolerance (27 are needed):

| Check | What happened |
|---|---|
| `network.interfaces[lo0].downBytesPerSecond` | Loopback at about 48 MB/s from the load generator. Median difference from the 10 ms reads 0.2 KB/s, worst round 1.9 MB/s. |
| `network.interfaces[lo0].upBytesPerSecond` | As above. |
| `gpu.utilization` | Under the check that reads the driver counter alone in windows just before and after Sightglass's window (the driver's figure covers the time since any process last read it). Median difference 3 points, worst 25 points, against a tolerance of ±15 points outside the range. |

Earlier full runs: 242 of 243 at 163c69e (the one failure was `gpu.utilization`, 26 of 30 rounds). The original audit, its 14 defects (D1 to D14) and how each was fixed are in [docs/accuracy-audit.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/accuracy-audit.md).

### What cannot be checked independently

- **Temperatures, fans and system power:** the only reference (`powermetrics`) needs `sudo`. The verifier checks consistency, range, stability and a rise under load, which is not an independent check.
- **GPU utilisation:** the only unprivileged source is the same driver counter Sightglass reads, so the comparison is a consistency check.
- **Per-process energy** as an absolute number: no unprivileged tool reports per-process watts.
- **Sleep and wake, battery discharge, critical memory pressure:** not exercised during the audit.
- **Chips other than M3 Pro:** not available.

## Quick check: `scripts/accuracy-check.sh`

A shorter comparison of per-process CPU and memory with `top(1)`:

```bash
scripts/accuracy-check.sh [seconds]     # default 5
```

It builds the release `sightglass`, runs `top -l 3` over the window, and runs `sightglass top --processes --json` over a window that starts at `top`'s second sample and has the same length (`top`'s second sample under-reports busy processes, so its third is used). It prints up to 15 processes with both figures and the differences, then the mean and largest difference, against the PRD's target of 2 percentage points of CPU and 5% of memory. It needs Python 3.

See also [[Command-line tool]], [[Troubleshooting and FAQ]].
