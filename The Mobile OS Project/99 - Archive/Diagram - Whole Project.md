> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> The hardware track drew our own module standard, dropped for MNT (D3). The current picture is in [[00 - Home]].

# Whole Project Architecture

```text
                         CONVERGENT COMPUTING
                                  |
              +-------------------+-------------------+
              |                                       |
       SOFTWARE TRACK                         HARDWARE TRACK
              |                                       |
       Linux / Wayland                     Modular platform
              |                                       |
        Compositor                         Mechanical rules
              |                             Electrical rules
     Convergence engine                     Module contracts
              |                             Discovery
       Adaptive shell                       Capabilities
              |                             Firmware
      Adaptive apps                         Power
              |                             Security
              |                             Compatibility
              |                                       |
              +-------------------+-------------------+
                                  |
                          FUTURE FULL SYSTEM
                                  |
                  +---------------+---------------+
                  |                               |
             Mobile context                 Desktop context
                  |                               |
              Touch-first                  Keyboard/mouse
              Small display                 Large display
              Compact UI                    Windows/workspaces
```

## The circle

The project eventually becomes a loop:

```text
Standardized hardware
        |
        v
Known capabilities
        |
        v
Convergent OS
        |
        v
Adaptive UI/app environment
        |
        v
Hardware can expand the available capabilities
        |
        +---------------------> back to OS
```
