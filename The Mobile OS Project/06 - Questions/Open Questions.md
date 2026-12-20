> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - **Compositor** section: answered by D6 (wlroots, phoc fork, policy inside the compositor).
> - **Mobile hardware** "which phone": superseded by D1. Other questions there now apply to the compute module.
> - **Modular platform** and **Governance** sections: superseded by D3 (MNT's standard, not ours).
> - **OS** "Android application compatibility / Waydroid": answered by D8. "Existing distro?": yes, candidates in [[Roadmap]].
> - New questions are added at the bottom.

# Open Questions

These are deliberately unanswered.

## Convergence

- What exactly constitutes a "desktop-capable context"?
- Should users be able to override automatic context detection?
- How should applications declare mobile/desktop capabilities?
- How should window state survive transitions?
- Should the system support multiple external displays?
- How should display roles be assigned?
- What happens with two different input environments simultaneously?
- How should touch and pointer interact?
- What happens when the device is low on battery while docked?

## Applications

- Do applications need a new toolkit?
- Can existing GTK/Qt/SDL/web applications adapt sufficiently?
- Should the system expose an adaptive UI API?
- Should apps declare preferred layouts rather than fixed modes?
- How much should the shell transform versus the app itself?

## Compositor

- wlroots or another architecture?
- Existing compositor modified or new compositor?
- How much should the compositor know about capability state?
- Where should policy live: compositor, session manager, shell, or separate daemon?

## Mobile hardware

- Which phone hardware is a good first target?
- What is the minimum mainline kernel support needed?
- How should Android-only hardware be handled?
- How much vendor firmware can be tolerated?

## OS

- Distribution built on an existing Linux distribution?
- Custom base?
- Package model?
- Update mechanism?
- Immutable vs mutable system?
- Android application compatibility?
- Waydroid or another compatibility approach?
- Native app ecosystem?

## Modular platform

- What exactly is the module boundary?
- What must be standardized mechanically?
- What must be standardized electrically?
- Which existing buses should be used?
- How are modules discovered?
- How are capabilities described?
- How is firmware handled?
- How are security credentials handled?
- How is backward compatibility guaranteed?
- How is certification governed?
- How are vendor-specific extensions represented without breaking interoperability?

## Governance

- Open specification?
- Foundation?
- Consortium?
- Reference implementation?
- Compliance trademark?
- Certification laboratory?

These questions should be answered through experiments and research, not assumptions.

## Added 2026-12-20

### Hardware
- ~~i.MX8M Plus vs RK3588 (vs others)~~ Leading candidate is now MNT Quasar QCS6490 (D12). The others are fallbacks. See [[Compute Module]].
- Does an MNT module physically fit a 75.6 mm wide, 10–11 mm phone? See [[Compute Module#Fit risk]].
- ~~DP Alt Mode on a SoC without native DP: is a bridge chip acceptable?~~ Moot for Quasar: native DP for USB-C Alt Mode. Only relevant if we fall back to i.MX8M Plus.
- Modem: daughterboard vs M.2, 4G vs 5G. **Rule set:** best mainline support wins (D22). Exact part chosen just-in-time (D23).
- ~~Where Wi-Fi/BT lives~~ On the carrier (D17). Still open: M.2 card vs low-power soldered part. See [[Paper Spec]].

### Software
- ~~Base distro: Arch Linux ARM, Debian arm64, or Alpine?~~ Answered: Arch-based (D13).
- ~~ModemManager vs oFono~~ Whichever is best supported for our stack (D19).
- ~~Input seats: one seat or one per output?~~ One shared seat (D20). Details during implementation.
- Live window migration: how do apps handle scale/DPI changes without restarting? Direction: explicit "move to other screen" action, phone-suitable apps only on the phone screen (D21). See [[Device Modes]].
- **KWin vs wlroots/phoc (new fact, 2026-12-20):** SHIFT shows convergence work on KWin + Plasma Mobile. To be settled by individual tests (D16). If SHIFT helps: fork, build, upstream PR (D18). See [[Reuse Map]].
- Suspend power on mainline QCS6490 (~1.25 W whole-system on Pocket Reform). What's needed to reach phone-class standby? Target set: Android-like aggressive power by default (D25).
