# Panel: AI

The AI panel shows your coding tools' plan limits, local model servers, the agents running now and, if you switch it on, the AI providers' status pages. Model servers and limit files (of the tools you allowed) are read only while this panel or the AI area of the main window is open. See [[AI]] for the main window's AI area and the full list of what is read.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-ai-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-ai-light.jpg" width="420" alt="The AI panel">
</picture>

## Layout

From top to bottom:

1. **Header**: "AI" and a subtitle: "Live" while the store is current, "Read at …" while loading, "Stale since …", or the reason it is unavailable. The pin and "Open AI in the main window".
2. When the store is stale, "Not updated since …" in amber with a **Retry** button; when it is unavailable, the reason with **Retry**.
3. Sections, in this order by default: **Coding tools** (one card per installed tool), **Local models** (models on local model servers), **Model servers** (a small CPU graph from recorded history, with its own range: 1 h, 6 h, 24 h, 7 d), **Agents** (titled "Agents now": coding-agent owners running now), **Provider status** (off until you switch it on). Each can be hidden or moved in Settings › Menu bar › Module panels ([[Customising the panel]]).
4. **Footer**: the "Sightglass itself" own-cost line. There is no range control.

## Coding tools

Tools are Claude Code, Codex, Cursor and OpenCode. "No coding tool found" when none is installed; while the first read runs, two static placeholder rows stand in.

Installed tools whose files Sightglass may not read yet share one compact card, **Read usage files · On this Mac only**, with a small switch per tool. Its tooltip: "Each tool's own files show its limits and token counts. Nothing is sent anywhere." Nothing of a tool is read, and no card is drawn for it, until its switch is on. The same answers are in Settings › Privacy › **Coding tools**. See [[Privacy and permissions]]. Once a tool is allowed, it gets its own card:

- A small ring with the first limit window's used share, the tool's name and a chip naming where the figures came from: **Live** (Claude Code's status line), **CLI** (Codex's own command), **Local files**, **Estimate** (usage logs) or **Sign-in**.
- The main figure is the countdown to the first current window's reset.
- A **Week** bar when the tool has a weekly window.
- One line per current window: "label: …% used · resets in …".
- When every window is stale: "Not current · written … ago" in amber, with each window's last known figure on hover. A figure older than 15 minutes, a failed read or an ended window is stale; an ended window is never shown as current.
- With no limit known: "Limit unknown", for Cursor "Limit not reported locally", and for OpenCode "No plan limit" (OpenCode has none of its own); the full reason is on hover.

### Live limits

Each tool's own switch, off by default. The same switches are in Settings › Privacy › Coding tools, and Codex's is also **Codex live limits** in Settings › Privacy › Connections; each place changes the same value.

| Tool | What the switch does |
|---|---|
| Claude Code | Adds Sightglass as Claude Code's status line, which receives the plan's limits after each response. It never replaces an existing status line: if one is set, the card says "Status line in use". The two limit windows are kept in `~/Library/Application Support/Sightglass/claude-rate-limits.json`. If the `sightglass` command is not found next to the app, the card says so. |
| Codex | Runs `codex app-server` every 5 minutes; Codex asks its server with its own sign-in. Only while the AI view is open and `codex` is installed. |
| Cursor | No switch: Cursor keeps its usage on its server, so the limit is a dash with the reason. |
| OpenCode | No switch: its token counts come from `opencode stats --json`, run with `--standalone` at most every 5 minutes after the tool's switch in the consent card is on. |

## Local models

One row per model on each reachable server: a dot (green when loaded), the model's name, the server's name, the memory it holds, **Unload** (loaded Ollama models only) and **Test speed**. "Looking" while probing; "No model server running" when none answers.

- Only `localhost`, `127.0.0.1` and `::1` are contacted. Default ports: Ollama 11434, LM Studio 1234, OpenAI-compatible 8080 (port 5000 is skipped because the AirPlay Receiver listens there). A default port counts only if it answers with the right JSON shape. Other endpoints can be added in the AI area.
- Under a model, when the server reports it while serving: its generation speed ("… tok/s"), the context in use ("context …% used") and the loaded context length. llama.cpp (started with `--metrics`) and vLLM report these on their `/metrics` page; Ollama and LM Studio do not, so for them speed comes only from **Test speed**. These paths are tested with fixtures and mock servers only; no llama.cpp or vLLM server was run.
- **Test speed** runs only when pressed and shows "… tok/s · first token … s".
- **Unload** asks Ollama to keep the model for zero seconds (`keep_alive: 0`). Only Ollama has a documented unload request, so other servers get no Unload button.

## Agents now

Each coding-agent owner running now (Claude Code, Codex, Gemini CLI, Cursor Agent, Aider), with its session count and CPU. "None running" when there are none.

## Provider status

A switch in the title, off by default; the same stored value as **AI provider status pages** in Settings › Privacy › Connections and on the first-run screen. While on, the providers' public status pages are read every 5 minutes; no page is contacted while it is off. Providers: Anthropic, OpenAI, Cursor, GitHub (Copilot). Each row shows the provider's current status; one that needs attention is tinted amber. While any enabled provider needs attention, the AI menu bar item adds a "!" in the warning tone and the Overview panel's AI row shows an **Incident** chip ([[Menu bar]]). **Notify on incidents** (on by default once status is on) posts a notification for each new incident ([[Alerts and notifications]]).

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
