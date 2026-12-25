---
title: Desktop-First Modular Linux Phone
type: index
status: active
---

# Desktop-First Modular Linux Phone

> My own repairable, modular phone that runs mainline desktop Linux and becomes a full desktop when docked. The brief and rules for working in this vault are in [[CLAUDE]].

## Vision
A phone whose core is a **desktop-class Linux machine**, with the mobile UI as a front. Plug in a screen, keyboard and mouse and it's a full Linux desktop, not a scaled-up phone UI. Each display gets the UI that suits it ([[Per-Output Compositor]]). The original experience goals still hold: [[Original Vision]].

```text
 Linux desktop apps + Android apps (container)
                    |
   One compositor, per-output policy
   phone panel = mobile  |  monitor = desktop (or mobile, your choice)
                    |
   Standard services (modem, Wi-Fi, cameras, audio)
                    |
   Mainline Linux: one kernel config, one device tree
                    |
   My carrier board + swappable MNT compute module
```

## Start here
- **[[Decisions]]**: what's locked, why, and what it replaced
- **[[Roadmap]]**: where we are (step 0 done → step 1 paper spec)
- Hardware: [[Device Spec]] · [[Ideal Device Spec]] · [[Compute Module]] · [[Paper Spec]] · [[Sourcing the Device]]
- Software: [[Software Stack]] · [[Kernel Strategy]] · [[Per-Output Compositor]] · [[Device Modes]] · [[Interface Design]] · [[System Services]] · [[Android Apps]]
- Plan: [[Emulation Plan]] · [[Development Environment]] · [[Learning Map]] · [[First Experiments]]
- Questions: [[Open Questions]] · [[Research Principles]]
- History: [[Project Evolution]] · [[Superseded Ideas]] · `99 - Archive/`
- Reference: [[Reuse Map]] · [[Glossary]] · [[Research Index]] · [[Existing Project References]] · [[Existing Device Options]] · [[ARM Virtual Device Results]]
- Log: [[Project Log]]

## Honest limits
- Emulation proves software, not physics (power, thermals, RF, certification).
- Phone SoC means phone-class performance. "Full desktop" means real desktop software and UX, not laptop speed.
- Modularity costs thickness and some efficiency. That's accepted.
- Android apps that need Play Integrity mostly won't run.

---

## Earlier framing (superseded 2026-12-20)

> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> The original home page, kept as written. The starting path (WSL, external SSD), "do not require a new phone", motivation 2 (any device) and step 11 (a standard) were replaced by D1, D3, D10 and D11. Motivations 1 and 3 are still the reason for the project.


### Convergent Computing (original)

> A long-term personal project exploring a mobile computing system that can gracefully expand from a phone into a desktop computer, eventually backed by an open, modular mobile-computing platform.

#### Current thesis

The project is **not** primarily about making a prettier Android desktop mode.

It is about building a computing environment in which the same underlying device can adapt its interaction model to the capabilities currently available:

- small touchscreen → mobile environment
- external display → larger/multi-window environment
- keyboard + mouse → desktop interaction
- external storage / power / peripherals → expanded workflows

The long-term direction is a complete, user-owned OS/platform rather than an Android skin.

#### Current starting point

Start at the software layer:

1. Learn Linux graphics/input/system architecture.
2. Study Wayland and compositors.
3. Prototype on Windows + existing Ubuntu WSL.
4. Move the same development environment to Linux on an external SSD.
5. Use the real Linux installation to work with DRM/KMS, Wayland, GPU/display/input stacks.
6. Build an intentionally ugly, primitive proof-of-concept.
7. Make output/display handling reliable.
8. Add capability-aware policies, app placement, screen movement and graceful transitions.
9. Build system applications and a coherent shell.
10. Progress downward into deeper OS integration and eventually mobile hardware.
11. In the long term, investigate a standardized modular mobile-computing hardware/software platform.

#### Project philosophy

- Prove concepts before polishing them.
- Prefer existing open components before rewriting everything.
- Do not start by writing a kernel.
- Do not require a new phone to begin.
- Do not let the existence of DeX or Android desktop mode define the project.
- Treat this as a multi-year systems project, not a race to market.
- Keep architectural notes and experiments in this vault.

#### The Motivation
1. Why can't I run desktop Linux on a mobile device?
2. Why don't existing mobile ports of any ROM/OS (Linux *or* Android) compatible with any device I would want it to run on?
3. Why don't existing ports provide a proper-enough ecosystem to use a mobile device *like* a desktop if I want to? (Including running desktop software, while acknowledging that some devices may not be able to provide enough performance to compete with an actual desktop machine)
