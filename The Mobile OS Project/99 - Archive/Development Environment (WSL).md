> [!warning] Superseded (2026-12-20) — see [[Decisions]]
> The laptop now runs EndeavourOS, and the WSL + external SSD plan is obsolete (D11). See [[Development Environment]].

# Development Environment

## Current machine

Huawei MateBook D15

- Intel Core i3-10110U
- 10th generation
- 8 GB RAM
- 256 GB storage
- Intel UHD integrated graphics

It is currently the main personal machine for development, browsing and gaming.

## Phase 1

Use Windows as the host.

Ubuntu is already installed under WSL.

This is primarily for:

- learning
- source reading
- compiling
- experimenting with Linux userspace concepts
- early compositor work where the environment allows it

## Phase 2

Use a performant external USB SSD.

Install a real Linux system on it.

The intended workflow:

```text
Internal SSD
Windows
       +
External SSD
Linux
```

Boot Linux directly when doing systems work.

## Why an SSD instead of a USB flash drive?

Compositor/system development involves many small reads/writes, package operations, builds and source trees.

An external SSD provides a much better development environment than treating a flash drive as a daily OS disk.

## Phase 3

After the Linux setup is trusted:

- migrate/clone the Linux installation to internal storage
- keep Windows as fallback until no longer needed

This is separate from the phone hardware project.

The same laptop can therefore be both:

- initial development machine
- real Linux graphics test machine
