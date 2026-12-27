---
title: Android Apps
type: design
status: draft
---

# Android Apps

D8: Android apps are **supported**, running as a **guest in a container** on our mainline kernel. Android is never the base system, so D5 stays intact. First versions will be crude.

## How it works (Waydroid, the starting point)
Waydroid runs a full Android userspace in an LXC container that shares our Linux kernel. Android apps think they're on a phone. Their windows are handed to our Wayland compositor.

```text
Android apps
     |
Android userspace (in container)  <- guest
     |
Waydroid bridge ---- Wayland ----> our Per-Output Compositor
     |
OUR mainline Linux kernel (binder enabled)
```

## Works on the laptop (2026-12-27)
Lab experiment 07, inside our Quickshell shell, on the stock Arch LTS kernel (6.18.71) with the Rust binder driver.

- Android starts in about 15 to 20 seconds, with the first Android app. No kernel freeze in about ten short runs.
- Waydroid is a **whole Android system** minus the kernel, so its back bar, keyboard and home screen come along. We hide the back bar and skip the home screen.
- **One window mode for all of Android:** full-screen apps (right for the phone) or floating windows (right for a monitor). Not both at once yet.
- Android apps use Android's own keyboard.
- ARM-only APKs don't run on this Intel laptop.
- Not tested: ARM, sleep, battery use, camera, sound, microG.

## What it requires from us
- **Kernel:** binder support (binderfs) in our one kernel config. Binder is Android's IPC system, and Android can't run without it.
  - **Checked 2026-12-22** (lab experiment 06): the laptop's stock Arch kernels already include binder (the new Rust version), so Waydroid tests need no custom kernel there. Waydroid runs on the Rust driver (2026-12-27).
- **GPU:** hardware rendering wants a **Mesa** driver. A closed GPU blob would leave Android apps in slow software rendering. That's why "Mesa driver" is a criterion in [[Compute Module]].
- **Compositor:** Waydroid's multi-window mode gives one Wayland window per Android app. See [[Per-Output Compositor]].
- **Architecture:** our device is arm64, so native ARM Android apps run without translation. That's an advantage over x86 laptops.

## Honest limits
- Apps that check **Play Integrity** (banking, Google Wallet, many streaming and some games) mostly **won't work**, whatever we do.
- Google services need GApps or **microG**.
- Phone-specific integrations (notifications, share sheet, file access between Android and Linux) will be crude for a long time.

## When
After the compositor works on QEMU (roadmap step 2, late). It's a good integration test for per-output window handling.

#verify Waydroid's current support for arm64 + Mesa drivers on the candidate SoCs.
