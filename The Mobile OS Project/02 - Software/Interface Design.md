---
title: Interface Design
type: spec
status: draft
---

# Interface Design

> [!note] Partly superseded (2026-12-31): see D33 in [[Decisions]]
> The shell is now our own, in Quickshell. The "Where in SHIFT" column no longer applies. The design itself does.

How much of the [FenrirOS mockup](https://claude.ai/artifact/NM4PeKZBfTah5ZnHV4LP4L) our shell (SHIFT, on Plasma) can do. Checked 2026-12-25 by reading the design (all but the wordmark page) and the shell's code. **Started:** colours, fonts and wallpaper, in the lab's `09-fenrir-look`. Rules: D31 in [[Decisions]].

| Part | Possible? | Where in SHIFT |
|---|---|---|
| Colours | Easy | `color-schemes/`, `SurfaceColors.qml`, `desktoptheme/` |
| Fonts (Chakra Petch, Inter, JetBrains Mono) | Easy | `fonts/` |
| Animation speeds | Easy | `Motion.qml` |
| Wallpaper | Easy | `wallpapers/` |
| Top bar, dock, title bars, tiling | Exists, needs restyling | `containments/panel`, `folio`, `kwin/decorations`, `kwin/scripts/shift-tiling` |
| Phone home, quick settings, lock screen | Exists, needs new layouts and some new widgets | `folio`, `actiondrawer`, `shell/contents/lockscreen` |
| Small corners, 45° cuts | One control at a time | Corners are set in about 130 places |
| Boot screen | Simple for now | Later |
| Icons | One at a time | `icons/` |
| Workspace overview | Has to be built | New |
| All-in-one System settings page | Has to be built | New |
| Look inside apps | Partly: KDE apps take colours and fonts, others won't match | |

**Missing from the pages I checked:** the full app list, the on-screen keyboard, calls, and the light theme.

**Try it:** `./try.sh` in the lab's `09-fenrir-look` runs it directly on the laptop.
