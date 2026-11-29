# Licence

Sightglass is free and open-source software under the MIT licence. This page gives the copyright line, what the licence allows, and what third-party code the project includes.

## MIT licence

The full text is in [LICENSE](https://github.com/lvlohammadi/sightglass/blob/main/LICENSE). Its copyright line reads:

```
Copyright (c) 2026 Ramin Mohammadi
```

In short, the licence lets anyone use, copy, modify, merge, publish, distribute, sublicense and sell copies of the software, on the condition that the copyright notice and the permission notice are included in all copies or substantial portions of it. The software is provided "as is", without warranty of any kind. The LICENSE file is the authoritative text; this summary is not.

`scripts/make-app.sh` copies `LICENSE` into every app bundle (`Sightglass.app/Contents/Resources/LICENSE`), and the bundle's `Info.plist` states "Copyright © 2026 Ramin Mohammadi. MIT licence."

## Third-party code

Sightglass includes no third-party code. [Package.swift](https://github.com/lvlohammadi/sightglass/blob/main/Package.swift) declares no package dependencies: every target depends only on other targets in the same package and on Apple's system frameworks and libraries (Foundation, AppKit, SwiftUI, IOKit, SystemConfiguration, CoreWLAN, CoreServices, Security, IOReport, `sqlite3`), which are part of macOS.

The separate verifier package in `Verification/` depends only on the main package, by path.

Tools that the build and the tests use but that are not shipped (the Swift toolchain, Xcode's `actool` and `xcstringstool`) come with Apple's developer tools. The CI workflow uses GitHub's `actions/checkout`, `actions/cache` and `actions/upload-artifact`, pinned to commits; they run on GitHub and are not part of Sightglass.

See also [[Building from source and contributing]].
