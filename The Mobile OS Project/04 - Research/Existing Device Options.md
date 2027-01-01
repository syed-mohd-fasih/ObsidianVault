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

## Where to get one (2026-12-27)

> [!note] Research, no purchase (D28)
> Prices are from search results and shop pages, not confirmed with sellers. KD amounts are rounded.

**Order I'd try:** my own POCO M3 if it restarts reliably, then a borrowed or cheap iPhone XR once its graphics are confirmed. For phone plus monitor: a used **OnePlus 8 Pro (IN2023)**.

| Device | Where | Price | Catch |
|---|---|---|---|
| OnePlus 8 Pro | [Amazon.ae, listed as IN2023](https://www.amazon.ae/OnePlus-Ultramarine-IN2023-Amazon-Exclusive/dp/B0876LF87F) | Used, about 807 AED (67 KD) | Stock and shipping to Kuwait #verify |
| | [OpenSooq Kuwait](https://kw.opensooq.com/en/mobile-phones-tablets/mobile-phones/oneplus/oneplus-8-pro) | One at 80 KD, 256 GB green | May be gone, model unknown #verify |
| | [FoneZone UAE](https://www.fonezone.ae/products/oneplus-8-pro-128gb-8gb-ram-onyx-black) | 1,209 AED (100 KD), in stock | [Lists delivery only within the UAE](https://www.fonezone.ae/policies/shipping-policy), model not stated |
| | [OLX Pakistan](https://www.olx.com.pk/mobile-phones_c1453/q-oneplus-8-pro-non-pta), through a friend | Non-PTA, 12/256 GB: mostly Rs 40,000–60,000 (about 44–66 KD) | Private sellers, model unknown |
| | [Starcity, Pakistan](https://starcity.pk/product/one-plus-8-pro-256gb-storage-12gb-ram/) | PTA approved, used: about Rs 88,000 (96 KD) | Model and stock #verify |
| Fairphone 5 | eBay, used, 8/256 GB: [one](https://www.ebay.com/itm/820379610317), [another](https://www.ebay.com/itm/820515980603) | $436 and $490 (134 and 150 KD) | Stock and shipping to Kuwait #verify. Sold out at Back Market and refurbed (I checked), Fairphone's own shop and Revendo |
| Radxa Dragon Q6A (open board) | [Radxa](https://radxa.com/products/dragon/q6a/) | [From $59.50](https://x.com/RadxaComputer/status/1982783046425157818) at launch (18 KD), 4 GB | No modem. HDMI for the monitor; no phone-sized touchscreen proven to work yet |
| Particle Tachyon (board, 5G) | [Particle](https://store.particle.io/products/tachyon-5g-single-board-computer-high-capacity-9300mah-li-ion-battery) | $424 with battery (130 KD) | Needs a screen |

**OnePlus 8 Pro:** the [port](https://github.com/darknagel/oneplus-instantnoodlep-nura-unofficial) is tested on the IN2023 only. Ask the seller for a photo of the model number and proof that the bootloader unlocks. Its images up to v2026.11.10 overcharge the battery: use v2026.11.15 or newer.

**Best route now: Pakistan.** A friend can bring or send one. Non-PTA phones are cheaper because Pakistani networks block them, which doesn't matter in Kuwait. Ads far below Rs 40,000 are suspicious.

**Not this one:** a [Daraz listing](https://www.daraz.pk/products/8-8gb-128gb-i434672502-s2088087301.html) at Rs 60,000 is the plain OnePlus **8**, not the 8 Pro.

**Check before paying:**
- [ ] **Settings > About phone** says **IN2023**. IN2020 is China, IN2021 India, IN2025 North America: not tested with the port.
- [ ] **OEM unlocking** in Developer options can be switched on.
- [ ] Google and OnePlus accounts are signed out.
- [ ] The IMEI from `*#06#` matches the box, was never changed ("patched"), and isn't reported stolen.
- [ ] No green tint or lines on the screen. Touch, charging, SIM and cameras work.
- [ ] If possible, a monitor works through a USB-C to HDMI adapter.

**Fairphone 5:** discontinued, and two to three times the price of a OnePlus from Pakistan. Still no recent report of a monitor working on it.

### My POCO M3 (free, phone side only)
- **State:** it worked, but after turning off it wouldn't start until the battery ran flat. Reflashing global MIUI through the test points helped only some of the time. Put away for 3 to 4 months, found 2027-01-01 and dead. **After a reflash it charged from 1% to 50%, then died when I turned it on. Going to a phone shop.** Last time it worked, it had been left on the charger with a black screen for a long while, then started.
- **Known fault ("deadboot").** Cause not established: some blame a MIUI update, others fixed it by [replacing the power chip](https://xdaforums.com/t/poco-m3-does-not-turn-on-anymore-solution-fix.4429771/). [Unplugging the battery](https://xdaforums.com/t/guide-poco-m3-deadboot-temporary-fix.4529273/) is the usual workaround. If it's the hardware, Linux won't fix it.
- **Existing work:** a [Linux server on the POCO M3](https://github.com/hellosifat-dev/poco-m3-linux-server) (one phone, no touch), and its sister, the Redmi 9T, with [screen, touch and graphics working](https://github.com/HJD-Dev365/lime-mainline). There, sound is unfinished and calls aren't started.
- **No monitor:** the chip has no video output over USB-C.
- **Estimate for our shell on its screen with touch:** one long day or two evenings, with 15 to 40 restarts. Only holds if it restarts reliably.
- [ ] Find it, charge it, see if it starts. Don't reflash yet. *(Found, reflashed and charged to 50% on 2027-01-01. Never reached MIUI.)*
- [x] Bootloader: already unlocked, after a week of waiting back then.
- [ ] Copy off anything worth keeping.
- [ ] Turn it off and on five times. If that fails, get a repair price for the power chip first.
- [ ] Before the shop: one more try after a night without power.
- [ ] Shop: try a known-good battery and a bench supply, then check the power chip and its soldering. Price before any repair. No flashing, no relocking, no board swap.
- [ ] If the repair costs about as much as a used POCO M3 or Redmi 9T, buy the used one, with an unlockable bootloader.
- [ ] Put a copy of the backup on another drive.

#### Revival attempt, 2027-01-01
**It charged, then died again.** After flashing official MIUI 14.0.2 and reconnecting the battery: low battery symbol, then the POCO logo and 1% on the wall charger. It reached 50% with the battery no more than lukewarm. Holding Power to start it from the charging screen turned it dark, and it hasn't reacted since, with or without the charger.

| Test | Battery in | Battery out |
|---|---|---|
| Before: plugged in | Nothing on screen or USB, even after 4 hours on the charger | Low battery symbol at first, later a restart loop |
| Before: EDL through the test point | Works | Works |
| Before: restart from EDL | Nothing, twice | Vibrates, screen lights briefly, loops |
| After the flash | **Power held: low battery symbol. Charger: logo, charging at 1%** | Still loops, only a glow |
| After it died at 50% | Nothing, also after reconnecting the battery | EDL works. A restart goes back to EDL by itself after 5 seconds, no loop |

- **What was on it:** the engineering ROM from the video (`QL2879-citrus-V065-Q-0613`, a `userdebug` build from June 2021), over an older MIUI 14.0.2. Its startup files were intact, not corrupted.
- **Main suspect: the power chip or its soldering.** It fails when it has to start or restart, and it kept shutting down for my brother too. Not measured.
- **Less likely:** processor or memory soldering, or the battery sagging under load. A flat battery no longer explains it.
- **Software is unlikely:** after it died, the startup files still matched the ROM, and the same software had run the charging screen.
- **Checked by eye:** the EDL pads are clean and the power button clicks normally.
- **What woke it the first time isn't known.** The flash, the restart from EDL and reconnecting the battery came together. Repeating it without the flash didn't work.
- **The loop without a battery proves little:** the cable alone probably can't power a start.

- **Flash checked:** the startup files and the whole main system match the ROM. IMEI, calibration and bootloader lock data are unchanged.

**Getting into EDL** (Qualcomm's emergency mode, which works even when the phone won't start):
1. Unplug USB. Battery out is safest.
2. Bridge the two small pads at the bottom left of the board, below the lowest camera ([photo](https://miuirom.org/updates/edl-point), copy saved with the files below).
3. Plug in USB while holding them, and let go after about 10 seconds. The screen stays black.
4. `lsusb` shows `05c6:9008`.

**Tool:** `edl` (AUR `edl-git`) on Linux, no Windows or MiFlash needed. The loader inside the official ROM works, with no Xiaomi account.

```bash
edl printgpt --memory=ufs --lun=0 --loader=prog_firehose_ddr.elf   # read-only check
edl reset --loader=prog_firehose_ddr.elf                           # restart the phone (no --memory here)
```

**Flashing with `edl`:** don't give it the ROM's `userdata.img` as it is. The image ends in 9.3 GB of empty space, which `edl` tries to hold in memory, and it died there halfway through the flash. Expand the sparse images with `simg2img` first and leave out the empty end. `flash2/` is that fixed set: everything except `super`, which was already written and checked.

**Files**, in `~/Downloads/poco-m3/`:
- `backup/`: IMEI, radio and calibration data, and the boot files. Only useful for this phone. Private, keep it out of git.
- `backup-full/`: all 79 partitions as they were with the engineering ROM, without my data. Private too.
- `rom/`: global MIUI 14.0.2 (Android 12), checksum verified. For the global model, M2010J19CG, which mine is.
- Never run `flash_all_lock`: it relocks the bootloader.

## What our OS can run on, ignoring price (2026-12-23, second pass)

> **This replaces the recommendation in the shortlist below.** The first pass missed the OnePlus 8 Pro and Galaxy S21 FE ports. First choice is now the **OnePlus 8 Pro**.

**Hard requirements:** unlockable bootloader, a mainline-type kernel, open graphics (Mesa) so KWin runs, and monitor output over USB-C. Calls, sleep and Waydroid matter for daily use, not for a first demo. In practice that means Qualcomm Snapdragon phones.

Status is what each project reports. We have tested none of them.

| Device | Monitor | Calls | Plasma Mobile | Ready image | Main catch |
|---|---|---|---|---|---|
| **OnePlus 8 Pro** (IN2023) | Yes, with sound | Yes, VoLTE | Tested | **Yes** | Slow charging; one main developer; based on Alpine, not Arch |
| **Galaxy S21 FE** (SM-G990B2 only) | Yes, desktop panel on the monitor | **No modem** | **Yes, on Arch** | **Yes** | No sleep, no cameras |
| **OnePlus 9 Pro** | Yes, docks unreliable | Yes, VoLTE | Tested | No | Manual install |
| **Fairphone 5** | In mainline, no recent report #verify | Yes | Through Nura #verify | **Yes** | Monitor unconfirmed |
| **RedMagic 11 Pro** | Yes, with sound | Yes | Not listed, uses its own shell on Fedora | No | Very new, one developer |
| OnePlus 7 Pro | Yes | Untested | Yes; a separate Arch kit exists | Partly #verify | Phone side unfinished |
| OnePlus 7T Pro | Yes, no sound | Untested | Yes | Yes | Bluetooth broken |
| LG G8x | Yes, dock tested | Partial, no VoLTE | #verify | #verify | Calls unfinished |
| Galaxy S22 (SM-S901E) | Yes | Untested | Yes | #verify | Phone side unfinished |

**Not possible for now:** Surface Duo 2 (great otherwise, but monitor output isn't enabled yet), Xiaomi Mi 10 and OnePlus 6/6T (USB 2.0), and phones that only have Android ROMs.

**Two ways to use this**
- **One phone for everything:** OnePlus 8 Pro.
- **Fastest first demo of our shell:** Galaxy S21 FE. It already runs Arch, KWin and Plasma Mobile with a desktop on the monitor. It can't make calls.

**Work left on our side:** build our patched KWin and SHIFT shell for the phone's system. The OnePlus 8 Pro image is Alpine-based, so we either build for Alpine or put Arch on top of its kernel (#verify, untested).

**Sources:** [OnePlus 8 Pro](https://github.com/darknagel/oneplus-instantnoodlep-nura-unofficial) ([monitor notes](https://github.com/darknagel/oneplus-instantnoodlep-nura-unofficial/blob/HEAD/docs/displayport.md)), [Galaxy S21 FE](https://github.com/RaikaShinohara/alarm-r9qb2), [RedMagic 11 Pro](https://github.com/Reixo0/nx809j-mainline), [OnePlus 7 Pro](https://github.com/emilyastranova/guacamole_nura) ([Arch kit](https://github.com/jboptical/guacamole-linux-kit)), [LG G8x](https://github.com/gauravsuman007/nura-g8x), [Galaxy S22](https://github.com/Felipe00100/S22-SM-S901E-Linux-), [Surface Duo 2](https://github.com/Andy1210/OpenDuo), [Mi 10](https://github.com/miercolesvd/mi10-arch-linux)

## iPhone XR with Orchard Linux (2026-12-27)

> [!note] Noted only
> No purchase planned (D28). Nothing here is tested by us; it all comes from the project's own pages and reports.

[Orchard Linux](https://orchardlinux.org/) puts Linux on iPhones and iPads with A5 to A13 chips, next to iOS. **Omarchy A** is the same project's ready-made desktop, built on Arch Linux ARM. Orchard is the base and installer, and also offers plain Arch, Debian, Fedora and Alpine.

**Why it's interesting:** used iPhone XRs go for about 30–40 KD in Kuwait (my own check, battery likely worn).

| | iPhone XR |
|---|---|
| Graphics, touch, Wi-Fi, sound, camera, charging, sleep | [Listed as working](https://orchardlinux.org/devices/iphone-xr/), one listed tester (the maintainer) |
| Mobile data | [Reported earlier](https://github.com/OrchardLinux/orchard/pull/866) with an extra tool, but the technical notes list it as missing #verify |
| Calls | [Not yet](https://github.com/OrchardLinux/packages/pull/135) |
| Bluetooth audio | Not yet (a must-have for our own device, D22) |
| USB accessories | [Very new](https://github.com/OrchardLinux/orchard/pull/1048), merged 25 Dec 2026. USB stick and sound tested |
| Monitor | **Nobody has reported it on an XR.** Done on an iPad mini 5 with the same chip, see below |
| Starting Linux | Needs a computer every time. The iPad mini 5 also needed a small USB board ("usbliter8"); the XR probably does too #verify |

**Monitor: the adapter matters**
- **Apple's Lightning to HDMI adapter: works in iOS, not expected in Linux.** It's a [small computer](https://theapplewiki.com/wiki/Haywire): the phone loads software onto it, then sends compressed video. I found no Linux driver.
- **Possible route:** Lightning to USB camera adapter + **DisplayLink** dock. One person got [1080p on an iPad mini 5](https://github.com/OrchardLinux/orchard/issues/1021) this way. It was experimental, sometimes failed after a cold start, and used DisplayLink's closed software.
- Lightning on these reports runs at USB 2.0 speed (about 30 MB/s), and DisplayLink compresses the picture on the processor. Fine for a demo, not for fast video or games.

**Verdict:** a cheap test bench for our **phone side** on real touch and ARM, with a possible monitor demo. Not a replacement for the phones above, which have real video output over USB-C.

**Second look, 27 Dec, evening**
- **Graphics unclear:** the device page lists the GPU as working, the project's [technical notes](https://github.com/OrchardLinux/orchard/blob/main/docs/bring-up/n841.md) list it as missing. Without it our shell would be very slow.
- **Mobile data on the XR** is an [untested setup](https://github.com/OrchardLinux/packages/pull/135) added on 25 Dec. The tests so far were on an iPhone 8 Plus. No calls.
- A Linux computer is enough. The technical notes also use a "usbliter8" board; its price, and whether every start needs it, aren't stated.
- iOS stays, in less space. KWin isn't mentioned on any page I read.
- Idea: borrow an old XR before buying. It must be signed out of iCloud.

**Check before ever buying:** working graphics, a monitor report on an XR, whether KWin runs on its graphics driver, and which board is needed to start it.

## Shortlist for the prebuilt port (D29, researched 2026-12-23)

**Rule:** it must run *our* shell (KWin), using community work that already exists, with open or closed parts. Must be easy to buy. Everything below comes from the projects' own pages and user reports, not from our tests.

| | **Fairphone 5** (first pick at the time) | **OnePlus 9 Pro** (runner-up) | OnePlus 7T Pro |
|---|---|---|---|
| Chip | QCM6490, same family as our own device | Snapdragon 888, faster | Snapdragon 855+ |
| Kernel support | In mainline, plus an active community kernel | About 160 extra patches on Linux 7.3 | Extra patches on Linux 6.16 |
| Who maintains it | Several developers; Nura names it a candidate for its top support tier | Mostly one person per project, started Nov 2026 | One person, since July 2026 |
| Ready-made install | **Yes, web installer** (Nura) | No, manual steps the author never replayed from scratch | Release with notes |
| Plasma Mobile | Available through Nura, not checked on this phone #verify | Tested | Tested |
| **Monitor over USB-C** | On in mainline; developer reported it working in 2023. **No recent user report found** #verify | **Works at 1080p with a USB-C to HDMI adapter**; docks are unreliable | Works at 2560x1440@60, no sound |
| Calls | Work, new and still a bit rough. No Bluetooth calls in the standard version | VoLTE works for two testers | Not tested with a SIM |
| Sleep / battery | One user gets 1.5–2 days; some sleep bugs | About 1.5 days standby (estimate) | Partial |
| Waydroid | Works, camera doesn't | Works with Google Play | Not listed |
| Arch Linux | One developer runs Arch on it #verify where the packages are | **Arch Linux ARM port exists** | No |
| Used price seen | About €490–530 (EU shops) | About $280–400 (US shops) | Not checked |

### Recommendation (first pass, replaced above)
**Fairphone 5.** Work on it carries over to our own device (same chip family), it has the broadest support, and it has a real installer. It's discontinued since January 2026, so buy used or refurbished.

**OnePlus 9 Pro** if price or Arch matters most. It has the best *proven* monitor output, but the port is young, depends on one or two people, and was tested on very few phones. Buy model LE2123 (global) and avoid the T-Mobile LE2127 unless the seller proves the bootloader is unlocked #verify.

### Ruled out
- **TANYANG X1:** USB 2.0 on its spec sheet, so almost certainly no monitor output, and no Linux port found for it.
- **POCO X6 Pro** (same chip as the X1): Android ROMs only, no Linux port found.
- **OnePlus 6/6T:** well supported and cheap, but USB 2, so no monitor.
- **Ubuntu Touch / Halium ports** (Android drivers): KDE dropped Halium in 2020, so our KWin shell doesn't run on them.
- **SHIFT6mq:** gained USB-C monitor output in 2026, but it's an older chip (SDM845) and hard to find. Worth watching.

### Check before buying
- [ ] Someone with a Fairphone 5 confirms a monitor works on a current Nura or mainline kernel. Ask in the Nura chat.
- [ ] Network bands and VoLTE with my carrier.
- [ ] The seller confirms the bootloader can be unlocked.
- [ ] **Never run `qbootctl` on a Fairphone 5:** it can brick the phone.

### Useful finds
- **postmarketOS is now called Nura.**
- A OnePlus 9 Pro project listed "no per-output windowing" as a missing feature for external monitors on 2026-12-20 (since closed). That is exactly what our shell does.

### Sources
- Fairphone 5: [daily-use report](https://catwithcode.moe/Blog/2026.11.05_PostmarkedOS_FP5_Daily_Driver/PostmarkedOS_FP5_Daily_Driver.html), [Nura on call audio](https://nura.eco/blog/2026/10/11/Nura-update-2026-09/), [BengalOS port](https://github.com/isyourbrainfoss/bengalos-fp5), [mainline device file](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/qcom/qcm6490-fairphone-fp5.dts), [monitor working, 2023](https://fosstodon.org/@z3ntu/111132695265417281), [Arch user](https://linmob.net/weekly-update-41-2026/)
- OnePlus 9 Pro: [Arch port](https://github.com/LuCiLuna/oneplus9pro-arch), [postmarketOS port](https://github.com/ket0x4/oneplus9-postmarketos), [Omnipha kernel](https://github.com/omnipha/linux-qualcomm-sm8350), [per-output issue](https://github.com/omnipha/linux-qualcomm-sm8350/issues/178)
- OnePlus 7T Pro: [port](https://github.com/Sr-0w/hotdog-linux-bringup)
- [KDE drops Halium](https://plasma-mobile.org/2020/12/14/plasma-mobile-technical-debt/), [phone comparison, Oct 2026](https://computingforgeeks.com/best-linux-phone/)
- Prices: [Fairphone, Back Market](https://www.backmarket.ie/en-ie/p/fairphone-5), [refurbed](https://www.refurbed.de/en-de/p/fairphone-5/), [OnePlus, SellCell](https://www.sellcell.com/buy/phones/refurbished-oneplus-9-pro/), [Back Market](https://www.backmarket.com/en-us/p/oneplus-oneplus-9-pro-256-gb-morning-mist-fully-unlocked-gsm-cdma/8c80f73a-180c-480e-9905-f44b12aa02df)

---

*Below: the first, mainline-only search from 2026-12-22.*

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
| POCO M3 | SM6115 | **No**, chip has no DisplayPort output | Ruled out for docking. I own one, so it may still serve for the phone side, see above |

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
