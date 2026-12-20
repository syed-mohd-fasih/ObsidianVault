---
title: Device Spec
type: spec
status: draft
---

# Device Spec

The top-level physical definition of the device. Locked parts come from [[Decisions]] (D1–D4). Component choices live in [[Compute Module]] and [[Paper Spec]].

## Envelope (D4)

| | Value | Notes |
|---|---|---|
| Footprint | **164.6 × 75.6 mm** | Huawei Nova 11i as **preferred** reference, not locked (D24). Corners rounded as needed |
| Thickness | **~10–11 mm** target | The Nova 11i is 8.6 mm, too thin for a module stack |
| Layout | Battery **beside** the board stack, not under it | Stacking adds thickness. Side-by-side costs area instead |

**Why thickness matters so much:** in a phone, the "stack" is display + board + connector + module + shielding/thermal + back cover, all on top of each other. Every connector mating height and every board thickness adds up. A swappable module adds a connector pair and a second board where a normal phone has one board with the SoC soldered on. That's where the extra ~2 mm goes.

**Interior width is the tightest number.** 75.6 mm outside minus walls and display border leaves roughly 70 mm or less inside #verify. Any compute module has to fit that width or be rotated to run along the length. See [[Compute Module#Fit risk]].

## Swappable parts (D2)

Service-swappable means power off, remove screws, unplug connectors and swap. There's no hot-swap and no glue.

| Part | Attachment | Why it's swappable |
|---|---|---|
| Compute module (SoC + RAM) | Module connector, screwed | Main upgrade path, Framework-mainboard style |
| Modem | Small daughterboard (FPC/board-to-board, screwed). M.2 is an option to evaluate | Bands and carriers differ by region. Modems age |
| Battery | Pull tab or clips | Wears out first |
| Display | Screws + FPC | Breaks most often |
| Cameras | Small FPC modules | Upgradeable, and the cameras you'd want vary |
| USB-C port | Own daughterboard | It's the dock/desktop link **and** a mechanical wear part |

**FPC / board-to-board (B2B), for the record:** an FPC is a flexible printed cable (the thin ribbon in every phone). A B2B connector is a tiny two-part connector that snaps two boards together face to face. Both are much thinner than an M.2 slot, which is why the modem prefers them.

## Not decided yet
- Sensors, speakers, mic, vibration motor, buttons, SIM/eSIM, antennas. See [[Paper Spec]].
- Charging path and power budget. See [[Paper Spec#Battery and power]].
