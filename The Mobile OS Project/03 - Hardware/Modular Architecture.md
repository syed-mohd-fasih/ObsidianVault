> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - Replaceable compute module, "why not socket everything", backward compatibility: **still holds** and now uses MNT modules (D3).
> - The "stable chassis" list: display, battery and USB-C are now **swappable** too, along with modem and cameras (D2). See [[Device Spec]].
> - "Mechanical, electrical, thermal, firmware and capability contracts": these come from MNT's module spec, not ours.

# Modular Hardware Architecture

## Stable chassis

A possible chassis contains relatively stable components:

- display
- battery
- speakers
- USB-C
- basic sensors
- physical structure
- antenna/RF components as appropriate
- peripheral boards

## Replaceable compute module

The compute module is the most strategically important replaceable component.

Possible contents:

```text
SoC
RAM
GPU
NPU
ISP
memory controller
storage controller
```

The exact boundary is an engineering decision.

## Backward compatibility

A major objective would be:

```text
Chassis Gen 1
   |
Compute Gen 1 / Gen 2 / Gen 3
```

provided the modules meet the relevant mechanical, electrical, thermal, firmware and capability contracts.

This creates a platform ecosystem rather than a sequence of disposable devices.

## Why not socket everything?

Modern mobile SoCs integrate many functions and mobile devices are constrained by:

- size
- power
- heat
- signal integrity
- manufacturing complexity
- cost

Therefore a replaceable compute module is more realistic than PC-style individual CPU/GPU/RAM sockets.

The architecture should be modular where modularity provides useful value, not modular for its own sake.
