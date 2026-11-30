# Panel: AI

The AI panel shows your coding tools' plan limits, local model servers, the agents running now and, if you switch it on, the AI providers' status pages. Model servers and limit files (of the tools you allowed) are read only while this panel or the AI area of the main window is open. See [[AI]] for the main window's AI area and the full list of what is read.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-ai-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-ai-light.jpg" width="420" alt="The AI panel">
</picture>

## Layout

The AI panel has no optional sections: it cannot be rearranged in Settings. From top to bottom:

1. **Header**: "AI" and a subtitle: "Live" while the store is current, "Read at …" while loading, "Stale since …", or the reason it is unavailable. The pin and "Open AI in the main window".
2. **Coding tools**: one card per installed tool.
3. **Local models**: models on local model servers.
4. **Model servers**: a small CPU graph from recorded history, with its own range (1 h, 6 h, 24 h, 7 d).
5. **Agents now**: coding-agent owners running now.
6. **Provider status**: off until you switch it on.
7. **Footer**: the "Sightglass itself" own-cost line. There is no range control.

## Coding tools

One card per installed tool (Claude Code, Codex, Cursor). "No coding tool found" when none is installed.

Until you allow Sightglass to read a tool's files, its card shows a dash ring, "Not read yet" and the question "Read *tool*'s usage files on this Mac to show its limits and token counts? Nothing is sent anywhere.", with **Not now** and **Allow**. None of that tool's files are opened before **Allow**. After **Not now** the card keeps the dash and says "Reading its files is off · Settings › Privacy"; the answer can be changed in Settings › Privacy › **Coding tools**. See [[Privacy and permissions]]. Once allowed, the card shows:

- A small ring with the first limit window's used share, the tool's name and a chip naming where the figures came from: **Live** (Claude Code's status line), **CLI** (Codex's own command), **Local files**, **Estimate** (usage logs) or **Sign-in**.
- The main figure is the countdown to the first current window's reset.
- A **Week** bar when the tool has a weekly window.
- One line per current window: "label: …% used · resets in …".
- When every window is stale: "Not current · written … ago" in amber, with each window's last known figure on hover. A figure older than 15 minutes, a failed read or an ended window is stale; an ended window is never shown as current.
- With no limit known: "Limit unknown", or for Cursor "Limit not reported locally"; the full reason is on hover.

### Live limits

Each tool's own switch, off by default. The same switches are in Settings › Privacy › Coding tools, and Codex's is also **Codex live limits** in Settings › Privacy › Connections; each place changes the same value.

| Tool | What the switch does |
|---|---|
| Claude Code | Adds Sightglass as Claude Code's status line, which receives the plan's limits after each response. It never replaces an existing status line: if one is set, the card says "Status line in use". The two limit windows are kept in `~/Library/Application Support/Sightglass/claude-rate-limits.json`. If the `sightglass` command is not found next to the app, the card says so. |
| Codex | Runs `codex app-server` every 5 minutes; Codex asks its server with its own sign-in. Only while the AI view is open and `codex` is installed. |
| Cursor | No switch: Cursor keeps its usage on its server, so the limit is a dash with the reason. |

## Local models

One row per model on each reachable server: a dot (green when loaded), the model's name, the server's name, the memory it holds, **Unload** (loaded Ollama models only) and **Test speed**. "Looking" while probing; "No model server running" when none answers.

- Only `localhost`, `127.0.0.1` and `::1` are contacted. Default ports: Ollama 11434, LM Studio 1234, OpenAI-compatible 8080 (port 5000 is skipped because the AirPlay Receiver listens there). A default port counts only if it answers with the right JSON shape. Other endpoints can be added in the AI area.
- **Test speed** runs only when pressed and shows "… tok/s · first token … s".
- **Unload** asks Ollama to keep the model for zero seconds.

## Agents now

Each coding-agent owner running now (Claude Code, Codex, Gemini CLI, Cursor Agent, Aider), with its session count and CPU. "None running" when there are none.

## Provider status

A switch in the title, off by default; the same stored value as **AI provider status pages** in Settings › Privacy › Connections and on the first-run screen. While on, the providers' public status pages are read every 5 minutes; no page is contacted while it is off. Providers: Anthropic, OpenAI, Cursor, GitHub (Copilot). Each row shows the provider's current status; one that needs attention is tinted amber. **Notify on incidents** (on by default once status is on) posts a notification for each new incident ([[Alerts and notifications]]).

## Figures

| Figure | Meaning | Source |
|---|---|---|
| Limit used | Fraction of the tool's limit, as the tool reports it; whole percent. Current only while fresh (under 15 minutes old). | Claude Code: the status-line payload (`rate_limits.five_hour`, `.seven_day`) when Live limits is on, else the cached figure in `~/.claude.json`. Codex: `codex app-server` (`account/rateLimits/read`) when Live limits is on, else `rate_limits` in its session logs. |
| Countdown to reset | The tool's own reset time minus now; unavailable after it. | Same sources. |
| Source chip | Where the limit came from. | `UsageSource` |
| Model memory held | Bytes the server says the loaded model takes (Ollama: the SIZE column of `ollama ps`), binary units. | The server's own API on loopback. |
| Tokens per second, first token | From the speed test. | `SpeedTest`, on demand only. |
| Model servers graph | CPU of the busiest model-server owners in the range; owners outside the busiest are not counted. | Recorded history. |
| Agent CPU | Share of one core, one decimal below 100%. | The engine's attribution (`proc_pid_rusage`). |
| Session count | Sessions of that agent tool. | The engine's attribution. |
| Provider status | The status page's indicator or description. | Each provider's Statuspage `summary.json`. |

Message content, account fields and sign-in files are never read; the exact files and fields are listed in the [SightglassAI README](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassAI/README.md) and on [[AI]]. See also [[Privacy and permissions]].
