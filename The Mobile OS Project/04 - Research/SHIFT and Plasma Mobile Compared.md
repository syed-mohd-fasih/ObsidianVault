---
title: SHIFT and Plasma Mobile Compared
type: research
status: active
---

# SHIFT and Plasma Mobile Compared

What SHIFT and Plasma Mobile have on 2026-12-31 that our Quickshell shell doesn't (D33 in [[Decisions]]). Made by reading SHIFT's code (a fork of Plasma Mobile, 6.8) next to ours. I didn't try each feature, so this says what exists, not how well it works.

## Needed before it's a real phone

| Missing in ours | What they have | Size for us |
|---|---|---|
| Mobile network | Signal strength, mobile data tile, automatic operator settings (APN), SIM step in the setup | Medium, needs a modem |
| Calls and texts | Separate KDE apps: Plasma Dialer and Spacebar | Could run in our shell as they are #verify |
| ~~Airplane mode~~ (done 2026-12-31), hotspot, flashlight | One tile each | Small, hotspot is medium |
| Vibration | A plugin, with settings | Small, needs a device |
| Automatic rotation | Turns with the sensor. Ours only has a button | Small, needs a device |
| Double tap to wake | A setting | Depends on the device |
| First start | A setup wizard: Wi-Fi, SIM, time, navigation | Medium |

## Nice on the phone

| Missing in ours | What they have | Size for us |
|---|---|---|
| Widgets on the home screen | Place, move and set up KDE widgets | Large |
| Search beyond apps | KRunner: files, settings, sums | Medium |
| Buttons instead of gestures | A choice between the two | Small |
| ~~Screen recording~~ (done 2026-12-31) | A tile | Small |
| ~~Keep awake~~ (done 2026-12-31) | A tile ("Caffeine") | Small |
| Volume per app and per output | A full volume panel. Ours is one slider | Medium |
| Progress in notifications | File copies and downloads | Medium |
| Android settings | Install an APK, per-app settings, Play Protect registration | Medium |
| Our keyboard in Android apps | **They don't have this either**, as far as I found #verify | See [[Android Apps]] |

## Nice on the desktop

| Missing in ours | What they have | Size for us |
|---|---|---|
| ~~System tray~~ (done 2026-12-31) | Icons of background apps | Small, Quickshell has it built in |
| Tiling | Automatic tiling and snap layouts | Large. KWin's own edge snapping needs no work |
| Virtual desktops and overview | Shown in the dock | Medium, KWin does the hard part |
| ~~Calendar~~ (done 2026-12-31) | Under the clock | Small |
| Dock: reorder by dragging, middle-click closes | Both | Small |
| Panels that hide themselves | A tile | Small |
| Gaming mode | A full-screen launcher for a gamepad | Not planned |

## Everywhere
- **Light theme**, and an accent colour taken from the wallpaper. Ours is dark only.
- **Translations.** Ours is English only.
- **Accessibility settings.** Ours has none.
- **Years of use on real phones** (Plasma Mobile). Ours has never run on one. This is the biggest difference.

## What we have that they don't
- **Phone and desktop at the same time**, one per screen. Theirs is one switch for everything (D6).
- **Survives unplugging and replugging the monitor.** SHIFT crashes there.
- **Lock screen shows only app names and counts.** It never receives the text.
- **Much less code.** SHIFT is about 100,000 lines.
- **Starts from a copy of the files.** Nothing to compile except one tiny helper.

## Suggested order
1. ~~Small and possible now: system tray, calendar, airplane mode, keep awake, screen recording.~~ Done 2026-12-31.
2. With a phone: vibration, rotation, flashlight, mobile network, calls.
3. Later: widgets, wider search, tiling, first start, light theme.
