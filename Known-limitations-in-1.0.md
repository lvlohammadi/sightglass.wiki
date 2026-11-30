# Known limitations in 1.0

What Sightglass 1.0.1 does not do, has not been tried on, or does over budget. The same list is in the [README](https://github.com/lvlohammadi/sightglass#known-limitations-in-10) and the [1.0.1 release notes](https://github.com/lvlohammadi/sightglass/releases/tag/v1.0.1).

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
- **Own cost is over budget.** Measured at 1.0.1: menu bar only 0.59% of one core and 117 MB
  (budget 0.5%, 80 MB); CPU panel pinned 3.12% and 138 MB (budget 2%, 120 MB); main window on
  Overview 11.6% and 158 MB (budget 5%, 200 MB). The figures published with 1.0.0 were
  measured while another copy shared the history file and are replaced by these. The pinned panel's cost is SwiftUI's rendering
  of its per-second sections, which has no cheap fix; the window's is the Overview's live
  sections. The cost with background network recording on is not measured
  ([docs/overhead.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/overhead.md)).
- **Accuracy**: 271 of 272 verifier checks pass at 1.0.1. Failing: per-process CPU at idle,
  179 of 204 process rounds within 2 points of `ps`
  ([docs/accuracy-audit.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/accuracy-audit.md)).

See also [[Performance modes and own cost]], [[Accuracy]], [[Privacy and permissions]].
