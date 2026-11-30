# Release process

How a Sightglass release is prepared: the version and build number, what `scripts/release.sh` checks and produces, the commands it prints for a person to run, the Homebrew formula update, and the CHANGELOG convention. The script never tags, pushes or publishes anything itself.

## Version and build number

The version has one home: `SightglassVersion.current` in [Sources/SightglassEngine/Version.swift](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Version.swift) (`1.0.2` at fd226b7). The app and `sightglass --version` report it. `scripts/version.sh` reads it:

| Command | Prints | Used for |
|---|---|---|
| `scripts/version.sh` | the full version, for example `0.1.0-beta.2` | the app, `--version`, the release tag `v<version>` |
| `scripts/version.sh --short` | `MAJOR.MINOR.PATCH` only, for example `0.1.0` | `CFBundleShortVersionString` |
| `scripts/version.sh --build` | the build number | `CFBundleVersion` |
| `scripts/version.sh --commit` | the short commit, or `unknown` | `Info.plist` and bug reports |

The version must start with `MAJOR.MINOR.PATCH`, or the script fails.

**Build number.** The number of commits in the checkout's history (`git rev-list --count HEAD`), so it only grows along `main`. `SIGHTGLASS_BUILD_NUMBER` overrides it (the Homebrew formula sets the release's). Without the full history (a source archive or a shallow clone) it falls back to the short version. 0.1.0-beta.2 is build 217, commit 7bb6175; 1.0.1 is build 479, commit 832dd27; 1.0.2 is build 489, commit 47e21a5.

**Commit.** From git, or, in an archive made by `git archive` or GitHub's source download, from a line that `.gitattributes` asks git to fill in.

## Before a release

What the script's checks require, in order:

1. Set the release version in `Sources/SightglassEngine/Version.swift` (no `-dev`).
2. Move the `[Unreleased]` entries in `CHANGELOG.md` under a new `## [x.y.z] - date` heading.
3. Merge to `main` and check out a clean `main` that matches `origin/main`.
4. Run `make release-dry-run` (or `scripts/release.sh --dry-run`) to see every check and the result without stopping at the first failure.
5. Run `scripts/release.sh`.

## `scripts/release.sh`

```bash
scripts/release.sh --dry-run   # everything, with failed checks reported instead of fatal
scripts/release.sh             # the real thing: every check must pass
```

### Checks

| Check | Fails when |
|---|---|
| Clean checkout | `git status --porcelain` shows changes |
| On `main` | another branch is checked out |
| `HEAD` is `origin/main` | after `git fetch origin main --tags`, the two differ |
| Release version | the version contains `-dev` |
| Tag is free | `v<version>` exists locally or on `origin` |
| CHANGELOG section | `CHANGELOG.md` has no `## [<version>]` section (a dry run then takes the notes from `[Unreleased]`) |
| Tests | `./scripts/test.sh` fails |
| No build-machine paths | `scripts/check-paths.sh`, run on the built app, finds a `/Users/` path with `strings` other than the documented example paths (the `/Users/dev/…` sample data, the `/Users/demo/…` paths of the `--demo` data set, and the `/Users/…` placeholder) |

In a dry run each failure is printed with "(dry run: continuing)" and counted; at the end it says how many checks failed and that nothing was tagged, pushed or published. In a real run the first failure stops the script.

### What it produces

Everything goes to `build/release/`:

| File | What |
|---|---|
| `Sightglass.app`, `dSYMs/` | Built, signed and checked by `scripts/make-app.sh --output build/release`, including its 5-second launch check. The dSYMs stay local and are not published |
| `Sightglass-<version>.zip` | The app, zipped with `ditto` (keeps the signature and extended attributes). The script unzips it to a temporary folder and verifies the signature again |
| `SHA256SUMS.txt` | SHA-256 of the zip |
| `release-notes.md` | The CHANGELOG section for the version, then an Install section (how to open an ad-hoc signed app, the zip's checksum), a Build from source section, and the build number and commit |

### The commands it prints

After a real run it prints, and does not run:

```bash
git tag -a v<version> -m "Sightglass <version>"
git push origin v<version>
gh release create v<version> --prerelease --verify-tag --title "Sightglass <version>" \
    --notes-file build/release/release-notes.md \
    build/release/Sightglass-<version>.zip build/release/SHA256SUMS.txt
```

`--prerelease` is added only when the version has a suffix (such as `-beta.2`). It then reminds you to update the Homebrew formula with the tag's source archive and `BUILD_NUMBER`.

Each release has two files: `Sightglass-<version>.zip` and `SHA256SUMS.txt`. Releases no longer publish a `-dSYMs.zip`: the debug symbols carried the build machine's home path, so the zip was removed from both pre-releases. `scripts/make-app.sh` still writes the dSYMs to `build/dSYMs` (or `<output>/dSYMs`) for local use, and it builds with `-file-prefix-map` so that source paths inside the binaries read `Sources/…`, not the build machine's folders.

Releases are signed ad hoc and not notarised, because the project has no paid Apple Developer membership (notarisation and a Developer ID certificate need one). See [[Installation]] for what that means for people who download a release.

## Homebrew formula

[Packaging/sightglass.rb](https://github.com/lvlohammadi/sightglass/blob/main/Packaging/sightglass.rb) builds the app and the command-line tool from the release's source archive with `scripts/make-app.sh`, installs `Sightglass.app` in its keg and links `sightglass` into Homebrew's `bin`. It needs nothing beyond the source, since the package has no dependencies. The formula points at the `v1.0.2` source archive with `BUILD_NUMBER = "489"`; it sets `SIGHTGLASS_BUILD_NUMBER` from that value except for a `--HEAD` build.

It is published through the tap [lvlohammadi/homebrew-tap](https://github.com/lvlohammadi/homebrew-tap) as `Formula/sightglass.rb`; users run `brew install lvlohammadi/tap/sightglass`.

The formula has one source, `Packaging/sightglass.rb`. The tap's file is a copy of it:

```bash
scripts/update-tap.sh <version> <build>   # writes url, sha256 and BUILD_NUMBER into Packaging/sightglass.rb, then copies it unchanged to the tap's Formula/sightglass.rb
scripts/update-tap.sh --check             # reports any difference between the two
```

Commit the updated `Packaging/sightglass.rb` in the main repository too.

## CHANGELOG convention

[CHANGELOG.md](https://github.com/lvlohammadi/sightglass/blob/main/CHANGELOG.md) follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

- Every change a user would notice adds a line under `## [Unreleased]` in the same pull request.
- A release turns that into `## [x.y.z] - YYYY-MM-DD`. The pre-releases so far use subsections such as Added, Changed and Fixed, plus Measured, Off by default, Not checked by hand and Known gaps where they apply.
- `scripts/release.sh` copies the section from its `## [x.y.z]` heading to the next `## [` heading into the release notes, leaving out link-reference lines.
- Figures in a release section carry the commit they were measured at (for example own cost at 0b35681 and accuracy at 6ab6552 for 0.1.0-beta.2).

See also [[Changelog]], [[Building from source and contributing]].
