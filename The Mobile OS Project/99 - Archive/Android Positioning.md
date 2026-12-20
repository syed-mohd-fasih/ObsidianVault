> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> Assumes a modular standard under "Android / Linux / other OS". Now mainline Linux only, with Android apps as a container guest (D5, D8).

# Where This Fits Relative to Android

Android's software architecture is broadly:

```text
Applications
    |
Android Framework
    |
Android Runtime / Native Libraries
    |
HAL
    |
Linux Kernel
    |
Hardware
```

The project's convergent environment is not intended to be "another Android."

It can initially be built on Linux and can eventually be its own OS environment.

## HAL distinction

Android's HAL already abstracts hardware.

Conceptually:

```text
Android Framework
       |
    Camera HAL
       |
 Vendor implementation
       |
 Camera hardware
```

The project's convergence work is above/beside this at first: it concerns the session, compositor, outputs, inputs and adaptive environment.

The eventual modular-hardware project would address a deeper boundary beneath OS-specific abstractions.

## Treble / vendor boundary

Project Treble is relevant because it demonstrates the importance of a stable interface between generic Android and vendor-specific implementation.

The long-term modular-platform idea asks a different but related question:

> Can the physical mobile computer itself have a standardized interoperability boundary so that independently manufactured modules can work together?

Thus:

```text
Android / Linux / future OS
          |
      OS interfaces
          |
   Modular platform
          |
   physical modules
```

The modular platform should not be confused with Android.
