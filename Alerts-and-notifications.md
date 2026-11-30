# Alerts and notifications

Sightglass posts four kinds of notification: alert rules you set (a figure above or below a threshold for a while), critical findings from Insights, provider incidents from the AI panel's provider status, and app updates found by Packages › Updates. This page covers the alert rules and how to edit them, replaying them over recorded history (in the app and with `sightglass alerts`), each kind of notification, and the Notifications permission. As of commit b109a19 on `main`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-alerts-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-alerts-light.jpg" width="720" alt="The Alerts area">
</picture>

## Alert rules

A rule reads: **When** *subject* is *above* (or *below*) *threshold* for at least *duration*; **Then** notify; **But not** between *quiet hours*; **At most every** *interval*.

- Rules are judged on one-minute steps of recorded history ([[History and Rewind]]), the finest width history keeps for system series over 7 days, so a live check and a 7-day replay read the same buckets.
- A step counts when its level is past the threshold and at least half of the minute was recorded. The run must continue without a gap; a gap starts it again.
- A rule fires once per run, at the end of the step where the condition has held for the duration.
- In quiet hours nothing fires. A condition met in quiet hours fires when they end, if it still holds.
- A rule does not fire again sooner than its minimum interval after its last firing.
- A rule that is off costs nothing.

### What a rule can watch

| Subject | Threshold typed in |
|---|---|
| CPU | cores busy |
| memory used | GB |
| swap | GB |
| memory pressure | 1 warning, 2 critical |
| thermal state | 1 fair, 2 serious, 3 critical |
| CPU temperature | °C |
| system power | W |
| download | MB/s |
| disk writes | MB/s |
| *owner* CPU | % of a core |
| *owner* memory | GB |

The owner subjects are offered for up to twelve owners running when the Alerts area opens. In a minute where an owner was not among the top 50 by name, its level counts as zero for "above" and as unknown for "below".

### The rules Sightglass starts with

| Rule | When | For at least | Quiet hours | At most every |
|---|---|---|---|---|
| CPU busy | CPU above 80% of all cores (in cores busy) | 5 min | 22:00–07:00 | 1 h |
| Memory pressure | memory pressure above 0.5 (warning or worse) | 2 min | none | 1 h |
| Throttling | thermal state above 1.5 (serious or worse) | 1 min | none | 1 h |
| CPU hot | CPU temperature above 90 °C | 5 min | none | 1 h |
| Swap large | swap above 8 GB | 10 min | none | 6 h |

All five are on until you change them.

## Editing rules

In the main window, **Alerts** (⌘9; see [[Main window]]):

- **Rules** lists every rule with a switch, its name, the rule as a sentence ("When CPU is above 6.4 cores busy for at least 5 m; but not 22:00–07:00, at most once every 1 h 0 m.") and its replay over the last 7 days. A switch takes effect at once.
- Click a rule to edit it, or **New rule** to add one (it starts as CPU above 4 cores busy for 5 minutes).
- The **Editor**: a name; **When** (the subject); **is** above or below, the threshold and its unit; **for at least** (1 to 240 minutes); **Then** "notify, and mark it on the Timeline"; **But not** **between** (quiet hours, 22:00–07:00 when first ticked, adjustable by the hour); **At most every** (15 minutes to 24 hours, in 15-minute steps). **Save and replay** saves the rule and replays it; **Delete** removes it.
- **Notification preview** shows how the notification will look, using the last firing in the replay, or the rule itself when it would not have fired.

Each firing posts a notification and writes an **alert** marker into the recorded history, at the time it fired, named by the notification's title. The Timeline draws it with its other events (app launches, thermal-state changes, clock changes, CPU spikes and findings). No marker is written when history recording is off.

The rules are kept in the app's defaults (`alerts.rules`), so they travel with the settings export ([Receipts, Share and Export](Receipts-Share-and-Export)).

## Replay over history

Each enabled rule shows "would have fired *n* times in the last 7 days" (or "would not have fired…", or "no history recorded in the last 7 days"), with how much was recorded when less than about 90% of the week was. The replay uses the same evaluator as the live check, from a fresh state. It runs when the Alerts area opens and when a rule is saved; nothing replays while the area is closed.

### The `alerts` command

```
sightglass alerts [--rules <file.json>] [--days <n>] [--at <time>] [--db <path>] [--json]
```

| Option | Default | Meaning |
|---|---|---|
| `--rules <file.json>` | the built-in example rules | A JSON array of alert rules |
| `--days <n>` | 7 | Days to replay, up to 90 |
| `--at <time>` | now | Replay up to this ISO 8601 time |
| `--db <path>` | the app's file | Read another history file |
| `--json` | | `evaluatedAt`, `rulesSource`, and per rule its `rule`, `range`, `firings`, `coveredSeconds` and `coarseSteps` |

The built-in example rules are the five above, with longer names ("CPU above 80% of all cores for 5 minutes" and so on); the command does not read the rules saved in the app. For each enabled rule the text output says "would have fired *n* times (*recorded time* recorded)", lists up to ten firings with their time, level, highest (or lowest) level and how long it held, and notes how many steps were judged on history coarser than one minute (older owner history is kept at 5 minutes).

The easiest way to write a rules file is to start from the `rule` objects that `sightglass alerts --json` prints. Every field except `quietHours` is required. Example (values for an 8-core Mac):

```json
[
  {
    "id": "cpu-busy",
    "name": "CPU busy",
    "subject": { "series": { "_0": { "key": "cpu.total", "kind": 0, "unit": 0 } } },
    "comparison": "above",
    "threshold": 6.4,
    "duration": 300,
    "quietHours": { "startMinute": 1320, "endMinute": 420 },
    "minimumInterval": 3600,
    "enabled": true
  }
]
```

`threshold` is in the subject's own units (cores busy here; bytes for memory and swap; °C; watts), `duration` and `minimumInterval` are seconds, and quiet hours are minutes of the local day. See [[Command-line tool]].

## Notifications

| Kind | When | Title | Body | Turned off by |
|---|---|---|---|---|
| Alert rule | Checked once a minute (10 s after each minute ends, so samples still being written are in); one notification per firing | the rule's name | the firing's numbers, for example "level … · highest … · held for …" | the rule's switch |
| Critical finding | Checked every 5 minutes; once per finding (a finding keeps its identity while its episode continues, and posted ones are remembered across launches) | "*Rule*: *subject*", for example "Memory pressure: This Mac" | the finding's sentence | **Notify for critical findings** in Insights (on by default), or that rule's switch there |
| Provider incident | While **Provider status** is on in the AI panel, status pages are read every 5 minutes; once per incident (the last 500 are remembered across launches) | "*Provider*: *incident*" | its status and impact | **Notify on incidents** under **Provider status** (on by default), or turning **Provider status** off |
| App updates | After an automatic check of Packages › Updates (at most every six hours, with a source switched on); one notification for the updates not announced before | "*n* app updates available" | up to three app names | **Notify me when updates are found** in Packages › Updates (off by default); see [[Updates]] |

- Only three rules can produce a critical finding: **Memory pressure** at critical, **Thermal throttling** at critical, and **Disk filling** within a day ([[Insights and Why]]).
- The alert and finding checks run in the background whether or not the window is open, as long as the app records history (it does unless started with `--no-history`). With no rule enabled the alert check reads nothing.
- When provider status is first switched on, incidents already open are recorded without a notification, so you do not get a backlog. Provider status is off by default; it contacts the providers' public status pages ([[AI]], [[Privacy and permissions]]).

## The Notifications permission

macOS asks once whether Sightglass may post notifications. Sightglass asks at the moment of need:

- In the Alerts area, while any rule is on, a prompt appears above the rules ("Alerts", "To tell you when something needs attention.") with **Allow** and **Not now**. **Allow** shows macOS's own prompt. **Not now** is remembered and Sightglass does not ask again by itself.
- If you never answered, the first notification Sightglass tries to post makes macOS ask.
- Settings › **Notifications** › **Permission** shows the state:

| State | Shown |
|---|---|
| Not asked | "Not asked yet" and **Allow…** |
| Allowed | "Allowed" |
| Refused (in the prompt or later in System Settings) | "Off in System Settings" and **Open System Settings**, which opens the Notifications pane |
| Run outside an app bundle (a development build, which cannot post notifications) | "Not asked yet" with **Allow…** disabled |
| Unknown to Sightglass | the reason, "Unknown notification state" |

Under the state, one sentence says what it means, for example "Allow notifications so your alert rules and critical findings can tell you when something needs attention."


Refused notifications are not queued: a firing while notifications are refused is not shown later. See [[Privacy and permissions]].
