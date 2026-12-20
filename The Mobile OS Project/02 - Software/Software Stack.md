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
