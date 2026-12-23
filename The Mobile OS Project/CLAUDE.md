# CLAUDE.md — Desktop-First Modular Linux Phone

This vault is the single source of truth for a long-term personal project: designing my own repairable, modular mobile device that runs mainline desktop Linux and becomes a full desktop when docked. Read this file fully before touching any note.

## Who this is for

- Me first. I'm a full-stack (web) developer with no electronics background, learning hardware and low-level Linux from scratch. The learning curve is part of the point.
- Built for myself (Omarchy-style: "this is how *I* want it"). Everything open source and documented. Any public release is years away (4–5+).

## Core vision

A phone whose core is a **desktop-class Linux machine**. The mobile UI is just a front. Plug in a screen, keyboard and mouse and it's a full Linux desktop, not a scaled-up phone UI (think Samsung DeX, but real mainline Linux and real desktop apps).

"Desktop-first" means **architecture and compute**, not forcing desktop UI onto a 6" screen. Each display gets the UI that suits it.

## Locked decisions (as of 2026-12-20)

1. **My own device, not ports.** No trying to support every phone on the market. One hardware definition: one kernel config, one device tree. **Exception (D29):** also port to at least one prebuilt device the community has already done some work on; mainline isn't required there.
2. **Service-swappable, not hot-swappable.** Power off, a few screws and connectors, swap the part. Not Project Ara. Swappable parts:
   - Compute module (SoC + RAM): the main upgrade path, Framework-mainboard style
   - Modem: small daughterboard (FPC/board-to-board, screwed down) preferred over a full M.2 card for space; M.2 still an option to evaluate
   - Battery: pull tab or clips, no glue
   - Display: screws + FPC
   - Cameras: small FPC modules
   - USB-C port: its own daughterboard (it's the docking/desktop link and a wear part)
3. **Compute modules on an existing standard.** Don't invent a module standard. Primary reference: MNT Research's open processor-module ecosystem (MNT Reform / Pocket Reform). My original contribution is the **phone-shaped carrier board + case**, ideally adapted from MNT's open design files.
4. **Physical envelope.** Huawei Nova 11i footprint as the *preferred* reference (not locked; trade-offs judged case by case): **164.6 × 75.6 mm**, corners rounded as needed. Thickness target **~10–11 mm**, accepted as the cost of a swappable compute module (8.6 mm original is too thin for a module stack). Battery sits beside the board stack, not under it.
5. **Software.** Mainline desktop Linux, no Android underneath. Telephony, Wi-Fi, cameras via standard daemons (ModemManager/oFono, NetworkManager, libcamera), independent of the UI. Android apps run only as a guest in a container (see 8).
6. **Compositor.** One Wayland compositor (wlroots, C) with **per-output policy**: mobile shell rules on the built-in panel (reuse Phosh components), full desktop window management on external displays, both running concurrently. Hard problems: moving a live window between outputs, input-seat routing. Display chooser: new external output asks "Desktop or Mobile?", remembers per EDID; built-in panel defaults to mobile. Capability detection (screen size, keyboard, pointer, power) only *suggests* the chooser's default; the user's per-EDID choice wins.
7. **Emulate before spending.**
   - Software: QEMU (aarch64 `virt`, multi-head virtio-gpu, oFono `phonesim` for a fake modem) → Renode with a board description matching my spec.
   - Hardware: virtual chassis in FreeCAD using real STEP models of parts; KiCad later for boards.
   - Then real hardware in this order: one compute module on a dev setup → custom carrier board.
8. **Android apps supported, in a container.** Waydroid as the starting point, on our own kernel (binder enabled); Android is never the base system. First versions crude. Requires a GPU with a mainline Mesa driver for hardware rendering.
9. **Phone first.** Android-like aggressive power management by default; full performance only when docked or explicitly toggled. The phone screen runs phone-suitable apps; apps move between screens by shortcut or by dragging (D27). One shared input seat.
10. **Wireless is non-negotiable.** Modem, Wi-Fi and Bluetooth (main audio path) must have solid mainline support.

## Honest limits to keep in view

- Emulation proves software, not physics: power, thermals, RF/antennas, carrier certification and SoC vendor access can't be emulated.
- Phone SoC = phone-class performance. "Full desktop" means real desktop software and UX, not laptop-class speed.
- Modularity costs thickness and some efficiency. That's an accepted trade.
- Android apps that check Play Integrity (banking, Google Wallet, some games) mostly won't work; Google services need microG/GApps.

## Superseded ideas (keep, mark as superseded, never delete)

- Project Ara-style hot-swappable modules / custom backplane: dropped (thickness, signal integrity, no ecosystem).
- Inventing my own module interconnect standard: dropped in favour of an existing one (MNT).
- OS running on "virtually any mobile device": dropped (porting pain). Partly returns as "any device built on the module spec."
- Hot-swapping between mobile and desktop compositors on dock: replaced by one compositor with per-output policy.
- WSL2 + external SSD dev environment: obsolete, laptop now runs EndeavourOS (Arch-based, KDE).
- Starting with postmarketOS/Plasma Mobile contributions: still useful for learning and credibility, no longer the main path.
- Software-first, modular hardware as a later layer: replaced by the roadmap below (hardware and software in parallel).
- One global mobile/desktop mode decided by capabilities: replaced by per-output policy; capabilities now only suggest the chooser default.

When a note describes one of these as current, add a callout at the top:
`> [!warning] Superseded (2026-12-20) — see [[Decisions]]` and a one-line reason. Don't rewrite the body.

## Roadmap (rough, no dates)

0. **Vault takeover:** audit existing ChatGPT-era notes, mark superseded content, restructure.
1. **Paper spec (interface-level):** compute module choice, plus the *kinds* of modem, display + display-out path (USB-C DP Alt Mode), battery, cameras, sensors. Exact part models are chosen just-in-time, after the software runs; all specs stay theoretical until purchase. Prefer parts with mainline Linux support; the GPU must have a mainline Mesa driver.
2. **Software on QEMU:** Arch-based distro (Arch Linux ARM + own device repo), per-output window policy on KWin + Plasma Mobile/SHIFT (D26; phoc fork as fallback) → Waydroid.
3. **Virtual chassis:** FreeCAD layout inside the envelope.
4. **Renode board model** matching the spec.
5. **First purchase:** one compute module + dev setup.
6. **Carrier board design** (KiCad), adapted from MNT's open files.
7. Prototype, iterate, document everything.

## Dev environment

- Laptop: Huawei MateBook D15, i3 10th gen, 8 GB RAM, 256 GB, EndeavourOS KDE.
- ARM emulation on x86 is slow. Develop compositor code natively on x86 where possible; use ARM emulation for integration testing.

## Vault conventions

- Use Obsidian `[[wikilinks]]` for internal links; keep links valid when renaming or moving notes.
- One topic per note. Prefer updating an existing note over creating a near-duplicate.
- Keep a `Decisions` note as a dated log: decision, date, reasoning, what it replaced. It lives at the vault root (`Decisions.md`).
- Folders are numbered; note filenames are not (so `[[Note Name]]` links resolve). Fully superseded notes move to `99 - Archive/` with the warning callout; partly superseded notes get a `> [!note] Partly superseded` callout naming the affected sections.
- Mark uncertain or unverified facts (part availability, prices, specs) with `#verify` and a source link when known. Don't present guesses as specs.
- Never delete notes or content without asking me first. Superseded ≠ deleted.
- Before any large restructure, summarise the plan and wait for my go-ahead. The vault is under git; small, reviewable commits.

## How to work with me

- Explain the *why* when introducing hardware or low-level concepts; I'm learning, and I want to understand, not just copy.
- Be honest about feasibility. Push back when something won't work.
- Don't re-litigate locked decisions unless I ask or new facts change them; if they do, say so explicitly.
