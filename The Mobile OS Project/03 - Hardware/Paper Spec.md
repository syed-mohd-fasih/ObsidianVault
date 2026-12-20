---
title: Paper Spec
type: spec
status: draft
---

# Paper Spec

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

## Battery and power
- **Battery:** sized to whatever area is left beside the board stack (D4).
- **Charger and fuel gauge ICs** with mainline drivers. #verify parts
- **Power budget:** needed before choosing between i.MX8M Plus and RK3588. Estimate SoC + display + modem in idle, typical and docked states.

## Cameras
- Small FPC modules (D2). Sensors must be supported by **libcamera** and have mainline sensor drivers. The SoC also needs a supported ISP path. #verify per SoC
- **Honest note:** phone-quality camera processing on mainline Linux is far behind Android. Expect "it works" long before "it's good."

## Wi-Fi and Bluetooth
> [!question] Missing from the locked decisions
> Wi-Fi/BT isn't in the swappable-parts list. Some compute modules include it on-module and some don't. Should it be on the module, on the carrier, or its own swappable part? Decide during this step.

## Sensors and the rest
Accelerometer/gyro (screen rotation), proximity and ambient light (in-call screen off), magnetometer, GNSS (often in the modem), audio codec + speakers + mics, vibration motor, buttons, SIM/eSIM. All via IIO/ALSA mainline drivers where possible. #verify
