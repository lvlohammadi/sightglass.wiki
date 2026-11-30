# Panel: Power and heat

The Power and heat panel shows the battery, the whole machine's power draw, the temperatures and fans, and which apps use the most energy. Fan speed is shown, never changed: nothing in Sightglass writes to the SMC. This page goes through the panel section by section and says where every figure comes from.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-power-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-power-light.jpg" width="420" alt="The Power and heat panel">
</picture>

## Layout

From top to bottom:

1. **Header**: "Power and heat", a subtitle ("On power adapter" or "On battery" when a battery is present, and "thermal state …"), the pin and "Open Power and heat in the main window".
2. Optional sections, in this order by default: **Battery**, **Graph** (titled "System power"), **Temperatures**, **Apps and processes** (titled "Using energy"). Each can be hidden or moved in Settings › Menu bar › Module panels ([[Customising the panel]]).
3. **Footer**: the range control (Live, 1 h, 6 h, 24 h, 7 d) and "Low Power Mode on" or "Low Power Mode off". The panel has no own-cost line.

## Battery

Shown only on a Mac with a battery.

- A ring at the charge level, the percentage inside and a bolt while charging. While charging, a brighter band steps around the ring once per sample (not under Reduce Motion). The ring turns amber below 20% when not charging.
- Beside it: "≈ … left" on battery, "≈ … to full" while charging, or "Charging", "Charged" or "On battery" when the battery has not estimated a time.
- **Health · cycles**: the battery's maximum capacity and its cycle count.
- **Adapter**: the adapter's rated watts (its name on hover), "Not connected" when the battery reports no adapter, or a dash.

## System power

The title line carries the system power now. Under it, a graph of system power over the range (Live and 1 h from the in-memory history, 6 h to 7 d from the recorded history), with activity strips per owner on 1 h. Under the graph, a card of three rows that are always a dash:

| Row | Reason shown |
|---|---|
| CPU power | "macOS 27 does not report CPU power to apps on this chip" |
| GPU power | "Not read yet: the GPU energy counter works on this chip but is not wired in" |
| Memory power | "macOS 27 does not report memory power to apps on this chip" |

## Temperatures

The title line shows the fans ("Fans 1,200 · 1,250 rpm", "No fans" on a fanless Mac, or "Fans —"); its tooltip says "Fan speed is read only; Sightglass never changes it." Then one row per sensor group, each with a heat strip (a cool-to-hot track with a marker) and the reading:

| Row | What it is |
|---|---|
| Performance cores | Mean of the performance-core sensors. |
| Efficiency cores | Mean of the efficiency-core sensors. |
| Hottest core sensor | The single hottest core sensor, so a hot spot is not hidden by the mean. |
| GPU | Mean of the GPU sensors. |
| SSD | The SSD's own sensor. |
| Battery | The hottest battery sensor. |

A reading of 60 °C or more is drawn in the power hue. Rows appear only for sensors that answered with a plausible value (above 10 °C and below 120 °C). With no sensor read, the section shows the reason or "Reading the sensors…".

## Using energy

The owner list, with **Apps | Processes** and **All ›** (opens Power and heat in the main window). Up to four rows (three in Compact density), each with the owner's power, a share bar, its share of system power as a percentage chip, and a one-minute trend; the tooltip says "CPU energy of this owner's processes". Clicking a row opens it to its processes.

- **Rest of the system**: "System power that no row above accounts for: display, GPU, memory, and processes Sightglass cannot read."
- **Battery cost** (only on battery): each owner with the battery time its draw is costing, "≈ 38 min" for example. It is hidden on mains power, or when system power or the battery's time estimate is unavailable.

## Figures

| Figure | Meaning | Source |
|---|---|---|
| Battery charge | % of full charge, whole percent. | `IOPSCopyPowerSourcesInfo`: current ÷ max capacity (`SystemBatterySource`). |
| Time left, time to full | The battery's own estimate, always shown with ≈. | `IOPSCopyPowerSourcesInfo`. |
| Health | % of design capacity, as System Settings shows "Maximum Capacity". Read at most once an hour. An estimate (NominalChargeCapacity ÷ DesignCapacity) if that read fails. | `system_profiler SPPowerDataType -json` |
| Cycles | Charge cycle count. | `AppleSmartBattery` |
| Adapter | Rated watts of the connected adapter. | `AppleSmartBattery` `AdapterDetails` |
| System power | Watts for the whole machine (SoC, memory, display, storage), updated about once a second; one decimal from 1 W, whole mW below. An **estimate** (≈) when the SMC read fails and the battery gauge's 60-second average is used instead. | SMC key `PSTR`; fallback `PowerTelemetryData.SystemLoad`. |
| CPU, GPU, memory power | Always unavailable (—): IOReport's CPU, Neural Engine and DRAM energy channels did not move under load on macOS 27; the GPU energy counter works but is not wired in. | [capabilities](https://github.com/lvlohammadi/sightglass/blob/main/docs/capabilities.md) |
| Temperatures | °C, whole degree; read every 5 s while a view is open. Marked ≈ on chips other than M3 Pro, the only chip whose sensor keys were checked on hardware. | SMC `Tp*` (performance cores), `Te*` (efficiency cores), `Tg*` (GPU), `TB*T` (battery); the SSD from the HID sensor "NAND CH0 temp". |
| Fan speed | Revolutions per minute, whole rpm; read only. | SMC `FNum` and `F<n>Ac`. |
| Thermal state | nominal, fair, serious, critical. | `ProcessInfo.thermalState` |
| Low Power Mode | On or off. | `ProcessInfo.isLowPowerModeEnabled` |
| Owner energy | Watts: the energy the kernel charges to the CPU cores that ran the owner's processes, between two process sweeps (every 2 s while a view is open). No GPU, display or memory. One busy performance core is about 4 W; a lightly used efficiency core a few mW. | `proc_pid_rusage` `ri_energy_nj` |
| Share chip | Owner watts ÷ system power. | Calculated. |
| Rest of the system | System power minus the listed owners. | Calculated. |
| Battery cost | With battery time T at system power P, an owner drawing p costs T·p ÷ (P − p): how much longer the battery would last without it. Always an estimate. | Calculated (`BatteryImpact`). |

Not tested yet ([capabilities](https://github.com/lvlohammadi/sightglass/blob/main/docs/capabilities.md)): anything on battery power (discharge figures, time to empty), thermal states other than nominal, and any chip other than M3 Pro. Definitions: [docs/ARCHITECTURE.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/ARCHITECTURE.md#definitions-of-every-number).
