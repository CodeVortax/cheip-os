# Kernel patches for `realme-rmx3830`

Nothing is here yet, on purpose.

The patches, the config fragment and the DTS are not proven on hardware, so
they are not copied in. They live in the port's own repository, where they are
built by CI:

<https://github.com/CodeVortax/kernel-port>

- `overlay/arch/arm64/configs/ums9230-hulk.fragment`: kernel config fragment
- `overlay/arch/arm64/boot/dts/sprd/ums9230-hulk.dts`: board device tree
- `overlay/patches/`: panel (FT8057P-S) and touch patches
- `overlay/drivers/`: in-tree drivers the port adds

Base: the ums9230-mainline fork (`4a5b97b8`, Linux 7.1.0-rc1).

When a patch is confirmed by a boot report, it gets copied here as
`0001-what-it-does.patch`, numbered, with a header saying what it does and why.
Until then the fork is the single source: duplicating unproven patches in this
repository would only let the two copies drift apart.
