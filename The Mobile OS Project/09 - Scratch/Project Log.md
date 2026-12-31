# Project Log

Use this as a chronological development diary.

Recommended entry format:

## YYYY-MM-DD — Experiment title

### Goal

### Setup

### What I expected

### What happened

### What I learned

### What broke

### Architectural consequence

### Next experiment

---

## 2026-12-20: Vault takeover (roadmap step 0)

### Goal
Audit ChatGPT-era notes against the new CLAUDE.md brief, mark superseded content, restructure.

### What happened
- Restructured folders and archived 11 fully superseded notes to `99 - Archive/` with warning callouts.
- Partly superseded notes got `[!note]` callouts naming the affected sections. Original bodies untouched.
- New: [[Decisions]] (D1–D11), [[Device Spec]], [[Compute Module]], [[Paper Spec]], [[Per-Output Compositor]], [[System Services]], [[Android Apps]], [[Roadmap]], [[Emulation Plan]], [[Development Environment]], [[Superseded Ideas]].

### Decisions made
- Android apps supported via container (D8).
- Capability detection kept as a refinement: it supplies the chooser default (D9).
- The new roadmap wins over software-first (D10).

### What I learned / risks found
- MNT modules were designed for laptops, so fit in a 75.6 mm wide phone is unproven.
- i.MX8M Plus has no native DisplayPort, so DP Alt Mode would need a bridge.

### Next
Roadmap step 1: paper spec, starting with the compute module and its power budget.

## 2026-12-20: Compute and stack research

### What happened
- Found **MNT Quasar (QCS6490)**: a mobile-class Qualcomm chip on an MNT module, with open GPU drivers and native DP for USB-C Alt Mode. €749, scarce. Now the leading candidate (D12).
- Decided: Arch-based (D13), mainline kernel + own patches with Cachy-style tuning (D14).
- Power estimate from MNT's claims: browsing OK, **suspend ~15 h on a phone battery**, which makes mainline power management the big battery problem.
- Prior art: Phosh docked mode (global), Lomiri (mode-based), **SHIFT** (same vision, Plasma Mobile/KWin, docked behaviour unclear).
- Method: test each piece individually, then integrate on the virtual device (D15). D6 under test (D16). Wi-Fi on carrier (D17).

### Next
Set up a code repo for the individual tests.

## 2026-12-20: Lab repo started

### What happened
- Created `~/Projects/mobile-os-lab` (local git, separate from the vault): README with the experiment list, a template, and **experiment 01: Phosh docked mode, nested** (`run.sh`, `phoc.ini`, guide).
- Read phosh/phoc source (0.59) to write it. Findings to confirm by running:
  - Phosh decides it's a phone from systemd's chassis type (`handset`).
  - Docking triggers on external display + pointer.
  - Docked mode flips **global** settings (auto-maximize, OSK, `is-phone`), which supports [[Per-Output Compositor]]'s premise.
- Undock behaviour can't be tested nested. It needs QEMU or hardware.

### Next
Run experiment 01 and record the results in [[Per-Output Compositor]] and [[Reuse Map]]. Then 02: SHIFT on KWin.

## 2026-12-21: Experiment 01 run (Phosh docked)

### What happened
- Ran Phosh 0.59 nested in KDE Plasma (host is Plasma, not Hyprland). Phone mode and docked mode both worked; settings isolated in a separate dconf database.
- **Result:** docked mode is global, and the shell moves entirely to the monitor, leaving the phone panel as dead desktop space. "Phone becomes a desktop," not "phone + desktop." The [[Per-Output Compositor]] gap is real. Details in [[Reuse Map]].
- Reusable: docking detection logic, adaptive-app filter (fits D21).

### Next
Reset chassis (`sudo hostnamectl chassis ""`). Experiment 02: SHIFT on KWin.

## 2026-12-21: Experiment 02 run (Plasma Mobile + SHIFT)

### What happened
- Installed `plasma-mobile` (Arch, 6.8.4) and built SHIFT natively on Arch. Needed 4 small API fixes for Plasma 6.8 (branch `lab/plasma-6.8` in the lab's `shift-shell/` clone). Good first contact with a fork (D18).
- **Result:** both use one global `convergenceModeEnabled` flag. Upstream keeps phone bars on the phone screen but floats its windows. SHIFT puts its desktop (dock, top bar) on the primary screen, so the phone screen *becomes* the desktop. Neither does phone + desktop at once. Details in [[Reuse Map]].
- All three existing stacks (Phosh, Plasma Mobile, SHIFT) share the gap [[Per-Output Compositor]] targets.

### Next
Decide D16 base (phoc fork vs KWin + SHIFT pieces), then experiment 03. Reset chassis. Optional: email SHIFT's author with these findings.

## 2026-12-21: D26 + experiment 03, first per-output prototype

### What happened
- **D26:** compositor base is KWin + Plasma Mobile/SHIFT; phoc fork is the fallback. Email draft to SHIFT's author saved outside the vault (`~/Documents/SHIFT email draft.md`).
- **Experiment 03:** a KWin script replaces SHIFT's global window script with a **per-output** one. Phone screen: borderless and maximized. Monitor: normal desktop windows. Both at once. A "Move to other screen" shortcut (Meta+Shift+M) works both ways. Gotcha: SHIFT's tiling script fought the phone policy and had to be disabled.
- This is the [[Per-Output Compositor]] idea running for the first time.

### Next
Experiment 04: per-output shell chrome (phone status bar + nav on the panel, SHIFT dock on the monitor). Then app filtering (D21).

## 2026-12-21: experiment 04, per-output shell chrome

### What happened
- Phone bars on the phone screen and SHIFT's desktop dock and top bar on the monitor, **at the same time**. Together with 03, this is the full [[Per-Output Compositor]] picture running in a nested session for the first time.
- Moving apps between screens works both ways (shortcut and drag). Apps switch between phone style and desktop style as they cross.
- Hard part: putting SHIFT's dock overlay on the second screen crashed plasmashell (null screen inside Qt Wayland). It was fixed by setting the window's screen from C++ before the window exists, the way Plasma's own panels do. Could be a Qt bug worth reporting #verify.
- SHIFT changes are on a local branch `lab/per-output-shell` (good material for the SHIFT email).

### Next
Dock shows apps from both screens (filter per output?). Launch placement rule. App filtering on the phone (D21). Then experiment 05 (Arch ARM in QEMU).

## 2026-12-21: experiment 04, monitor hotplug

### What happened
- Tested unplugging the monitor and plugging one back in. The nested KWin can't "disable" its outputs, so I closed an output's window to unplug it, and wrote a small Wayland client (`hotplug/plug`) that asks KWin for a new virtual monitor to plug one in.
- **First try failed:** the new monitor got wallpaper only, because the dock and top bar were made once for the old screen. **Fixed** by rebuilding them on every screen change.
- After the fix: 3 plug/unplug cycles, 0 crashes. Apps on the monitor fall back to the phone (phone style) when it is unplugged. A different monitor (other name and size) gets the dock and top bar at its own size.
- Caveat: virtual hotplug only. Real USB-C DP Alt-mode still needs testing on hardware.
- The SHIFT email draft (outside the vault) now includes the 03/04 prototype results.

### Next
Finish 04's loose ends (light), then pick the next light tests. Heavy work (QEMU) waits for an evening slot.

## 2026-12-21: experiment 04, loose ends closed

### What happened
- **Dock per screen:** the monitor's dock now lists only apps on the monitor. The filter was already in SHIFT but never told which screen it was on.
- **Launch placement:** no code needed. KWin opens new apps on the screen you last touched, clicked or focused, so tapping the phone's app drawer opens on the phone. Touch-only behaviour still #verify on hardware. Also fixed apps reopening on the monitor at their full phone size.
- **D21 app filter:** the phone's app drawer hides terminals and developer tools; the monitor keeps everything. Apps that declare they're made for phones always show. Only 3 of 241 apps on this machine declare a form factor, so the rule is "hide known desktop-only", not "show known phone-ready".
- **Needs a decision:** D21 says moving apps is an explicit action, but dragging a window across also re-styles it today. Keep or block?
- Cleanup: scratchpad and about 5.4 GB of downloaded debug symbols removed.

### Next
Proposed light tests: see the chat on 2026-12-21. Waiting for a pick.


## 2026-12-22: four light tests, and where a device could come from

### What happened
- **Binder (06):** already in the laptop's kernels. Waydroid needs no custom kernel here.
- **Modem (08):** real ModemManager against a fake modem, 27 of 27 checks pass.
- **Footprint (10):** our shell uses about 3x Phosh's memory; both are near idle. D26 stands.
- **SHIFT patches (04):** cleaned up to four small ones with an opt-in setting. Tested on two screens with hotplug, no crashes. Email draft updated.
- **App split dropped for now** (my decision): both screens list all apps.
- **Device research:** [[Existing Device Options]] (Fairphone 5 is the best existing phone) and [[Sourcing the Device]] (boards with our chip family, own carrier board, ODMs).

### Open
- Drag between screens: keep or block? (D21)
- First purchase: Tachyon board instead of the MNT module? (proposal in [[Sourcing the Device]])
- Upstream Plasma Mobile kept KWin at ~19–27% CPU while idle, ours didn't. Cause unknown.

### Next
Heavy tests when the laptop is free: Arch Linux ARM in QEMU (05), Waydroid (07).

## 2026-12-23: decisions, and experiment 05 boots

### What happened
- **Decisions:** dragging between screens stays (D27), no purchases yet (D28), and the OS should also run on at least one prebuilt device that the community has already done some work on (D29). My own device still stands.
- **Experiment 05, first pass:** Arch Linux ARM runs in QEMU with a phone screen and a monitor, each at its own resolution, showing different parts of one test picture. 9 of 9 checks pass. Boots in about a minute.
- KWin and Plasma Mobile for ARM are the same version as on the laptop (6.8.4). Binder is in the kernel, so Waydroid (07) needs no custom kernel. `sched_ext` isn't, so 09 will need one.
- Gotcha: in a window, QEMU reports the window's size as the screen size, so the shell has to set the phone's size itself.

### Next
Install Plasma Mobile and our SHIFT patches in the VM, then repeat the 03/04 checks on ARM. Widen the device search in [[Existing Device Options]] to phones with community ports (D29).

## 2026-12-23: our shell runs on ARM (experiment 05, second pass)

### What happened
- Installed Plasma Mobile in the ARM virtual device, cross-compiled SHIFT with our four patches on the laptop, and repeated the 03/04 checks. **All pass**, including two unplug/replug cycles and a real mouse drag (D27). No crashes.
- Full report with a screenshot: [[ARM Virtual Device Results]].

### What broke
- The first start stayed black: the session didn't pass its settings to systemd. Fixed.
- Several test failures were mistakes in the test, not the shell (key held too long, wrong drag position, clicking before the slow VM caught up). Fixed.

### Still open
- Holding the move shortcut bounces the window.
- The monitor is the active screen until the phone is touched.
- The monitor returned at a different resolution after a replug.

### Next
Fix the first two, then Waydroid (07). Light task: the device search under D29.

## 2026-12-23: shell bugs fixed, all checks pass on ARM

### What happened
- Fixed the two known script problems: a held shortcut moves the window once, and the phone is the active screen at startup.
- Found and fixed a bigger one: **after a monitor replug, apps on the monitor couldn't be clicked.** It was in our own SHIFT patch.
- All 16 checks now pass in one run. Details: [[ARM Virtual Device Results]].

### What I learned
- The nested tests never clicked an app after a replug, so they missed it. A repeated "flaky" failure was a real bug.
- The wrong monitor size after a replug comes from the virtual driver, not from us.

### Next
Fold the click fix into the SHIFT patch before sending the email. Waydroid (07). Device search under D29.

## 2026-12-23: prebuilt device search (D29)

- **Recommended: Fairphone 5**, with the **OnePlus 9 Pro** as runner-up. Not decided, nothing bought (D28).
- Fairphone 5: same chip family as my own device, calls now work, has an installer. Monitor output still needs a recent user report.
- OnePlus 9 Pro: has an Arch Linux ARM port and proven monitor output, but the port is weeks old.
- The TANYANG X1 is ruled out for this: USB 2.0 and no Linux port. Details: [[Existing Device Options]].
- **Second pass, same day:** the first pick changed to the **OnePlus 8 Pro** (calls, monitor and a ready image all reported working). The Galaxy S21 FE is the quickest demo: Arch and Plasma Mobile already run on it, but no calls.

## 2026-12-24: "Desktop or Phone?" question per monitor (unfinished)

### What happened
- Built the question from D6/D9. A new monitor asks on both screens. Landscape suggests Desktop, portrait suggests Phone, and my choice wins and is remembered per monitor. A "Screen Mode" quick setting is written but not tested.
- **Works in tests:** the question, the suggestion, a real click on Phone, the open app changing style, asking again, "Not now".
- **Bug in SHIFT, fixed:** the home screen wasn't restored after a restart. Held over four restarts.
- **Second SHIFT bug, fix not built or tested:** its bars call `maximize()`, which Plasma 6.8 removed. Probably why the monitor's first phone bars come out sideways.
- TYGEEK answered: the X1 has no video output. See [[Sourcing the Device]].
- Waydroid is installed in the virtual device but never started. microG is downloaded.
- Decided: unplugging moves every app to the phone (D30). I'll keep looking for an affordable phone; until then, work continues in the virtual device.

### Next
1. Rebuild SHIFT with the bar fix (branch `lab/screen-mode-chooser`), then `deploy.sh`.
2. Run `chooser-test.py` (remembering, rotation and restart parts haven't run yet), then the 16 checks in `shell-test.py`.
3. Commit the lab and SHIFT once they pass. Put the home screen fix on its own branch, `lab/fix-homescreen-restore`: the SHIFT email draft already names it.
4. Then Waydroid (07).

## 2026-12-25 and 26: Crash on replug, and the first FenrirOS look

### What happened
- **Fixed, seen working:** the phone's bottom buttons were cut off whenever desktop mode was on for any screen.
- **Not fixed: replugging a monitor set to Phone can crash the shell.** The top bar sets its height and position again while its screen is gone, and saving that crashes. My first fix (waiting for the screen) didn't help. Next fix: the bars skip that step when they have no screen.
- **Also open:** after a replug, the monitor's phone bars don't come back.
- The 16 older checks haven't been run on this build. Nothing in the lab or SHIFT is committed.
- **First FenrirOS look** (D31): colours, wallpaper and fonts. It's in the lab, `09-fenrir-look`, and runs directly on the laptop with `./try.sh`, much faster than the virtual device.
- In a window, the virtual device's phone screen takes the window's size. Fix: `kscreen-doctor output.Virtual-1.addCustomMode.540.900.60000.full`, then pick mode 536x900.

### Next
1. Fix the crash and the missing bars, rebuild, then run the replug test, the chooser test and the 16 checks.
2. Commit the lab and SHIFT once they pass.
3. Go on with the look, one piece at a time. See [[Interface Design]].

## 2026-12-26 (night): the shell starts to look like FenrirOS

Worked directly on the laptop with `09-fenrir-look/try.sh`, no virtual device. WL-0 is the phone, WL-1 the desktop.

### What happened
- **Each screen now minds its own business.** Closing the phone's app drawer used to open the desktop's start menu, and the desktop's top bar opened the phone's quick settings. Home button, start menu, quick settings and bars now stay on their own screen.
- **Bars:** every screen keeps its own top bar and bottom bar. Maximised apps stop between the top bar and the dock.
- **Look, from the design (D31):** two wallpapers (upright and wide), fonts, top bar, floating dock, start menu, quick settings and terminal colours.
- **Dock:** an open pinned app shows once, with a line under it. Pin and remove from the start menu's right-click menu. Dragging to the dock stays phone-only, on purpose.
- **Icons:** the design's line icons in the bars, dock and quick settings. Apps keep their own icons.
- **Corners:** a quick settings tile that is on has its top left corner cut at 45°. First control to get it.
- **Left-edge menu:** now has a small visible handle and opens only there, not along the whole edge.
- **Lock screen:** big clock on both. The phone has "swipe up" and a number pad, the desktop a password field.
- KDE apps were blue instead of violet because the platform theme name has to be lowercase `kde`.

### What I learned
- **SHIFT assumes one screen in many places.** In QML, `Screen.name` inside something that isn't visible (a `Connections` or a shortcut) gives the *main* screen, not the one it sits on. Ask the visible root item instead: `root.Screen.name`.
- Windows declared inside a panel or home screen open on the main screen unless they're bound to another one.
- Closing the test windows left helper programs running. The start script now stops them.

### Not checked yet
- The fix for the crash on replug, and tonight's changes in the virtual device.
- The replug test, the chooser test and the 16 older checks.
- The left-edge menu when open, and unlocking with the new number pad.

### Next
1. Build tonight's changes for the virtual device, then run the replug test, the chooser test and the 16 checks.
2. Everything is committed locally as work in progress. Split the home screen fix onto `lab/fix-homescreen-restore`, then update the SHIFT email draft.
3. **Bug: unlocking takes two tries.** Enter, or the enter button on screen, has to be pressed twice. Possible cause, not checked: the password is sent before the login check is ready for it.
4. **Review and clean up the code**, so a small change is quick:
   - Each setting in one place. Colours and sizes are partly in `Fenrir.qml`, partly spread over the shell and the lab scripts.
   - See changes to the look without a full rebuild and restart.
   - One command to build, install and restart, so no step gets forgotten.
   - Fix the one-screen assumptions everywhere at once, not one bug at a time.
5. Look: a simple boot screen, then the small leftovers (the "Dynamic Tiling" tile says On when it's off).

## 2026-12-27: Replug still fails in SHIFT, and our own shell with Quickshell works

### Virtual device, build with last night's changes
- **Replug test failed:** one crash caused all 9 failures. The monitor came back without its top bar and dock, then the shell crashed. It happened in Phone and Desktop mode.
- Desktop/phone prompt: 21 of 22. The one failure was probably a slow start.
- Older checks: 12 passed, 5 failed, all from the replug problem.

### Three SHIFT fixes, written but not built or tested
- **Crash guard:** it remembered that a panel has a screen and never noticed when the screen went away. Now it checks each time. This may not be the whole cause.
- **Missing bars:** we counted saved bars, not visible ones. Hidden bars are now made again.
- **Double enter:** the first enter was dropped while the password system was still starting. Now it waits and sends the password by itself.

### Trial: our own shell (lab, `11-quickshell`)
- **Why:** code we understand, full control over the look, and no fighting with SHIFT and KDE updates. KWin keeps managing the windows.
- **It works.** Phone: home screen, app drawer, quick settings, swipes, recent apps. Desktop: top bar, dock, start menu. New monitors ask "Desktop or Phone?" and the answer is remembered.
- **Replug: 8 rounds and 4 very quick ones, no crash.** The same kind of test breaks SHIFT.
- About 1,100 lines. The shell uses 155 MB (183 with a monitor), SHIFT's 314 (351). Ours does less so far, and the two weren't measured in exactly the same way.
- Saving a file updates the running shell. All checks take about half a minute, against about 40 minutes in the virtual device.
- KWin gives us the window list through KDE's own module. It doesn't offer Quickshell's lock screen or window previews.
- **Not decided yet:** SHIFT stays an option (D26 unchanged).

### Not checked yet
- A real cable, a real touchscreen, and ARM.
- The on-screen keyboard runs but doesn't appear when a text field is tapped.

### Next
1. Quickshell: on-screen keyboard, smoother animations, then the lock screen.
2. SHIFT: build the three fixes and run the replug check on the laptop first.
3. Decide: Quickshell or SHIFT as the main direction.
4. On hold until the SHIFT fixes pass: splitting off the home screen fix, and the SHIFT email draft.

### Later: no more prompt, inputs per screen, and iPhones
- **The "Desktop or Mobile?" prompt is gone** (D32). External screens are always desktops, wide or tall. Done in the Quickshell shell and tested with a tall 800×1280 monitor. SHIFT still has the prompt.
- **One test failed once:** the swipe that opens quick settings, while all tests ran at the same time. It then passed four times in a row on its own. Probably load, not proven.
- **Inputs per screen:** touch and the on-screen keyboard belong to the phone, mouse and keyboard to the desktop. Typing still goes to one place at a time, as decided in D20. The on-screen keyboard doesn't open on a tap yet.
- **Interest from my lead engineer**, who is planning an Android launcher and suggested looking at iPhones. Findings: [[Existing Device Options]]. Noted only, no purchase.

### Afternoon: the Quickshell shell becomes usable
Lab commits `e15b539` to `c35a204`. Ten groups of checks, all passing in about a minute, in an invisible session.

- **On-screen keyboard:** opens when a finger taps a text field on the phone, not when the mouse clicks on the monitor. `./run.sh --phone` lets the mouse count as a finger.
- **Motion:** apps open from their icon, follow the finger, and close back into it.
- **Live previews** in the phone's recent apps, and above the desktop dock when the mouse rests on an icon. This corrects this morning's note: KWin does offer them, through KDE's own modules.
- **Lock screen:** our own design on both screens, run by KDE's lock program, so KDE still checks the password. PIN pad on the phone, password field on the desktop. The double enter is fixed here.
- **Notifications:** one stack per app, kept until dismissed, with buttons and replies. They don't survive a restart of the shell.
- **On the lock screen, only the app's name and how many** (my choice). The lock screen never receives the text.
- **Brightness** slider, and a **rotation** tile with sideways layouts for every phone screen.

### Two mistakes in the tests, both fixed
- **Lock test:** it marked my real session as locked, though the screen never locked. Test sessions no longer reach the system's login service.
- **Quick settings test:** stray taps turned off the laptop's real Wi-Fi and set Performance mode. Those switches now do nothing in tests, and each full run checks that the laptop's settings didn't change.
- The older experiments (01 to 05, 08 to 10) don't have the lock protection yet. Don't use the lock screen in those windows.

### Not checked yet
- Unlocking with a real password, and the brightness slider on a real screen.
- How smooth it feels with a finger, and what the live previews cost on a phone.
- Replies with a real chat app.
- Still open from this morning: a real cable, a real touchscreen, and ARM.

### Next
1. Clean up the Quickshell code.
2. SHIFT: build the three fixes and try the replug crash on the laptop.
3. Decide: Quickshell or SHIFT as the main direction.
4. Needs a phone: mobile data, calls, texts, automatic rotation.

### Late afternoon: Android apps run, and the phone gets a back gesture
Lab commits `e848ab4` to `900e77d`. Eleven groups of checks, all passing.

- **Android apps work inside our shell** (Waydroid on the laptop, lab `07-waydroid`). Each app fills the phone screen and has its own name, icon and card. Android notifications reach our shell. Tested with F-Droid, installed from an APK. Details: [[Android Apps]].
- **Back gesture:** swipe in from either side of the phone, for every app and for the shell's own panels. Many desktop apps ignore "back".
- **The two wolf wallpapers are back**, upright and wide, also on the lock screen. I noticed they were missing.
- **Tried by hand:** unlocking with my real password works, and so does the brightness slider.
- **Trails behind a dragged app:** seen by me, not reproduced in tests. The whole screen now redraws while an app moves, which is a guess.
- **No more wallet prompts** in the test window.
- **Quickshell code cleaned up**, same behaviour.
- **SHIFT cleanup** on its own branch, `lab/cleanup`: no more "Desktop or Phone?" prompt (D32), one check instead of 69 copies, leftovers removed. **Not built or run.** The branch also has this morning's three fixes.
- Experiments 02 to 04 now have the lock screen protection too, not run yet.

### Todo
1. **Android on both screens:** full screen on the phone and floating on the monitor. Waydroid has one setting for all of Android.
2. **Keyboard in Android apps:** they open Android's own. Ours needs a bridge.
3. **Idea, later:** a setting for which apps the phone lists: only Android apps, phone-friendly apps, or everything (fits D21).
4. SHIFT: build `lab/cleanup` and try the replug crash on the laptop. No date.
5. Decide: Quickshell or SHIFT as the main direction.
6. Find a device to run this on: [[Existing Device Options]].
7. I create the GitHub repos for the lab and the SHIFT fork.

---

## 2026-12-28 and 29: closer to Android, five apps, and one system for movement
Lab commits `421ab1f` to `f3a8554`, and `8e9c940`.

- **Phone shell:** quick settings in two steps with movable tiles, home pages and folders, swiping between apps, power menu, screenshots, Wi-Fi and Bluetooth lists, media controls.
- **Five apps of our own:** Clock, Calculator, Notes, Files and Settings. 41 to 58 MB each, nothing used when idle.
- **All movement is in one place** (`shell/motion`). Components no longer animate themselves, and KWin only fades windows. This fixed the shrinking bars, apps stuck at the wrong size, and cards in recent apps that didn't open.
- **Known limit:** alarms can't wake a sleeping device yet.

---

## 2026-12-31: Quickshell chosen, running on ARM, and a KDE theme

- **Decided:** our own shell instead of SHIFT (D33). What that costs us: [[SHIFT and Plasma Mobile Compared]].
- **Our shell runs in the ARM virtual device**, phone and monitor. Putting it there takes about 10 seconds, against 15 minutes to build SHIFT. Touch, apps, recent apps, moving to the monitor, unplugging and the lock screen work there.
- **Lock screen bug found and fixed:** a password entered right after locking could leave it on "Checking…". KDE asks for the password just before it listens, and our answer came too early. The test had the same wrong assumption, so it's corrected too.
- **Less work when idle:** the home screen redrew itself 90 times in 15 seconds, now 7.
- **Laptop tests:** all 352 checks pass.
- **Open:** in one VM run, a quick swipe up to go home did nothing. It worked 5 out of 5 times after that. Cause unknown.
- **KDE theme:** the FenrirOS look now runs on my own laptop, to learn which icons and functions we need. It should also carry over to SHIFT or Plasma Mobile if we ever go back #verify.

- **Theme, first round of use:** own folder and file icons, the wolf on the launcher, and new tray icons (bell, USB stick, brightness, firewall, weather). Folder previews are off in Dolphin: cleaner, so our Files app stays without them too.
- **Five features from the comparison are in our shell:** system tray, calendar, airplane mode, keep awake and screen recording.
- **KDE's recorder can hang when stopping on a busy device.** Asking it to stop a second time saves the video.
- **Not checked yet:** airplane mode with real radios, and sound in recordings.

- **Three more from the comparison:** progress of copies with pause and cancel, search for files, settings and sums, and moving dock icons by dragging.
- **Boot and login in our look, for this laptop:** built in `09-fenrir-look/boot`, not installed yet. The login manager is Plasma Login Manager, not SDDM. The second HUAWEI logo is the firmware's picture, still in graphics memory when Plymouth stops.
- **To check after installing:** the order of screens at a real start.

### Next
1. Live with the theme and note what looks wrong or is missing.
2. The next items from the comparison.
3. Later: new Wi-Fi networks and Bluetooth pairing, our keyboard in Android apps, matching Android's look.
4. I create the GitHub repos.
