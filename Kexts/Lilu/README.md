# Lilu.kext

**Version:** 1.7.2
**Source:** [acidanthera/Lilu](https://github.com/acidanthera/Lilu/releases)
**Required by:** All builds

## Purpose

Lilu is the **foundation kext** for almost every other kext in an OpenCore EFI. It provides a plugin-based patching framework that other kexts (WhateverGreen, AppleALC, etc.) hook into.

## Dependencies

- **Required by:** WhateverGreen, AppleALC, NVMeFix, VirtualSMC
- **Load order:** **Must be first** — every Lilu plugin expects Lilu to load before it

## Usage Notes

- **Always update Lilu first** when updating kexts, then update its plugins
- Lilu plugins must match the Lilu version they were compiled against (generally compatible within the same minor version)
- Debug version available for troubleshooting (`LiluDebug.kext`), but use release version for daily driving
