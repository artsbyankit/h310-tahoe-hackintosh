# USBMap.kext

**Version:** 1.0
**Source:** Custom (generated with USBToolBox)
**Required by:** H310 builds

## Purpose

Custom USB port map that:

- Defines which USB ports are enabled
- Sets port types (USB 2.0, 3.0, internal, etc.)
- Avoids the 15-port limit (macOS enforces a 15-port cap)

## Notes

- H310-specific — ports differ from Z390
- Generated using USBToolBox
- Must be regenerated if USB ports are changed/added
- Z390 uses **USBPower.kext** + **SSDT-RHUB.aml** instead
