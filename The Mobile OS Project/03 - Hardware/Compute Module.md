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

- **What:** an open-hardware module family with Qualcomm Dragonwing chips. **QCS6490, QCS8550 and QCS8750 versions are pin-compatible** ([source repo](https://source.mnt.re/reform/reform-qcs6490)). That's an upgrade path inside the same socket, like a newer CPU on the same motherboard. #verify the 8550/8750 status
- **Chip class:** QCS6490 is the IoT sibling of the Fairphone 5's QCM6490, so it's a real phone-class chip. #verify whether QCS lacks the integrated modem (fine either way, we use a separate modem per D2)
- **GPU:** Adreno 643 on open Mesa **freedreno** (OpenGL) and **turnip** (Vulkan) ([sbcwiki](https://sbcwiki.pages.dev/docs/soc-manufacturers/qualcomm/dragonwing-6490)).
- **Mainline:** Linaro/Qualcomm upstreaming. Other QCS6490 boards (Radxa Dragon Q6A) are being upstreamed ([DTS patch](https://lkml.iu.edu/2509.3/00870.html)). MNT reports daily-driver use in Reform Next and a postmarketOS arm64 userspace running ([Feb 2026](https://mntre.com/media/reform_md/2026-02-28-feb-update.html), [Mar 2026](https://mntre.com/media/reform_md/2026-03-31-march-update.html)).
- **Availability:** beta in Feb 2026. The first batch of 50 was ordered from Thundercomm in July 2026 and was selling out. The next batch is "probably months" away ([July 2026](https://mntre.com/media/reform_md/2026-07-31-july-update.html), [shop](https://shop.mntre.com/products/mnt-quasar-6490-processor-module)). #verify price and stock before roadmap step 5
- **Firmware:** needs Qualcomm's signed closed firmware (GPU, DSP, Wi-Fi), like any phone chip. Accepted in D12.
- **Display out:** on Reform, external HDMI/DP needs adapters still in development. #verify how the QCS6490 exposes DisplayPort on the module pins (needed for USB-C DP Alt Mode)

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
| **MNT Quasar QCS6490** | Adreno 643 / freedreno, turnip | Yes, via module pins #verify | Phone-class | **Leading** |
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
- rotating the module along the phone's length
- raising the thickness target

Any of these would come back to you as a decision, not be made silently.
