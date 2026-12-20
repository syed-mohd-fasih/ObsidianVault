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

## MNT ecosystem (starting reference)

All of this is from memory and needs checking against MNT's docs before any decision. #verify, source: https://mntre.com and https://source.mnt.re

- MNT Reform and Pocket Reform take interchangeable processor modules. Known modules include NXP i.MX8M Plus, NXP i.MX8MQ, NXP LS1028A, Rockchip RK3588 (MNT RCORE), and Amlogic A311D / Raspberry Pi CM4 via adapters. #verify
- The module connector is a SO-DIMM-style edge connector. #verify the exact connector, pinout and mating height
- MNT's hardware is open (KiCad sources), which is what makes "adapt MNT's carrier designs" possible (roadmap step 6). #verify licence

## Selection criteria

In priority order:

1. **Mainline Linux support.** It boots an upstream kernel with an upstream device tree, not a vendor BSP kernel.
2. **GPU with a mainline Mesa driver.** Needed for a usable desktop *and* for hardware-rendered Android apps (D8).
3. **Display-out path.** The SoC needs native DisplayPort for USB-C DP Alt Mode, or else a bridge chip (see below).
4. **Internal display interface.** MIPI DSI for a phone panel.
5. **Power envelope.** Phone-class sustained power (a few watts), since we're passively cooled inside 10–11 mm.
6. **Physical fit.** It must fit the envelope (see [[#Fit risk]]).
7. **Availability.** Can I actually buy one for the dev setup (roadmap step 5)?

## Candidates (first pass, everything #verify)

| SoC | GPU / Mesa driver | Native DP out? | Power class | Notes |
|---|---|---|---|---|
| NXP i.MX8M Plus | Vivante GC7000UL / etnaviv | No (HDMI, DSI, LVDS) | Low | Excellent mainline support, weak GPU. DP Alt Mode needs an HDMI→DP bridge |
| Rockchip RK3588 | Mali-G610 / panthor | Yes (USB-C/DP combo PHY) | Higher | Strongest "desktop" candidate. Mainline still maturing. Power and thermals are a real question in a phone |
| Amlogic A311D | Mali-G52 / panfrost | No (HDMI, DSI) | Medium | Good Mesa support. Same DP bridge issue |

> [!question] Open
> - i.MX8M Plus vs RK3588 is the classic trade: battery and mainline maturity vs desktop performance. Both should stay on the table until the paper spec has a power budget.
> - Does a module with no native DP plus a bridge chip give usable DP Alt Mode? It adds a part, power use and board area.

## Fit risk

**Pushback, flagged honestly:** MNT modules were designed for laptops, where thickness and width are generous. A SO-DIMM-format module is ~67.6 mm wide #verify, against a phone interior of roughly ≤70 mm (see [[Device Spec#Envelope (D4)]]). The connector's mating height also adds directly to the 10–11 mm stack.

This doesn't break D3, but it's the first thing the FreeCAD virtual chassis (roadmap step 3) must prove or disprove. If a laptop module can't fit, the options are:
- a smaller module from the same ecosystem
- rotating the module along the phone's length
- raising the thickness target

Any of these would come back to you as a decision, not be made silently.
