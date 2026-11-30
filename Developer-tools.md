# Developer tools

What Sightglass shows about development work on the Mac: git worktrees, coding-agent sessions, containers, listening ports, units of work (builds, tests, installs), and package managers, caches and toolchains with their clean-up. Everything here is read-only except the few actions listed under each section, and every action that changes something is shown in full and needs a confirmation first.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-developer-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-developer-light.jpg" width="720" alt="The Developer area">
</picture>

In the app these live in the main window's **Work** group: **Developer** (⌘5) and **Packages** (⌘6), and in the [Developer panel](Panel-Developer). On the command line they are `sightglass worktrees`, `agents`, `containers`, `units`, `ports`, `deps`, `caches` and `toolchains` (see [[Command-line tool]]). The code is in [`Sources/SightglassDeveloper`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassDeveloper) and [`Sources/SightglassPackages`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassPackages).

## When it reads

The developer module reads only while a view that shows it is open (or a command runs). While watched, it polls on these intervals ([`DeveloperMonitor.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassDeveloper/Monitor/DeveloperMonitor.swift)):

| Part | Interval |
|---|---|
| Agent sessions, container statistics, what runs in each worktree | 2 s |
| Worktree git state (`git status`, branches, merge check) | 15 s |
| Looking for a container runtime socket while none is found | 10 s |
| Rescanning the scanned folders for new repositories | 60 s |
| Worktree sizes | measured lazily at low priority, then cached |

The package scan (Packages area) runs when the area opens and when you press **Refresh**; it is not on a timer in that area.

## Worktrees

### Where Sightglass looks

Repositories are found two ways:

1. **Scanned folders.** The app scans the folders listed in Settings › General › **Scan folders** (`~/Developer` by default), up to three levels down. Hidden folders and folders named `node_modules`, `Library`, `Pods`, `DerivedData`, `vendor`, `target`, `build` and `dist` are not entered, and the walk stops after 20,000 folders. **Add…** adds folders, the minus button removes one, and **Default** goes back to `~/Developer` alone. The list is read before every scan, so a change applies without a restart. With no folders, worktrees are found only from running processes and dependency folders are not searched. The same list is where the Packages area looks for dependency folders. Key: `developer.scanFolders` (the home folder stored as `~`, so an exported list works on another Mac).
2. **Running processes.** The working directory of every readable process is checked; if it is inside a git worktree, that repository is added. A repository whose top folder is your home folder (a dot-files repository) is skipped, and so are Homebrew and MacPorts checkouts (`/opt/homebrew`, `/usr/local/Homebrew`, `/opt/local`).

For each repository found, every worktree listed by `git worktree list` is shown, main worktree first. The command line adds `--folder <path>` (repeatable, three levels down), the current directory, and `--exclude <path>` (never read repositories or worktrees inside that folder).

### What is shown

| Column or field | Meaning |
|---|---|
| Worktree | Repository name and branch ("project / feat/x"), or the short commit when detached |
| Changed | Entries `git status` lists: staged, unstaged, untracked and conflicted (ignored files excluded) |
| ↑ ↓ (Ahead / behind) | Commits the upstream does not have, and upstream commits this branch does not have. **As of the last fetch: Sightglass never fetches.** |
| Last commit | Committer time of HEAD |
| Merged | Whether the branch tip is reachable from the default branch (what `git branch --merged` reports); "default branch" for the default branch itself |
| Size | Allocated size of the worktree folder on disk, hard links counted once; marked ≈ once stale |
| Derived | Xcode DerivedData folders whose workspace is in this worktree, kept apart from Size |
| Procs | Processes whose working directory is inside the worktree |

The detail view adds the processes, drawn as a tree with each child under its parent, the ports they listen on, and containers tied to the worktree. It also measures, when it opens, where the worktree's space goes: **Git data** (or "Kept in the main worktree" for a linked worktree), each dependency folder inside it, and **Everything else** (an estimate). DerivedData stays listed separately, since it lives outside the worktree. A container is tied either by its Compose working directory (measured) or because it bind-mounts a folder from the worktree (shown as "≈ mounts a folder", an estimate).

### Actions

| Action | What it does | Confirmation |
|---|---|---|
| **Editor** / **Open in Editor** | Opens the folder in the first installed of Cursor, VS Code, Zed, Sublime Text 4, Xcode (else the default app) | None (changes nothing) |
| **Terminal** / **Open in Terminal** | Opens the folder in the first installed of Ghostty, Warp, iTerm2, Terminal | None |
| **Finder** / **Reveal in Finder** | Reveals the folder | None |
| **Remove worktree…** | Runs `git worktree remove <path>` | Yes; marked **Cannot be undone** |

**Remove worktree…** is disabled, with the reason shown, when the worktree is the main worktree ("The main worktree holds the repository"), when its changes have not been read yet, when it has uncommitted changes, when something (a process or an agent session) is running in it, or when it is locked. The confirmation lists `git worktree remove <path>` and "Branch <name> is kept". This command is not forced: if git refuses, its message is shown.

**Removing a worktree with uncommitted changes.** When uncommitted changes are the only thing blocking removal (not the main worktree, not locked, the change count read and above zero, nothing running in it), the detail also offers **Remove with uncommitted changes…**. It asks twice. The first card lists `git worktree remove --force <path>`, "Its uncommitted changes are deleted with it" and "Branch <name> is kept", with **Continue…**. A second, separate card follows: "Delete 3 changed files for good?", saying they cannot be recovered, with **Delete 3 changed files and remove**.

## Coding-agent sessions

A session is a running coding agent and every process it started. Which processes are agents comes from the same owner table the rest of the app uses ([`OwnerClassifier.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Attribution/OwnerClassifier.swift)), so the developer view and the CPU attribution never disagree.

| Agent | Recognised by |
|---|---|
| Claude Code | the `claude` binary or the `@anthropic-ai/claude-code` script |
| Codex | the `codex` binary (or `codex-*`) or the `@openai/codex` script |
| Gemini CLI | the `@google/gemini-cli` script or a script named `gemini` |
| Cursor Agent | `cursor-agent` |
| Aider | `aider` |
| opencode | `opencode` |

For each session Sightglass shows the process count, CPU (share of one core), memory (physical footprint), energy (watts, from per-process energy counters), uptime, CPU time and the worktree it runs in.

**Working or waiting** is always inferred. The state chip reads "working" or "waiting" without ≈, because it is a status, not a figure; its tooltip says it is inferred:

- For Claude Code, Sightglass reads the status Claude Code writes to `~/.claude/sessions/<pid>.json` ("busy", "waiting" or "idle"). Only `pid`, `procStart`, `status` and the update time are read, and the file is used only if its recorded start time matches the process (so a reused pid is not mistaken).
- Otherwise, a session whose processes used 5% of one core or more over the sampling window counts as working; below that, waiting.

## Containers and runtimes

### Runtimes found

Sightglass looks for a Docker-compatible API socket at these paths (a `stat` per path, so with no runtime installed it opens nothing):

| Runtime | Socket checked |
|---|---|
| (whatever `DOCKER_HOST` names, when it is a `unix://` socket) | that path |
| Docker Desktop | `~/.docker/run/docker.sock` |
| OrbStack | `~/.orbstack/run/docker.sock` |
| Colima | `~/.colima/default/docker.sock`, `~/.config/colima/default/docker.sock` |
| Rancher Desktop | `~/.rd/docker.sock` |
| Podman | `~/.local/share/containers/podman/machine/podman.sock`, `…/podman-machine-default/podman.sock`, `$TMPDIR/podman/podman-machine-default-api.sock` |
| Other ("Docker-compatible runtime") | `/var/run/docker.sock` |

A link to a socket already found (such as `/var/run/docker.sock`) counts once, under the product it points to.

**Apple `container`** has no socket. When `/usr/local/bin/container` exists, Sightglass reads it through its command line: `container system status --format json`, `container ls --all --format json` and `container stats --no-stream --format json` (statistics are re-read at most every 5 seconds, because the tool itself takes two seconds to sample). It never starts the service. **This adapter is tested against recorded output only**; it has not been exercised against a live installation by the project. Apple `container` does not report disk use, so it has no **Runtime disk** row.

### What is shown

For each runtime: its version and virtual machine size, and its own cost on the Mac (CPU, memory, energy and process count of the runtime's processes). For each container: state, CPU %, memory usage and limit, network and block I/O, process count, restarts, health, ports and Compose project. Statistics are computed the way `docker stats` computes them. Containers are grouped by Compose project in the **Developer** area.

The detail of a running container lists **Processes inside** (pid, command and time), from the API's `GET /containers/{id}/top`. Its memory row is named **VM memory** when the container has no memory limit of its own.

**Runtime disk** reads each Docker-compatible runtime's disk use (the API's `/system/df`), with what is **Reclaimable**. It is slow on the runtime's side, so it is read on demand.

Each row of the runtime disk table (images, stopped containers, volumes, build cache) has a **Clean…** button. It needs the `docker` command line; without it the button says so. The confirmation shows the runtime's own prune command against that runtime's socket, "The runtime decides what is unused; its output is shown as it runs", and "Frees up to …":

| Row | Command |
|---|---|
| Images | `docker -H unix://<socket> image prune --all --force` |
| Stopped containers | `docker -H unix://<socket> container prune --force` |
| Volumes | `docker -H unix://<socket> volume prune --force` |
| Build cache | `docker -H unix://<socket> builder prune --force` |

After you confirm, the command's output is shown line by line in the area. Apple `container` is not offered, and demo or preview data never runs anything. Sightglass never prunes through the API.

### Actions

| Action | Request | Confirmation |
|---|---|---|
| **Start** (stopped container) | `POST /containers/<id>/start` (Apple: `container start <id>`) | None: starting changes nothing that was running |
| **Restart…** | `POST /containers/<id>/restart` (Apple: `stop` then `start`) | Yes |
| **Stop…** | `POST /containers/<id>/stop` (Apple: `container stop <id>`) | Yes |
| **Copy ID** | copies the container id | None |
| **Open Logs in Terminal** | opens Terminal running `docker -H unix://<socket> logs --tail 200 --follow <id>` (Apple: `container logs --follow -n 200 <id>`) | None |

The confirmation shows the exact API request or command and the runtime it goes to.

## Kubernetes

When `kubectl` is installed, the Developer area shows the current context. Only a cluster whose API server is on this Mac is queried (namespaces, pods with state, ready count and restarts, and CPU and memory when the metrics API answers); a remote context is named and not queried. Without `kubectl` the section does not appear. It has been checked against fixtures only, not a live cluster. See [[Kubernetes]].

## Listening ports

Every listening TCP port with its process and the owner behind it (app, agent session, container runtime, model server), and whether it is reachable from the network or only from this Mac. Ports held by other users' processes are not visible without elevated access.

| Action | What it does | Confirmation |
|---|---|---|
| **Open in Browser** | opens `http://localhost:<port>` (or the bound address) | None |
| **Copy URL** | copies that URL | None |
| **Quit <process>…** | sends `kill -TERM <pid>` | Yes; the confirmation shows the command and "Frees port <n>" |

The app does not record ports in history; `sightglass ports` reads them when it runs.

## Units of work

A unit of work is a build, test run, install, image pull, simulator session or agent session, with every process that belonged to it. Sightglass watches process starts and exits (and finds others in its periodic sweeps), then matches commands against one table ([`WorkUnitPatterns.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassDeveloper/WorkUnits/WorkUnitPatterns.swift)). Examples of what is recognised:

| Kind | Examples |
|---|---|
| Build | `swift build`, `xcodebuild`, Xcode builds (from the build service, a heuristic), `cargo build`, `go build`, Gradle, Maven, Bazel, `cmake --build`, `npm run build`, `tsc`, `vite build`, `next build`, `docker build`; `make`, `ninja`, `webpack` and similar as heuristics |
| Test | `swift test`, `xcodebuild test`, `cargo test`, `go test`, `npm test`, `vitest`, `jest`, `pytest`, `rspec`, `ctest` |
| Install | `npm install`, `yarn install`, `pip install`, `uv sync`, `poetry install`, `cargo install`, `go mod download`, `bundle install`, `pod install`, `composer install`, `brew install`, `swift package resolve` |
| Pull | `docker pull`, `ollama pull` |
| Simulator | the iOS Simulator app and its devices (heuristic) |
| Agent session | from the agent table above |

Matches on a generic name or an inferred boundary are recorded as heuristics (not certain). The **Builds, tests and installs** section in the **Developer** area lists running units and, for finished ones, a receipt card with the figures recorded in history (Duration, Core time, Peak memory, Energy, Transferred, Written) beside the previous similar run. Costs are summed from recorded history; see [Receipts, Share and Export](Receipts-Share-and-Export). On the command line, `sightglass units --duration <s>` watches for that long (default 10 s).

## Packages and toolchains

The **Packages** area (title **Packages and toolchains**) and the `deps`, `caches` and `toolchains` commands find every package manager, shared cache, project dependency folder and runtime version installed, and size them. Detection reads files and environment variables; a tool is run only for `--version` when its version cannot be read from a file, from `/`, with a five-second timeout and with update checks, telemetry and downloads switched off.

### Ecosystems covered

One adapter per ecosystem ([`Sources/SightglassPackages/Adapters`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassPackages/Adapters)):

| Ecosystem | Tools | Caches and stores | Toolchains |
|---|---|---|---|
| JavaScript | node, npm, pnpm, Yarn, Corepack, Bun, Deno | npm `_cacache`, npx installs, pnpm stores (each layout), pnpm metadata, Yarn classic and Berry, Bun, Deno, Corepack, node-gyp headers, nvm downloads, Prisma engines | nvm, fnm, Volta, mise, asdf |
| Python | python3, pip, pipx, uv, Poetry, pyenv, Conda | pip, pipx applications, uv, Poetry, Conda `pkgs` | python.org frameworks, pyenv, uv |
| Rust | cargo, rustup | Cargo registry and git checkouts, rustup toolchains and downloads | rustup toolchains |
| Go | go | module cache, build cache | GOROOT, Go toolchains it downloaded |
| Java and Kotlin | gradle, mvn | Gradle caches, distributions, JDKs; Maven local repository; Kotlin/Native | JDKs, SDKMAN, Gradle wrapper distributions |
| Ruby | ruby, gem, bundle | user-installed gems, Bundler cache | rbenv, rvm, chruby |
| PHP | composer, php | Composer cache and global packages | |
| .NET | dotnet | NuGet packages | .NET SDKs |
| Swift and Apple | swift, pod | SwiftPM caches, CocoaPods cache and spec repositories, DerivedData and its module cache, the command-line Clang module cache, Xcode caches, device support, archives, component downloads, simulator devices, test clones, simulator caches and runtime images | Xcode bundles with a working `xcodebuild`, swift.org toolchains |
| Homebrew | brew | download cache, Cellar, Caskroom | runtime formulae (node, python@, go, openjdk…) |
| Test browsers | | Playwright, Puppeteer | |

### Dependency folders

Searched under your home folder, without `~/Library`, the Trash, `~/Pictures`, `~/Music`, `~/Movies`, and every folder already listed as a cache or toolchain (`deps --root <path>` searches elsewhere; `/` and network volumes are refused). Recognised folders: `node_modules`; Python virtual environments (`.venv`, `venv`, `env`, `.env`, `virtualenv` containing `pyvenv.cfg`); `.tox`; `target` (Cargo or Maven); `Pods`; `vendor` (Composer or Go); `bundle` (Bundler); `.gradle` and Gradle `build`; SwiftPM `.build`; and the build outputs `.next`, `.nuxt`, `.svelte-kit`, `.turbo`, `.parcel-cache`. Each is listed with the lockfile or manifest that can rebuild it and when the project was last used.

### Sizes

Sizes are allocated size with each file counted once. The KiB figure equals what `du -sk` prints for the same folder; the readable figure uses decimal units, as Finder does. "Exclusive" is what removing the folder alone would free: APFS clones and hard links to files outside are excluded, so a pnpm or Bun `node_modules` cloned from a store can free far less than its size. Scans run at background priority with throttled disk I/O.

### Clean-up

Requirements are set in [docs/PRD.md §18 item 14](https://github.com/lvlohammadi/sightglass/blob/main/docs/PRD.md) and enforced in [`Cleanup.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassPackages/Cleanup/Cleanup.swift). Sightglass suggests and never deletes by itself.

**How it works in the app.** Tick caches or dependency folders, press **Clean selected (<size>)…**, and a confirmation lists each exact command or each path, any item skipped with its reason, and the expected space freed. Nothing runs until you confirm, and right before running every guard is checked again. The command line (`sightglass caches`) only prints the commands; it never runs them.

**Shared caches are cleaned only through the tool's own command.** These are the commands offered at b109a19:

| Cache | Command | Effect (as shown) |
|---|---|---|
| npm download cache | `npm cache clean --force` | Deletes npm's download cache (`_cacache`) |
| npx installs | `npm cache npx rm` (npm 11 or later) | Removes every package npx installed for one-off runs |
| pnpm store (current layout only) | `pnpm store prune` | Removes packages no project references any more |
| Yarn classic cache | `yarn cache clean` | Deletes Yarn's download cache |
| Bun install cache | `bun pm cache rm` | Deletes Bun's global install cache |
| Deno cache | `deno clean` | Deletes Deno's global cache |
| Corepack package managers | `corepack cache clean` | Deletes the package-manager versions Corepack downloaded |
| pip cache | `pip cache purge` | Deletes pip's download and wheel cache |
| uv cache | `uv cache clean` | Deletes uv's whole cache |
| Poetry cache | `poetry cache clear PyPI --all --no-interaction` | Deletes Poetry's PyPI cache |
| Conda package cache | `conda clean --all --yes` | Deletes Conda's unused packages, tarballs and index cache |
| Go module cache | `go clean -modcache` | Deletes every downloaded module (and downloaded Go toolchains) |
| Go build cache | `go clean -cache` | Deletes Go's build cache |
| Composer cache | `composer clear-cache` | Deletes Composer's download cache |
| NuGet packages | `dotnet nuget locals all --clear` | Deletes every NuGet local cache |
| SwiftPM caches | `swift package purge-cache` | Deletes SwiftPM's global repository and manifest cache |
| CocoaPods download cache | `pod cache clean --all` | Deletes every pod in CocoaPods' download cache |
| Simulator devices | `xcrun simctl delete unavailable` | Deletes simulator devices whose runtime is no longer installed |
| Homebrew download cache | `brew cleanup --prune=all` | Deletes every cached download and removes old versions of installed formulae and casks |

A cache whose tool has no safe offline command is offered nothing, and the reason is shown instead. This covers the Cargo registry and git checkouts, rustup toolchains and downloads, Gradle caches, distributions and JDKs, the Maven repository (its purge resolves again over the network), Kotlin/Native, user gems, the Bundler cache (only from inside a project), Composer global packages, pipx applications, Yarn Berry's global cache, pnpm metadata and pnpm stores of another pnpm version, node-gyp headers, nvm's cache (a shell function), Prisma engines, every Xcode cache, archive, device-support and component folder, the module caches, simulator caches, test clones and runtime images, Homebrew's Cellar and Caskroom, and Playwright and Puppeteer browsers (their commands run through `npx`, which may download). If a tool is not installed, its command is not offered.

**Project folders are removed only when all of these hold:**

- a lockfile or manifest that can rebuild the folder exists (the rebuild command is shown, such as `pnpm install` or `cargo build`);
- no process has its working directory in the project, its executable in the folder, or a file open in it;
- the folder is a real directory, not a symbolic link, with the expected name for its kind;
- its resolved path lies strictly inside the selected root (never the root itself, never `/`);
- no other volume is mounted inside it and every part of it can be read.

Removal moves the folder to the Trash. Links are never followed.

**What it will never delete:** your source files, lockfiles or manifests, anything outside the listed folder, anything reached through a symbolic link, anything outside the selected root, and anything on another volume. It never runs a clean-up on its own: every command and every move to the Trash follows a confirmation you gave.

**Toolchains** are listed with their version, whether they are the default, size and last use. The **Suggestions** section can point out **Dependency folders unused for 90 days** and **Toolchains unused for 90 days, not the default** (both switches on by default).

A toolchain can be uninstalled only through its manager's own command, and never the default one. Each toolchain row has a checkbox and shows that command, or "no uninstall command" when there is none. Ticking rows shows **Uninstall selected…**; the same confirmation card as for caches follows, titled "Uninstall *name*?" (or "Uninstall *n* toolchains?") with an **Uninstall** button, and nothing runs before you confirm. A toolchain whose executable is running is blocked. The commands offered:

| Manager | Command |
|---|---|
| fnm | `fnm uninstall <version>` |
| mise (Node) | `mise uninstall node@<version>` |
| asdf (Node) | `asdf uninstall nodejs <version>` |
| pyenv | `pyenv uninstall -f <version>` |
| rbenv | `rbenv uninstall -f <version>` |
| rustup | `rustup toolchain uninstall <name>` |

A command is offered only when the manager's executable is found. Other managers (nvm, Volta, rvm, uv and the rest) get no command.

## Related pages

- [Developer panel](Panel-Developer) and [[Command-line tool]]
- [[AI]] for model servers and coding-tool usage
- [[Privacy and permissions]] for what is read
- [[Performance modes and own cost]]
