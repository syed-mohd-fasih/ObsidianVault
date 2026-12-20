# Existing Project References

## Samsung DeX

Useful reference for desktop-style Android behavior.

Questions to study:

- What triggers desktop mode?
- How are outputs handled?
- How are apps presented?
- How does input change?
- What happens on disconnect?
- Which parts are Samsung-specific?

## Huawei desktop/projection

Previously explored using a Huawei Nova 11i with EMUI 14.2 / Android 12.

Useful as a real-world example of:

- wireless projection
- phone/display relationships
- vendor-specific desktop functionality

## postmarketOS

Useful as a mobile Linux foundation/reference.

Questions:

- How are phone-specific hardware components integrated?
- How much is mainline?
- How is the graphical session organized?
- Which devices have useful external-display support?

## PinePhone / PinePhone Pro

Useful as an open mobile Linux reference.

Important lesson:

A developer-friendly phone does not automatically have the compute power of a modern flagship.

The project should therefore separate:

- openness
- performance
- repairability
- external display
- Linux support

## Fairphone

Useful reference for repairability and modular replacement.

Important distinction:

Repairable ≠ fully upgradeable ≠ open cross-vendor modular platform.

## Project Ara

Useful historical reference for modular smartphone architecture.

Key lesson:

Physical modularity alone does not automatically produce a sustainable ecosystem.

## Framework

Useful conceptual reference for:

- documented interfaces
- repairability
- upgradeability
- ecosystem thinking

The long-term idea asks what happens if similar principles are applied to mobile computing at a standardized platform level.

## Added 2026-12-20

### MNT Research (Reform, Pocket Reform)
**Primary reference** (D3). Open-hardware laptops with interchangeable processor modules and published KiCad sources. The module ecosystem is what the device builds on. See [[Compute Module]]. https://mntre.com #verify

### Purism Librem 5
Mainline-Linux phone that uses **M.2** cards for modem and Wi-Fi. A real-world data point for the modem daughterboard vs M.2 question, and the origin of **Phosh/phoc**, which the compositor reuses. Also a lesson in how thick a modular phone gets. #verify thickness

### Phosh / phoc
Mobile shell (GTK) and its wlroots compositor (phoc). The planned compositor is a phoc fork with desktop policy on external outputs. See [[Per-Output Compositor]].

### PinePhone / PinePhone Pro (update)
Useful for mainline driver history (modem EG25-G, cameras). Not a target device (D1).

### Framework (update)
Its swappable **mainboard** is the direct analogy for the compute module upgrade path.
