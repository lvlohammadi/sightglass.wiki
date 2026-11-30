# Drive health

The Disk panel's **Drive health** section shows the internal SSD's own health log (NVMe SMART), as the drive reports it. Sightglass reads it without administrator rights. This page is true of `main` at b109a19.

Sources: [`Samplers/System/DiskHealth.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Samplers/System/DiskHealth.swift) (the reader) and [`Panel/DiskHealthSection.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Panel/DiskHealthSection.swift) (the section).

## What it shows

| Row | What it is |
|---|---|
| Chip beside the title | **Healthy**, or **Check the drive** when the drive raised a critical warning or its spare capacity is at or below its threshold |
| Warnings | Any critical warning the drive raised, in words: "Spare capacity is below the drive's threshold", "Temperature is outside the drive's limits", "Reliability is degraded by media errors", "The drive is read-only", "The volatile memory backup failed" |
| **Wear** | The drive's own estimate of how much of its rated write endurance is used. It can pass 100%; the drive keeps working |
| **Spare** | Spare capacity left, with the level below which the drive warns |
| **Temperature** | In °C. A dash when the drive does not report one |
| **Powered on** | Hours powered on, with the number of starts |
| **Written** | Data written over the drive's life, with data read beside it |
| **Unsafe shutdowns** | Count |
| **Media errors** | Count |

The drive's model name appears in the section's tooltip. Every figure is the drive's own report; Sightglass does not compute any of them. Written and read come from the drive's data-unit counters (512,000 bytes each).

## When it is read

Once when the section appears, then every ten minutes while it is on screen. Closed, it reads nothing. The figures change over days, not seconds.

## Where it appears

The section is on by default and comes last in the Disk panel. It can be hidden or moved in Settings › Menu bar › **Module panels**, like the panel's other sections. See [Disk panel](Panel-Disk) and [[Customising the panel]].

## How it is read

Sightglass asks macOS for block storage devices that say they are "NVMe SMART Capable" and reads the first one whose health log answers. It goes through the NVMe SMART plug-in in Apple's SDK (`IOKit/storage/nvme/NVMeSMARTLibExternal.h`), called from a small C shim. When no drive answers, the section shows the reason: "macOS did not list the internal drive", "No drive here reports NVMe health", or "The drive's health log could not be read (error …)".

## Limits

- Only one drive is shown: the first that answers. There is no list of drives and no choice between them.
- It has not been tried with an external drive attached, so whether an external drive could answer first is not known.
- It was read live on one Mac (an M3 Pro) only.

## Related

[Disk panel](Panel-Disk) · [[Accuracy]] · [[Privacy and permissions]]
