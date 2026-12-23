---
title: ARM Virtual Device Results
type: research
status: active
---

# ARM Virtual Device Results

Lab experiment 05, 2026-12-23. **Our two-screen shell runs on ARM**, on a virtual device with a phone screen and a monitor. This covers most of stage B of the [[Emulation Plan]].

![[arm-two-screens.png]]
*Left: phone screen, calculator in phone style. Right: monitor, file manager in a normal window, with SHIFT's top bar and dock.*

## Why it matters
Until now everything ran on the laptop's x86 chip, inside a window of the normal desktop. Here the system runs on its own: ARM kernel, Arch Linux ARM, and KWin driving the display hardware directly, like on a phone. The hardware is still imaginary, so this proves software only.

## What runs
| Piece | Version |
|---|---|
| Arch Linux ARM, stock kernel | 7.1.6 |
| KWin, Plasma Mobile | 6.8.4 (same as the laptop) |
| SHIFT + our four patches | branch `lab/per-output-clean`, built for ARM |
| Our window script | from experiment 03 |

## Test results: all passed
The test uses real (virtual) key presses and mouse movements.

| Check | Result |
|---|---|
| Phone bars on the phone, dock and top bar on the monitor, at once | ✅ |
| Phone is the active screen at startup; a new app opens there in phone style | ✅ |
| Shortcut moves an app to the monitor and back; its style follows | ✅ |
| Phone app and desktop app at the same time | ✅ |
| The monitor's dock lists only the monitor's apps | ✅ (seen in screenshots) |
| Unplug the monitor: its app falls back to the phone in phone style (twice) | ✅ |
| Plug it back in: the desktop shell returns (twice) | ✅ |
| Drag a window from the monitor to the phone (D27) | ✅ |
| No crashes, same shell process throughout | ✅ |

**How it was tested:** all 16 checks passed in one run (2026-12-23, after the fixes below), with two unplug/replug cycles.

## Problems found in our shell, now fixed
1. **After a replug, apps on the monitor couldn't be clicked.** SHIFT's dock and top bar are one window covering the whole monitor, and it lets clicks through except on the bars. Our patch rebuilds that window on a replug, but the new one never got its clickable area, so it swallowed every click. **This was a bug in our own SHIFT patch** ("keep the desktop windows on their home screen's output"), so the fix belongs in it before it goes to SHIFT's author. The first report blamed the failed drags on test timing; that was wrong.
2. **Holding the move shortcut bounced the window.** One press now moves it once.
3. **The monitor was the active screen at startup**, so apps opened there. The phone is now active at startup and after a replug.

**Not our bug:** after a simulated replug, the monitor comes back at 1024x768. The virtual graphics driver stops sending the monitor's identity (EDID), so KWin treats it as unknown. Lesson for the "Desktop or Mobile?" chooser (D6): a monitor without an EDID can't be remembered.

## Setup lessons
- **Session environment:** the session must hand its settings to systemd. Without that, a Plasma background service (`kactivitymanagerd`) crashes and the shell stays black.
- **Screen size:** KWin picked 5120x2160 for the virtual monitor, so the session sets sizes itself.
- **Building for ARM:** compiling inside the VM would be very slow. We **cross-compile**: the laptop's own compiler produces ARM programs, using ARM libraries copied from the VM's packages. The first build took roughly 15 minutes. A real device would need the same method.
- **Unplugging:** the virtual graphics driver doesn't announce an unplugged screen, so we add that notice ourselves. KWin's reaction is real, the cable isn't.
- **Kernel features:** binder is built in, so [[Android Apps|Waydroid]] needs no custom kernel here. `sched_ext` isn't, so experiment 09 needs another kernel.

## What this does not prove
- **Speed.** Everything is emulated and drawn by the CPU, so it's slow. That says nothing about a phone.
- **Touch.** The test used a mouse pointer.
- **Real drivers**, USB-C monitor output, power, modem. Those need hardware.
- The shell with the VM in a visible window. Only the invisible (headless) mode was tested with the shell.
- Memory: the shell used about 700 MB and KWin about 330 MB with two apps open. CPU drawing inflates this #verify on hardware.

## Where things are
Code: `~/Projects/mobile-os-lab/05-arch-arm-qemu` on the laptop (its README has all commands).

```
MEM=3G CPUS=4 ./run.sh --headless     # start the virtual device
./ssh.sh systemctl start lab-shell    # start the shell, 2-3 min after a fresh boot
./shell-test.py                       # run all checks, about 4 min
./screenshot.py                       # save both screens to logs/
./ssh.sh poweroff                     # stop
```

It takes about 13 GB of disk, all in `work/`. **Don't run `./build.sh` casually:** it resets the VM and wipes the installed shell.

## Next
1. Waydroid (07).
2. Search for a prebuilt device with community work (D29), see [[Existing Device Options]].

Related: [[Per-Output Compositor]] · [[Emulation Plan]] · [[Project Log]] · [[Decisions]]
