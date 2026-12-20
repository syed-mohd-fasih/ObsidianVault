> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> Inventing an open cross-vendor module standard was dropped in favour of MNT's existing one (D3). The compute-module section lives on in [[Compute Module]].

# Long-Term Modular Mobile-Computing Platform

This is the second major project hidden inside the larger vision.

The idea evolved from:

> "Why can't I replace phone components like PC components?"

into:

> "What if the industry had a standardized modular mobile-computing architecture?"

## What it is not

Not simply:

- a modular phone product
- another Android fork
- a replacement for MIPI
- a replacement for USB
- a request for vendors to publish all their proprietary implementations

## What it is

A possible **open modular mobile-computing hardware and software platform specification**.

The phone/device would be one reference implementation.

The real artifact would be the interoperability standard.

## Conceptual stack

```text
OS: Android / Linux / other OS
             |
     module abstraction
             |
 discovery / capabilities
 power / firmware / security
 compatibility / versioning
             |
 mechanical + electrical rules
             |
 MIPI / PCIe / USB / I3C / UFS / ...
             |
 physical modules
```

## Possible modules

- Compute module
- Camera module
- Display module
- Storage module
- Sensor module
- Audio module
- I/O module
- Battery/power module

## Compute module

A realistic architecture does not necessarily socket CPU, RAM and GPU individually.

A replaceable compute module could contain:

- SoC
- RAM
- GPU
- NPU
- ISP
- memory/storage controller
- potentially storage

This resembles replacing a laptop motherboard more than replacing a DIMM.

## Goal

A chassis from one company could accept a compute module from another company if both conform to the same standard.

The module manufacturer can use whatever internal implementation it wants.

The interoperability boundary is constrained.

## Philosophy

The goal is not to control how vendors implement their technology.

The goal is to control the **contract at the interoperability boundary**.
