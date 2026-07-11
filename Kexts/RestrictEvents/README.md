# RestrictEvents.kext

**Version:** 1.1.6
**Source:** [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents/releases)
**Required by:** H310 Tahoe, Z390 Sequoia

## Purpose

Blocks unwanted system events and enables OTA (Over-The-Air) macOS updates on unsupported hardware.

## Features

- **Blocks `revproxy`** — prevents Apple from sending unsupported notification
- **Enables OTA updates** — with `revpatch=sbvmm` boot-arg, shows Software Update as available
- **Suppresses hardware model mismatch warnings**
- **Spoofs board-id** for update compatibility

## Notes

- Required for **Tahoe OTA updates** (H310 Tahoe build)
- Required for **Sequoia OTA updates** (Z390 build + `revpatch=sbvmm`)
- Optional for H310 Sequoia (can also set SecureBootModel=Disabled for OTA)
