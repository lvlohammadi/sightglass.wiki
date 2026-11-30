# Known limitations in 1.0

What Sightglass 1.0.2 does not do, has not been tried on, or does over budget. The same list is in the [README](https://github.com/lvlohammadi/sightglass#known-limitations-in-10) and the [1.0.2 release notes](https://github.com/lvlohammadi/sightglass/releases/tag/v1.0.2).

- **Not signed by Apple.** There is no Developer ID (no paid Apple Developer membership), so
  the app is signed ad hoc and the first open needs one approval in System Settings, as
  described under Install ([[Installation]]).
- **Verified on one chip.** Every figure was checked against macOS's own tools on an M3 Pro.
  On other chips, figures from private sources (cluster frequency, GPU power, temperatures)
  are marked as estimates (≈) until they are verified there.
- **Background recording is off by default.** Per-app network usage and internet quality are
  recorded only while a Network panel or window is open, unless you turn on "Record network
  usage in the background" or "Record internet quality in the background" (Settings ›
  History). With them off, the Network traffic alert rule, Transferred in receipts and quality
  drops on the Timeline cover only those minutes.
- **On-device phrasing is off by default**: finding text is written by fixed rules unless you
  turn on the on-device model.
- **Never tried by hand**: the optional privileged helper (protocol 3; never installed, its
  protocol and checks have unit tests); the adapter for Apple's `container` runtime (recorded
  command output only); llama.cpp, vLLM and Ollama figures (fixtures and mock servers only);
  the Shortcuts actions seen in the Shortcuts app; device battery levels with a real Bluetooth
  device; drive health on an external drive; settings sync between two Macs; Claude Code's
  live limits through its status-line path; trackpad pan and pinch on graphs; Lens and alert
  notifications arriving on screen. Kubernetes and App Store updates were verified live;
  settings sync, the Shortcuts actions, Open at Login and the update check were verified as
  far as one Mac allows.
- **Not built**: desktop widgets and Control Center controls (they need an App Group, which
  needs a Team ID from a paid Apple Developer membership,
  [docs/capabilities.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/capabilities.md)); per-process network for other accounts in
  the helper (it needs the network statistics source to run as root); Cursor's exact plan
  limits (Cursor writes none locally).
- **Own CPU cost is over budget; memory is within.** Measured at 1.0.2 on a Mac in use (load
  3.3–4.1): menu bar only 0.56% of one core and 23–38 MB (budget 0.5%, 80 MB); CPU panel pinned
  3.03% and 45 MB (budget 2%, 120 MB); main window on Overview 11.2% and 122 MB (budget 5%,
  200 MB; 8.2% on a quiet Mac before the release). The pinned panel's cost is SwiftUI's
  rendering of its per-second sections; the window's is the Overview's per-second update and
  a floor of about 4.3% that remains with its content hidden and is not yet broken down. The cost with background network recording on is not measured
  ([docs/overhead.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/overhead.md)).
- **Accuracy**: 270 of 273 verifier checks pass at 1.0.2, on a Mac in use. Failing: GPU
  utilisation over its stated window (idle and load, 26 of 30 rounds each) and the recorded
  core-seconds of a busy short-lived process (34.4 s against 39.4 s, 4 of 8 rounds)
  ([docs/accuracy-audit.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/accuracy-audit.md)).

See also [[Performance modes and own cost]], [[Accuracy]], [[Privacy and permissions]].
