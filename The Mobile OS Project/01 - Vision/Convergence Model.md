> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - "One compositor, mobile policy + desktop policy": **still holds.**
> - One global MOBILE *or* DESKTOP state: **replaced** by per-output policy, where both run at once on different displays (D6). See [[Per-Output Compositor]].
> - "Desktop mode is not the goal, adaptive computing is": now **desktop-first** in architecture and compute, with each display getting the UI that suits it.

# Convergence Model

## Core model

```text
                    SAME DEVICE
                         |
              +----------+----------+
              |                     |
        Phone display        External display
              |                     |
              v                     v
       +-------------+       +---------------+
       | MOBILE MODE |       | DESKTOP MODE  |
       |             |       |               |
       | fullscreen  |       | windows       |
       | gestures    |       | keyboard      |
       | touch-first |       | mouse         |
       | compact UI  |       | taskbar       |
       +-------------+       +---------------+
```

The important invariant:

```text
                 SAME LINUX SYSTEM
                        |
                 SAME user session
                        |
                 SAME filesystem
                        |
                 SAME applications
```

The environment changes; the underlying computing context does not need to.

## Better abstraction

Do not define the system as two separate desktop environments.

Think:

```text
              CONVERGENT SHELL
                     |
           +---------+---------+
           |                   |
       Mobile policy       Desktop policy
```

The same compositor/session can apply different policies depending on available capabilities.

## Example capability state

```text
display.internal = true
display.external = true

input.touch = true
input.keyboard = true
input.pointer = true

power.external = true
storage.external = true
```

This state could lead to a desktop-capable environment.

A phone with only:

```text
display.internal = true
input.touch = true
```

would remain mobile-oriented.

## Important principle

Desktop mode is not the goal.

**Adaptive computing is the goal.**
