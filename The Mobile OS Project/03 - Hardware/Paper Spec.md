---
title: Paper Spec
type: spec
status: draft
---

# Paper Spec

> [!note] Interface-level until the software runs (D23)
> Exact part models are picked just-in-time. Until then this note says *what kind* of part is needed (e.g. "MIPI-DSI panel with an upstream driver"). Names below are research leads, not choices. Modem, Wi-Fi and Bluetooth must have solid mainline support whatever the form factor (D22).

Roadmap step 1. For every part, the question is **"does it have mainline Linux support?"** before "is it good?" The compute module has its own note: [[Compute Module]]. Physical limits are in [[Device Spec]].

Everything below is a starting list, not a choice. Part names are examples to research. #verify every one.

## Modem
- **Attachment:** a small daughterboard (FPC/B2B) is preferred. M.2 is an option to evaluate (D2).
- **Why it's hard:** the modem is a separate computer running its own closed firmware. Linux talks to it over USB (and audio over I2S/PCM). ModemManager or oFono handle calls and SMS. Antennas and carrier certification can't be emulated (see honest limits in [[CLAUDE]]).
- **Look at:** Quectel EG25-G (PinePhone, well supported by ModemManager). Broadmobi BM818 (Librem 5, M.2). 5G M.2 modules are likely too large. #verify
- **Open:** is 4G enough for the first prototype? Region/band coverage for where you live.

## Display and display-out
- **Internal panel:** MIPI DSI, ideally one with an existing upstream panel driver. #verify
- **External (docking):** USB-C **DisplayPort Alt Mode**. The USB-C connector's high-speed lanes carry DisplayPort instead of USB data. This needs:
  - DP from the SoC, or a bridge (see [[Compute Module]])
  - a mux/switch chip
  - a **USB-PD controller** to negotiate the mode #verify parts
- **Touch:** an I2C touch controller with a mainline driver.

## USB-C daughterboard
- Carries Alt Mode, USB data **and** charging power, which makes it the busiest connector on the device. That's why it's its own swappable board (D2).
- The PD controller decides power direction (charging the phone vs powering a dock's peripherals).
- **Reference design:** Pocket Reform **Mainboard 2.0** implements USB-C DP Alt Mode for Quasar's DP-on-FPC output. It's open, so reuse its circuit.

## Battery and power
- **Battery:** sized to whatever area is left beside the board stack (D4).
- **Charger and fuel gauge ICs** with mainline drivers. #verify parts
- **Power budget:** first estimates are in [[Compute Module#Power (estimates from MNT's claims, not measurements)]]. Browsing ~3–5 h on a phone-size battery. **Suspend ~15 h is the blocker** (a mainline power-management problem). The modem must also stay reachable during suspend for incoming calls.

## Cameras
- Small FPC modules (D2). Sensors must be supported by **libcamera** and have mainline sensor drivers. The SoC also needs a supported ISP path. #verify per SoC
- **Honest note:** phone-quality camera processing on mainline Linux is far behind Android. Expect "it works" long before "it's good."

## Wi-Fi and Bluetooth
> [!note] Decided: on the carrier (D17). Form factor still open.
> Wi-Fi/BT isn't in the swappable-parts list. **Update 2026-12-20: Quasar has no Wi-Fi/BT on-module**, so it must live on the carrier (PCIe lane available). MNT uses an M.2 Intel AX210, which is a laptop card: big and power-hungry for a phone. Options: an M.2 card (swappable, thick) or a low-power chip-down/module part on the carrier. #verify candidates with mainline drivers

## Sensors and the rest
Accelerometer/gyro (screen rotation), proximity and ambient light (in-call screen off), magnetometer, GNSS (often in the modem), audio codec + speakers + mics, vibration motor, buttons, SIM/eSIM. All via IIO/ALSA mainline drivers where possible. #verify
