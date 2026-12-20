---
title: Development Environment
type: reference
status: active
---

# Development Environment

D11. Replaces [[Development Environment (WSL)]].

## Machine
Huawei MateBook D15:
- Intel Core i3-10110U (10th gen)
- 8 GB RAM, 256 GB SSD
- Intel UHD integrated graphics
- **OS: EndeavourOS (Arch-based), KDE Plasma (Wayland)**

## How to use it
- **Native x86 first.** Build and run compositor code nested inside KDE. This is fast, and Intel graphics use mainline Mesa, so DRM/KMS and hotplug are real.
- **ARM emulation for integration only.** QEMU aarch64 on an i3 with 8 GB is slow, so keep emulated sessions small. See [[Emulation Plan]].
- **Real monitor hotplug** with the laptop's HDMI port is a free test of output add/remove before any phone hardware exists.

## Constraints to keep in mind
- 8 GB RAM limits QEMU guest size while also running KDE and a browser.
- 256 GB storage: arm64 rootfs images, toolchains and kernel builds add up. Watch disk usage. #verify free space
- FreeCAD and KiCad run fine natively.
