> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> Inverted: the device itself is now the goal, not a demo for a standard (D1, D3).

# Reference Device vs Platform Standard

A crucial distinction:

## Reference device

One team can build a physical device that demonstrates the architecture.

It proves:

- the modules fit
- the interfaces work
- the software can discover them
- the OS can use them
- modules can be replaced/upgraded

## Platform standard

The deeper goal is a public specification that lets unrelated manufacturers implement compatible modules.

```text
                PLATFORM SPEC
                     |
       +-------------+-------------+
       |             |             |
    Chassis        Compute       Camera
    vendor         vendor        vendor
       |             |             |
       +-------------+-------------+
                     |
              interoperable system
```

The first milestone is therefore not "become an industry standard."

It is:

> Build a reference implementation strong enough to demonstrate that the proposed contract is useful and technically viable.
