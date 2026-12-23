---
title: Existing Device Options
type: research
status: active
---

# Existing Device Options

Which device could I buy to test this OS on real hardware before my own exists? Checked 2026-12-22.

> [!note] Research, not a decision
> **Update 2026-12-23 (D29):** porting to one prebuilt device is now a goal. It needs existing community work, not mainline support, so the mainline-only scan below is too narrow and should be widened. No purchase yet (D28).
>
> D1 stands: the roadmap is my own device, not ports ([[Decisions]]). This looks at **one** existing device as a test bench. Nothing here is a plan to buy (D7).

## What it needs

1. **Mainline Linux**, no vendor kernel.
2. **A GPU with a Mesa driver.** Every Qualcomm option below has one (freedreno/turnip).
3. **A monitor over USB-C.** Without it, docking can't be tested.
4. **A chip close to the planned QCS6490** ([[Compute Module]]), so the work carries over.
5. **An unlockable bootloader.**

## USB 3 doesn't guarantee a monitor

A USB-C port is a connector, not a feature list. A monitor needs all of these:

- the chip has a DisplayPort output
- the phone maker **wired** it to the port (**DisplayPort Alt Mode**: some of the USB 3 wires carry video instead)
- the kernel's device file (device tree) describes that wiring and switches it on

USB 3 only shows that the fast wires exist. A USB 2-only port doesn't have them, so it rules out normal Alt Mode. So **USB 3 is a good filter, not proof**.

## How the search was done

Scanned every device marked `chassis-type = "handset"` in the mainline kernel (commit `c912c0c`, 2026-12-21), all chip makers: **258 entries**. That count includes gaming handhelds, chip makers' reference boards and variants of one model.

Limits:
- Older device files without that marker are missed.
- Separate kernel forks aren't covered, apart from the Galaxy S22 port below.
- "Switched on in mainline" means the kernel describes it, not that I've seen it work.

## Result

**The Fairphone 5 is the only retail phone in the scan with USB-C monitor output switched on in mainline.**

### Phones

| Device | Chip | Monitor output | Notes |
|---|---|---|---|
| **Fairphone 5** | QCM6490, same family as planned | **On in mainline** | Best overall match. Repairable. About £446–473 refurbished (UK), €594–637 (German eBay) |
| **Galaxy S22, Snapdragon model** (SM-S901E) | SM8450 | Reported working in **one person's port**, not mainline | That port reports Plasma Mobile, GPU, touch, Wi-Fi, audio and suspend working. Modem not proven with a SIM. The author warns that One UI 8 firmware relocks the bootloader. Many S22s use an Exynos chip instead: wrong model |
| **SHIFTphone 8** | QCM6490, same family | USB 3 wired, monitor output **not on** | Could be a small patch if the hardware is wired for it #verify. Prices found: €433–839 |
| **Sony Xperia 1 III / 5 III** | SM8350 | Hardware has it (kernel patch notes say "DP out"), **not on** in mainline | Would need our own patch. Modem, audio and camera state #verify |
| Nothing Phone (1), Motorola Edge 30, Xiaomi 11 Lite 5G NE, Xiaomi 12 Lite | SM7325, same family | **No**, USB 2 only | Good for kernel and power work, not docking |
| OnePlus 6 | SDM845 | **No**, USB 2 only | Well supported otherwise |
| POCO M3 | SM6115 | **No**, chip has no DisplayPort output | Ruled out |

### Gaming handhelds (no modem)

Retroid Pocket 6, Retroid Pocket Nova, AYN Thor, AYN Odin 2 Portal and AYN Odin 2 Mini all have monitor output **on in mainline**.

- They use the **QCS8550**, the chip of MNT's possible upgrade module ([[Compute Module]]). Much faster than the QCS6490.
- Touchscreen, GPU, Wi-Fi and battery, so they can test the shell, docking and Android apps.
- **No modem**, so no calls or SMS, and suspend results won't include one.
- Retroid Pocket 6: about $244–279 (Oct 2026). Odin 2 Mini is discontinued.

## Recommendation

- **To test the whole phone: Fairphone 5.** Same chip family, and kernel, suspend, modem and monitor work should mostly carry over.
- **To test only shell and docking: a QCS8550 handheld**, cheaper and faster, but not a phone.
- **When:** after the arm64 image boots in QEMU ([[Emulation Plan]]). Before that there is nothing to install.

## Check before buying

- [ ] A user report of a monitor working on a Fairphone 5 with a mainline kernel #verify
- [ ] Calls, audio and suspend state on it #verify
- [ ] The seller confirms the bootloader can be unlocked
- [ ] Prices, which were search results from 2026-12-22 #verify

## Workaround for USB 2 phones: GUD

GUD is a mainline driver that treats a small computer (Raspberry Pi Zero or 4) as a USB display adapter. The phone should see a real second screen. USB 2 is slow, so it suits windows and text, not video. Proposed for the OnePlus 6, with no proof found that it works well #verify.

## Sources

- [Mainline Qualcomm device files](https://github.com/torvalds/linux/tree/master/arch/arm64/boot/dts/qcom)
- [Fairphone 5 DisplayPort patch](https://lkml.indiana.edu/hypermail/linux/kernel/2504.3/02202.html)
- Fairphone 5 prices: [Back Market UK](https://www.backmarket.co.uk/en-gb/p/fairphone-fairphone-5-256-gb-black-unlocked/55307153-c76d-442e-9a3b-3ee794fc25b8), [Netzwelt](https://www.netzwelt.de/refurbished/fairphone-5.html)
- [Galaxy S22 port](https://github.com/Felipe00100/S22-SM-S901E-Linux-)
- [Xperia 1 III / 5 III kernel patch](https://lkml.indiana.edu/hypermail/linux/kernel/2111.1/06489.html)
- [SHIFTphone 8 mainline support](https://mail.phoronix.com/news/SHIFTphone-8-Linux-Patches)
- [Handheld comparison and prices](https://tech-insider.org/au/?p=1300) (weak source)
- [GUD in Linux 5.13](https://www.phoronix.com/news/Generic-USB-Display-GUD-5.13), [GUD for the OnePlus 6](https://gitlab.com/sdm845-mainline/linux/-/issues/12)

Related: [[Phone Choices and Testing Strategy]] (archived, earlier candidates) · [[Kernel Strategy]] · [[Linux Mobile Landscape]]
