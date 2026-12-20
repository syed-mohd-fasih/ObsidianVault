> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - Phase 7 is no longer "current strategy". See Phase 8 at the bottom.

# Project Evolution

## Phase 1 — Phone as desktop computer

Initial idea:

> A phone should become a genuine desktop computer when connected to a monitor.

Not a fake desktop skin.

The system should retain mobile practicality while gaining desktop capabilities.

## Phase 2 — Learn from existing systems

Investigated:

- Huawei projection / desktop behavior
- Samsung DeX
- Android desktop direction
- Linux phones
- postmarketOS
- custom ROMs
- desktop operating systems on phones

Conclusion:

Existing systems demonstrate parts of the idea, but none fully represent the desired long-term architecture.

## Phase 3 — Explore custom OS architecture

The idea became:

> Build a convergent OS where the same computing environment adapts to available capabilities.

This led toward:

- Linux
- Wayland
- compositor work
- capability-driven policies
- adaptive applications

## Phase 4 — Explore modular hardware

A separate question emerged:

> Why can't the physical phone itself become as interoperable and upgradeable as a PC?

This led to research into:

- Phonebloks
- Project Ara
- Fairphone
- Framework

## Phase 5 — Platform realization

The modular-phone question became broader:

> What exactly would have to be standardized so that different companies could build interoperable mobile-computing modules?

This led to the idea of a:

**standardized modular mobile-computing hardware and software platform specification**

## Phase 6 — Vendor-conformance framing

The deeper problem became clearer.

The goal is not to stop vendors from innovating.

The goal is to prevent the interoperability boundary from being reinvented for every device.

The project would define:

- module contracts
- capabilities
- discovery
- power
- firmware
- security
- compatibility
- conformance tests

## Phase 7 — Current strategy

Start with software.

Do not buy special hardware.

Build the convergence concept on the existing laptop.

Then progressively move downward until the project eventually owns more of the OS and, potentially, the hardware platform.

## Phase 8: Desktop-first modular Linux phone (2026-12-20)

After months of discussion across different AIs, the project narrowed into a concrete device:

- **My own device**, not ports (D1). One kernel config, one device tree.
- The modular platform question resolved into **using MNT's existing module ecosystem**, with my contribution being the carrier board and case (D3). Inventing a standard was dropped.
- **Service-swappable** parts, not Ara-style hot-swap (D2).
- Convergence became **per-output policy** in one compositor (D6). The capability idea survives as the chooser's default (D9).
- **Android apps** supported in a container (D8).
- **Emulate before spending** (D7). Software and hardware proceed in parallel (D10).

The CLAUDE.md brief became the source of truth, and the vault was restructured around it. See [[Decisions]] and [[Superseded Ideas]].
