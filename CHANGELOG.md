# Changelog

## v2.0.0: 2026-11-03 (macOS Tahoe 26.7.2, OpenCore 1.0.8)

Boot-tested on the hardware listed in the README, first from a USB stick with the debug EFI, then from the SSD.

### New
- **Onboard analog audio works on Tahoe:** SimpleHDA 1.0.0 + AppleALC 1.9.8, ALC662 layout-id 11. Rear line-out, front headphones and the boot chime are confirmed.
- **Two EFIs:** `EFI-SSD-Stable` (daily use, quiet boot) and `EFI-USB-Debug` (DEBUG builds, log files, verbose boot).
- **Working USB map:** USBToolBox 1.2.0 + UTBMap. The old `USBMap.kext` targeted the wrong controller class (`AppleUSBXHCISPT` instead of `AppleIntelCNLUSBXHCI`), so it never applied.
- Beginner guide: [HOW-TO-INSTALL.md](HOW-TO-INSTALL.md).

### Fixed
- VoodooHDA removed. It never loaded: OpenCore can't inject it on macOS 11+, since it depends on `IOAudioFamily`, which OpenCore can't link against.
- SIP fully re-enabled (was `03000000`), and `csr-active-config` added to `NVRAM → Delete` so the value always applies.
- TRIM enabled on SATA SSDs (`EnableTRIM` NVRAM variable).
- `ROM` was empty (all zeros in NVRAM). Now set (use your own MAC address).
- About This Mac showed "Core i9" (`ProcessorType = 4105`). Now auto-detected.
- Boot chime pointed at a codec that doesn't exist: `AudioCodec 0 → 1`, `AudioOutMask 2 → 17`.
- `AppleXcpmCfgLock` disabled: the OpenCore log proves CFG-Lock is unlocked on this board.

### Changed
- iGPU: removed display-only framebuffer patches; headless needs only `AAPL,ig-platform-id` + `device-id`.
- APFS `MinDate`/`MinVersion` set to OpenCore's secure default (`0`).
- `KernelArch = x86_64`, `HideAuxiliary = YES`.
- Added a **disabled** AGDP `board-id → board-ix` patch as a WhateverGreen fallback (per Dortania's Tahoe notes).
- `-v` removed from the stable EFI's boot-args.

### Kept on purpose
- Legacy Booter memory quirks. Dortania's modern combo froze at the kernel handoff on this firmware.
- `SecureBootModel = Disabled` + `revpatch=sbvmm`, which Tahoe OTA updates need.

## v1.0.0 "Hackitosh": 2026-08-18 (macOS Tahoe 26.2)
- First release. OpenCore 1.0.7, VoodooHDA (not actually loading), unapplied USB map.
