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
