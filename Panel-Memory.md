# Panel: Memory

The Memory panel shows how the Mac's unified memory is used, how much pressure it is under, swap, and which apps hold the most. This page goes through it section by section and says where every figure comes from.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-memory-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-memory-light.jpg" width="420" alt="The Memory panel">
</picture>

## Layout

From top to bottom:

1. **Header**: "Memory", the total as a subtitle ("18 GB unified memory", for example), the pin and "Open Memory in the main window".
2. **Composition ring** (always shown), with its legend and the pressure chip.
3. Optional sections, in this order by default: **Graph**, **Facts**, **Apps and processes** (titled "Holding memory"). Each can be hidden or moved in Settings › Menu bar › Module panels ([[Customising the panel]]).
4. **Footer**: the range control (Live, 1 h, 6 h, 24 h, 7 d) and the "Sightglass itself" own-cost line.

## Composition ring

- A segmented ring with four parts: **App**, **Wired**, **Compressed** and **Cached**. **Free** is the empty track. The used figure sits in the centre with "of" and the total under it.
- An outer arc in three zones (normal, warning, critical) with a marker in the current zone: memory pressure. Pressure is a state, not a number, so the marker sits mid-zone.
- A thin inner arc: swap in use as a share of the swap files. Its tooltip reads "Swap: …% of the swap files in use".
- Beside the ring, a chip (**Normal**, **Pressure**, **Critical**, or "Pressure —" when not reported) and the legend with the bytes of each part: App, Wired, Compressed, Cached, Free.

## Graph

Titled by the range ("Last two minutes", "Last hour", "Last 6 hours", "Last 24 hours", "Last 7 days"), with a legend: **In use** (memory used as a share of physical memory) and **Swap** (a dashed line, swap used on the same scale: used swap over physical memory).

- Live and 1 h come from the engine's in-memory history; 6 h, 24 h and 7 d from the recorded history.
- The band "Usual for this hour on this Mac" shows the usual range once history exists.
- On 1 h, activity strips per owner sit under the graph.
- Hover, click to pin and drag to select work as in the CPU panel ([CPU and GPU panel](Panel-CPU-and-GPU)).

## Facts

| Row | Shows |
|---|---|
| Swap used | Swap in use. When swap changes by at least 100 kB/s it adds "growing …/s" or "shrinking". |
| Compression | The compression ratio, then "… packed into …": the original size of the compressed pages and the memory they take. |
| Page-ins · page-outs | Pages read in from and written out to disk, per second. |

## Holding memory

The owner list, with a **footprint** unit hint, **Apps | Processes** and **All ›** (opens Memory in the main window). The hint's tooltip says each row is the app's physical footprint, as Activity Monitor's Memory column: its own memory plus its compressed pages. Memory two apps share is counted in both, so the rows can add up past memory in use. The hint is left out when the header has no room.

- **Apps**: up to five rows (four in Compact density), each with the owner's memory, a share bar and a one-minute trend. A chip shows growth when an owner has grown or shrunk by at least 100 MB over the last ten minutes (marks are taken once a minute; nothing shows before two minutes); the tooltip says "Change over the last N minutes". Clicking a row opens it to its processes.
- "N more apps" totals the owners left out, with a track showing their share of memory used.
- A remainder row, **Kernel and other accounts**: "Memory in use that no row above holds: the kernel, wired memory and processes Sightglass cannot read without elevated access."
- When the remainder cannot be worked out and the owners' footprints add up to more than memory in use, the remainder row is replaced by **Counted in more than one app**, showing the overlap as a negative figure ("−1.2 GB", for example). Its tooltip: rows minus this overlap equal memory in use.
- **Processes** shows single processes; on a pinned moment or a selected stretch it shows the recorded per-process history.

## Figures

All memory is shown in **binary units**, as Activity Monitor does: 1 GB = 2³⁰ bytes. Every memory figure is one read, not an average.

| Figure | Meaning | Source |
|---|---|---|
| Used (centre of the ring) | App + Wired + Compressed, as Activity Monitor's "Memory Used". One decimal below 100 GB. | `host_statistics64(HOST_VM_INFO64)` × page size (`SystemMemorySource`, `MemoryCalculator`) |
| In use % (graph) | Used ÷ physical memory. | Same. |
| App | Internal pages − purgeable pages. | Same. |
| Wired | Wired pages. | Same. |
| Compressed | Pages held by the compressor. | Same. |
| Cached | External (file-backed) pages + purgeable pages. | Same. |
| Free | Free pages (vm_stat free + speculative). | Same. |
| Other | Whatever is left of physical memory after the parts above; not drawn in the ring, carried as an estimate. | Calculated. |
| Memory pressure | normal, warning, critical; a dash with the reason when macOS does not report a level. | `kern.memorystatus_vm_pressure_level` (1, 2, 4) |
| Swap used, swap size | Bytes. | `vm.swapusage` |
| Swap growth | Change in swap used ÷ measured time between two reads; shown only from 100 kB/s. | Two reads of `vm.swapusage`. |
| Compression ratio, "packed into" | Original bytes of compressed pages ÷ bytes the compressor holds. | `host_statistics64` (uncompressed pages in compressor, compressor pages). |
| Page-ins · page-outs | Pages per second between two reads; a dash on the first sample. | `host_statistics64` counters. |
| Owner memory | Physical footprint, as Activity Monitor and `footprint(1)`. Read at each process sweep (every 2 s while a view is open). | `proc_pid_rusage` `ri_phys_footprint` |
| Growth chip | Owner footprint now minus its footprint at the oldest mark, up to ten minutes back; shown from 100 MB. | Calculated in the app from the sweeps. |
| Kernel and other accounts | Memory used minus the listed owners; always an estimate. | Engine attribution. |

Only the "normal" and "warning" pressure levels were seen during the capability check; the critical level has not been seen on real hardware ([capabilities](https://github.com/lvlohammadi/sightglass/blob/main/docs/capabilities.md)). Memory per app was checked against `top` and was within 0.15% ([[Accuracy]]).
