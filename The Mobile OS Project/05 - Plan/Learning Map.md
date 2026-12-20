> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - C, Linux, graphics, Wayland, wlroots: **unchanged.**
> - Android section: lower priority. Binder is still relevant because Waydroid needs it (D8).
> - **Missing tracks added at the bottom:** electronics basics, PCB/KiCad, CAD/FreeCAD, emulation, mobile hardware buses.

# Learning Map

## C

Prior experience:

- C was the first language in the user's university Programming Fundamentals course.
- The user also began programming with CS50 Programming Fundamentals.
- C is therefore a comfortable low-level starting point.

Topics to refresh:

- pointers
- memory
- structs
- function pointers
- ABI
- dynamic linking
- POSIX
- file descriptors
- processes
- threads
- event loops

## Linux

Learn:

- kernel vs userspace
- processes
- syscalls
- devices
- udev
- systemd/logind
- permissions
- filesystems
- sockets
- IPC

## Graphics

Learn:

- DRM
- KMS
- GPU buffers
- modesetting
- framebuffer concepts
- synchronization
- rendering pipeline

## Wayland

Learn:

- protocol model
- clients
- compositor
- surfaces
- outputs
- seats
- input
- xdg-shell

## wlroots

Learn enough to understand:

- backends
- outputs
- inputs
- renderer
- scene graph
- compositor event flow

## Rust

Rust is not the first implementation language for this project, but should not be ignored.

Smithay provides a Rust-based compositor ecosystem.

Later Rust knowledge can be useful for:

- safe systems components
- services
- tooling
- components where memory safety is valuable

## Mobile Linux

Eventually learn:

- Android/Linux kernel differences
- device trees
- ARM boot process
- vendor kernels
- mainline kernels
- mobile power
- suspend/resume
- modem architecture
- touchscreen
- camera pipelines
- battery/charging

## Android

Learn:

- AOSP architecture
- HAL
- Binder
- Treble
- VINTF
- GKI
- vendor modules
- system/vendor separation

This is particularly important for understanding what Android already solved and where the project's own platform would need to differ.
