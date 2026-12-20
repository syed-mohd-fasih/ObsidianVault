> [!note] Partly superseded (2026-12-20) — see [[Decisions]]
> - #1, #3, #5 and #6: **still hold.** #1 (existing standards first) is now D3.
> - #2 and #4 (vendor implementation freedom, independent implementations of *our* spec): belonged to the dropped standard (D3).

# Research Principles

## 1. Existing standards first

Before inventing an interface, ask whether an existing standard already solves that layer.

Examples:

- MIPI
- USB
- PCIe
- DisplayPort
- I3C
- UFS

## 2. Separate interfaces from implementations

A vendor should be able to implement a component however it wants internally.

The project should standardize the boundary required for interoperability.

## 3. Prefer capability-based design

Avoid:

```text
if Samsung:
    do X
```

Prefer:

```text
if capability X exists:
    enable behavior Y
```

## 4. Prove with independent implementations

For the eventual modular platform, a particularly strong proof is:

```text
Implementation A
+
Implementation B
+
same public specification
=
interoperability
```

## 5. Prototype before standardizing

A bad standard written before building anything is likely to encode bad assumptions.

The order should be:

```text
experiment
  |
prototype
  |
discover constraints
  |
revise architecture
  |
document
  |
standardize
```

## 6. Keep the layers separable

Do not accidentally make:

- the OS
- the compositor
- the hardware platform
- the application toolkit

one inseparable project.
