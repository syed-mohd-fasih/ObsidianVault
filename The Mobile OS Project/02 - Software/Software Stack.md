> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - The separate "Capability / Context Engine" layer: policy now lives **inside the compositor**, per output (D6, D9).
> - "Potential full OS distribution": the base is an existing distro (Arch ARM, Debian arm64 or Alpine; open in [[Roadmap]]). See the current stack at the bottom.

# Software Stack

The conceptual stack currently looks like this:

```text
Applications
      |
System UI / Shell
      |
Convergence Engine
      |
Wayland compositor
      |
Linux userspace / system services
      |
Linux kernel
      |
Hardware
```

A more detailed future stack:

```text
+--------------------------------------+
| Applications                         |
+--------------------------------------+
| Convergent Shell / System UI         |
+--------------------------------------+
| Capability / Context Engine          |
+--------------------------------------+
| Window / Workspace / Output Policy   |
+--------------------------------------+
| Wayland Compositor                   |
+--------------------------------------+
| Input / Audio / Device Services     |
| libinput / PipeWire / udev / etc.   |
+--------------------------------------+
| Linux graphics + kernel subsystems  |
| DRM/KMS, drivers, power, networking |
+--------------------------------------+
| Hardware                            |
+--------------------------------------+
```

## Why start here?

This allows the core idea to be proven without:

- writing a kernel
- creating an entire Linux distribution
- writing every hardware driver
- building a package manager
- inventing a display server

The early project is primarily about the **convergence layer**.

## Long-term

The project may eventually own more of the stack:

```text
custom system applications
        |
custom shell
        |
custom convergence services
        |
OS integration
        |
mobile hardware support
        |
potential full OS distribution
```

## Current stack (2026-12-20)

```text
+---------------------------------------------------------+
| Linux desktop apps        | Android apps (Waydroid)     |
+---------------------------------------------------------+
| Mobile shell (Phosh parts)  |  Desktop shell / panel     |
+---------------------------------------------------------+
| Per-Output Compositor (wlroots, C, phoc fork)           |
|   per-output policy + display chooser (EDID memory)     |
|   capability detection -> chooser default (D9)          |
+---------------------------------------------------------+
| System services: ModemManager/oFono, NetworkManager,    |
| libcamera, PipeWire, udev, logind, UPower, iio-sensors  |
+---------------------------------------------------------+
| Base distro: Arch Linux ARM + own device repo (D13)     |
+---------------------------------------------------------+
| Mainline Linux kernel: one config, one device tree      |
+---------------------------------------------------------+
| Carrier board (mine) + MNT compute module               |
+---------------------------------------------------------+
```

See [[Per-Output Compositor]], [[System Services]], [[Android Apps]], [[Compute Module]].
