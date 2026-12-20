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
