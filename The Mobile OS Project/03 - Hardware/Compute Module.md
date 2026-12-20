---
title: Compute Module
type: spec
status: draft
---

# Compute Module

The swappable SoC + RAM board. It's the main upgrade path (D2) and is built on **MNT Research's open processor-module ecosystem** (D3). My own work is the phone-shaped **carrier board** it plugs into.

## Why a module plus a carrier board?

A normal phone solders the SoC directly onto one main board. Splitting it means:
- **Module:** SoC, RAM, power regulation for the SoC, and sometimes storage. This is the hard, dense, high-speed part (the RAM traces alone need careful impedance-controlled routing).
- **Carrier board:** everything phone-specific. Display connector, modem, battery charging, USB-C, cameras, sensors.

So I never have to design the hardest part of the board, and upgrading means swapping the module, not the phone. The laptop equivalent is Framework's swappable mainboard. MNT does it for their Reform laptops.

## MNT ecosystem

MNT is the **socket**, not the chip (D12). Modules share a 200-pin SO-DIMM edge connector and pinout, also used by MNT Reform Next ([cnx-software](https://www.cnx-software.com/2024/12/31/mnt-reform-next-open-source-rk3588-modular-12-5-inch-laptop/)). The full module list is on [MNT's modularity page](https://mntre.com/modularity.html): i.MX8MQ, i.MX8M Plus, RCM4 (A311D / Raspberry Pi CM4), LS1028A, RKX7, RCORE RK3588, **Quasar QCS6490**.

## Leading candidate: MNT Quasar (QCS6490), checked 2026-12-20

Sources: [shop page](https://shop.mntre.com/products/mnt-quasar-6490-processor-module), [modularity table](https://mntre.com/modularity.html), MNT updates [Feb](https://mntre.com/media/reform_md/2026-02-28-feb-update.html) / [Mar](https://mntre.com/media/reform_md/2026-03-31-march-update.html) / [Jul 2026](https://mntre.com/media/reform_md/2026-07-31-july-update.html). The source repo (https://source.mnt.re/reform/reform-qcs6490) couldn't be fetched, so KiCad details are unread.

- **What's inside:** a Thundercomm **TurboX C6490P** SoM on an MNT adapter board to the 200-pin SO-DIMM connector. Open KiCad sources "except insides of TurboX C6490P". Schematics partial.
- **Specs:** Kryo 670 (8 cores). Adreno 643 (OpenGL 4.6, Vulkan 1.4). **8 GB LPDDR4x + 128 GB UFS 2.2**, the only config offered.
- **Display:**
  - **1× MIPI-DSI** (internal panel)
  - **1× DisplayPort on FPC for USB-C Alt Mode** (needs Pocket Reform Mainboard 2.0)
  - dual display: yes
  - no HDMI, no eDP

  So the USB-C dock path exists natively, and MB 2.0 is an open reference for the Alt Mode circuit.
- **Wireless:** **no Wi-Fi, Bluetooth or modem on the module.** MNT uses an M.2 Intel AX210 on the carrier. Exposes PCIe 2.0 (Pocket Reform uses one lane for NVMe, one for Wi-Fi).
- **Price/stock:** **€749.** Beta in Feb 2026. The first batch of 50 went into production on 2026-07-23 and was "running out quickly", with the next batch "probably months" away. #verify stock as of now
- **Upgrade path:** a **QCS8550** Quasar was tested in Reform Next (Mar 2026), still in development. QCS8750 isn't mentioned by MNT, only by the repo description. #verify
- **Firmware:** Qualcomm signed blobs (accepted, D12).

## Power (estimates from MNT's claims, not measurements)

MNT says the Pocket Reform with Quasar gets "up to 5h of browsing on Wi-Fi" and "up to 24h of sleep". The Pocket Reform battery is 2 × 3.7 V 4000 mAh ≈ **30 Wh** ([handbook](https://mntre.com/documentation/pocket-reform-handbook.pdf), [Hackster](https://hackster.io/news/mnt-s-pocket-reform-highly-open-netbook-edges-closer-to-launch-receives-finalized-specifications-04d76538512b)). So:

| State | Pocket Reform whole system | Same draw on a ~19 Wh phone battery (Nova 11i: 5000 mAh) |
|---|---|---|
| Browsing | ~6 W | ~3 h |
| Suspend | **~1.25 W** | **~15 h** |

- The browsing figure includes a 7" screen, a keyboard, a laptop Wi-Fi card and MNT's system controller. A phone would draw less, so ~3–5 h of screen-on time is a plausible guess. #verify
- **Suspend is the real red flag.** Phones idle at a small fraction of a watt, so a phone that's dead overnight is unusable. The same chip family lasts days on standby in the Fairphone 5 under Android, which means the **silicon can do it and mainline power management can't yet**. This is the predicted battery gap, now with a number. It's also where our kernel patches matter most ([[Kernel Strategy]]).
- No TDP, idle-draw or thermal figures are published. MNT says it "doesn't get too hot".

## Selection criteria

In priority order:

1. **Mainline Linux support** (upstream kernel + device tree, no vendor BSP kernel)
2. **GPU with a mainline Mesa driver** (desktop + Android apps, D8)
3. **Mobile-class power** (passively cooled in 10–11 mm)
4. **Display-out path**: native DP for USB-C DP Alt Mode, or a bridge chip
5. **MIPI DSI** for the internal panel
6. **Physical fit** (see [[#Fit risk]])
7. **Availability** for the dev setup (roadmap step 5)

## Candidates

| Module | GPU / Mesa | Native DP? | Power class | Role |
|---|---|---|---|---|
| **MNT Quasar QCS6490** | Adreno 643 / freedreno, turnip | **Yes**, DP on FPC for USB-C Alt Mode | Phone-class (suspend immature on mainline) | **Leading**. €749 |
| i.MX8M Plus | GC7000UL / etnaviv | No (HDMI, DSI, LVDS) | Low | Mature fallback. Weak GPU, DP needs a bridge |
| RCORE RK3588 | Mali-G610 / panthor | Yes | Higher (tablet/SBC) | Desktop-power option. Power and thermals questionable in a phone |
| A311D (via RCM4) | Mali-G52 / panfrost | No | Medium | Unlikely. Adapter adds thickness |

> [!question] Open
> - Quasar's power draw and thermals in a phone enclosure (it was designed for laptops). #verify
> - Next batch timing and price.

## Performance: what to expect

Rough comparisons, not benchmarks. #verify with real numbers before choosing.

| Module | Roughly equivalent phone chip | Class |
|---|---|---|
| Quasar QCS6490 | Snapdragon 778G (2021) | Upper mid-range |
| Quasar QCS8550 | Snapdragon 8 Gen 2 (2023) | Former flagship |
| Quasar QCS8750 | Snapdragon 8 Elite (2024) | Recent flagship |

- **CPU:** open-source software costs nothing here. Same silicon, same speed. QCS6490 is roughly in the league of the MateBook's i3-10110U, probably faster multi-core. #verify
- **GPU:** freedreno/turnip are competitive with Qualcomm's own driver in many workloads.
- **Where we'll trail flagships:** battery life (mainline power management tuning), cameras (closed image processing on Android, libcamera far behind), and UI smoothness at first. Compiler flags don't fix these. Driver and tuning work does.
- **The upgrade path closes the CPU/GPU gap over time** through pin-compatible modules, without replacing the phone.

## Fit risk

**Pushback, flagged honestly:** MNT modules were designed for laptops, where thickness and width are generous. A SO-DIMM-format module is ~67.6 mm wide #verify, against a phone interior of roughly ≤70 mm (see [[Device Spec#Envelope (D4)]]). The connector's mating height also adds directly to the 10–11 mm stack.

This doesn't break D3, but it's the first thing the FreeCAD virtual chassis (roadmap step 3) must prove or disprove. If a laptop module can't fit, the options are:
- a smaller module from the same ecosystem
- **put the Thundercomm TurboX C6490P SoM (the chip inside Quasar) directly on our carrier, skipping MNT's adapter.** Thinner, but it gives up the MNT socket (would revisit D3/D12) #verify SoM size
- rotating the module along the phone's length
- raising the thickness target, or relaxing the footprint (allowed case by case, D24)

Any of these would come back to you as a decision, not be made silently.
