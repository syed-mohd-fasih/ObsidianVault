---
title: Device Modes
type: design
status: draft
---

# Device Modes

The device is **a phone first** (D25). Desktop power and desktop apps are unlocked when docked or explicitly switched on. Each screen's UI is handled by [[Per-Output Compositor]]. This note covers *what runs* and *how much power it gets*.

## Modes (working names)

| | Phone mode (default) | Docked / performance mode |
|---|---|---|
| Trigger | Undocked | Docked (external display set to Desktop), or toggled manually |
| Power | Android-like aggressive management: deep suspend, CPU caps, background limits | Full performance |
| Phone screen | Phone-suitable apps: simple apps, APKs, games (D21) | Still a phone screen (per-output, D6) |
| External screen | n/a | Full desktop: terminal, IDEs, large apps |

## App suitability (D21)
- The phone screen shows phone-suitable apps by default. Terminals, IDEs and large desktop apps live on the desktop screen.
- **Reuse idea:** Phosh already filters its app grid with a `.desktop` file key (`X-Purism-FormFactor`) that marks apps as mobile-friendly. #verify current key name. That's a ready-made way to tag apps.
- Moving an app between screens is an **explicit action** ("Move to other screen"), not drag and drop.

> [!question] Later
> - Can the user still force a desktop app onto the phone screen (an override)?
> - What happens to a desktop-only app when you undock: suspend it, keep it in the background, or move it anyway?
> - Is the performance toggle a quick setting, automatic on charger, or both?

## Power side (D25)
Tools that exist for this (reuse first, [[Reuse Map]]):
- **power-profiles-daemon** (power-saver / balanced / performance profiles) to switch on dock or toggle #verify
- **CPU frequency caps** and `sched_ext` power-aware schedulers like `scx_lavd` ([[Kernel Strategy]])
- **suspend-to-RAM with wake sources** (modem for calls/SMS, RTC for alarms). The modem must wake the phone. #verify how Phosh/postmarketOS devices do it

**Honest note:** the current estimate is ~15 h standby on a phone battery ([[Compute Module#Power (estimates from MNT's claims, not measurements)]]). Getting Android-class standby on mainline is probably the hardest software problem in the project, harder than the compositor.
