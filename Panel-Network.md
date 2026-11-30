# Panel: Network

The Network panel shows how fast data is moving now, the quality of the link to the router, a speed test on request, which apps and sites use the network, usage totals and the interface details. Its probes and link details are read only while this panel (or the Network area of the main window) is open; per-app flows are also read every 10 seconds while history recording is on (see [[Network]]). See [[Network]] for the main window's Network area.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-network-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-network-light.jpg" width="420" alt="The Network panel">
</picture>

## Layout

From top to bottom:

1. **Header**: "Network", the primary interface's name as a subtitle (or "Offline"), the pin and "Open Network in the main window".
2. Sections, in this order by default: **Graph** (the ↓ and ↑ rates now, then download above a centre line and upload below it), **Quality and speed** (the Quality and Speed cards side by side), **Apps and processes** (titled "Who is using it": the Apps | Sites list), **Usage** (totals for today, this week and this month), **Facts** (Interface, Signal, Channel, Router, DNS, Tunnel, Public IP), **Interfaces** (up to five interfaces carrying traffic). Each can be hidden or moved in Settings › Menu bar › Module panels ([[Customising the panel]]).
3. **Footer**: the range control and the "Sightglass itself" own-cost line.

## Rates and graph

- The two large figures are the machine's total download and upload rate.
- The mirrored graph scales both halves to the larger peak. A band, "Usual download for this hour on this Mac", appears once history exists. Hover shows "↓" and the rate at that moment; click pins it, drag selects a stretch.
- Live and 1 h are drawn from the engine's in-memory history (up to 3,600 one-second samples). 6 h, 24 h and 7 d load the recorded network in and out series from the history file, like the CPU, Memory, Disk and Power panels, with the same note when the range has little or nothing recorded.

## Quality

The probe runs only while the panel is open; before its first round the card says "Probe runs while open", then "Probing".

- A rating chip: **Good**, **Fair**, **Poor** or **Down**.
- **Latency** (median round trip), **Jitter**, **Loss** and **DNS**, two by two.
- A small line of recent round trips (the last 60).
- "No drops today" or "N drops today". A drop starts at the first of two consecutive lost probes to a public target and ends at the next reply. The tooltip names the router the latency probes go to.

When a public target is set in the Network window, an **Internet** row shows its median round trip and loss (an estimate, with the hint "Routed through a tunnel: the tunnel app may answer itself", when the route goes through a tunnel). Without a target the row is not shown and no drops can be counted.

With no connection, or with Wi-Fi off, the card names the reason instead of "Probe runs while open", and **Run test** in the Speed card is disabled.

These probe rounds belong to the panel. Separately, a recorder probes once a minute in Efficient mode (every 30 s in Balanced, 15 s in Detailed) for recorded history; see [[Network]] and [[History and Rewind]].

**DNS** is "Off" until you set a DNS test host in the Network window, because a lookup sends a query to your DNS servers.

## Speed

- **Run test** runs macOS's own `networkQuality` tool (`/usr/bin/networkQuality -c`). It loads the connection for about 15 seconds and sends real traffic, so it runs only when you press the button ("Testing…" while it runs).
- ↓ and ↑ from the last result, in Mb/s, and a sparkline of the last tests (up to ten) once there are two.
- **Link**: the primary interface's link rate.
- A warning when the test went through a proxy ("Through a proxy") or the loopback interface ("Via loopback"); the tooltip explains it.

## Who is using it

The list has an **Apps | Sites** switch. Each row has the app's icon (from its bundle; a symbol only when there is none), a share bar (its share of today's total), and beside the bar the bar's own measure, the total today, with the download rate now under it. Clicking a row opens the other dimension: an app's sites, or a site's apps (up to five each).

- Totals cover external traffic today; the live rate comes from the current window.
- A name with ≈ is derived: a group of addresses under one domain, or an inferred role.
- With a full tunnel (VPN) on, a line "≈ Sites via …" warns that apps' sites become stand-in addresses or the tunnel server.
- Empty states: "Open to start", "Starting", "No traffic yet", or the reason per-app traffic is unavailable.

Host names come only from sources on this Mac: names Sightglass itself resolved to that exact address, and `/etc/hosts`. Reverse DNS is never used. See [[Privacy and permissions]].

## Usage

Totals for **Today**, **Week** and **Month**. Week is shown only once recording started before today, and Month only once it started before this week and differs from Week. The two largest interfaces are named only when more than one interface carried traffic. They are counted only while Sightglass is running; with nothing counted the card says "Counted while Sightglass is open". The tooltip on each line gives when recording started.

## Facts card

| Row | Shows |
|---|---|
| Interface | The primary interface's name and BSD name, for example "Wi-Fi (en0)", or "No default route". |
| (prompt) | When Location access is missing, a row asks for it under the title "Wi-Fi network name": macOS shows the network name only to apps with Location access; the location itself is not read. |
| Signal | Wi-Fi signal in dBm, with the noise beside it. |
| Channel | Wi-Fi channel and band. |
| Router | The default gateway's address. |
| DNS | Up to two DNS servers. |
| Tunnel | The VPN or tunnel app and its interface, "None", or a dash; always an estimate. |
| Public IP | Shown only when a public address lookup is switched on (off by default). |

## Interfaces

Up to five interfaces that are primary or carrying traffic now (the loopback interface is left out), each with a pair of bars (down over up, on a shared scale) and both rates.

## Figures

Rates are **decimal**: 1 MB/s = 10⁶ bytes per second; whole KB/s from 10 KB/s, one decimal below, and "<0.1 KB/s" for a trickle, never 0. Daily and period totals in the list and the Usage card use the binary byte formatter (1 GB = 2³⁰ bytes).

| Figure | Meaning | Source |
|---|---|---|
| Download, upload | Sum over physical interfaces of the change in their byte counters ÷ the measured time between two reads. Estimate (≈) when an interface's counter reset; dash ("Waiting for a second sample") on the first read. Tunnel bytes are not added, because they also cross a physical interface. Read every second while a panel shows it. | 64-bit counters from the `IFMIB_IFDATA` sysctl (`SystemNetworkSource`, `NetworkCalculator`). `getifaddrs` is not used: on macOS 27 it truncates counters to 32 bits. |
| Per-interface rates | The same, per interface. | Same. |
| Latency | Median round trip to the router over the kept rounds. | Unprivileged ICMP (`ICMPProbe`), one round every 4 s while open; up to 720 rounds are kept. |
| Jitter | Mean absolute difference between consecutive round trips. | Same probes. |
| Loss | Lost share of probes sent. | Same probes. |
| Rating | Down when nothing came back; Poor from 5% loss, 150 ms median or 50 ms jitter; Fair with any loss, over 60 ms median or over 20 ms jitter; otherwise Good. | `QualityStats.rating` |
| DNS | Median lookup time of the test host. | Lookups of the host you set; off until set. |
| Speed ↓ ↑ | Mb/s from the last `networkQuality` run. | `/usr/bin/networkQuality -c` JSON. |
| Link | The interface's link rate, Mb/s. | System link details. |
| App and site traffic | Bytes of open TCP and UDP flows of your own processes. Flows of root and other accounts, and flows carried by Network.framework's own user-space stack, are not seen. | The private `NetworkStatistics` framework, read in-process without root (`NStatFlowSource`). |
| Tunnel | On (with the app and interface) or off; always an estimate, never from traffic. | Routes of internet destinations, point-to-point interfaces and VPN services in System Settings (`TunnelDetector`). |
| Signal, noise, channel | dBm, channel number, band. | Wi-Fi link details (`LinkDetails`), refreshed about every 30 s while open. |

More on the probes, the speed test and site names is on [[Network]]. Definitions: [docs/ARCHITECTURE.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/ARCHITECTURE.md#definitions-of-every-number).
