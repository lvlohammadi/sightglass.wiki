# Sightglass

Sightglass is a macOS menu bar monitor that answers one question: what is using this Mac,
and why. This wiki describes everything the app and its command-line tool do, setting by
setting and figure by figure, as of release 1.0.5 and the `main` branch after it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/banner-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/banner-light.jpg" alt="Sightglass: what is using this Mac, and why">
</picture>

Sightglass runs on Apple silicon Macs with macOS 27 or later. It is free and open source
(MIT), signed ad hoc rather than by Apple, and sends nothing anywhere unless you turn a
feature on ([[Privacy and permissions]]).

## Status

This is version 1.0.2 (2026-11-30), a cost release after 1.0.0 and 1.0.1. The features described in this wiki are built and covered by tests, and the figures have been checked against the system's own tools (`top`, Activity Monitor, `vm_stat`, `ioreg` and others; see [[Accuracy]]): 270 of 273 verifier checks pass at 1.0.2. I use it every day on one M3 Pro; no other chip has been tried.

Its own CPU cost is over every budget and its memory within (measured at 1.0.2 on a Mac in use: menu bar only 0.56% of one core, the pinned CPU panel 3.03%, the main window 11.2%; see [[Performance modes and own cost]]). What is off by default, never tried by hand or not built: [[Known limitations in 1.0]].

## Start here

| If you want to | Read |
|---|---|
| Install it, update it or remove it | [[Installation]] |
| Know what to do in the first five minutes | [[Quick start]] |
| Change what the menu bar shows | [[Menu bar]] |
| Look up one setting | [[Settings reference]] |
| Fix something | [[Troubleshooting and FAQ]] |
| Know what 1.0 does not do | [[Known limitations in 1.0]] |

## Using Sightglass

- [[Menu bar]]: items, the combined item, grouping, spacing, labels.
- Panels, one per module: [CPU and GPU](Panel-CPU-and-GPU), [Memory](Panel-Memory),
  [Network](Panel-Network), [Disk](Panel-Disk), [Power and heat](Panel-Power-and-heat),
  [Developer](Panel-Developer), [AI](Panel-AI).
- [[Customising the panel]]: blocks, sections, pinning.
- [[Main window]]: Overview, Timeline, Apps, Insights, Alerts, Developer, Packages, AI, Network.
- [[History and Rewind]], [Receipts, Share and Export](Receipts-Share-and-Export),
  [[Insights and Why]], [[Alerts and notifications]].
- [[Developer tools]], [[AI]], [[Network]].
- [[Appearance and styles]], [[Keyboard shortcuts]], [[Command-line tool]].

## How far to trust it

- [[Accuracy]]: the three value states, the verifier, the known differences.
- [[Performance modes and own cost]]: what Sightglass itself costs, measured.
- [[Privacy and permissions]]: every connection and every permission, with its switch.
- [[Optional helper]]: what the privileged helper adds and how it is kept safe.
- [[Known limitations in 1.0]]: off by default, not tried by hand, not built, over budget.

## The project

- [[Building from source and contributing]], [[Architecture overview]], [[Release process]].
- [[Changelog]], [[Licence]].

The source of these pages is kept outside the code, in this wiki only. The code, the
command-line tool's `--help` and the documents in
[`docs/`](https://github.com/lvlohammadi/sightglass/tree/main/docs) are the reference when
a page and the app disagree; please [open an issue](https://github.com/lvlohammadi/sightglass/issues) if you find one.
