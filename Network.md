# Network

How Sightglass measures network traffic per app and per site, the privacy settings for site history, connection quality probes, the speed test, the public address lookup, link details and VPN or tunnel detection. Nothing here sends anything off the Mac except the speed test (only when you run it), the quality probes to your router, a public quality target and a DNS test host (each off until you set one), and the public address lookup (off by default).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-network-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/area-network-light.jpg" width="720" alt="The Network area">
</picture>

In the app this is the **Network** area in the main window's **Work** group (⌘8) and the [Network panel](Panel-Network). On the command line it is `sightglass net` (see [[Command-line tool]]). The code is in [`Sources/SightglassNetwork`](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassNetwork).

## When it reads

The Network panel and area read in full only while one of them is open. While open they refresh every 2 seconds; link details and tunnel state are read every 15th refresh (about every 30 s), a quality round runs every 2nd refresh (about every 4 s), and the Today, Week and Month totals are recomputed every 5th refresh. When the last network view closes, those reads stop.

While history recording is on and no network view is open, the app still reads the traffic counters and flows every 10 seconds, so that per-app traffic can be recorded (see below). It sends nothing: no probe, lookup or test runs for this.

Separately, a low-rate quality recorder probes for history all the time; see [Quality, recorded](#quality-recorded) below.

## Per-app and per-site traffic

### How it is measured

Two sources are combined:

| Source | What it gives | Covers |
|---|---|---|
| Interface counters (the interface MIB) | bytes in and out per interface, including packet headers | all traffic on the Mac |
| The kernel's network statistics (the private `NetworkStatistics` framework, read in-process without root) | payload bytes per connection (flow), with the process at each end | TCP and UDP flows of processes run by **your user** |

Each flow is charged to its process and then to that process's owner (an app with its helpers, an agent session, a container runtime, a model server), using the same owner table as the rest of Sightglass. A flow that opens and closes between two polls is still counted once, with its final counters.

What the flow source does not cover: other users' and root's processes; flows carried by Network.framework's own user-space stack; QUIC as a separate kind. The difference between the interface counters and the attributed flows is shown as **not attributed** in the **Interfaces** card (and as the unattributed remainder in `sightglass net`), never hidden.

### Sites

A site is the remote address of a flow. The statistics interface gives no host names to an unprivileged process, and Sightglass never uses reverse DNS or looks names up to label traffic. A site is shown by name only when the name is known on this Mac: an entry in `/etc/hosts`, or a name Sightglass itself resolved to that exact address (the DNS test host or the quality target). Otherwise the address is shown, with a role where one is known: "(router)", "(DNS server)", "(this Mac)", "(tunnel server)" (an estimate), or "(stand-in address from the tunnel app)". Site names never leave the Mac.

**Group by domain** (Sites view) groups host names under their registrable domain ("www.example.co.uk" → "example.co.uk"), using a built-in list of public suffixes; the group label is marked ≈.

### Views and ranges

The traffic explorer has three views, **Apps**, **Sites** and **Connections**, and four ranges, **Live**, **Today**, **Week** and **Month**. Opening an app row shows its sites; opening a site row shows the apps that used it. The default scope is external traffic: everything except loopback. With a tunnel up, tunnelled bytes are counted on the tunnel and again, wrapped, on the physical interface (charged to the tunnel app there). The **Usage** card gives Today, Week and Month per physical interface, from the interface counters.

Per-app and per-site totals are kept in memory by the running app (one-minute buckets for the last day, hourly buckets before that, up to 40 days). While history recording is on:

- each closed minute of per-app traffic (bytes received and sent, per owner) is written to the history file with the other per-owner figures, so the **Network traffic** insight can fire and owner receipts show **Transferred**;
- the per-app and per-site traffic history is saved to `~/Library/Application Support/Sightglass/network-traffic.json` every five minutes and when recording stops, and read back at launch, so the totals survive a restart. Before saving, the **Site history** choice is applied. Each bucket keeps its 40 busiest site rows; the rest of an app's traffic in that bucket is saved as "Site not recorded", so app totals stay exact.

Whole-Mac network in and out are recorded in history with the other vitals; see [[History and Rewind]].

**Per-app network on owners.** Each owner's received plus sent rate is put on the engine's owner with the same key (`OwnerNetwork`), so the Apps area's Network column, the owner tables and the Lens show it beside CPU, memory and energy. An owner with no flows in a current sample used none (0, measured). With no current sample (the network feed reads only while a view shows network) the figure is a dash that says why. The Apps area keeps the feed running while it is visible.

**Usage card.** The Today, Week and Month totals in the panel and area show Week only once recording reaches before today, and Month only once it reaches before this week. The per-interface split is shown only when more than one interface carried traffic.

### Privacy settings

The privacy controls are at the bottom of the **Network** area:

| Control | Choices | Default in the app | Effect |
|---|---|---|---|
| **Site history** | **Off**, **24 h**, **7 days**, **30 days** | 24 h | How long per-site detail is kept. Off: sites are shown live but never kept. Older site detail becomes "not recorded"; totals stay. |
| **Clear sites** | button | | Forgets all per-site detail now; totals stay |
| **Exclude** / **Include** (on each app row in the Apps view) | per app | nothing excluded | An excluded app's bytes are still counted, under one "Excluded apps" row with no sites, so the totals still add up |

The area shows how many apps are excluded. The site history choice and the excluded apps are kept in the app's defaults (`network.privacy.v1`), restored at launch, and carried by the settings export.

## Quality

Quality is latency, jitter and loss over ICMP echo probes, sent through an unprivileged datagram socket (no root needed) with a 2-second timeout per probe.

| Probe | In the app | On the command line |
|---|---|---|
| Router | probed every round while a network view is open, and by the history recorder at its own low rate | on by default; `--no-router` turns it off |
| Public target | off until you enter a **Public target** (an address or a name) in the Network area; then probed every round beside the router. Remembered across launches (`network.qualityTarget.v1`) | only with `--target <host>`; none otherwise |
| DNS lookup time | off until you enter a **DNS test host** in the Network area | `--dns <host>` |

The defaults in the quality module ([`Quality.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassNetwork/Quality/Quality.swift)) are: every probe off, one round every 5 seconds when on, and **paused while Low Power Mode is on** ("Paused while Low Power Mode is on"). The app keeps the pause; the last 720 rounds are kept. `sightglass net quality` runs 10 rounds one second apart by default (`--rounds`, `--every`).

| Figure | Meaning |
|---|---|
| Latency | median round trip |
| Jitter | mean absolute difference between consecutive round trips (RFC 3550, without smoothing) |
| Loss | share of probes with no reply |
| DNS | median lookup time of the DNS test host |

A rating is given beside the numbers: **poor** at 5% loss or more, a median over 150 ms or jitter over 50 ms; **fair** at any loss, a median over 60 ms or jitter over 20 ms; **good** otherwise; **down** when nothing came back. A drop is two consecutive lost probes to the public target; whether the router still answered during it tells a local problem from one past the router. Drops need a public target: in the app, set one in the Network area; on the command line, pass `--target <host>`.

When the route to the public target goes through a tunnel, the report says so: the tunnel app may answer locally, so the figure is not internet latency. In the app the **Quality** card then shows the target's figure as an estimate, with the hint "Routed through a tunnel: the tunnel app may answer itself".

With a public target set, the Quality card shows an **Internet** row (median round trip and loss); without one the Network area shows "Off" with "Set a public target in the Network window". Under the two fields the area notes "Probes go out of this Mac every few seconds while Sightglass is open".

## Quality, recorded

Besides the probes that run while a network view is open, a recorder started with history recording at launch probes all the time at a low rate: one round every 60 s in Efficient, 30 s in Balanced and 15 s in Detailed, paused in Low Power Mode ([`QualityRecorder.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Features/Quality/QualityRecorder.swift)). It runs only the probes you allowed: the router (local) always, the public target and the DNS host only when set in the Network area.

Each round is written to history as `quality.router` and `quality.internet` (round trips in microseconds) and `quality.loss` (0 or 1 per round to the public target, so a bucket's average is the loss fraction). A probe with no reply is a loss, never a 0 ms latency. Each drop, once it ends, becomes a marker on the Timeline ("Internet dropped for … · router answered" or "router did not answer").

The **Poor internet quality** finding (`poor-internet`) fires after 10 minutes or more in which loss to your public target is 5% or more or its round trip is 150 ms or more. Without a public target there is nothing for it to read. See [[Insights and Why]].

## Speed test

The speed test runs the system's own `networkQuality` tool (`/usr/bin/networkQuality -c`). It loads the connection for about 15 seconds and sends real traffic to Apple's servers, so it **runs only when you ask**: **Run test** on the Speed card, or `sightglass net speedtest`. Nothing schedules it.

It reports download and upload throughput, responsiveness (round trips per minute under load), idle round-trip time, the interface and the server. When the tool reports a proxy in the path, or the loopback interface, a note says the numbers include the proxy. The app keeps the last 10 results while it runs; the card shows the link rate beside them. `sightglass net speedtest --interface <name>` binds the test to one interface.

## Public address lookup

Off by default. Your public address is only known to a service outside the Mac, so Sightglass asks one only after you switch on **Public address lookup** and pick a service under **Lookup** in the **Public address** card:

| Choice | URL called |
|---|---|
| ipinfo.io | `https://ipinfo.io/json` |
| ipapi.co | `https://ipapi.co/json/` |
| ifconfig.co | `https://ifconfig.co/json` |
| **Custom URL** | the http or https URL you type; it must answer a GET with JSON |

Only the chosen URL is called: when you choose it, and again while the Network area is open if the last answer is older than 10 minutes. The request uses no cache and stores no cookies. The card shows the address, place and operator as the service reports them, all marked ≈. The choice is remembered across launches.

There is one switch for this, shown in three places: the **Public address** card, Settings › Privacy › **Connections** › **Public address lookup**, and the first-run screen. All three read and write the same stored value (`outbound.publicAddress`). An earlier build's own switch (`network.publicAddress.enabled.v1`) is adopted once and removed. See [[Privacy and permissions]].

## Link details

The **Link** card reads local configuration only; nothing goes on the network.

| Row | Source |
|---|---|
| Network | the Wi-Fi network name; **needs Location permission** (see below) |
| Signal | RSSI in dBm, with the noise floor |
| Channel | channel, band (2.4, 5 or 6 GHz) and width |
| Security | the Wi-Fi security type |
| Ethernet interfaces | link speed as the driver reports it |
| Link rate | Wi-Fi: CoreWLAN's transmit rate; otherwise the driver's rate |
| Address | the primary interface's addresses |
| Router | the primary IPv4 service's router |
| DNS | the resolvers ordinary lookups go to |
| Tunnel | see below |

macOS hands the Wi-Fi network name only to apps with Location access. Sightglass asks for it at the moment of need (in the Network panel), and Settings › Privacy › **Permissions** has a **Wi-Fi network name** row that shows its state ("macOS shows the network name only to apps with Location access. Your location is not read."). Without it the name is a dash with the reason "The network name needs Location permission".

## Tunnel and VPN detection

Every Mac has several idle `utun` interfaces, so Sightglass never decides from interface names alone. It reads:

- the routing table, asking where a spread of internet addresses would be sent, to tell a full tunnel (every tested destination goes through it) from a split tunnel (only some networks);
- the VPN services configured in System Settings and their status (connected, connecting, and so on);
- up, point-to-point interfaces and the primary interface;
- which of your processes holds each tunnel's control socket (the tunnel app); other users' processes cannot be read.

The result is labelled an estimate, with the reason in plain words. With a full tunnel active, the Sites view notes "≈ Sites via <name>", because apps' sites become stand-in addresses or the tunnel server; the tunnel app's busiest remote address is labelled as the tunnel server.

## Command line

| Command | What it does |
|---|---|
| `sightglass net` | link, tunnel, rate per interface, top apps and the unattributed remainder |
| `sightglass net apps` | by app, with each app's sites |
| `sightglass net sites` | by site, with the apps that used it (`--group-domains` groups by registrable domain, marked ≈) |
| `sightglass net connections` | one row per connection (flow) |
| `sightglass net quality` | latency, jitter and loss to the router and a target you name; DNS lookup time |
| `sightglass net speedtest` | runs `networkQuality` now (about 15 s; loads the connection) |
| `sightglass net verify` | checks the module against `netstat`, `nettop`, `ping` and the system configuration |

Options and examples are on [[Command-line tool]].

## Related pages

- [Network panel](Panel-Network)
- [[Privacy and permissions]]
- [[Accuracy]]
- [[Settings reference]]
