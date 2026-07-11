# RealtekRTL8111.kext

**Version:** 3.0.0
**Source:** [Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X/releases)
**Required by:** H310 builds

## Purpose

Provides Ethernet connectivity for Realtek Gigabit LAN controllers (RTL8111/8168 series).

## Notes

- H310 motherboard uses Realtek RTL8111 — **this kext is required**
- Z390 uses Intel I219-V — uses **IntelMausi.kext** instead (different kext)
- Known to have issues with certain RTL8111 revisions; update to latest version if you have connection drops
- Not a Lilu plugin — standalone kext
