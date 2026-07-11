# NVMeFix.kext

**Version:** 1.1.3
**Source:** [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix/releases)
**Required by:** All builds

## Purpose

Power management and initialization fix for NVMe SSDs on non-Apple hardware. Fixes:

- **Power state transitions** — prevents boot hangs related to NVMe power management
- **Initialization timing** — fixes NVMe drive detection issues
- **Energy savings** — enables proper idle power states

## Notes

- Essential for NVMe boot drives on H310/Z390
- Samsung SSDs (like the 970 EVO in the H310 build) benefit significantly
- Works as a Lilu plugin
