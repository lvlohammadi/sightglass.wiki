# Changelog

Where to find what changed in each version of Sightglass. The full list of changes is kept in the repository, not on this wiki.

## Where it lives

- **[CHANGELOG.md](https://github.com/lvlohammadi/sightglass/blob/main/CHANGELOG.md)**: every change a user would notice, by version, in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Changes not yet released are under `[Unreleased]`.
- **[GitHub Releases](https://github.com/lvlohammadi/sightglass/releases)**: each release's notes (its CHANGELOG section plus install instructions), the app zip and `SHA256SUMS.txt`.

## Published releases

Both are pre-releases, signed ad hoc and not notarised (see [[Installation]]).

| Version | Published | Tag commit | Build | Notes |
|---|---|---|---|---|
| [0.1.0-beta.2](https://github.com/lvlohammadi/sightglass/releases/tag/v0.1.0-beta.2) | 2026-11-29 | 7bb6175 | 217 | History in every panel, per-process history, `history` and `receipt` commands, cluster frequency, developer actions, the optional privileged helper, panel layout, the Apple `container` adapter. Own cost and accuracy figures in the notes. |
| [0.1.0-beta.1](https://github.com/lvlohammadi/sightglass/releases/tag/v0.1.0-beta.1) | 2026-11-29 | ef22d83 | 183 | The first pre-release. |

Each release has two files: `Sightglass-<version>.zip` and `SHA256SUMS.txt`. Both pre-releases also had a `-dSYMs.zip` at first; it was removed because the debug symbols carried the build machine's home path (see [[Release process]]).

## Figures in the notes

Measured figures in a release section carry the commit they were taken at. For 0.1.0-beta.2: own cost at 0b35681 (menu bar only 0.21% of one core in Efficient; the CPU panel 3.45%, over its 2% budget at that run; later runs on a busy Mac ranged from 1.86% to 3.46%, so the budget question is open) and accuracy at 6ab6552 (240 of 243 verifier checks pass). See [[Performance modes and own cost]] and [[Accuracy]].

How a release is prepared, and how its notes are built from CHANGELOG.md: [[Release process]].
