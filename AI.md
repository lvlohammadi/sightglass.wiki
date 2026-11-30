# AI

What Sightglass shows about AI work on the Mac: local model servers and the models they hold, coding-tool usage and plan limits for Claude Code, Codex and Cursor, token counts for OpenCode, provider status pages, and an on-demand speed test for local models. Everything is read from this Mac unless you switch on one of the outbound reads described below; all of them are off by default.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-ai-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-ai-light.jpg" width="720" alt="The AI area">
</picture>

In the app this is the **AI** area in the main window's **Work** group (⌘7) and the [AI panel](Panel-AI). On the command line it is `sightglass ai` (see [[Command-line tool]]). The code is in [`Sources/SightglassAI`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassAI).

## When it reads

Nothing in the AI module runs until a view watches it. While the AI panel or area is open:

| Part | Interval |
|---|---|
| Local model servers | every 5 s |
| Coding-tool files (only tools you allowed) | every 60 s, and at once after an answer changes |
| Default model-server ports, while no server is found | at most once a minute |
| Codex live limits (only when switched on) | at most every 5 minutes |
| Provider status pages (only when switched on) | every 5 minutes |

Provider status is the exception to "only while open": once switched on, it keeps reading every 5 minutes (so incident notifications can arrive) and resumes after a relaunch until you switch it off.

## Local model servers

### Which servers are found

A server is found in three ways ([`ModelServerMonitor.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassAI/Models/ModelServerMonitor.swift)):

1. **A running process** that the owner table classifies as a model server; its listening ports are then asked.
2. **A default port** that answers with the right JSON shape.
3. **An endpoint you added.**

| Server | Recognised process | Default port | Asked with |
|---|---|---|---|
| Ollama | `ollama`, `ollama_llama_server`, the Ollama app | 11434 | `/api/ps`, `/api/tags`, `/api/version` |
| LM Studio | the LM Studio app, `~/.lmstudio/`, `lms` | 1234 | `/api/v0/models` |
| MLX server | `mlx_lm.server`, `mlx-omni-server`, `mlx_vlm.server` | 8080 | OpenAI-compatible `/v1/models` |
| llama.cpp | `llama-server`, `llama-cpp-server` | 8080 | OpenAI-compatible `/v1/models` |
| Any other OpenAI-compatible server (vLLM, LocalAI, Jan …) | (none) | add it yourself | `/v1/models` |

Port 5000 is deliberately not probed: macOS's AirPlay Receiver listens there. With no model-server process, no added endpoint and nothing on the default ports, a poll costs a process sweep plus, at most once a minute, three refused loopback connections.

**Only this Mac is contacted.** The HTTP client accepts only `localhost`, `127.0.0.1` and `::1` and refuses any other host before connecting.

### What is shown

Under **Local models**: each model, whether it is loaded, the memory it holds, and the server's name. The full figures (also in `sightglass ai models`):

| Figure | Source |
|---|---|
| Model in memory | Ollama `/api/ps` `size` (the SIZE column of `ollama ps`); unavailable for other servers |
| Model on disk | Ollama `/api/tags`; llama.cpp `meta.size`; unavailable for others |
| Unload timer | when the server reports when it will unload the model |
| Server footprint | sum of the physical footprints of the server's processes |
| Server CPU and energy | the engine's per-process counters (CPU energy only; macOS charges no GPU energy to processes) |
| System GPU | whole-GPU utilisation, shown as a correlation, not per server |

**Speed and context while serving.** For an OpenAI-compatible server that lists one model, Sightglass also reads its `/metrics` page when that page is on: llama.cpp (started with `--metrics`) and vLLM publish one. From it come the generation speed (llama.cpp `llamacpp:predicted_tokens_seconds`; for vLLM, the rate of `vllm:generation_tokens_total` across two reads) and the share of the context (KV cache) in use. The model's row shows them with its context length. Ollama and LM Studio report no live speed; for them it comes from **Test speed**. These paths are covered by fixtures written from the documented metric names and by mock servers; no llama.cpp or vLLM server was run against them.

**Unload** appears for a loaded model on an Ollama server. It asks Ollama to keep the model for zero seconds (`POST /api/generate` with `keep_alive: 0`). Other servers have no unload request.

### Adding and removing endpoints

The **AI** area has a **Model server endpoints** card. Choose the kind (Ollama, LM Studio or OpenAI-compatible server), enter a **Host** and **Port**, and press **Add**. The host must be `localhost`, `127.0.0.1` or `::1`; any other host is refused with "Only this Mac is contacted". Each added endpoint has a **Remove** button. Added endpoints are remembered across launches. With none added, the card says **Default ports only**.

On the command line, `--endpoint <kind>@<port>` (or `<kind>@<host>:<port>`, loopback hosts only) asks one more local server (kind: `ollama`, `lm-studio`, `openai-compatible`).

## Speed test for models

**Test speed** on a model row (or `sightglass ai models --speed-test <model>`) sends one request and measures it. It runs only when you ask; nothing calls it on a timer.

| Setting | Value |
|---|---|
| Prompt | "Write a short paragraph about the sea." |
| Tokens asked for | 128, temperature 0, not streamed |
| Request | Ollama `/api/generate`; LM Studio `/api/v0/chat/completions`; others `/v1/chat/completions` |
| Timeout | 120 s (loading a model can take a while) |
| Power | system power (SMC) sampled every 0.25 s during the test, and for 1 s before it as the idle draw |

| Result | How it is computed |
|---|---|
| Tokens per second | measured when the server times generation itself (Ollama `eval_duration`, LM Studio `stats`, llama.cpp `timings`); otherwise tokens ÷ wall time, an estimate that includes reading the prompt |
| First token | seconds to the first token, where the server reports it |
| Tokens per watt-hour | tokens ÷ (mean whole-Mac power × wall time); an estimate, because it includes everything else the Mac did. Also given above the idle draw. |

The panel shows tokens per second and time to first token; the command line also prints the energy figures.

## Coding-tool usage

Sightglass reads usage for **Claude Code**, **Codex**, **Cursor** and **OpenCode**, **only after you allow it, per tool**. In the AI views, every installed tool not yet allowed sits in one compact card, **Read usage files · On this Mac only**, with a switch per tool; the tooltip reads "Each tool's own files show its limits and token counts. Nothing is sent anywhere." Until a tool's switch is on, none of its files are opened and it has no card of its own; Sightglass only checks whether the tool's folders or app exist. The answer can be changed in Settings › Privacy › **Coding tools** (**Read *tool*'s usage files**), and is stored under `ai.localFiles.<tool>.v1`. The Codex live-limits read and Claude Code's relayed limits are part of that tool's reading, so they also wait for the answer. `sightglass ai usage` reads the files when you run it.

Reading is read-only: files are only opened for reading, and Cursor's SQLite databases are opened with `mode=ro`. Message content, code, file names and sign-in data are never read.

| Tool | Files read | Fields read | Never read |
|---|---|---|---|
| Claude Code | `~/.claude.json` | `cachedUsageUtilization` only (cut out of the file before decoding) | account fields, projects; the sign-in is in the keychain |
| Claude Code | `~/.claude/projects/**/*.jsonl`, `~/.config/claude/projects`, `$CLAUDE_CONFIG_DIR/projects` | assistant lines: `message.usage`, `message.id`, `requestId`, `model`, `timestamp` | message content |
| Codex | `$CODEX_HOME/sessions/**/*.jsonl` and `archived_sessions/*.jsonl` (`$CODEX_HOME` defaults to `~/.codex`) | `token_count` events: `info.total_token_usage`, `rate_limits` | `auth.json` |
| Cursor | `~/Library/Application Support/Cursor/User/globalStorage/state.vscdb` | the one row `cursorAuth/stripeMembershipType` (the plan), by exact-key query | every other row, including the sign-in |
| Cursor | `~/.cursor/ai-tracking/ai-code-tracking.db` | `ai_code_hashes`: distinct `requestId` per `model` by `createdAt` | code, file names |
| OpenCode | no file: runs `opencode stats --standalone --days <n> --json` | steps, input, output (with reasoning), cache write and cache read, for today and the last 7 days, as OpenCode counts them | everything else |

OpenCode is found on the `PATH` or in `~/.opencode/bin`. The command runs at most every 5 minutes. `--standalone` keeps it from starting OpenCode's background service and leaving it running. OpenCode uses the providers' own keys and has no plan limit, so its card shows a dash and **No plan limit**. Its counts are measured as OpenCode reports them.

### What is shown

Under **Coding tools**, each installed tool's plan limits when a current figure exists: the share of each window used and the countdown to its reset. A source chip says where the figure came from: **Live** (Claude Code's status line), **CLI** (the codex command), **Local files**, or **Estimate**. A limit older than 15 minutes, or from a read that failed, is shown as stale with when it was last true; a window that has ended is never shown. A tool with no current limit shows a dash and the reason, never "no limit". Cursor has no local source for its limit, so it always shows **Limit not reported locally**. OpenCode shows **No plan limit**.

There is no adapter for Gemini CLI, GitHub Copilot CLI, Aider or Zed's agent.

The **Tokens** section in the **AI** area shows counts from this Mac's logs, always marked ≈ because the plan also counts other devices:

| Window | Meaning |
|---|---|
| 5-hour block | from the first message at or after the previous block's end, for 5 hours; an estimate with no reset or countdown |
| Today | local midnight to now |
| Last 7 days | the last 7 × 24 hours |

Claude Code and Codex are counted as messages with input, output, cache-write and cache-read tokens (each kind separately, never one summed "tokens used"). Cursor is counted as requests that wrote code; its tokens are unavailable. When the codex command reports the vendor's own daily token count, it is shown with a **CLI** chip.

## Live limits

Each tool's exact plan limits come from its own source. Both switches are labelled **Live limits** on the tool's card, are also in Settings › Privacy › **Coding tools** (**Claude Code live limits**, **Codex live limits**), and are off by default.

### Claude Code: adds Sightglass as its status line

Claude Code has no command that prints the plan's usage non-interactively. It does hand the 5-hour and 7-day windows (`rate_limits.five_hour` and `.seven_day`, for subscribers) to a status-line command after each response. Turning on **Claude Code live limits**:

- adds this to `~/.claude/settings.json`: `"statusLine": {"type": "command", "command": "\"<path>/sightglass\" ai statusline"}`, where `<path>` is the `sightglass` command inside the app bundle (`Sightglass.app/Contents/Helpers/sightglass`);
- from then on, after each response, Claude Code runs `sightglass ai statusline`, which keeps only those two windows in `~/Library/Application Support/Sightglass/claude-rate-limits.json` (owner-only permissions) and prints a short line such as `5h 38% · 7d 12%` in Claude Code's status line. Every other field of the payload is ignored.

It never replaces a status line you already have: in that case the card shows **Status line in use** instead of the switch. Turning it off removes the `statusLine` entry only if it is Sightglass's own. If `~/.claude/settings.json` is not valid JSON, nothing is written and the problem is shown. Without the switch, Sightglass falls back to `cachedUsageUtilization` in `~/.claude.json` for windows still open.

### Codex: asks the `codex` command every 5 minutes

Turning on **Codex live limits** lets Sightglass run the installed `codex` as `codex app-server` and ask it `account/rateLimits/read` and `account/usage/read`. It runs at most every 5 minutes, only while the AI view is open, only when `codex` is installed, at background priority, with a 20-second timeout. **Codex makes the network request itself, with its own sign-in**; Sightglass sees only the answer and never logs it. On the command line the same read is `sightglass ai usage --codex-cli`.

### Cursor

Cursor has no command or local file that reports its limits, so there is no Live limits switch for it.

## Provider status pages

Off by default. Turning on **Provider status** in the AI panel or area (or **AI provider status pages** in Settings › Privacy › Connections or on the first-run screen, the same stored value) reads the public Statuspage summary (`…/api/v2/summary.json`) of each known provider every 5 minutes:

| Provider | Status page |
|---|---|
| Anthropic | https://status.claude.com |
| OpenAI | https://status.openai.com |
| Cursor | https://status.cursor.com |
| GitHub (Copilot) | https://www.githubstatus.com |

Each shows its overall indicator, open incidents and components not operational. **Notify on incidents** (on by default once provider status is on) posts a notification for a new incident; see [[Alerts and notifications]]. Switching provider status off stops the reads.

On the command line no page is contacted unless named and allowed: `sightglass ai status --provider anthropic --online` (ids: `anthropic`, `openai`, `cursor`, `github`). Without `--online` no status page is read; with it, the host contacted is printed.

**One switch per connection.** Settings › Privacy › **Connections** lists **AI provider status pages** and **Codex live limits**. Each is the same stored value as the switch in the AI views (`ai.providerStatus.on.v1`, `ai.codexCLI.on.v1`), so changing either place changes both. See [[Privacy and permissions]].

## In the menu bar

The **AI** menu bar item (off by default) shows the **AI usage** figure: the used share of the coding-tool limit nearest to running out (`AI 81%`, amber from 75%, red from 90%), when one is known, was read in the last 15 minutes and has not reset; else the number of running coding agents (`AI 2`); else the glyph alone. While an enabled provider's status page reports an incident or degraded service, the item adds "!" in the warning tone (red at 90% or more stays red), and VoiceOver adds ", AI provider incident". The Overview panel's AI row shows an **Incident** chip at the same time. No connection is added for this: the badge uses the statuses the AI views already hold, and provider status stays off by default. It takes the limit from the AI views' latest read: the menu bar does not start the AI module, since that would probe model servers every 5 seconds. See [[Menu bar]].

## Agents

The AI views also list running coding-agent sessions (**Agents now** in the panel). Detection and the working or waiting estimate are described in [[Developer tools]].

## Cost

Measured on an M3 Pro, release build, 2026-11-29 ([module README](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassAI/README.md)):

| Poll | Cost |
|---|---|
| Usage, first read (480 MB of transcripts touched in 7 days, 188 files of 2,165) | 1.1–1.3 s wall, once per launch of the view |
| Usage, steady (every 60 s): Claude Code / Codex / Cursor | 4.8 ms / 1.5 ms / 0.5 ms median |
| Model servers, steady, nothing installed (every 5 s) | 1.8 ms |
| Provider status | nothing unless switched on; then one HTTPS GET per provider every 5 minutes |

## Related pages

- [AI panel](Panel-AI) and [[Command-line tool]]
- [[Developer tools]] for agent sessions
- [[Privacy and permissions]]
- [[Settings reference]]
