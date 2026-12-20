> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - Undocked/docked/transition experience: **still the vision.**
> - "Capability communication": kept as a **refinement**. Capabilities now *suggest* the per-display Desktop/Mobile choice instead of flipping a global mode (D9).

# Original Vision

## The original problem

The idea began with a simple question:

> Why can't a phone be a genuinely capable computer that happens to become more useful when connected to a larger display?

The desired result is **not** a fake desktop UI stretched over a phone.

The device should remain one computing environment while its capabilities and interaction model expand or contract.

## Desired experience

### Undocked

A phone should behave like a phone:

- touch-first
- compact layouts
- gesture navigation
- fullscreen or near-fullscreen applications
- battery-conscious behavior
- small-display assumptions

### Docked / externally displayed

The same system should become a desktop computer:

- large display
- windows
- keyboard
- mouse/pointer
- multiple applications
- desktop workspaces
- taskbar/panel
- file-heavy workflows
- development tools
- office/media/light editing

### Transition

The transition should be graceful.

Unplugging the monitor should not mean:

> "The desktop disappeared. Good luck."

Instead:

- windows reorganize
- applications adapt
- the primary display changes
- input policies change
- desktop UI disappears or contracts
- mobile navigation returns

The underlying user session, filesystem, applications and device state should remain the same.

## Capability communication

The original concept can be thought of as **capability communication**.

Rather than hardcoding:

`external monitor detected = desktop mode`

the system should reason about the environment:

- What displays exist?
- What resolutions and orientations exist?
- Is touch available?
- Is a keyboard available?
- Is a pointer available?
- Is external power present?
- Is external storage available?
- What audio devices exist?
- What network capabilities exist?

The environment then determines what interaction model is appropriate.

This makes "desktop mode" an emergent system state rather than a vendor-specific toggle.
