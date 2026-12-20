> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> Assumes our own modular hardware abstraction under multiple OSes. Dropped (D3, D5).

# Android vs Project

```text
ANDROID
------------------------------------------------
Apps
Framework
Runtime / Native
HAL
Linux Kernel
Hardware


PROJECT'S LONG-TERM PLATFORM
------------------------------------------------
Apps
Convergent Shell
Capability / Context Engine
Wayland / OS services
Linux or another OS
Modular hardware abstraction
Module discovery/capabilities/power/security
Existing buses and protocols
Physical modules
```

## Key distinction

Android already has significant hardware abstraction.

The project adds a broader notion of:

```text
hardware capability
+
environment/context
+
adaptive presentation
+
potential cross-vendor physical modularity
```

The two concepts can eventually coexist.
