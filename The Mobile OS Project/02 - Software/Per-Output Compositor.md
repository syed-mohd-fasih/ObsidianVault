---
title: Per-Output Compositor
type: design
status: draft
---

# Per-Output Compositor

The current design (D6, refined by D9). Earlier thinking lives in [[Compositor and Wayland]], [[Convergence Model]] and [[Convergence Engine]].

## The idea

**One** Wayland compositor (wlroots, C), with **one policy per output (display)**:

```text
                 ONE compositor, ONE session
                            |
          +-----------------+-----------------+
          |                                   |
   Built-in panel                      External display
   policy = MOBILE (default)           policy = DESKTOP or MOBILE (chooser)
   Phosh-style shell                   full desktop window management
   fullscreen apps, gestures           overlapping windows, panel, workspaces
          |                                   |
          +---------- both live at once ------+
```

The difference from the old model: the old model had one global state, *the system* was in MOBILE or DESKTOP mode. Now each display has its own state, so the phone screen can stay a phone while the monitor is a desktop.

## Display chooser (D6 + D9)
1. A new external output appears. Read its **EDID**, the small data block every monitor sends describing itself (maker, model, serial, resolutions).
2. If this EDID was seen before, apply the remembered policy.
3. If not, ask **"Desktop or Mobile?"**. The default suggestion comes from capabilities (D9), for example "large display + keyboard + pointer attached → suggest Desktop."
4. Remember the answer per EDID. The built-in panel defaults to Mobile.

## Hard problems (named in CLAUDE.md)
- **Moving a live window between outputs.** A window on a mobile output is fullscreen and touch-sized. Moving it to a desktop output means a new size, a new scale and possibly a different DPI, with no app restart. Same in reverse on **unplug**: windows on the external display must land somewhere sensible on the phone (the old [[Convergence Engine]] unplug flow is still the right checklist).
  - **Direction:** moving is a "Move to other screen" action or a drag (D27). The phone screen runs phone-suitable apps only (D21, [[Device Modes]]).
- **Input-seat routing.** In Wayland a *seat* is a group of input devices (keyboard, pointer, touch) with one focus. Touch on the phone screen and a mouse on the monitor at the same time raises the question: one seat or two? Which output gets keyboard focus?
  - **Decided: one shared seat** (D20), like desktops. Focus rules come at implementation.

## Prior art (checked 2026-12-20)
Phosh already has a **global docked mode** (extends to the external screen, stops auto-maximizing). Lomiri does mode-based convergence on one external display. Neither runs both UIs at once. Our change is "docked: global" → "docked: per output". Details and sources: [[Reuse Map#Prior art for convergence (checked 2026-12-20)]]. Watch **SHIFT** (2026).

## Build path (roadmap step 2)
0. **Study first:** run Phosh docked mode (nested/QEMU) and read how phoc decides docked vs undocked. Skim Lomiri's and SHIFT's approach.
   - **Phosh: done 2026-12-21** (lab experiment 01). Docked mode is one global switch; the shell moves wholesale to the monitor and the phone panel is left as empty desktop space. Detection = chassis `handset` + external display + pointer. The adaptive-app filter already does D21's job. Our gap is confirmed. See [[Reuse Map#Prior art for convergence (checked 2026-12-20)]].
   - **Plasma Mobile + SHIFT: done 2026-12-21** (lab experiment 02). Both use one global flag that rewrites KWin's config. SHIFT adds a polished desktop (dock, drawer, tiling with per-screen layouts) on the primary screen only. Neither keeps a phone UI on the panel while the monitor runs a desktop. Reusable on the KWin path: SHIFT's dock/drawer QML, tiling script, envmanager pattern.
   - **Decided 2026-12-21 (D26): KWin path.** Per-output window policy as a KWin script first (lab experiment 03), Plasma Mobile shell on the panel, SHIFT desktop on external outputs. phoc fork is the fallback.
   - **First prototype works, 2026-12-21** (lab experiment 03). A KWin script (`peroutputwindows`, about 130 lines QML/JS, based on `convergentwindows`) applies phone policy (borderless, maximized) on the built-in output and desktop policy (decorated, floating) on others, **at the same time**. Meta+Shift+M moves a window to the other screen and the policy follows (D21). Still global: shell chrome (SHIFT's dock sits on the primary output), app filtering, launch placement. Next: per-output shell chrome (lab 04).
   - **Per-output shell chrome works, 2026-12-21** (lab experiment 04). Phone status bar, nav bar and app drawer on the phone output; SHIFT's desktop top bar and dock on the monitor, at the same time. SHIFT's global `convergenceModeEnabled` became a per-screen check, and its chrome window is created for the right output from C++ (setting it from QML crashed plasmashell in Qt Wayland). Still open: dock task list is global, launch placement follows focus, app filtering (D21).
   - **Monitor hotplug works, 2026-12-21** (lab 04, nested/virtual only). Unplug: desktop chrome goes away, apps on the monitor fall back to the phone in phone style. Plug in a different monitor: the chrome is rebuilt there at the new size. 3 cycles, no crash. Needs a re-test on real DP Alt-mode hardware.
   - **04 loose ends closed, 2026-12-21.** Monitor dock lists only the monitor's apps. New apps open on the *active* screen (last touch, pointer or focus), so tapping the phone drawer opens apps on the phone. The phone's app drawer hides desktop-only apps (D21, proposed rule: phone metadata → show; terminals/dev tools → hide; else show). Drag-across also works, and stays (D27).
   - **Cleaned up, 2026-12-22.** The prototype is now four small patches with an opt-in setting (`perOutputConvergence`), ready to offer to SHIFT's author. Hotplug re-tested, no crashes. **App filtering is dropped for now:** both screens list all apps (see the note on D21).
   - **Runs on ARM, 2026-12-23** (lab experiment 05). Same shell on Arch Linux ARM in QEMU, with KWin driving the display directly instead of nested. Moves, drag and unplug/replug pass. Three bugs found and fixed: clicks on the monitor were blocked after a replug, holding the move shortcut bounced the window, and the monitor was the active screen at startup. Details: [[ARM Virtual Device Results]].
1. **tinywl**, wlroots' minimal example compositor, run **nested** (as a window inside KDE on the laptop). Learn the event flow.
2. Add a second output (nested multi-output, or QEMU multi-head, see [[Emulation Plan]]) and a per-output policy flag.
3. **Fork phoc**, the wlroots compositor under Phosh. It already has the mobile half. Add the desktop policy to external outputs.
4. Reuse Phosh components (shell, on-screen keyboard squeekboard, notifications) for the mobile side.

## Backlog carried from the old roadmap
From [[Five Year Roadmap]] stages 3–5, still valid: workspace behaviour, app placement memory, graceful unplug, persistent app state, and system apps (settings, launcher, file manager, display/input settings, power controls).

## Android windows
Waydroid's multi-window mode gives each Android app its own Wayland window. The compositor treats it like any other window, crude at first. See [[Android Apps]].
