---
title: System Services
type: design
status: draft
---

# System Services

D5: phone functions run through standard Linux daemons, **independent of the UI**. The compositor and shell are just clients of these services, so the desktop and mobile UIs see the same calls, Wi-Fi and cameras.

| Function | Service | Notes |
|---|---|---|
| Calls, SMS, mobile data | **ModemManager** or **oFono** | Phosh uses ModemManager. `phonesim` is oFono's fake modem, used in QEMU ([[Emulation Plan]]). Pick one early. #verify phonesim with ModemManager |
| Wi-Fi, networking | **NetworkManager** | Desktop standard |
| Cameras | **libcamera** | Also see [[Paper Spec#Cameras]] |
| Audio, call audio, **Bluetooth audio (first-class, D22)** | **PipeWire** + WirePlumber, BlueZ | Call audio routing on phones is notoriously fiddly #verify |
| Devices, hotplug | **udev** | Monitor and dock hotplug feed [[Per-Output Compositor]] |
| Sessions, seats, power keys | **systemd-logind** | |
| Battery, power state | **UPower** | |
| Sensors (rotation, light) | **iio-sensor-proxy** | |
| Android apps | **Waydroid** container | [[Android Apps]] |

> [!question] Open
> **Decided (D19):** whichever is best supported for our modem and stack.
> ModemManager or oFono? Phosh's stack leans on ModemManager, but CLAUDE.md names oFono `phonesim` for emulation. Possibly use phonesim for early tests and ModemManager for real hardware. #verify what phosh-on-QEMU setups use.
> **Update 2026-12-22:** ModemManager tested in the lab (experiment 08) and works for calls, SMS and network. Known limit: when several SMS arrive in one burst it can miss some until the modem restarts (seen on the AT path only #verify on real modems).

## Base distro
**Arch-based** (D13): Arch Linux ARM + our own device repo. Debian arm64 (what MNT ships) and Alpine (postmarketOS) stay as references to borrow packaging from.
