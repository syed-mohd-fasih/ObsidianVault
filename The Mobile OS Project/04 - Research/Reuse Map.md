---
title: Reuse Map
type: reference
status: active
---

# Reuse Map

What already exists as open source and what is genuinely ours. Rule: **reuse first** ([[Research Principles]] #1). PC analogy: we're *building* a custom PC, not *manufacturing* one.

## Already exists, we reuse it

| Layer | Existing open source | Notes |
|---|---|---|
| Kernel | Mainline Linux. Linaro/Qualcomm QCS6490 enablement. MNT's Quasar work. postmarketOS Fairphone 5 (QCM6490) phone fixes | [[Kernel Strategy]] |
| Tuning | `sched_ext` schedulers (e.g. `scx_lavd`), CachyOS patches where they apply | #verify arm64 |
| Distro | Arch Linux ARM. DanctNIX (Arch ARM + Phosh, PinePhone) as precedent | D13. #verify DanctNIX status |
| Phone UI | Phosh, phoc, squeekboard, GNOME Calls, Chatty | Phosh already has a docked mode (see below) |
| Phone services | ModemManager, NetworkManager, libcamera, PipeWire, UPower, iio-sensor-proxy | [[System Services]] |
| Desktop apps | Any normal Linux desktop app | |
| Android apps | Waydroid | [[Android Apps]] |
| Compute | MNT Quasar QCS6490 module | [[Compute Module]] |
| Board design | MNT's open KiCad sources, incl. **Pocket Reform Mainboard 2.0** (already built for Quasar, incl. USB-C DP Alt Mode) | Starting point for the carrier board and USB-C daughterboard |
| Emulation, CAD | QEMU, Renode, FreeCAD, KiCad | [[Emulation Plan]] |

## Genuinely ours

1. **Phone-shaped carrier board**, adapted from the Pocket Reform mainboard
2. **Case**
3. **Device tree** for our board, mostly derived from MNT's
4. **Kernel config + small patch set**, mostly borrowed
5. **Per-output policy** in a phoc fork: the one genuinely new piece of software ([[Per-Output Compositor]])
6. **Package repo** tying it together

## Prior art for convergence (checked 2026-12-20)

| Project | What it does | Gap vs our D6 |
|---|---|---|
| **Phosh docked mode** (Librem 5, PinePhone) | Detects keyboard + mouse + display, extends to the external screen, stops auto-maximizing windows, shortcuts to move windows between screens ([Purism](https://puri.sm/posts/my-first-week-of-librem-5-convergence/), [Purism, 1 year](https://puri.sm/posts/my-first-year-of-librem-5-convergence/)) | It's a **global** docked/undocked state, not per-output. Reported rough edges: no obvious launcher on the external screen, "undock" getting stuck ([forum](https://forums.puri.sm/t/questions-about-using-phosh-in-docked-mode-with-an-external-monitor/15831), undated) |
| **Lomiri** (Ubuntu Touch) | Convergence when a monitor + keyboard + mouse are attached ([UBports](https://ubports.com/lomiri), [FOSDEM 2023](https://archive.fosdem.org/2023/schedule/event/lomiri/)) | Mode-based. One external display. No touch on external screens. Shell crash on unplug listed as open work. Mir/Qt, not wlroots |
| **Plasma Mobile** | Full desktop mode on an external display is still a feature request ([KDE bug 506285](https://bugs.kde.org/show_bug.cgi?id=506285)) | Not there yet |
| **SHIFT** (2026) | **A fork of Plasma Mobile (KDE Plasma 6) on KWin**, in QML/C++. Not a compositor, a shell layer. Convergence mode is toggled in `plasmamobilerc`. Started 2026-04-08 (~3 weeks of evenings when written up). Last visible commit 2026-06-01. Has a Fairphone 5 config. SHIFT code is EUPL-1.2 ([article](https://dev.to/marcoallegretti/shift-the-third-time-i-tried-convergence-3gpn), [repo](https://code.marcoallegretti.me/marcoallegretti/shift-shell), mirror of invent.kde.org/marcoa/shift-shell) | Same vision, different stack (KWin, not wlroots). Docs suggest a **global** switch. "Multi-monitor behaviour" is listed as unfinished. **Tested 2026-12-21 (lab 02): global.** One `convergenceModeEnabled` flag rewrites KWin's global config; the "Docked Mode" toggle itself is upstream Plasma Mobile code. Docked, SHIFT's dock and top bar go on the **primary** screen, so the phone screen becomes the desktop and the other screen gets only wallpaper. The phone screen does **not** stay mobile. Needed 4 small fixes to build on Plasma 6.8 |

**Tested 2026-12-21 (Phosh 0.59, nested, lab experiment 01 in `~/Projects/mobile-os-lab`):** confirmed **global**. Docking switches on automatically when the chassis is `handset` and there's an external display + pointer. It sets `auto-maximize=false` and disables the on-screen keyboard for the whole compositor. The **entire shell moves to the monitor**; the phone panel keeps no top bar, launcher or home bar, just empty desktop space where new windows can still land (unmaximized, desktop title bars). Windows can straddle both screens (one continuous layout). The app grid shows only adaptive apps in phone mode, all apps when docked. Note: this is the reverse of the older forum report "no launcher on the external screen"; Phosh has changed since.

**Tested 2026-12-21 (Plasma Mobile 6.8.4 upstream, lab 02):** same global flag as SHIFT. Docked, the phone screen keeps its status and nav bars, but windows on it become floating desktop windows. Closest of the three to keeping a phone UI, but still global.

**Conclusion:** D6 stands for now, under test (D16). If SHIFT helps, fork it, build on it and upstream a PR (D18). Contacting the author is planned (email, not yet). Nobody found so far runs a mobile UI on the phone panel **and** a full desktop on the monitor **at the same time**. Phosh's docked mode means phoc already handles multiple outputs and a desktop-ish policy, so our fork changes "docked: global" into "docked: per output". That's a smaller change than writing the policy from scratch.
