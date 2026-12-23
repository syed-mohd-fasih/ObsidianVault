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
| New app opens on the phone in phone style (after touching the phone) | ✅ |
| Shortcut moves an app to the monitor and back; its style follows | ✅ |
| Phone app and desktop app at the same time | ✅ |
| The monitor's dock lists only the monitor's apps | ✅ (seen in screenshots) |
| Unplug the monitor: its app falls back to the phone in phone style (twice) | ✅ |
| Plug it back in: the desktop shell returns (twice) | ✅ |
| Drag a window from the monitor to the phone (D27) | ✅ |
| No crashes, same shell process throughout | ✅ |

**How it was tested:** every check passed, but not all in one run. Unplug/replug passed in three runs. The drag passed in a step-by-step trace and in the last run, which skipped unplugging. The crash check's final version hasn't been run: in the last run it failed because it noted the process ID before the shell had started, so I confirmed "no crashes, one process" from the VM's logs instead, then fixed the check.

## Problems found in our shell (to fix)
1. **Holding the move shortcut bounces the window.** Holding Meta+Shift+M repeats it, so the window goes over and straight back. The script should ignore repeats.
2. **The monitor is the active screen at startup.** The dock's window takes focus, so until you touch the phone, new apps open on the monitor. Our script's "phone first" step runs too early.
3. **After a replug, the monitor came back at 1024x768** instead of the 1280x720 set before. Cause not checked yet. It may be the virtual monitor, not us.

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
1. Fix problems 1 and 2 (small, in the window script).
2. Look into problem 3.
3. Waydroid (07).
4. Search for a prebuilt device with community work (D29), see [[Existing Device Options]].

Related: [[Per-Output Compositor]] · [[Emulation Plan]] · [[Project Log]] · [[Decisions]]
