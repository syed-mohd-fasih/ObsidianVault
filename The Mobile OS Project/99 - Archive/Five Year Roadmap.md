> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> Replaced by [[Roadmap]] (D10). The WSL/SSD stages are obsolete (D11). Stages 3–5 survive as backlog in [[Per-Output Compositor]].

# Five-Year Roadmap

This is deliberately a long-term "monster" project.

The goal is not to ship everything immediately.

## Stage 0 — Documentation and learning

- Learn Linux architecture deeply.
- Learn Wayland.
- Learn compositor architecture.
- Study wlroots.
- Study Smithay enough to understand the alternative Rust ecosystem.
- Study DRM/KMS.
- Study udev/device discovery.
- Study libinput.
- Study PipeWire.
- Study session management and power management.

## Stage 1 — First convergence prototype

Development environment:

```text
Windows
  |
Ubuntu WSL
```

Build a tiny proof of concept.

Target:

```text
internal display only
    -> mobile-like policy

external display
    -> desktop-like policy
```

The UI can be ugly.

The objective is to prove the state transition.

## Stage 2 — Real Linux graphics environment

Use the external SSD plan.

```text
Windows internal SSD
        +
Linux external SSD
```

Boot the real Linux installation.

Now work with:

- real DRM/KMS
- GPU drivers
- Wayland
- real monitor hotplug
- input devices
- real power/session behavior

The development environment can later be migrated from external SSD to the internal drive once confidence is high.

## Stage 3 — Convergence mechanics

Implement:

- display detection
- output policies
- input detection
- window placement
- workspace behavior
- mobile/desktop UI policies
- screen transitions
- graceful unplug behavior

## Stage 4 — Application behavior

Explore:

- application filtering by environment
- moving applications between displays
- window transformation
- mobile vs desktop layouts
- persistent application state
- application capability metadata

## Stage 5 — System applications

Build the project's own:

- settings
- launcher
- file manager
- task/panel UI
- notification system
- display settings
- input settings
- power controls
- system overview

## Stage 6 — Mobile hardware

Move the system to a real mobile Linux target.

Solve:

- touch
- rotation
- suspend/resume
- battery
- modem
- Wi-Fi/Bluetooth
- cameras
- audio
- mobile power constraints

## Stage 7 — OS integration

At this point, progressively own more of the stack:

```text
system applications
shell
convergence services
OS integration
hardware integration
distribution
```

## Stage 8 — Modular platform research

In parallel or later:

- formalize hardware module classes
- define capabilities
- define discovery
- define firmware contracts
- define power contracts
- define security
- define versioning
- define mechanical/electrical requirements
- build reference modules
- build conformance tests

## Stage 9 — Full-circle system

The eventual vision:

```text
Modular hardware
       |
Standard hardware contracts
       |
Linux / custom OS
       |
Capability engine
       |
Convergent shell
       |
Mobile <-> Desktop computing
```
