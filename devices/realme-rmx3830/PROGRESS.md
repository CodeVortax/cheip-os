# Realme C51 (`realme-rmx3830`): port progress

Status legend: `DONE` · `WIP` · `TODO` · `BLOCKED`.
"Green" means the kernel compiles in CI. It does **not** mean the hardware works.
Only a probe seen in `dmesg` on the phone moves a row to `DONE`.

The work itself lives in <https://github.com/CodeVortax/kernel-port>: a pinned
clone of the [ums9230-mainline fork](https://codeberg.org/ums9230-mainline/linux)
(`4a5b97b8`, Linux 7.1.0-rc1) plus an `overlay/` branch. This folder records
where that stands for Cheip OS; it is not a build recipe yet.

Last updated: 2026-12-14.

## The headline

- **First hardware boot: never attempted.** No image from this port has run on
  the phone. Every "works" below is a compile result, not a hardware result.
- **Port is behind the easy stage.** Mainline Linux has no UMS9230 support at
  all: no clock driver, no pinctrl, no device tree. All three were written for
  this port. That part is done and builds.
- **Two walls are vendor blobs**, not work: the Mali GPU has no mainline/Mesa
  driver, and Wi-Fi/modem/camera ship as 5.15 GKI modules. Cheip OS wants
  DRM/KMS plus Mesa, so the realistic ceiling here is software rendering.

## Milestones

| ID | Milestone | State | Evidence |
|---|---|---|---|
| S1 | Board identified from stock dump | DONE | `ums9230_hulk`, dtbo index 0 |
| S2 | Live device facts (panel, RAM, touch, boot) | DONE | read-only collector, panic-free |
| M1 | arm64 `Image` + DTB build clean | DONE | CI green, zero warnings |
| M2a | `ums9230.dtsi` + board DTS | DONE | dtc-clean |
| M2c | Pinctrl `qogirl6` (436 pins) | DONE | builds, unused pin groups deferred |
| M2b | Clock driver `ums9230-clk.c` | WIP | compiles; probe never seen |
| F0 | Fork pinned, overlay branch | DONE | base `4a5b97b8` |
| F1 | Overlay repo + CI | DONE | `Image` 7.9 MB, DTB 42 KB |
| F2 | `boot.img` / `vendor_boot.img` packing | DONE | payload hashes verified; unsigned |
| F3 | **First hardware boot** | **TODO** | blocks almost everything else |
| M5 | GPU / Wi-Fi / modem / camera | BLOCKED | 5.15 vendor blobs, out of scope for 7.1 |

## Feature areas: built, not proven

These all compile in CI. None has been seen working on the phone. Each one is
waiting on the same thing: a boot.

| Area | % | What exists | What is unknown |
|---|---:|---|---|
| Board DTS (first-boot subset) | 98 | memory, UART1, `/chosen`, ramoops, eMMC, USB role, FGU battery table, Type-C/PD, panel, backlight, keys, audio card, thermal | touch, charger, full rail/OPP data |
| Kernel config fragment | 99 | gates for SPI, MFD, regulator, simpledrm/fbcon, pstore, initramfs, eMMC, USB gadget, FGU, RTC, TCPM, thermal, DVFS, LEDs, DRM panel | probes |
| Framebuffer console | 70 | simpledrm fallback, DPU/DSI/FT8057P-S, PWM backlight | never seen lit |
| PMIC / regulators (SC2730) | 70 | MFD + regulator + ADI | rail values and probes |
| Storage (eMMC) | 60 | `sdio3` 8-bit HS, filesystems, SELinux, cgroups | does `mmcblk0` appear |
| USB | 55 | MUSB + HS PHY, `dr_mode = "otg"`, TCPM connector graph | enumeration, role switch |
| Display (DPU/DSI) | 70 | panel driver patch, DPU/DSI wiring | panel and backlight |
| Input (keys/vibrator) | 55 | `gpio-keys` stock HULK mapping, `sc27xx-vibra` | any event at all |
| Audio | 45 | DPCM card, IIS0/IIS1 to digital + SC2730 codecs, stock routes | playback; no headset-jack driver |
| Charger / fuel gauge | 55 | SC2730 FGU with C51 ATL OCV table | no charger driver, so no charging |
| Thermal / CPU DVFS | 60 | `sprd_thermal`, `sprd-cpufreq-v2` | trip points, readings |
| Touch | 5 | vendor wiring known (SPI3, GPIO144/145) | driver does not compile yet |
| Wi-Fi / GPU / modem / camera | 0 | nothing | BLOCKED on vendor blobs |
| Userspace (postmarketOS) | 30 | stock vendor ramdisk runs | no postmarketOS rootfs exists |

Rough totals for the C51 scope: **first-boot readiness ~94%, daily driver ~29%,
vendor blobs 0%**. The first number is a build estimate, not a promise; the gap
between it and the third row of the milestone table is the whole problem.

## What is actually next

1. **Fix the touch build.** The branch tip (`rmx3830/touch-live-wip`) fails CI:
   `focaltech_spi_v2.c:550` sets `.remove = fts_ts_remove` but the callback
   returns `int` where `void (*)(struct spi_device *)` is expected.
2. **Boot once, minimally.** Pack `fb-fallback` with nothing else enabled, flash
   it, and read `ramoops` / `dmesg` back. One change per boot: eight areas are
   currently unproven, and booting them together makes a failure unattributable.
3. **Answer the open question the port stands on:** does the unlocked bootloader
   accept an unsigned 7.1 `boot.img` / `vendor_boot.img` at all? Ten minutes
   with a cable; nothing else can be concluded before it.

## Why this is not a Cheip device yet

Cheip OS needs a mainline DRM/KMS kernel **and** a Mesa GPU driver. This port has
the display controller path compiling but no GPU driver, and no Wi-Fi. Even
after a successful first boot, the honest expectations are:

- shell over software rendering (llvmpipe): maybe, slowly;
- Wi-Fi: no;
- installer / OTA: needs the release matrix, which needs a booting device first.

`status` stays `port` and `works` stays empty until there is a real boot report.
