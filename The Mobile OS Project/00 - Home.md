---
title: Convergent Computing
type: index
status: active
---

# Convergent Computing

> A long-term personal project exploring a mobile computing system that can gracefully expand from a phone into a desktop computer, eventually backed by an open, modular mobile-computing platform.

## Current thesis

The project is **not** primarily about making a prettier Android desktop mode.

It is about building a computing environment in which the same underlying device can adapt its interaction model to the capabilities currently available:

- small touchscreen → mobile environment
- external display → larger/multi-window environment
- keyboard + mouse → desktop interaction
- external storage / power / peripherals → expanded workflows

The long-term direction is a complete, user-owned OS/platform rather than an Android skin.

## Current starting point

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

## Project philosophy

- Prove concepts before polishing them.
- Prefer existing open components before rewriting everything.
- Do not start by writing a kernel.
- Do not require a new phone to begin.
- Do not let the existence of DeX or Android desktop mode define the project.
- Treat this as a multi-year systems project, not a race to market.
- Keep architectural notes and experiments in this vault.

## The Motivation
1. Why can't I run desktop Linux on a mobile device?
2. Why don't existing mobile ports of any ROM/OS (Linux *or* Android) compatible with any device I would want it to run on?
3. Why don't existing ports provide a proper-enough ecosystem to use a mobile device *like* a desktop if I want to? (Including running desktop software, while acknowledging that some devices may not be able to provide enough performance to compete with an actual desktop machine)