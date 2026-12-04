# Changelog

Where to find what changed in each version of Sightglass. The full list of changes is kept in the repository, not on this wiki.

## Where it lives

- **[CHANGELOG.md](https://github.com/lvlohammadi/sightglass/blob/main/CHANGELOG.md)**: every change a user would notice, by version, in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Changes not yet released are under `[Unreleased]`.
- **[GitHub Releases](https://github.com/lvlohammadi/sightglass/releases)**: each release's notes (its CHANGELOG section plus install instructions), the app zip and `SHA256SUMS.txt`.

## Published releases

All are signed ad hoc and not notarised (see [[Installation]]). 1.0.0 is the first stable release, 1.0.1 a fix release, 1.0.2 a cost release, 1.0.3 a Developer release, 1.0.4 a settings release and 1.0.5 a verification release after it; the two before them are pre-releases.

| Version | Published | Tag commit | Build | Notes |
|---|---|---|---|---|
| [1.0.5](https://github.com/lvlohammadi/sightglass/releases/tag/v1.0.5) | 2026-12-04 | faf89be | 715 | A verification release: the efficiency-cluster frequency check keeps the cluster busy (10 of 10 under load), history checks without a recorder are skipped, test runs no longer pile up preferences. |
| [1.0.4](https://github.com/lvlohammadi/sightglass/releases/tag/v1.0.4) | 2026-12-04 | 4c3d376 | 711 | A settings release: every choice kept across updates, downgrades and reinstalls (read field by field over its default, unreadable values kept aside), one-time migrations at launch; the verifier's load lasts as long as its rounds. |
| [1.0.3](https://github.com/lvlohammadi/sightglass/releases/tag/v1.0.3) | 2026-12-04 | 0cd79d8 | 704 | A Developer release: remove a worktree (with its branch by git's safe delete), Settings › Developer, richer worktree, build and agent rows, three-state fixes across panels and commands. Accuracy in the notes; own cost not re-measured. |
| [1.0.2](https://github.com/lvlohammadi/sightglass/releases/tag/v1.0.2) | 2026-11-30 | 47e21a5 | 489 | A cost release: the Overview's owner table redraws only what changed and keeps one process classifier, per-site network history loads on first use, cheaper history upkeep, the verifier's per-process reference. Own cost and accuracy in the notes. |
| [1.0.1](https://github.com/lvlohammadi/sightglass/releases/tag/v1.0.1) | 2026-11-30 | 832dd27 | 479 | A fix release: history protections when two copies of the app record one file, short-lived processes keep their CPU time, a history file per copy, lower idle cost. Corrects the own-cost figures published with 1.0.0. |
| [1.0.0](https://github.com/lvlohammadi/sightglass/releases/tag/v1.0.0) | 2026-11-30 | 6d9d7da | 469 | The first release: Shortcuts and Spotlight actions, device batteries, drive health, settings sync through a folder, App updates, continuous internet quality and network recording (both off by default in the background), findings worded by a local model (off by default). Own cost (over budget) and accuracy in the notes; limits in [[Known limitations in 1.0]]. |
| [0.1.0-beta.2](https://github.com/lvlohammadi/sightglass/releases/tag/v0.1.0-beta.2) | 2026-11-29 | 7bb6175 | 217 | History in every panel, per-process history, `history` and `receipt` commands, cluster frequency, developer actions, the optional privileged helper, panel layout, the Apple `container` adapter. Own cost and accuracy figures in the notes. |
| [0.1.0-beta.1](https://github.com/lvlohammadi/sightglass/releases/tag/v0.1.0-beta.1) | 2026-11-29 | ef22d83 | 183 | The first pre-release. |

Each release has two files: `Sightglass-<version>.zip` and `SHA256SUMS.txt`. The two pre-releases also had a `-dSYMs.zip` at first; it was removed because the debug symbols carried the build machine's home path (see [[Release process]]).

## Figures in the notes

Measured figures in a release section carry the commit they were taken at. For 1.0.3, on a Mac in use: accuracy 270 of 273; own cost not re-measured (the 1.0.2 figures stand). For 1.0.2, on a Mac in use: own cost menu bar only 0.56% of one core and 23–38 MB, the pinned CPU panel 3.03% and 45 MB, the main window 11.2% and 122 MB (8.2% on a quiet Mac), CPU over every budget and memory within; accuracy 270 of 273. For 1.0.1, both at 7ce595d: own cost menu bar only 0.59% of one core and 117 MB, the pinned CPU panel 3.12% and 138 MB, the main window 11.6% and 158 MB, all over their CPU budgets; accuracy 271 of 272 verifier checks. The own-cost figures published with 1.0.0 (at 94248b5) were measured while a second copy of the app shared the history file and are replaced by the 1.0.1 figures; accuracy at 1.0.0 was 271 of 272. For 0.1.0-beta.2: own cost at 0b35681 (menu bar only 0.21% of one core in Efficient; the CPU panel 3.45%, over its 2% budget at that run; later runs on a busy Mac ranged from 1.86% to 3.46%, so the budget question is open) and accuracy at 6ab6552 (240 of 243 verifier checks pass). See [[Performance modes and own cost]] and [[Accuracy]].

How a release is prepared, and how its notes are built from CHANGELOG.md: [[Release process]].
