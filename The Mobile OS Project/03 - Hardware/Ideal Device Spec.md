---
title: Ideal Device Spec
type: spec
status: draft
---

# Ideal Device Spec

What the perfect one-piece device for our OS looks like, written 2026-12-24. There are three versions. The second half of this note can be sent to a manufacturer such as TYGEEK. This is a **wish list, not a decision**: my own modular device stays in [[Device Spec]], and nothing is being bought (D28).

## The three versions

| | 1. Perfect | 2. Open, easy-to-get parts | 3. Beast |
|---|---|---|---|
| **Goal** | Best everyday phone that docks | I can build and repair it myself | Replace a laptop |
| **Chip** | QCM6490 or Snapdragon 8 Gen 2 | QCS6490 / QCM6490 on a ready-made board or module | Snapdragon 8 Elite Gen 5 |
| **RAM / storage** | 12–16 GB / 256–512 GB | 8 GB / 128 GB | 24 GB / 1 TB |
| **Battery** | 5000–6000 mAh | 4000–5000 mAh, a standard pack | 7000+ mAh |
| **Cooling** | Passive, vapour chamber | Passive | Vapour chamber + fan |
| **Thickness** | 10–11 mm | 13–18 mm at first (guess) | 11–13 mm |
| **Who makes it** | A manufacturer | Me | A manufacturer |
| **Closest thing today** | Fairphone 5 | Particle Tachyon on a bench | RedMagic 11 Pro |
| **Main weakness** | Needs a manufacturer who shares source | Bulky, and calls are the hard part | Price, heat, new and rough Linux support |

## Version 2: open and easy-to-get parts

This is the path I'm already on ([[Device Spec]], [[Sourcing the Device]]). Prices are from 2026-12-22 unless noted.

| Part | Pick | Where / price seen |
|---|---|---|
| Brain, to start | **Particle Tachyon** (QCM6490, modem built in, USB-C video on in mainline) | $299–399. Not sold for the Middle East: check bands first |
| Brain, cheaper | **Rubik Pi 3** (QCS6490, USB-C video on in mainline, no modem) | $179 |
| Brain, open and swappable | MNT Quasar module (open KiCad files, except the chip module inside) | €749 + €199 board |
| Brain, final small phone | Thundercomm C6490P module, 39 × 33 mm, soldered | Price unknown #verify |
| Brain, not Qualcomm | A Rockchip RK3588 module, such as Radxa's CM5 (RK3588S2) | Current price unknown #verify. Uses more power, USB-C video not finished in mainline |
| Modem | Quectel EG25-G (4G, used in the PinePhone) | Distributors. Known to work with ModemManager; VoLTE depends on the carrier |
| Wi-Fi / Bluetooth | M.2 card with a mainline driver, such as Intel AX210 | Common laptop part. Thick and power-hungry |
| Screen | 1080p MIPI DSI panel that already has a Linux driver, ideally a phone spare part | Panel or spare-part sellers |
| Battery | Finished single-cell pack with protection circuit | Never bare cells |
| USB-C, charging | Copy MNT's open Pocket Reform circuit | KiCad files |
| Cameras | One sensor with mainline and libcamera support | Leave until last |
| Board | Own design in KiCad | JLCPCB, PCBWay |
| Case | 3D printed, screws only | Later machined |

**What isn't open, even here:** the chip's firmware, the modem's firmware and the Wi-Fi firmware. No phone-class part avoids that.

**RAM is expensive right now.** Shortages keep pushing up board prices (the 16 GB Raspberry Pi CM5 costs about $375–415 since November 2026), so 8 GB is the sensible size here.

## Version 3: the beast

| Part | Spec |
|---|---|
| Chip | **Snapdragon 8 Elite Gen 5** (SM8850). Second choice: Snapdragon 8 Elite (SM8750) |
| RAM / storage | 24 GB LPDDR5X / 1 TB UFS 4.x |
| Screen | 6.8" flat OLED, 1440p, 120 Hz or more |
| USB-C | 4K at 120 Hz video plus USB 3 data on one cable. A second USB-C port for charging, if possible |
| Battery / charging | 7000+ mAh, 65 W or more over standard USB PD, and running straight from the charger when docked |
| Cooling | Large vapour chamber **and a fan** |
| Network | 5G, Wi-Fi 7, Bluetooth 5.4 or newer |
| Size | Up to 165 × 78 × 13 mm |

**Can it compete with a laptop?**
- **Short bursts: yes.** It scores about 12,000 in Geekbench 6 multi-core, just behind the 9-core Apple M4 in an iPad.
- **Long, heavy work: less so.** A phone can't shed heat like a laptop, so long builds slow down. That's why the fan matters.
- **Apps:** normal Linux apps built for ARM run at full speed. Windows and x86 apps need translation and run slower.
- **RAM can't be upgraded later**, so buy enough at the start.

**Why it's realistic:** the **RedMagic 11 Pro** has this chip, a fan and up to 24 GB. One developer already runs mainline-based Linux on it with calls, 5G, a monitor with sound, and sleep. It's early work with no ready image. Sold in Kuwait: about 274 KWD (12/256) to 389–439 KWD (24 GB/1 TB). The OnePlus Pad 2 Pro tablet (Snapdragon 8 Elite) also runs Linux with a monitor.

## Notes for me (don't send)

**What matters most:** video over USB-C, open graphics drivers, an unlockable bootloader and kernel source. A slower phone with these beats a flagship without them.

**About Snapdragon and Chinese makers:** Chinese brands such as Xiaomi and OnePlus use Snapdragon all the time. For a small maker the hurdles are Qualcomm's licences, NDAs and minimum orders. So ask, and let them say no.

| Chip | Linux today | Modem | Verdict |
|---|---|---|---|
| **Qualcomm QCM6490** | Mainline. Same family as the Fairphone 5 and MNT Quasar. Sold for industrial devices with long support | Built in (QC**S**6490 has none) | **First choice** |
| Snapdragon 8 Gen 2 / QCM8550 | Good mainline base #verify | Built in on the phone version | Faster, dearer |
| Snapdragon 865 / 888 | Community phones run Linux with a monitor and calls ([[Existing Device Options]]) | 865: separate chip. 888: built in | Proven, but old stock |
| MediaTek Genio 700 / 1200 | Boots mainline, open Mali graphics | None, needs a separate module | Best non-Qualcomm option |
| Rockchip RK3588S (Chinese) | Good mainline, open graphics. USB-C video still being merged in mid-2026 | None, needs a separate module | Easiest to get, but power-hungry for a phone |
| MediaTek Dimensity (phone chips) | No mainline phone port found | Built in | Only with full kernel source |
| Unisoc | No usable open support found | Built in | Avoid |

**Expect pushback on:** kernel source, bootloader, and schematics (offer to sign an NDA). If they refuse the first two, stop there.

**Check myself:** Zain's exact 4G/5G bands and VoLTE rules #verify.

**Sources:** [QCM6490 brief](https://docs.qualcomm.com/doc/87-28733-1/87-28733-1_REV_F_QUALCOMM_QCS6490_QCM6490_Processors_Product_Brief.pdf), [MediaTek Genio on mainline](https://www.cnx-software.com/2025/11/04/progress-on-upstream-linux-for-mediatek-genio-iot-socs-and-boards/), [RK3588 USB-C video, June 2026](https://lists.infradead.org/pipermail/linux-rockchip/2026-June/072325.html), [Snapdragon 8 Elite Gen 5 scores](https://www.notebookcheck.net/Snapdragon-8-Elite-Gen-5-performs-on-par-with-Apple-A19-Pro-in-official-benchmarks.1123261.0.html), [RedMagic 11 Pro port](https://github.com/Reixo0/nx809j-mainline), [its price in Kuwait](https://www.alezay.com/product-category/mobile-phones/redmagic-mobiles/redmagic-11-pro-price-in-kuwait/) ([also here](https://kuwait.microless.com/product/redmagic-11-pro-smartphone-6-85-boe-x10-fhd-144hz-display-snapdragon-8-elite-gen-5-24gb-ram-1tb-rom-adreno-840-redmagic-os-11-7500mah-battery-subzero-11-pro/)), [OnePlus Pad 2 Pro port](https://github.com/yzddmr6/onepluspad-2pro-mainline), [CM5 and RAM prices](https://www.cnx-software.com/2026/11/03/when-will-this-stop-the-raspberry-pi-5-16gb-sbc-now-sells-for-385/). Rows without a link or #verify come from earlier notes or general knowledge.

---

# Device requirements: Linux phone with desktop mode

*Send from here down.*

**Purpose:** a phone that runs its own Linux system instead of Android. When connected to a monitor over USB-C, it becomes a full desktop computer, while the phone screen keeps working as a phone.

## 1. Required

A device without these cannot be used for this project.

| # | Requirement | Detail |
|---|---|---|
| 1 | **Video output over USB-C** | USB 3.1 or newer with DisplayPort Alt Mode. At least 1920×1080 at 60 Hz, with the phone screen on at the same time |
| 2 | **Unlockable bootloader** | We can flash and start our own unsigned boot image |
| 3 | **Kernel source** | Complete Linux kernel source, configuration and device tree for this exact model |
| 4 | **Recovery** | Original firmware and a flashing tool that can restore a device that does not start |
| 5 | **Graphics with open-source drivers** | Qualcomm Adreno or Arm Mali, supported by Mesa |
| 6 | **Memory** | 8 GB RAM, 128 GB storage |
| 7 | **4G with VoLTE** | Working in Kuwait on the Zain network |

## 2. Processor, in order of preference

1. Qualcomm QCM6490
2. Qualcomm Snapdragon 8 Gen 2 or QCM8550
3. Qualcomm Snapdragon 888 or 865
4. MediaTek Genio 700 or 1200, with a separate modem
5. Rockchip RK3588S, with a separate modem
6. MediaTek Dimensity, only with complete kernel source and video output over USB-C

If you suggest another processor, please tell us the exact model number.

## 3. Full specification

| Part | Minimum | Ideal |
|---|---|---|
| Processor | 8 cores, 64-bit ARM | QCM6490 or faster |
| Graphics | OpenGL ES 3.2, Vulkan 1.1 | Vulkan 1.3 |
| RAM | 8 GB | 12–16 GB LPDDR5 |
| Storage | 128 GB UFS 2.2 | 256–512 GB UFS 3.1, plus microSD |
| Screen | 6.1–6.7", 1080p, 60 Hz, flat | 6.5" flat OLED, 1080×2400, 120 Hz |
| Touch | 5 points | 10 points |
| USB-C | USB 3.1, DisplayPort Alt Mode, charging while connected to a monitor or dock | The same, up to 4K at 60 Hz, with USB 3 data and video at the same time |
| Mobile network | 4G, VoLTE, one SIM | 5G Sub-6, VoLTE, VoWiFi, two SIMs or SIM + eSIM |
| Bands | All 4G bands used by Zain Kuwait | Global 4G and 5G band set |
| Wi-Fi | Wi-Fi 5 | Wi-Fi 6 or 6E |
| Bluetooth | 5.0 | 5.2 or newer |
| Location | GPS | GPS, Galileo, BeiDou, GLONASS |
| Battery | 4500 mAh | 5000–6000 mAh, replaceable with screws and a pull tab |
| Charging | 18 W USB Power Delivery | 30 W or more, standard USB PD, with a charge limit |
| Cooling | Passive | Vapour chamber or large graphite sheet, for long desktop use |
| Rear camera | One camera, 12 MP | 50 MP main with optical stabilisation, plus ultrawide |
| Front camera | 5 MP | 12 MP or more |
| Audio | Earpiece, speaker, 2 microphones | Stereo speakers, 3 microphones, 3.5 mm jack |
| Sensors | Accelerometer, gyroscope, proximity, light | The same, plus compass, and a fingerprint reader in the power button |
| NFC | Not needed | Yes |
| Vibration | Any | Linear motor |
| Buttons | Power, volume up and down | The same, plus one programmable button or privacy switches |
| Size | Up to 170 × 80 mm | About 165 × 76 mm |
| Thickness | Up to 13 mm | 10–11 mm. A thicker phone is fine for a larger battery and easier repair |
| Case | Opens without breaking parts | Screws, no glue. Screen, battery, USB-C port and cameras can each be replaced |

Not important: waterproofing, wireless charging, a very thin body, a very high camera resolution, and Android software features.

### Optional: high-performance version

The same requirements, with these changes:

| Part | High-performance version |
|---|---|
| Processor | Qualcomm Snapdragon 8 Elite Gen 5 or Snapdragon 8 Elite |
| RAM and storage | 24 GB LPDDR5X, 1 TB UFS 4.x |
| Screen | 6.8" flat OLED, 1440p, 120 Hz |
| Video output | Up to 4K at 120 Hz |
| Battery and charging | 7000 mAh or more, 65 W USB PD, can run directly from the charger |
| Cooling | Large vapour chamber and a fan |
| Wireless | 5G, Wi-Fi 7 |
| Size | Up to 165 × 78 × 13 mm |

## 4. Documents and tools requested

- Kernel source, device tree and build instructions
- List of the main chips: screen panel, touch, cameras, Wi-Fi/Bluetooth, audio, charger, USB-C controller and sensors
- Firmware files these parts need, with permission to use them
- Schematics or a connector and pin list. We can sign an NDA
- Location of the serial debug (UART) test points
- Availability of spare screens, batteries and USB-C boards

## 5. Questions for the manufacturer

1. Which of your existing models is closest to this specification?
2. Which of the seven required points can it meet?
3. Do you design your own circuit boards, or does a partner design them?
4. If changes are needed, what are the engineering cost, minimum order and lead time?
5. What is the price of 1–2 samples?
6. Do you sell parts such as screens, batteries and cases separately?
