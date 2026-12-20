---
title: Kernel Strategy
type: design
status: draft
---

# Kernel Strategy

D14: a **mainline-based kernel with our own small patch set**, Cachy-style tuning allowed. The vendor BSP kernel is rejected.

## What "mainline" means here
Mainline describes **where the source comes from** (the official kernel at kernel.org), not how tuned it is. CachyOS is mainline plus patches, and so is this.

| Option | Verdict | Why |
|---|---|---|
| Vendor BSP kernel (e.g. Qualcomm Linux, 6.6 + KGSL) | **Rejected** | Frozen version, closed GPU stack (no Mesa, which hurts Wayland desktop and Waydroid), Qualcomm's schedule forever |
| Vanilla mainline | Baseline | Always current, open drivers, untuned |
| **Mainline + own patches** | **Chosen** | Current *and* tuned for one device (D1) |

## Where the kernel comes from (reuse first)
We don't write a kernel. We assemble one from existing open work:

1. **Upstream Linux**, which Arch Linux ARM tracks (D13).
2. **Linaro/Qualcomm QCS6490 enablement**, mostly already upstream or on its way.
3. **MNT's Quasar kernel and device-tree work** (https://source.mnt.re). It's the closest match to our module. #verify what's upstream vs MNT-only
4. **postmarketOS's QCM6490 patches** (Fairphone 5) for phone-specific bits: modem, audio, panel. #verify
5. **Our own:** the carrier-board **device tree** and one **defconfig** (binderfs for [[Android Apps]] included).

## Tuning (Cachy-style)
- **Scheduler:** `sched_ext` is mainline (6.12+). It lets you load a different CPU scheduler as a BPF program without patching the kernel. Latency/power-aware schedulers like `scx_lavd` are the first thing to try. #verify arm64 support
- **Compiler flags:** build for the exact CPU cores (QCS6490 is Cortex-A78 + A55 class, so `-mcpu=` for those) instead of generic armv8-a. Only possible because there's one device. #verify core types
- **LTO** (link-time optimisation) with clang.
- **CachyOS patches:** adopt any that apply to arm64. #verify which do

**Expectations:** a few percent in general and better responsiveness under load. It **won't fix battery life or cameras**. Those need driver and power-management work, which is where our patches matter most.

## Rules for the patch set
- Keep it small. Every patch either goes upstream eventually or has a written reason not to.
- Rebase on each stable release, which a rolling distro forces anyway.
- Firmware blobs come from `linux-firmware` (Qualcomm's signed GPU/DSP/Wi-Fi firmware, accepted in D12).
