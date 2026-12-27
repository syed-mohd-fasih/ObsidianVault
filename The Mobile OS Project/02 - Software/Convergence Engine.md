> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - A global context evaluation that switches the whole system: **replaced** by per-output policy (D6).
> - Capability detection: **dropped** with the chooser: external screens are always desktops (D32).
> - The unplug flow (restore internal display, reorganise windows): **still relevant**. Moving a live window between outputs is one of the named hard problems in [[Per-Output Compositor]].

# Convergence Engine

The convergence engine is the conceptual heart of the OS.

## Responsibilities

It should eventually answer:

1. What hardware/output capabilities are available?
2. What interaction model is appropriate?
3. Which display is primary?
4. How should windows be arranged?
5. Which system UI should be visible?
6. How should applications transition?
7. Which applications/features should be exposed?
8. What should happen when capabilities disappear?

## Example

```text
Monitor connected
        |
Keyboard detected
        |
Pointer detected
        |
External power detected
        |
        v
Desktop-capable context
        |
        +--> enable desktop panel
        +--> enable pointer-first policies
        +--> enable multi-window layout
        +--> move/resize eligible windows
```

On unplug:

```text
External display disappears
        |
        v
Re-evaluate capabilities
        |
        +--> restore internal display
        +--> collapse desktop UI
        +--> reorganize windows
        +--> adapt applications
        +--> return to touch-first navigation
```

## Do not hardcode the final design

The initial prototype may use simple conditionals.

The eventual system should probably use a declarative capability/policy model.

For example:

```text
Context:
  touch-only
  touch + pointer
  pointer + keyboard + large display
  large display + keyboard + external storage
```

These should be policies, not separate operating systems.
