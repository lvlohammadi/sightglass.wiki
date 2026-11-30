# Panel: Disk

The Disk panel shows the space on each volume, how fast the disks are reading and writing, and which apps are doing it. This page goes through it section by section and says where every figure comes from.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-disk-dark.jpg">
  <img src="https://raw.githubusercontent.com/lvlohammadi/sightglass/main/docs/screenshots/wiki/panel-disk-light.jpg" width="420" alt="The Disk panel">
</picture>

## Layout

From top to bottom:

1. **Header**: "Disk", a subtitle with the number of volumes and the startup disk's size ("2 volumes · startup disk 1 TB", for example), the pin and "Open Disk in the main window".
2. Optional sections, in this order by default: **Volumes**, **Activity**, **Apps and processes** (titled "Reading and writing"), **Drive health**. Each can be hidden or moved in Settings › Menu bar › Module panels ([[Customising the panel]]). The Disk panel has no fixed headline above them.
3. **Footer**: the range control (Live, 1 h, 6 h, 24 h, 7 d) and, when the sensor is read, "SSD temperature … °C". The Disk panel has no own-cost line.

## Volumes

One card per volume Finder shows (hidden volumes are skipped):

- The volume's name, an "external" chip for any volume other than the startup disk, the space free now (as `df` counts it, without purgeable space) and "free of" the total.
- A glass tank: the liquid is used space, a lighter band is purgeable space.
- A legend: "Used …", "Purgeable …" (when known) and the used share as a percentage.
- While no volume has been read yet: "Reading volume space…".

Under the cards, two one-line cards:

- **Time until full**, with an hourglass: "Full in ≈ … at the recent rate", from the insights' **Disk filling** forecast, read from recorded history when the panel opens. It is always a forecast (≈). When there is no forecast the card says why, for example "Free space is not falling; no date is projected." or "No recorded history yet."
- **Developer space you can get back**: the space held by shared caches that have a clean command plus dependency folders that can be rebuilt, as the Packages area last measured them. The tooltip splits the two. A dash ("Not measured yet: open Packages to measure") when nothing is measured. Clicking it opens Packages ([[Developer tools]]).

Then a **Findings** list can appear: open findings of the **Disk filling** and **Idle cost** rules, at most three, most severe first. Clicking one opens it in the Timeline. See [[Insights and Why]].

## Drive health

The internal SSD's NVMe health log: wear, spare, temperature, hours powered on, data written and any critical warning in words. Read when the section appears and every ten minutes while it is on screen. External drives behind a USB or Thunderbolt bridge show a reason instead. See [[Drive health]].

## Activity

The title line shows "Read …" and "· Write …" now. Under it, a mirrored graph: reads above the centre line, writes below. Live and 1 h come from the in-memory history; 6 h, 24 h and 7 d from the recorded history. Hover, click to pin and drag to select work as in the other panels.

## Reading and writing

The owner list, with **Apps | Processes** and **All ›** (opens Disk in the main window). It shows up to four rows (three in Compact density), only owners with non-zero disk activity, each with read + write per second, a share bar and a one-minute trend. With nothing measured yet it says "Measuring…". Clicking a row opens it to its processes. There is no remainder row in this list.

## Figures

Storage is shown in **decimal units**, as Finder: 1 GB = 10⁹ bytes. Rates are decimal too (1 MB/s = 10⁶ bytes per second).

| Figure | Meaning | Source |
|---|---|---|
| Total | The volume's capacity. | `volumeTotalCapacity` (`SystemDiskSpaceSource`) |
| Free | Free now, as `df` counts it (purgeable space not included). The CLI, the Disk panel and Insights say it one way: "free 28.0 GB · ≈ 6.9 GB more can be purged". | `volumeAvailableCapacity`. Space is read on the 30 s tier. |
| Purgeable | Space macOS can free on demand. Read from `volumeAvailableCapacityForImportantUsage` at most every five minutes (it costs 7 to 30 ms). Between reads it is carried forward as an **estimate**: when free space has grown, that growth is taken to be space macOS purged and is subtracted. A dash when macOS does not report it for the volume. | `volumeAvailableCapacityForImportantUsage` − `volumeAvailableCapacity` |
| Used | Total − (free + purgeable), so purgeable space is not counted as used. | Calculated. |
| Read, Write | Bytes per second between two reads, summed over the disks present in both samples. Read every second while a panel shows it; a dash on the first read. | `IOBlockStorageDriver` `Statistics` per disk (`SystemDiskIOSource`). The driver list is looked up once a minute. |
| Owner read + write | Bytes per second of the owner's processes between two process sweeps (every 2 s while a view is open). Only your own processes can be read without the [[Optional helper]]. | `proc_pid_rusage` `ri_diskio_bytesread` and `ri_diskio_byteswritten` |
| SSD temperature | °C, whole degree. | HID sensor service "NAND CH0 temp" (`SystemThermalSource`). |

Not tested yet: external disks ([capabilities](https://github.com/lvlohammadi/sightglass/blob/main/docs/capabilities.md)). Definitions: [docs/ARCHITECTURE.md](https://github.com/lvlohammadi/sightglass/blob/main/docs/ARCHITECTURE.md#definitions-of-every-number).
