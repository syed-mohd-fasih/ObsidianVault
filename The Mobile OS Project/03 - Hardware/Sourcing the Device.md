---
title: Sourcing the Device
type: research
status: active
---

# Sourcing the Device

How and where to get the custom device. Checked 2026-12-22. Prices are snapshots. #verify before buying

> [!note] Research, not a decision
> Nothing here changes D3/D12 (MNT socket), D7 (emulate first) or D23 (parts just-in-time). The two proposals at the bottom need a decision.

## Nobody sells it: it gets assembled in stages

Think of it as a web app: rent a standard server first, get the software right, then build custom infrastructure.

1. **Bench phone:** a ready-made board with the same chip, plus a screen and battery on wires. No PCB design.
2. **Own carrier board:** drawn in KiCad, made and assembled by a PCB factory. The chip comes on a finished module.
3. **Phone:** a smaller second carrier in a 3D-printed, later machined, case.

## Stage 1: boards with our chip family

All three have a device file in mainline Linux.

| Board | RAM | Modem | Monitor over USB-C (mainline) | Price seen |
|---|---|---|---|---|
| **Particle Tachyon** (QCM6490) | 4 or 8 GB | **Yes, 5G/LTE built in** | **On** | $299–399 |
| **Thundercomm Rubik Pi 3** (QCS6490) | 8 GB | No | **On** | $179 |
| **Radxa Dragon Q6A** (QCS6490) | 4–16 GB | No | Not on | About $83–184 (8 GB) |
| *MNT Quasar module* (QCS6490) | 8 GB | No | On FPC, needs Mainboard 2.0 | €749 + €199 board, 4–6 months |

**Tachyon is the closest thing to a phone on a board.** Its datasheet lists a 4-lane DSI screen connector, a LiPo battery connector with a charger, DisplayPort 1.4 over USB-C, Wi-Fi and analog audio. 85 × 56 × 18.5 mm, so it's a bench board, not a phone part.

- **Pick the region carefully:** `TACH8ROW` for outside North America (the `NA` models use other bands). Particle's ROW country list is mostly Europe plus India, Japan, South Korea, Australia, New Zealand and South Africa. **No Middle East countries are listed.** Unlisted doesn't prove it won't work, but check local bands and carrier rules first.
- The modem is enabled in mainline, but **voice calls aren't confirmed**. Particle sells it for data. #verify
- The mainline file doesn't enable the internal screen, Wi-Fi or audio yet, so those need work. #verify

## Stage 2: the chip on our own board

| Option | Size | Notes |
|---|---|---|
| **Thundercomm TurboX C6490P** | **39 × 33 × 2.75 mm** | The module inside MNT's Quasar. DSI + USB 3.1 with DP. Soldered down (LGA). Pin-compatible with the faster C8550. Single-unit price and minimum order unknown #verify |
| MNT Quasar | SO-DIMM, about 67.6 mm wide #verify | Swappable, open KiCad files, but thick and wide for a phone |

The size answers part of [[Compute Module#Fit risk]]: the bare module fits a phone easily. MNT's version is the tight one.

**The C6490P is soldered**, so on its own it breaks "swappable compute module". A fix is our own small daughterboard: the module plus a thin board-to-board connector, like MNT's adapter but phone-sized. That revisits D3/D12.

**Neither has a cellular modem** (QCS = no modem). The modem stays a separate part, as planned.

## Where the rest comes from

| Part | Where |
|---|---|
| PCB making and assembly | JLCPCB, PCBWay |
| Chips and connectors | Mouser, DigiKey, LCSC |
| Modem | Quectel EG25-G (used in the PinePhone), through distributors |
| Screen | Panel sellers, or phone spare parts with an existing Linux driver |
| Battery | Finished packs with a protection circuit. Never bare cells |
| Case | 3D print first, machined later |

No reliable quote exists for the carrier until there is a design. A dense board can take several revisions, so budget for more than one.

## The ODM route: buy ready-made phones (checked 2026-12-22)

An ODM sells finished phones that you can brand. Two were checked, from their own websites only (**not independently verified**).

| | [HiGS LAB](https://higslab.com/) (Shenzhen) | [TYGEEK](https://tygeek.com/) (Xi'an Tanyang) |
|---|---|---|
| Phones | HL Phone 6.7, HL Phone Rugged | TANYANG X1 |
| Chip | Unisoc T606 / MediaTek Helio G85; rugged: Helio G99 | MediaTek Dimensity 8300, 8 GB |
| Minimum order | Usually 500 per model, branded sample first | 50–99 trial order; **1–2 paid samples** for business buyers |
| "Custom ROM" means | Android with your logo, launcher and apps | Not described in detail |

**Why neither fits our OS today:**
- None of these chips has a device file in the mainline kernel (checked the MediaTek and Unisoc folders). We would have to build chip support ourselves, or use the vendor's Android kernel, which D5 and D12 reject.
- Neither site mentions kernel source, bootloader unlocking or video output over USB-C.

**When an ODM would fit:** one with a **QCM6490/QCS6490** phone or handheld that agrees in writing to the questions below. That chip is common in industrial handhelds #verify.

**Ask before paying for a sample:**
1. Exact chip model?
2. Can the bootloader be unlocked, and can we flash our own unsigned boot image?
3. Do we get the full kernel source and device tree for this exact phone?
4. Does USB-C output video (DisplayPort Alt Mode)?
5. Schematics or a pin list, under NDA if needed?
6. Price for 1–2 samples?

**Preference (mine, 2026-12-22):** TYGEEK first, with a ready-made phone, mainly the **TANYANG X1**. HiGS LAB is the backup. Message drafts for both are ready to send (kept outside the vault).

**TYGEEK's answer (2026-12-24, by email):**
- **The X1 can't output video.** USB 2.0, no DisplayPort Alt Mode, confirmed. That rules it out for us, because docking is the core idea.
- They don't know yet if another model has USB 3 with DisplayPort.
- Their engineers still have to check: bootloader unlocking, kernel source, drivers, recovery tools, Kuwait bands and VoLTE.
- They asked if video output is an absolute requirement. **Not answered yet.**

**Kept open (mine, 2026-12-24):** not for the X1, but as a possible maker of a custom device later. Best fit is probably parts and assembly for my own board (screen, battery, case), not a fully custom phone: a new board means engineering fees, and they would likely work from the chip maker's Android package. Still to find out: do they design their own boards, what do engineering and small prototype runs cost, and do they sell parts separately? #verify

**What to ask a manufacturer for:** [[Ideal Device Spec]], with a part that can be sent as is.

### Support for the TANYANG's chip outside mainline
The Dimensity 8300 (MT6897) is also in the POCO X6 Pro / Redmi K70E ("duchamp"), which helps:
- **Kernel source:** Xiaomi published it for that phone ([branch `bsp-duchamp-u-oss`](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/bsp-duchamp-u-oss)).
- **Community:** [mt6897-devs](https://github.com/mt6897-devs) works on an unofficial LineageOS port with a 6.1 kernel, active this week. Not on the official LineageOS wiki.
- **Open graphics:** the mainline `panthor` driver recognises its Mali-G615 GPU. Not proven on this chip #verify
- **Not found:** Halium, Ubuntu Touch, Droidian or postmarketOS ports.

It's all for Xiaomi's phone. The X1 has its own screen, touch, cameras and wiring, so **TYGEEK's own kernel source is still required**.

| Way to run our system on it | Keeps our KWin shell? | Effort |
|---|---|---|
| Linux in a container on top of Android | Yes, as an app-like session | Lowest. A demo, not our OS |
| Maker's kernel + open graphics driver (panthor/Mesa) | Yes, if it works | High, experimental. Best fit |
| Halium (Android drivers) | No, KWin dropped it in 2020 | High, plus a different shell |
| Mainline | Yes | Highest, no support for this chip yet |

All but the last use the maker's kernel, so choosing this phone means changing D5/D12. **Not decided.**
D12's "no ODM for now" stands unless one passes.

## Projects to learn from

- [Raspberry Pi CM5 phone](https://hackaday.com/2026/01/27/pi-compute-module-powers-fully-open-smartphone): off-the-shelf parts around one custom carrier board, same idea as ours
- [PulsePhone](https://www.pcbway.com/project/sponsor/PulsePhone_ea2dc2c7.html): one student, KiCad + JLCPCB, moving the compute module to a swappable board
- [Librem 5 dev kit](https://www.kicad.org/made-with-kicad/librem-5-dev-kit/): a real phone's development board, in KiCad

> [!note] Update 2026-12-23 — see [[Decisions]]
> No purchases yet (D28), so proposal 1 is on hold. An ODM phone no longer needs mainline, but it needs existing community work (D29). For the TANYANG X1, the community work found so far is for Xiaomi's phone with the same chip, not for the X1 itself.

## Proposals, need a decision

1. **First purchase (roadmap step 5): a Tachyon instead of the Quasar.** Cheaper, available sooner, and it has a modem. Rubik Pi 3 if the modem can wait.
2. **Compute module: C6490P on our own swappable daughterboard instead of the MNT SO-DIMM socket.** Decide after the FreeCAD layout (step 3) shows whether the MNT module fits.

## Sources

- Mainline device files: [Tachyon](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/qcom/qcm6490-particle-tachyon.dts), [Rubik Pi 3](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/qcom/qcs6490-thundercomm-rubikpi3.dts), [Dragon Q6A](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/qcom/qcs6490-radxa-dragon-q6a.dts)
- [Tachyon datasheet](https://docs.particle.io/assets/pdfs/datasheets/tachyon-datasheet.pdf), [price](https://liliputing.com/particle-tachyon-5g-single-board-pc-now-available-for-299/)
- [Rubik Pi 3 price](https://www.hackster.io/news/thundercomm-s-rubik-pi-3-edge-ai-board-developed-with-qualcomm-goes-on-sale-for-179-529c9a8384c2)
- [Dragon Q6A](https://www.cnx-software.com/2025/10/27/radxa-dragon-q6a-a-qualcomm-qcs6490-edge-ai-sbc-with-gbe-wifi-6-three-camera-connectors/)
- [MNT Quasar](https://shop.mntre.com/products/mnt-quasar-6490-processor-module), [MNT November 2026 lead times](https://mntre.com/media/reform_md/2026-11-30-november-update.html)
- [TurboX C6490P](https://www.thundercomm.com/product/c6490p-som)

Related: [[Compute Module]] · [[Paper Spec]] · [[Device Spec]] · [[Existing Device Options]] · [[Roadmap]]
