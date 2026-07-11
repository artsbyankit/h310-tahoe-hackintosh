# SMCSuperIO.kext

**Version:** 1.3.7
**Source:** [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases)
**Required by:** Z390 Sequoia (Optional for H310 builds)

## Purpose

Fan speed and voltage monitoring plugin for VirtualSMC. Reports:

- Fan RPM (all fans)
- System voltages
- Temperature sensor data from Super I/O chip

## Notes

- Plugin for VirtualSMC.kext
- Works with monitoring apps that read SMC keys
- Optional on H310 builds, included by default on Z390
- Requires `VirtualSMC.kext` to be loaded
