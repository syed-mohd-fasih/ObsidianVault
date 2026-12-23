---
title: Emulation Plan
type: plan
status: draft
---

# Emulation Plan

D7: **emulate before spending.** Mistakes are free in emulation and cost money in hardware.

## Software

### Stage A: native x86 (fastest)
Develop compositor code **natively on the laptop**. wlroots compositors can run **nested** inside KDE as a window, and a nested wlroots compositor can open more than one output window to fake a second display #verify. ARM emulation on this i3 is slow, so most iteration happens here.

### Stage B: QEMU aarch64 (integration)
- Machine: `qemu-system-aarch64 -M virt`, a generic ARM board that doesn't model any real chip but runs a normal arm64 distro.
- **Multi-head GPU:** virtio-gpu with two outputs (e.g. `max_outputs=2`) #verify flags. This gives "phone panel" + "external monitor" to test per-output policy.
- **Fake modem:** oFono `phonesim` simulates a modem so call/SMS UI can be tested without hardware.
  - **Update 2026-12-22** (lab experiment 08): replaced by our own small fake modem driving the real **ModemManager**, which Plasma Mobile uses. Network, SMS and calls pass 27 of 27 checks. No oFono needed.
- Purpose: prove the distro, services and compositor on arm64, not speed.
- **Update 2026-12-23** (lab experiment 05): Arch Linux ARM boots here with **two screens at different resolutions** (`max_outputs=2` confirmed). KWin, Plasma Mobile and Waydroid are packaged for ARM, and the kernel has binder. **Our two-screen shell runs on it** and passes the 03/04 checks: [[ARM Virtual Device Results]].

### Stage C: Renode (board-level)
Renode emulates *specific* boards and peripherals from a description file. Once [[Paper Spec]] picks parts, a Renode description that matches it tests boot, device tree and drivers closer to the real thing. #verify Renode's coverage of the candidate SoCs. It's strongest for microcontrollers, so application-class SoC support may be limited.

## Hardware

- **FreeCAD virtual chassis:** lay out real **STEP models** (3D files most manufacturers publish for parts) inside 164.6 × 75.6 × ~10–11 mm. First question to answer: does the module fit? ([[Compute Module#Fit risk]])
- **KiCad** later for the carrier board and daughterboards, starting from MNT's open sources.

## What emulation can't prove
Power draw, thermals, RF/antennas, carrier certification, and SoC vendor documentation access. Those only come with real hardware (roadmap step 5 onward).
