> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - MIPI DSI/CSI-2 and USB-C/DisplayPort: **directly relevant** to the carrier board and the display-out path. See [[Paper Spec]].
> - "Key distinction" (what *our* modular platform would additionally need): **superseded**, since we use MNT's module standard (D3).

# Existing Standards and Why They Matter

The project should build on existing standards rather than reinventing every interface.

## MIPI

MIPI already covers many mobile interfaces, including areas such as:

- camera
- display
- sensors
- audio
- chip-to-chip communication

Examples discussed:

- MIPI CSI-2
- MIPI DSI / DSI-2
- MIPI I3C

The project does not need to replace these.

Instead it can specify how modules use existing interfaces within a larger modular architecture.

## USB / USB-C / DisplayPort

External connectivity already has strong standards.

USB-C, USB4 and DisplayPort can provide:

- external displays
- peripherals
- docks
- storage
- input devices

This is important because the convergence prototype can leverage existing external hardware instead of inventing a dock protocol.

## PCIe / storage

Depending on the eventual hardware design, PCIe and standards such as UFS could participate in module connectivity.

## Key distinction

Existing standards answer questions such as:

> How does this electrical/protocol interface communicate?

The proposed modular platform additionally needs to answer:

> What is this module? What capabilities does it have? How is it powered? What firmware does it require? Is it compatible? How is it discovered? How is it managed by the OS?
