# Sightglass

Sightglass is a macOS menu bar monitor that answers one question: what is using this Mac,
and why. This wiki describes everything the app and its command-line tool do, setting by
setting and figure by figure, as of pre-release 0.1.0-beta.2 and the `main` branch after it.

Sightglass runs on Apple silicon Macs with macOS 27 or later. It is free and open source
(MIT), signed ad hoc rather than by Apple, and sends nothing anywhere unless you turn a
feature on ([[Privacy and permissions]]).

## Start here

| If you want to | Read |
|---|---|
| Install it, update it or remove it | [[Installation]] |
| Know what to do in the first five minutes | [[Quick start]] |
| Change what the menu bar shows | [[Menu bar]] |
| Look up one setting | [[Settings reference]] |
| Fix something | [[Troubleshooting and FAQ]] |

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

## The project

- [[Building from source and contributing]], [[Architecture overview]], [[Release process]].
- [[Changelog]], [[Licence]].

The source of these pages is kept outside the code, in this wiki only. The code, the
command-line tool's `--help` and the documents in
[`docs/`](https://github.com/lvlohammadi/sightglass/tree/main/docs) are the reference when
a page and the app disagree; please [open an issue](https://github.com/lvlohammadi/sightglass/issues) if you find one.
