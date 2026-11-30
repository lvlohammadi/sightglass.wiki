# Bluetooth batteries

Sightglass can show the battery levels of connected Bluetooth devices: keyboards, mice, trackpads and headphones, with the left, right and case levels of earbuds. It needs no permission. This page is true of `main` at b109a19.

**Not seen with a real device.** No Bluetooth device was connected while this was built and checked, so the live read returned an empty list. The parsers are tested against the real output format of `system_profiler`, with neutral device names. Levels on real hardware have not been compared with what macOS shows.

Sources: [`Samplers/System/DeviceBatteries.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassEngine/Samplers/System/DeviceBatteries.swift) (the reader) and [`Panel/Devices/DeviceBatteries.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassUI/Panel/Devices/DeviceBatteries.swift) (the view).

## Where it appears

It is off until you add it, in one of two places:

| Where | How to turn it on |
|---|---|
| **Device batteries** block in the **This Mac** panel | **Edit this panel** › **Add** › General › **Device batteries**, or Settings › Menu bar › **Panel**. See [[Customising the panel]]. |
| **Device batteries** section of the Power and heat panel | Settings › Menu bar › **Module panels** › Power and heat › tick **Device batteries**. It is the one module panel section that is off by default. See [Power and heat panel](Panel-Power-and-heat). |

## What it shows

One row per connected device: a symbol for its kind, its name, then each level it reports, for example "L 100%  R 96%  Case 52%" for earbuds. A level under 20% is drawn in the warning colour. A device that reports no level shows a dash, with "This device does not report its battery to macOS" in its tooltip. With nothing connected the block reads "No Bluetooth device with a battery is connected".

## How it is read

Two sources, merged by device name:

| Source | What it gives |
|---|---|
| IOKit: the `BatteryPercent` property of `AppleDeviceManagementHIDEventService` | The level of Apple's keyboards, mice and trackpads. The built-in keyboard and trackpad have no battery of their own and are left out. |
| `/usr/sbin/system_profiler SPBluetoothDataType -json` | Connected devices with their levels, including the left, right and case levels of headphones. |

When both sources list a device, the one with more levels wins (left, right and case over a single level). The device's kind (keyboard, mouse, trackpad, headphones, other) is guessed from the type `system_profiler` gives and from its name.

IOBluetooth is not used, because it would need the Bluetooth permission. Neither source needs a permission or an entitlement.

## Cost

Each read runs `system_profiler` once. The levels are read when the block or section appears, then once a minute while one of them is on screen. With both closed, nothing is read.

## Related

[Power and heat panel](Panel-Power-and-heat) · [[Customising the panel]] · [[Privacy and permissions]]
