> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> Module contracts and conformance testing belonged to our own standard, which was dropped for MNT's (D3).

# Vendor Interoperability and Conformance

This is one of the most important refinements of the project.

## The problem

Modern mobile vendors have legitimate reasons for custom implementations:

- SoC architecture
- power management
- thermal management
- RF
- camera pipelines
- firmware
- proprietary optimizations
- board layouts
- security

But this can produce device-specific stacks:

```text
Vendor A
hardware
  |
custom firmware
  |
custom drivers
  |
custom HAL
  |
Android

Vendor B
hardware
  |
different firmware
  |
different drivers
  |
different HAL
  |
Android
```

Android standardizes some upper interfaces, but substantial vendor-specific implementation remains.

This is one reason aftermarket OS and hardware reuse can be difficult.

## Desired approach

Do not tell vendors how to implement their internals.

Instead define:

> If you claim conformance to Module Standard X, you must implement Contract X.

For example:

```text
MODULE_DESCRIPTOR
GET_CAPABILITIES
GET_POWER_PROFILE
GET_FIRMWARE_VERSION
INIT
START
STOP
SUSPEND
RESUME
RESET
```

The exact API is a future design question, not a current specification.

## Conformance testing

The standard would eventually need a test suite:

```text
                 Platform Spec
                       |
               Conformance tests
                       |
             +---------+---------+
             |                   |
            PASS                FAIL
             |
       Compliant module
```

The important property is that two independently implemented modules can interoperate without either vendor needing to know the other's internal implementation.

## PC analogy

PCIe is a useful mental model.

A GPU vendor can implement the GPU however it wants.

The GPU still needs to communicate over the PCIe contract.

Likewise, this project would seek a mobile-computing equivalent:

```text
Vendor implementation
        |
        v
Standard contract
        |
        v
Other compliant hardware
```

The project is therefore about **constraining interoperability boundaries**, not constraining vendor creativity.
