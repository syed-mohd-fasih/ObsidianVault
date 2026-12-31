---
title: Decisions
type: log
status: active
---

# Decisions

Dated log of project decisions. Newest dates first. Each entry says what was decided, why, and what it replaced.
Superseded decisions are never deleted: they are marked and point to what replaced them.

Earlier (ChatGPT-era, undated) decisions are kept frozen in [[Early Decisions]]. Each one is accounted for in [[#Carried over from Early Decisions]] below.

---

## 2026-12-31: Our own shell

### D33. The shell is our own, in Quickshell, instead of SHIFT (amends D26, settles D18)
- **Decision:** Our Quickshell shell is the main direction, for the phone and the desktop. KWin stays the compositor.
- **Why:** It was easier to move forward with.
- **May be revisited.** The SHIFT branches stay as they are, but get no more work: the `lab/cleanup` build and its replug test are dropped.
- **The price:** features SHIFT and Plasma Mobile have that we must build ourselves: [[SHIFT and Plasma Mobile Compared]].
- **Replaces:** "Plasma Mobile as the phone shell and SHIFT's pieces for the desktop side" in D26, and the fork-and-upstream path in D18. The KWin half of D26 stands.

---

## 2026-12-27: No more prompt

### D32. An external screen is always a desktop (amends D6 and D9)
- **Decision:** The built-in screen is the phone. Every external screen gets the desktop shell, wide or tall, whatever its orientation. The "Desktop or Mobile?" prompt is gone, and so is the remembered answer per monitor.
- **Why:** Nobody connects a phone screen as an external monitor. The prompt asked a question with only one sensible answer, and a misclick was remembered.
- **Replaces:** The display chooser in D6 and all of D9. The rest of D6 stands: one compositor, both shells at once.

---

## 2026-12-25: The design

### D31. The FenrirOS design is the visual target, applied step by step
- **Decision:** The look comes from my [FenrirOS mockup](https://claude.ai/artifact/NM4PeKZBfTah5ZnHV4LP4L), one piece at a time. Small corners and 45° cuts are done one control at a time, and so are icons. The boot screen stays simple for now.
- **Our own decisions win** where the mockup differs on windows, workspaces and control: unplugging moves apps to the phone (D30) instead of parking them, one session runs across both screens, and input stays as it is.
- **Why:** Functional first. What fits where is in [[Interface Design]].

---

## 2026-12-24: Unplugging

### D30. Unplugging the monitor moves every app to the phone
- **Decision:** When the monitor is unplugged, all its apps move to the phone screen and keep running, including desktop-only ones like an IDE. Nothing is closed, paused or hidden.
- **Why:** Simple and predictable, and nothing gets lost. It's also what the shell already does.
- **Replaces:** The open question in [[Device Modes]] about desktop-only apps when undocking. D21 still decides what the phone shows by default.

---

## 2026-12-23: Glue first, and one prebuilt device

### D27. Dragging windows between screens stays (amends D21)
- **Decision:** Windows can be dragged between the phone screen and the monitor, alongside the "Move to other screen" shortcut.
- **Why:** This stage is glue, not polish: get the pieces to stick together before welding them in.
- **Replaces:** The "not drag and drop" part of D21.

### D28. No purchases yet
- **Decision:** Buy nothing for now: no Tachyon, no Quasar, no ODM sample. **Building my own device still stands** (D1).
- **Why:** The choice to build my own came partly from excitement and partly from frustration at how hard porting is. The goal holds, but it shouldn't rush a purchase.
- **Replaces:** Nothing. Puts the first-purchase proposal in [[Sourcing the Device]] on hold.

### D29. Port to at least one prebuilt device (amends D1)
- **Decision:** Get this OS running on **at least one** prebuilt device, as well as building my own. An ODM phone is still wanted, but the device can change, for example to a Fairphone or OnePlus.
- **The condition:** the community must already have done *some* work on that device. No building drivers, ports or glue from scratch. Mainline support is **not** required, and neither is fully open source.
- **Why:** To see it run on real hardware. My own device will be easier in one way, since I'll know what sits where, but it's much further off.
- **Limits:** this is for the prebuilt device only. My own device keeps mainline and no vendor kernel (D5, D12, D14).
- **Replaces:** "No ports" in D1, for this one case. Also D12's ODM rejection, if an ODM phone meets the condition.
- **Open:** which device. See [[Existing Device Options]].

---

## 2026-12-21: First lab results

### D26. Compositor base: KWin + Plasma Mobile/SHIFT (resolves D16, applies D18)
> **Partly superseded by D33 (2026-12-31):** the shell is our own, in Quickshell. KWin stays.

- **Decision:** Build per-output convergence on **KWin**, with Plasma Mobile as the phone shell and SHIFT's pieces (dock, drawer, tiling, envmanager) for the desktop side. First step: a KWin script that picks phone or desktop window policy **per output** instead of from the global flag.
- **Why:** Lab experiments 01–02 showed Phosh, Plasma Mobile and SHIFT all use one global docked switch, so none solves the problem and the question became which base is cheapest to make per-output.
  - KWin's window policy is in JS/QML scripts (`convergentwindows`, about 200 lines), so the prototype is a script, not a C fork.
  - Plasma already creates shell containments per screen.
  - SHIFT supplies a finished desktop. The fork-and-upstream path (D18) is open: a draft email to SHIFT's author exists.
- **Cost / risk:** KWin + Plasma are heavier than phoc + Phosh, which works against D25 (phone-first power). Re-check once power can be measured.
- **Measured 2026-12-22** (lab experiment 10, laptop, no apps open): our stack uses about 550–650 MB against Phosh's ~200 MB, and both are near idle once settled. Affordable with 8 GB, so D26 stands. Real battery use still needs the phone chip.
- **Replaces:** D6's "wlroots/phoc fork" as the build path. D6's *goal* (one compositor, per-output policy) stands. **phoc fork = fallback** if KWin proves too heavy.

---

## 2026-12-20: Open-decision sweep

### D18. Compositor stack: test SHIFT, then fork-and-upstream or keep the original (refines D16)
> **Settled by D33 (2026-12-31):** our own shell, no SHIFT fork.

- **Decision:** If testing shows SHIFT helps, fork its repo, build per-output behaviour on it, and **send it back upstream as a PR** when ready. If it doesn't help, keep D6 (wlroots/C/phoc fork).
- **Why:** Reuse a shared vision instead of competing with it. Upstreaming keeps us off a lonely fork.
- **Note:** contacting SHIFT's author is planned, but not yet. You'll email him yourself.

### D19. Modem daemon: whichever is best supported for our hardware and stack
- **Decision:** ModemManager vs oFono is chosen by **support for our modem and compositor stack**, not preference.
- **Why:** Pragmatism. Note: both Phosh and Plasma Mobile build on ModemManager, so it's the likely winner either way #verify. oFono `phonesim` may still be used for emulated tests.

### D20. One shared set of inputs
- **Decision:** One shared input set (one Wayland seat) across all screens, like desktops today. An attached keyboard/mouse is *the* keyboard/mouse. No separate input sets per screen. Details settled during implementation.
- **Why:** Simple, familiar, matches every desktop OS.

### D21. Phone mode runs phone-suitable apps; moving apps is an explicit action
- **Decision (direction):**
  - The phone screen runs apps that make sense on a phone: simple apps, APKs, games. No terminal, IDEs or large desktop apps by default.
  - Moving an app between screens is an **explicit action** ("Move this app to the other screen"), not drag and drop.
  - Details later. See [[Device Modes]].
- **Why:** Desktop apps on a 6" touch screen are often unusable. An explicit move is predictable.
- **Note:** this revives the earlier idea of "application filtering by environment" ([[Five Year Roadmap]] stage 4).
- **Update 2026-12-22 (my decision):** the phone/desktop app split is **dropped for now**. Both shells list all apps. The rest of D21 stands.
- **Update 2026-12-23:** dragging between screens is allowed (D27).

### D22. Modem, Wi-Fi and Bluetooth must be properly supported, no compromises
- **Decision:** Cellular, Wi-Fi and Bluetooth are **must-haves with solid mainline support**. Bluetooth audio is first-class (primary audio use). Part support outranks form factor (M.2 vs daughterboard vs soldered) when choosing.
- **Why:** A machine without good wireless is useless today, and Bluetooth is the main audio path.
- **Replaces:** Narrows the open "Wi-Fi form factor" question in D17. Support decides it.

### D23. Exact part models are chosen just-in-time, after the software runs
- **Decision:** The display panel, cameras, battery/charger ICs, sensors and USB-C chips stay **interface-level** ("a MIPI-DSI panel", "a libcamera-supported sensor") until the software runs properly and a part can no longer be left unnamed. Every spec is theoretical and virtual until purchase, and may change with budget and market availability (including the compute module).
- **Why:** Parts and prices change. Choosing early locks in guesses.
- **Replaces:** Changes roadmap step 1 from "choose parts" to "interface-level spec". See [[Roadmap]].

### D24. Envelope: Nova 11i size is preferred, not locked (relaxes D4)
- **Decision:** 164.6 × 75.6 mm and ~10–11 mm remain the **preferred** target. Where it becomes too costly (module fit, battery, thermals), trade-offs are judged case by case.
- **Why:** The fit risk is real. Better to know which corners can be cut than to break the design on a number.
- **Replaces:** "Locked" status of D4's dimensions.

### D25. Phone-first power: aggressive by default, full power only when docked or toggled
- **Decision:** The device behaves primarily as a smartphone, with power management as aggressive as Android's. Full performance only when **docked** or **explicitly toggled**. See [[Device Modes]].
- **Why:** It's a phone first. This also targets the mainline standby gap (~15 h estimate) directly.
- **Honest note:** matching Android's standby on mainline is probably the single hardest software problem in the project.

---

## 2026-12-20: Working method and pending calls

### D15. Test each piece on its own, then integrate on the virtual device
- **Decision:** Every component gets tested individually first, in its own repo (or folder of a code repo, separate from this vault): compositor options, Waydroid, modem stack (phonesim), Arch ARM image, kernel config, etc. Only then do they come together on the virtual device (QEMU → Renode, FreeCAD chassis), and finally on real hardware.
- **Why:** When something breaks you know which piece did it. Each test also answers an open question on its own.
- **Replaces:** Nothing. Defines how [[Roadmap]] steps 2–4 are worked.

### D16. D6 stack stays, but goes under test (KWin/SHIFT vs wlroots/phoc)
- **Decision:** D6 (wlroots, C, phoc fork) is **unchanged for now**. No fork of SHIFT yet. Phosh docked mode and SHIFT (Plasma Mobile on KWin) are each tested individually under D15. The stack is decided from those results.
- **Why:** New fact: SHIFT shares the vision on a KWin/Plasma stack. KWin is the desktop already in daily use and QML suits a web background, but SHIFT's docked behaviour is undocumented and it may be stalled. See [[Reuse Map]].
- **Replaces:** Nothing yet. Flags D6 as open to revision.

### D17. Wi-Fi/Bluetooth live on the carrier board
- **Decision:** Wi-Fi/BT goes on the carrier board. Whether it's an M.2 card or a low-power soldered part is still open ([[Paper Spec#Wi-Fi and Bluetooth]]).
- **Why:** The Quasar module has no Wi-Fi, BT or modem.
- **Replaces:** The open question of where Wi-Fi/BT lives.

---

## 2026-12-20: Kernel

### D14. Mainline-based kernel with our own patch set (clarifies D5)
- **Decision:** The kernel is upstream Linux plus a small patch set of our own (device tree, defconfig, Cachy-style tuning, phone fixes borrowed from MNT/postmarketOS). The vendor BSP kernel is rejected. See [[Kernel Strategy]].
- **Why:** "Mainline" means where the source comes from, not "untuned". CachyOS is mainline plus patches. The vendor kernel would bring Qualcomm's tuned battery and camera drivers sooner, but at the cost of a frozen version and a closed GPU stack, which breaks the desktop, Wayland and Waydroid all at once.
- **Replaces:** Nothing. Clarifies D5.

---

## 2026-12-20: Base distro

### D13. Arch-based
- **Decision:** The base distro is **Arch-based**: Arch Linux ARM as the starting point, with our own repo on top for device packages (kernel, firmware, compositor).
- **Why:** It matches the laptop (EndeavourOS), and the Omarchy-style "how *I* want it" approach. Rolling releases get new mainline kernel and Mesa work quickly, which matters while QCS6490 support is still landing.
- **Costs, accepted:**
  - Arch Linux ARM is a separate, smaller community project from Arch itself.
  - MNT ships Debian, so their device enablement has to be ported to PKGBUILDs.
  - postmarketOS (Alpine) has the most phone-specific packaging to learn from.
- **Precedent:** DanctNIX Mobile (Arch Linux ARM + Phosh for PinePhone). #verify current status
- **Replaces:** Open question "Arch ARM / Debian arm64 / Alpine" in [[Open Questions]].

---

## 2026-12-20: Compute clarification

### D12. MNT is the socket; the chip is chosen separately (clarifies D3)
- **Decision:** D3 picks MNT's **module interface** (200-pin SO-DIMM edge connector, MNT pinout). The SoC on the module is chosen on its own criteria: mobile-class power, mainline kernel, Mesa GPU. **Leading candidate: MNT Quasar (Qualcomm QCS6490).** Fallbacks: i.MX8M Plus (mature, low power, weak GPU, no DP), RK3588 (desktop power, phone-unfriendly power draw). See [[Compute Module]].
- **Why:** Most MNT modules use SBC/industrial chips that make poor phones. Quasar is a mobile-class chip with open GPU drivers (freedreno/turnip), upstream work by Linaro/Qualcomm and postmarketOS, and open hardware. Its QCS8550/8750 variants are pin-compatible, which gives a real upgrade path in the same socket #verify.
- **Accepted trade:** like every modern phone chip (and every PC), it needs **closed firmware blobs** (GPU, DSP, Wi-Fi). The kernel and drivers are open. A vendor-kernel BSP is **not** accepted.
- **Rejected for now:** going through an ODM. They build on the vendor's Android BSP, need large minimum orders, and are a product-launch route, not a personal prototype. Revisit near a public release (4–5+ years).
- **Replaces:** Nothing. Narrows D3.

---

## 2026-12-20: Vault takeover

### D1. My own device, not ports
- **Decision:** Build one device with one hardware definition: one kernel config, one device tree. No porting to existing phones.
- **Why:** Porting to many phones means fighting vendor kernels, closed bootloaders and undocumented hardware forever. One definition is the only scope one person can maintain.
- **Replaces:** "OS running on virtually any mobile device"; [[Phone Choices and Testing Strategy]]. Partly returns as "any device built on the module spec."

### D2. Service-swappable, not hot-swappable
- **Decision:** Power off, remove a few screws and connectors, swap the part. Swappable: compute module, modem, battery, display, cameras, USB-C port. See [[Device Spec]].
- **Why:** Hot-swap (Project Ara) costs thickness, signal integrity and a custom backplane, and it had no ecosystem behind it.
- **Replaces:** Ara-style hot-swap (web chats, never in the vault); the "stable chassis" list in [[Modular Architecture]], which treated display, battery and USB-C as fixed.

### D3. Compute modules on an existing standard (MNT)
- **Decision:** Don't invent a module standard. Use MNT Research's open processor-module ecosystem. My contribution is the phone-shaped carrier board and case. See [[Compute Module]].
- **Why:** A standard needs an ecosystem, governance and conformance testing, which is a project of its own. MNT's design is open, documented and shipping.
- **Replaces:** The open cross-vendor modular platform standard: [[Modular Platform]], [[Vendor Conformance]], [[Reference Platform vs Standard]].

### D4. Physical envelope
- **Decision:** 164.6 × 75.6 mm (Huawei Nova 11i footprint), corners rounded as needed, **~10–11 mm** thick. Battery sits beside the board stack. See [[Device Spec]].
- **Why:** A familiar, hand-tested size. The extra thickness is the accepted cost of a swappable module stack.
- **Replaces:** Nothing. This is new.

### D5. Software base: mainline desktop Linux
- **Decision:** Mainline desktop Linux with no Android underneath. Telephony, Wi-Fi and cameras go through standard daemons (ModemManager/oFono, NetworkManager, libcamera), independent of the UI. See [[System Services]].
- **Why:** Real desktop apps and a kernel I can actually maintain.
- **Replaces:** The "Android / Linux / other OS" framing in [[Android Positioning]].

### D6. One compositor, per-output policy
> **Partly superseded by D32 (2026-12-27):** no prompt and no remembered answer. External screens are always desktops.

- **Decision:** One wlroots compositor (C) with mobile rules on the built-in panel (reusing Phosh components) and full desktop window management on external outputs, both running at once. A new external output asks "Desktop or Mobile?", and the answer is remembered per EDID. See [[Per-Output Compositor]].
- **Why:** Restarting into a second compositor on dock kills the session. A single global mode can't handle "phone screen *and* monitor" at the same time.
- **Replaces:** Swapping between mobile and desktop compositors on dock (web chats); the single global MOBILE/DESKTOP state in [[Convergence Model]] and [[Convergence Engine]].

### D7. Emulate before spending
- **Decision:** QEMU → Renode for software. FreeCAD (with real STEP models) then KiCad for hardware. Then real hardware: one compute module on a dev setup → custom carrier board. See [[Emulation Plan]].
- **Why:** Mistakes are free in emulation and expensive in hardware. Also keeps the old principle "don't buy hardware to prove what can be proven without it."
- **Replaces:** Supersedes the older "don't buy a PinePhone yet" (moot: no PinePhone in the plan).

### D8. Android apps are supported, in a container
- **Decision:** Android apps run as a guest in a container on our Linux kernel. Waydroid is the starting point. Android is never the base system. First versions will be crude. See [[Android Apps]].
- **Why:** Real-world usability needs some Android-only apps. A container keeps D5 intact.
- **Consequences:**
  - The kernel config needs binder (binderfs).
  - A GPU with a mainline **Mesa** driver becomes a compute-module selection criterion.
  - The compositor must treat Android windows like any other window.
- **Honest limit:** Apps that check Play Integrity (banking, Google Wallet, some games) mostly won't work. Google services need microG or GApps.
- **Replaces:** Open questions "Android application compatibility?" and "Waydroid or another approach?" in [[Open Questions]].

### D9. Capability detection refines the display chooser
> **Superseded by D32 (2026-12-27):** there is no chooser any more.

- **Decision:** The original "capability communication" idea stays as a **refinement** of D6. The compositor reads capabilities (display size, keyboard, pointer, external power) to **suggest** the default answer for the "Desktop or Mobile?" chooser. The user's choice per EDID always wins.
- **Why:** Keeps the best idea from the earlier vision (no hardcoded "monitor = desktop"), and the per-output model keeps it from becoming a global mode switch.
- **Replaces:** Refines "desktop mode as a purely emergent state" in [[Original Vision]] and [[Convergence Engine]].

### D10. Roadmap order: the new roadmap wins
- **Decision:** Follow the [[Roadmap]]: vault takeover → paper spec → software on QEMU → virtual chassis → Renode → first purchase → carrier board → prototype. Hardware and software work run in parallel.
- **Why:** The device is now the project, and its spec constrains the software (SoC, GPU driver, display path).
- **Replaces:** "Start software-first" and "keep modular hardware as a later layer" in [[Early Decisions]]; [[Five Year Roadmap]].

### D11. Dev environment: EndeavourOS
- **Decision:** The laptop runs EndeavourOS (Arch, KDE). Compositor code is developed natively on x86 where possible, with ARM emulation for integration testing. See [[Development Environment]].
- **Why:** Real Linux with real DRM/KMS and hotplug, with no WSL layer in between.
- **Replaces:** "WSL first, real Linux second" and the external-SSD plan: [[Development Environment (WSL)]].

---

## Carried over from Early Decisions

These were made in earlier chats, undated, and are **reaffirmed 2026-12-20**:

| Early decision | Status |
|---|---|
| Start software-first | **Superseded** by D10 |
| Use existing laptop first | **Carried over.** Still the dev machine (D11) |
| WSL first, real Linux second | **Superseded** by D11 |
| C-first | **Carried over.** The compositor is C/wlroots (D6) |
| wlroots-first investigation | **Carried over.** Resolved into a phoc fork (D6) |
| Primitive UI first | **Carried over.** Crude first versions are fine, Android apps included (D8) |
| Do not start with kernel development | **Carried over.** Mainline kernel; we write config and a device tree, not a kernel |
| Do not buy a PinePhone yet | **Moot.** Replaced by D1 + D7 |
| Five-year horizon is acceptable | **Carried over.** Public release 4–5+ years away |
| Don't let commercial desktop modes define the goal | **Carried over.** DeX is a reference, not the target |
| Keep modular hardware as a later layer | **Superseded** by D3 + D10 |
