# Panel: Developer

The Developer panel lists the coding agents running now, your Git worktrees, containers and listening ports, with a few actions that always ask first. It is the short form of the Developer area in the main window; see [[Developer tools]] for the full view and how each source is read.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-developer-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-developer-light.jpg" width="420" alt="The Developer panel">
</picture>

## Layout

From top to bottom:

1. **Header**: "Developer" and a subtitle "N agents · N worktrees · N containers" (running containers only; a dash until the first scan returns, so an unknown count is never shown as zero). On the right: the pin and "Open Developer in the main window".
2. **Search**: filters every list below by name, branch, path, image, port or process.
3. A **confirmation card** when an action is waiting for your answer, and an error chip when the last action failed.
4. **Agents**, **Worktrees**, **Containers**, **Listening ports**: each shown only when it has something. This order is the default; each can be hidden or moved in Settings › Menu bar › Module panels ([[Customising the panel]]). "No agents, worktrees or containers." when all are empty.
   - While the first scan runs, three static placeholder rows stand in (nothing animates); their tooltip reads "Reading worktrees, agents and containers…".
   - When the read failed, the reason is shown with a **Retry** button.
   - When no update has come for 10 seconds, "Not updated since …" is shown in amber with **Retry**, and the lists below are dimmed.
5. **Reclaim space**: a row that opens the Packages area, with what the container runtimes could free.
6. **N app updates**: a row that opens Packages, shown only when app updates were found ([[Updates]]); "some running" when one of those apps is running.
7. **Agents and containers**: a small CPU graph from recorded history, with its own range (1 h, 6 h, 24 h, 7 d).
8. **Recent work**: the last two finished work units as receipts ([Receipts, Share and Export](Receipts-Share-and-Export)).

The Developer panel has no range control and no own-cost line in its footer.

## Agents

One line per coding-agent session: the tool (Claude Code, Codex, Gemini CLI, Cursor Agent, Aider), the folder it runs in, a state chip, its CPU and its memory.

- The state chip reads "working" or "waiting". It is a status, not a figure, so it carries no ≈; its tooltip says it is inferred from the session and its CPU. It is shown only when the state is known. For Claude Code it comes from Claude Code's own session files (busy or idle); otherwise from CPU: above 5% of one core over the window counts as working.
- CPU and memory are the totals of the session's root process and every process it started.

## Worktrees

Up to six worktrees, with **All ›** (opens Developer in the main window). Each line has a state dot, the title, a short status and the folder's size.

| Dot | Meaning |
|---|---|
| Filled green | Active: a process or agent is working in it. |
| Filled amber | Changed: uncommitted changes. |
| Filled red | Missing: Git lists it but the folder is gone. |
| Hollow | Clean or merged. |

The status reads, for example, "3 changed · ↑2 ↓1", "clean", "merged", "default" or "missing". **Remove…** is offered only for a linked worktree (not the main one) that is merged, idle, not locked and measured clean; an unread or cached change count is not enough. Right-click a line for **Open in Editor**, **Open in Terminal** and **Reveal in Finder**. When Git cannot be run, the section shows the reason.

## Containers

Up to six containers, running first. A running container shows memory used / its limit with a bar, its CPU and a restart button; a stopped one says "stopped". Errors from a runtime are listed at the top of the section. Right-click a line for **Restart…**, **Stop…** (or **Start** for a stopped one), **Copy ID** and **Open Logs in Terminal**. The Docker-compatible runtimes are read through their sockets; Apple's `container` runtime is read through its command line, and that adapter is **tested against recorded output only**.

## Listening ports

Ports as chips, "port process", at most twelve with a "+N" chip for the rest. A port reachable from the network is drawn in amber ("Reachable from the network"); a port bound to this Mac only is outlined ("This Mac only"). Right-click a chip for **Open in Browser**, **Copy URL** and **Quit …** (the process). Only your own processes' ports are visible without the [[Optional helper]].

## Actions and confirmation

Every action goes through one confirmation card that lists exactly what will run, with **Cancel** (Esc) and the verb:

| Action | What the card lists |
|---|---|
| Restart, start, stop a container | The Docker API request (`POST /containers/<id>/restart`, …) and the runtime; for Apple's runtime the `container` command (restart is stop, then start). |
| Remove a worktree | `git worktree remove <path>` and "Branch … is kept"; marked "Cannot be undone". |
| Quit the process on a port | `kill -TERM <pid>` and "Frees port …". |

## Figures

| Figure | Meaning | Source |
|---|---|---|
| Agent CPU | Share of one core over the process window, one decimal below 100%. | `proc_pid_rusage` of the session's processes; agents are recognised by the engine's `OwnerClassifier`, the same table the owner lists use. |
| Agent memory | Physical footprint of all the session's processes, binary units. | `ri_phys_footprint` |
| Agent state | working or waiting; always inferred. | Claude Code: `~/.claude/sessions/<pid>.json`; others: CPU above 5% of one core. |
| Worktree size | Space the folder takes on disk, counted as `du` counts it (allocated blocks, each hard-linked file once), binary units; a dash with the reason when not measured. | `SightglassDeveloper` `DiskUsage`. |
| Changed, ahead, behind, merged | Counts from Git. | `git` run by the worktree scanner. |
| Container memory / limit | Bytes, binary units; a dash with the reason when the runtime gives no figures. | Docker-compatible: the engine API's stats; Apple: `container stats`. |
| Container CPU | Percent, one decimal, as the runtime reports it. | Same. |
| Reclaim space | What the runtimes report they could free: unused images, stopped containers, volumes and build cache. Decimal units. Read once per opening. | The engine API's `GET /system/df` (Docker-compatible runtimes). |
| Agents and containers graph | CPU of the busiest owners of these kinds in the range; owners outside the busiest are not counted. | Recorded history. |

The panel's data comes from the Developer store, which runs only while a Developer view reads it. Docker Desktop was the only runtime present during the capability check; OrbStack, Colima, Rancher and Podman sockets are untested ([capabilities](https://github.com/lvlohammadi/sightglass/blob/main/docs/capabilities.md)).
