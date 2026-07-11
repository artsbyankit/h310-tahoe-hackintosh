# VoodooHDA.kext

**Version:** 3.1.2 (Modified)
**Source:** [CloverHackyColor/VoodooHDA](https://github.com/CloverHackyColor/VoodooHDA/releases)
**Required by:** H310 Tahoe only

## Purpose

Universal audio kext for macOS. Used in the Tahoe build because **AppleALC does not work in macOS Tahoe** (Apple removed AppleHDA.kext in macOS 26).

## Tahoe-Specific Modifications

Two critical Info.plist changes are required for Tahoe:

```xml
<key>IOPCIMatch</key>
<string>0xA3488086</string>
<key>IOProbeScore</key>
<integer>2000</integer>
```

### Why These Changes?

1. **`IOPCIMatch = 0xA3488086`** — Apple changed the IOName from `HDAS` to `pci8086,a348` in Tahoe. Without this, VoodooHDA can't attach to the audio controller.

2. **`IOProbeScore = 2000`** — AppleGFXHDA matches the same device with IOProbeScore=1, blocking VoodooHDA (default 0). Setting to 2000 ensures VoodooHDA loads first.

## SIP Note

Requires partial SIP disable (`csr-active-config = 03000000`) because VoodooHDA is not a signed kext.

## Comparison

| Feature | VoodooHDA (Tahoe) | AppleALC (Sequoia) |
|---------|-------------------|-------------------|
| **Compatibility** | Works in all macOS versions | Requires AppleHDA (broken in Tahoe) |
| **SIP Required** | Partial (03000000) | Full (00000000) |
| **Setup Complexity** | High — IOProbeScore + IOPCIMatch | Low — layout-id only |
| **Audio Quality** | Good | Excellent |
