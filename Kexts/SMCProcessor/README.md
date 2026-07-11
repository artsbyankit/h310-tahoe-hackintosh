# SMCProcessor.kext

**Version:** 1.3.7
**Source:** [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases)
**Required by:** Z390 Sequoia (Optional for H310 builds)

## Purpose

CPU temperature monitoring plugin for VirtualSMC. Provides accurate CPU temperature readings to macOS via SMC keys.

## Notes

- Plugin for VirtualSMC.kext
- Works with `istat menus`, `TG Pro`, `Macs Fan Control`, and other monitoring apps
- Optional on H310 builds, included by default on Z390
- Requires `VirtualSMC.kext` to be loaded
