> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - Experiments 1–4, 8 and 9: **still good** learning steps (now run on EndeavourOS and nested/QEMU, see [[Emulation Plan]]).
> - Experiments 5–7 and 10 (one global MOBILE/DESKTOP state): **reframed**. Do them **per output**, both at once (D6). No chooser: external screens are always desktops (D32).

# First Experiments

These are intentionally small.

## Experiment 1 — Understand Wayland

Questions:

- What is a Wayland client?
- What is a compositor?
- What is a surface?
- How does a surface become visible?
- How are outputs represented?
- How does input reach clients?

## Experiment 2 — Run existing compositors

Study:

- Sway
- Hyprland
- other wlroots-related compositors

Observe:

- configuration
- outputs
- workspaces
- input
- hotplug

## Experiment 3 — Read wlroots

Do not attempt to understand all of it.

Map:

- backend
- renderer
- output
- input
- surface
- scene graph
- event handling

## Experiment 4 — External monitor detection

Detect:

```text
monitor added
monitor removed
```

## Experiment 5 — Policy switch

Implement a primitive state:

```text
MOBILE
DESKTOP
```

based on output/input capabilities.

## Experiment 6 — Window policy

Mobile:

```text
one primary fullscreen window
```

Desktop:

```text
multiple windows
```

## Experiment 7 — Input policy

Mobile:

```text
touch-first
```

Desktop:

```text
pointer + keyboard
```

## Experiment 8 — Graceful unplug

Start with several windows.

Unplug the monitor.

Verify that the session remains intact and windows are reorganized.

## Experiment 9 — Reconnect

Plug the monitor back in.

Restore a desktop layout.

## Experiment 10 — Capability abstraction

Replace hardcoded "desktop mode" with a capability structure.

Example:

```text
DisplayCapability
InputCapability
PowerCapability
StorageCapability
AudioCapability
```

The remaining experiments should emerge from what these reveal.
