# Realme C51 (`realme-rmx3830`)

> **Early port. Nothing boots yet.** This folder exists to record the work and
> make it reviewable, not to offer an installable image. Do not flash anything
> from here expecting Cheip OS to start.

RMX3830: Unisoc UMS9230 (`qogirl6`), SC2730 PMIC, 4 GB RAM, eMMC, 720×1600
FT8057P-S panel. Bootloader is unlocked (`verifiedbootstate=orange`).

Mainline Linux has **no** UMS9230 support: no clock driver, no pinctrl, no
device tree. All three were written here. They compile; none has run on the
phone.

## Status

| | |
|---|---|
| First hardware boot | never attempted |
| Kernel builds | yes, CI green on several branches |
| Image flashable / flashed | packed, never flashed |
| Wi-Fi, GPU, modem, camera | blocked on vendor blobs (5.15 GKI) |
| Cheip OS userspace | no postmarketOS rootfs yet |

See [`PROGRESS.md`](PROGRESS.md) for the full milestone and per-area breakdown.
The port itself, with branches and CI, is at
<https://github.com/CodeVortax/kernel-port>.

## Install

There is nothing to install. When there is, the steps go in
[`install.json`](install.json) and this section will describe them by hand.

## What's here

- [`device.json`](device.json): status and what is known to work (nothing, yet).
- [`PROGRESS.md`](PROGRESS.md): milestones, per-area state, and what is next.
- [`kernel/`](kernel/): where this device's kernel patches and config fragment
  will land once they are proven on hardware. The working copies live in the
  fork above, under `overlay/`.

## Why it is not in the installer

Cheip OS wants a mainline DRM/KMS kernel and a Mesa GPU driver. The UMS9230
Mali GPU has no mainline driver, and Wi-Fi/modem ship only as 5.15 vendor
modules. Even after a first boot, the shell would be software-rendered and the
phone would have no Wi-Fi. `status` stays `port` and `works` stays empty until
there is a real boot report and a `/log.txt` from the device.
