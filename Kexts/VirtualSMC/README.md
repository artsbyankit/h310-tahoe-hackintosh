# VirtualSMC.kext

**Version:** 1.3.7
**Source:** [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases)
**Required by:** All builds

## Purpose

Emulates Apple's System Management Controller (SMC). Without VirtualSMC, macOS will not boot on non-Apple hardware. It provides:

- SMC key emulation (required for macOS kernel)
- Hardware monitoring keys (temperature, fan speed, voltage)
- Power management integration

## Notes

- **This is the actual kext that makes Hackintosh possible** — macOS panics immediately without SMC emulation
- Includes companion plugins: `SMCProcessor.kext`, `SMCSuperIO.kext`, `SMCLightSensor.kext`
- Replaces the older FakeSMC.kext (no longer maintained)
