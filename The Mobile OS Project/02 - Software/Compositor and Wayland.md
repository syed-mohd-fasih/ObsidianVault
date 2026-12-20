> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - "Modify or extend an existing compositor where practical": **decided**. Start from tinywl (nested), then fork **phoc** (D6). See [[Per-Output Compositor]].
> - Smithay/Rust: no longer an implementation option for the compositor. Rust stays on the learning list.
> - The "target proof" (no external display → mobile, external → desktop) is a global switch. The new proof is both at once.

# Compositor and Wayland

## Why the compositor matters

A Wayland compositor is positioned at the point where the system coordinates:

- surfaces/windows
- outputs/displays
- input
- composition
- scaling
- fullscreen behavior
- positioning
- presentation

That makes it a natural foundation for experimenting with convergence.

## Initial implementation direction

The preferred starting point is C and the wlroots ecosystem because:

- the user has significantly more C experience than Rust
- C was the user's first programming language in university
- low-level C feels like returning to the beginning of their development journey
- wlroots is a practical entry point into Wayland compositor development

The Rust ecosystem should still be learned as relevant. Smithay is the Rust-side compositor framework that has been discussed.

## Important restraint

Do not assume the first milestone requires writing a compositor from zero.

Potential progression:

1. Learn existing compositors.
2. Read wlroots/compositor source.
3. Prototype configuration/policy behavior.
4. Modify or extend an existing compositor where practical.
5. Build a dedicated shell.
6. Build more of the compositor when the project requirements justify it.

## Target proof

A deliberately ugly prototype is acceptable.

For example:

```text
No external display:
  fullscreen applications
  mobile navigation
  no desktop panel

External display:
  windows
  desktop panel
  pointer interaction
  keyboard shortcuts
```

If that works reliably, the fundamental convergence concept has been demonstrated.
