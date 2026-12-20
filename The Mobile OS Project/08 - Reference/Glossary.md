# Glossary

**Convergence**  
The ability of one computing environment to adapt between mobile and desktop interaction models.

**Convergent Shell**  
The user-facing system environment that changes layout and interaction policy according to available capabilities.

**Convergence Engine**  
The conceptual service responsible for detecting capabilities and selecting appropriate policies.

**Wayland**  
A protocol architecture in which clients communicate with a compositor responsible for presentation and input coordination.

**Compositor**  
The component responsible for composing application surfaces and coordinating displays/input.

**wlroots**  
A C library/toolkit used as a foundation by Wayland compositors.

**Smithay**  
A Rust framework/ecosystem for building Wayland compositors.

**DRM/KMS**  
Linux kernel graphics infrastructure used for direct rendering and display mode setting.

**HAL**  
Hardware Abstraction Layer; Android's interface boundary between framework-level behavior and hardware-specific implementations.

**Project Treble**  
Android architecture work that established a more stable separation between the Android framework and vendor implementations.

**GKI**  
Generic Kernel Image; Android's approach to separating a common kernel core from vendor-specific modules.

**MIPI**  
A family of mobile hardware interface specifications.

**Capability**  
A machine-readable description of something currently available to the computing environment, such as an external display, keyboard, pointer or storage device.

**Module Contract**  
The defined interface a hardware module must implement to be considered compatible with a modular platform.

**Conformance Test**  
A test suite used to determine whether an implementation follows the platform specification.

**Reference Implementation**  
A concrete implementation used to demonstrate that a specification works.

## Added 2026-12-20

**Compute module**  
Swappable board holding the SoC, RAM and their power circuitry. Plugs into the carrier board. See [[Compute Module]].

**Carrier board**  
The phone-specific main board the compute module plugs into. Display, modem, battery, USB-C, cameras. My own design.

**SoC**  
System on Chip: CPU, GPU, display controllers and more on one chip.

**Device tree**  
A data file that tells an ARM Linux kernel what hardware exists and how it's wired, since ARM hardware can't be auto-discovered like PCI.

**Mainline**  
Code merged into the official upstream Linux kernel (or Mesa), as opposed to a vendor's private fork.

**Mesa**  
The open-source userspace graphics driver stack (OpenGL/Vulkan) on Linux.

**EDID**  
Data a monitor sends describing itself. Used to remember Desktop/Mobile per display.

**Per-output policy**  
Each display gets its own UI rules (mobile or desktop) inside one compositor. See [[Per-Output Compositor]].

**Wayland seat**  
A group of input devices sharing one focus.

**phoc / Phosh**  
wlroots compositor / mobile shell from the Librem 5 project.

**tinywl**  
wlroots' minimal example compositor.

**DP Alt Mode**  
USB-C mode where the connector's high-speed lanes carry DisplayPort video.

**USB-PD**  
USB Power Delivery. Negotiates power and alternate modes over USB-C.

**FPC / B2B**  
Flexible printed cable / board-to-board connector. Thin ways to join boards.

**MIPI DSI / CSI-2**  
Standard display / camera interfaces between the SoC and the panel or sensor.

**STEP model**  
Standard 3D CAD file of a physical part.

**QEMU / Renode**  
Emulators: generic machines (QEMU `virt`) / specific board models (Renode).

**phonesim**  
oFono's simulated modem.

**Waydroid**  
Runs Android in a container on a Linux kernel.

**Binder**  
Android's IPC mechanism. Needs kernel support.

**Play Integrity**  
Google's app attestation. Blocks many apps on non-certified systems.

**ModemManager / oFono**  
Linux daemons that control cellular modems.

**libcamera**  
Linux camera stack for complex camera pipelines.
