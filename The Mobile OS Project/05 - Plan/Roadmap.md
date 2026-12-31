---
title: Roadmap
type: plan
status: active
---

# Roadmap

Rough order, no dates (D10). Hardware and software run in parallel where they don't depend on each other. Replaces [[Five Year Roadmap]].

| # | Step | Output | Notes |
|---|---|---|---|
| 0 | **Vault takeover** | Audit, mark superseded, restructure | Done 2026-12-20. See [[Project Log]] |
| 1 | **Paper spec (interface-level, D23)** | Compute module + the *kinds* of modem, display + DP Alt Mode path, battery, cameras, sensors. Exact models just-in-time, after software runs | [[Compute Module]], [[Paper Spec]], [[Device Spec]]. Prefer mainline-supported parts |
| 2 | **Software on QEMU** | Study Phosh docked mode / Lomiri / SHIFT → base distro, per-output KWin script (D26; phoc fork fallback) with our own Quickshell shell (D33). Later Waydroid | [[Emulation Plan]], [[Per-Output Compositor]], [[Android Apps]] |
| 3 | **Virtual chassis** | FreeCAD layout inside the envelope | First real test of [[Compute Module#Fit risk]] |
| 4 | **Renode board model** | Board description matching the spec | [[Emulation Plan]] |
| 5 | **First purchase** | One compute module + dev setup | Real hardware for the software from step 2 |
| 6 | **Carrier board** | KiCad, adapted from MNT's open files | |
| 7 | **Prototype** | Iterate, document everything | |

**Method (D15):** test each component on its own first, in a separate code repo (`~/Projects/mobile-os-lab`, local git, one folder per experiment), then integrate on the virtual device (steps 3–4), then on real hardware.

Individual tests planned so far:
- Phosh docked mode (nested/QEMU)
- SHIFT / Plasma Mobile on KWin (D16 decides the compositor stack)
- tinywl nested, multi-output
- Arch Linux ARM on QEMU `virt`
- Waydroid
- oFono phonesim / ModemManager
- kernel config with binderfs
- `sched_ext` schedulers

Steps 1 and 2 can overlap: the compositor work on x86 doesn't depend on the SoC choice. Step 2's distro choice and step 4 do.

**Base distro:** Arch-based, Arch Linux ARM + own device repo (D13).

**Horizon:** a public release is 4–5+ years away. Built for me first.
