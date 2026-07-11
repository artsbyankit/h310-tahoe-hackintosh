# H310 Hackintosh Guide — macOS Tahoe

> **System:** Frontech H310 + i5-8400 + RX 6600 XT
> **macOS:** Tahoe 26.2 (Build 25C56)
> **OpenCore:** 1.0.7 (RELEASE)
> **Built with:** [OpenCode](https://opencode.ai)

---

## Table of Contents

1. [Hardware Specifications](#hardware-specifications)
2. [About OpenCode](#about-opencode)
3. [BIOS Settings (Frontech H310)](#bios-settings-frontech-h310)
4. [Tools You Need](#tools-you-need)
5. [EFI Directory Structure](#efi-directory-structure)
6. [Kexts Required](#kexts-required)
7. [SSDTs Required](#ssdts-required)
8. [Firmware Drivers](#firmware-drivers)
9. [Config.plist — Complete Reference](#configplist--complete-reference)
10. [macOS Tahoe-Specific Changes](#macos-tahoe-specific-changes)
11. [Installation Process](#installation-process)
12. [Post-Install Steps](#post-install-steps)
13. [Audio Fix Journey (The Hard Part)](#audio-fix-journey-the-hard-part)
14. [Troubleshooting](#troubleshooting)
15. [Download Links](#download-links)
16. [Key Lessons Learned](#key-lessons-learned)

---

## Hardware Specifications

| Component | Model | Notes |
|-----------|-------|-------|
| **Motherboard** | Frontech H310 (FT-0482) | LGA 1151 v2, H310 Chipset, Micro-ATX |
| **CPU** | Intel Core i5-8400 | 6C/6T, 2.80GHz Base / 4.00GHz Boost, 65W TDP |
| **iGPU** | Intel UHD Graphics 630 | Device ID: 0x3E92 — Headless mode (compute only) |
| **dGPU** | AMD Radeon RX 6600 XT (XFX Speedster MERC 308) | 8GB GDDR6, Navi 23, RDNA 2 |
| **RAM** | 32GB DDR4-2667 (2x16GB Crucial Basics) | Dual-Channel, CL19, 1.2V |
| **Boot Drive** | Samsung SSD 970 EVO 500GB | NVMe M.2, PCIe 3.0 x4 |
| **Secondary** | Consistent 256GB SATA SSD | ExFAT data drive |
| **Secondary** | Crucial BX500 120GB SATA SSD | Former Sequoia drive |
| **External** | WD My Book 8TB | USB 3.0, 5400 RPM |
| **Audio Codec** | Realtek ALC662 | 6-Channel HD Audio, 3.5mm jacks |
| **Ethernet** | Realtek Gigabit LAN (RTL8111) | 10/100/1000 Mbps |
| **Display 1** | Acer XZ306CX | 29.5" Ultrawide, 2560x1080, 200Hz, DisplayPort |
| **Display 2** | LG E1941 | 18.5", 1366x768, 60Hz, VGA |
| **Mouse** | Logitech G402 Hyperion Fury | USB, 4000 DPI, 1000Hz polling |
| **Keyboard** | Wired USB Mechanical | Standard layout |
| **Microphone** | FIFINE K669 | USB |

> **Note:** This H310 build has **no WiFi or Bluetooth hardware** installed. Ethernet-only. No plans to add wireless.

---

## About OpenCode

> **Important:** This Entire Hackintosh Was Built with [OpenCode](https://opencode.ai)
>
> OpenCode is an AI-powered coding assistant that handled **everything** — from initial EFI creation to fixing the most obscure bugs. It is, without exaggeration, the best tool for Hackintosh builds I have ever used.

| Task | How OpenCode Handled It |
|------|------------------------|
| **Config.plist creation** | Generated a fully working config.plist from scratch — I didn't even open a config file |
| **Kext selection** | Picked exact kexts needed for H310 + i5-8400 + RX 6600 XT |
| **SSDT compilation** | Compiled SSDTs from source .dsl files, fixed errors |
| **Booter quirks** | Found the working set for H310's OEM firmware (legacy combo) |
| **Audio troubleshooting** | Diagnosed SIP issues, NVRAM persistence, IONameMatch failure, AppleGFXHDA conflict |
| **VoodooHDA IOPCIMatch fix** | Identified `IOName` change in Tahoe and added `0xA3488086` |
| **IOProbeScore fix** | Found AppleGFXHDA blocking VoodooHDA — added `IOProbeScore = 2000` |
| **OTA update setup** | Configured RestrictEvents + revpatch=sbvmm + SecureBootModel |

> *I used other AI tools before OpenCode, but nothing comes close. OpenCode didn't just generate configs — it understood the hardware, diagnosed real boot issues, and fixed bugs that would have taken days. The EFI it produced from nothing is the most perfect EFI I've ever had — better than anything I found online.*

---

## BIOS Settings (Frontech H310)

Enter BIOS by pressing `Del` at boot. Reset to optimized defaults first.

### Disable

> **Warning:** CSM (Compatibility Support Module) **MUST be disabled**. Leaving it on causes `gIO` GPU errors and boot failure.

| Setting | Why |
|---------|-----|
| Fast Boot | Skips unnecessary checks |
| Secure Boot | Blocks OpenCore |
| **CSM** | **Must be OFF** |
| VT-d | Can keep ON if `DisableIoMapper=YES` |
| Intel SGX | Not supported |
| Intel Platform Trust | Not supported |
| Serial/COM Port | Not needed |

### Enable

| Setting | Value | Why |
|---------|-------|-----|
| VT-x | Enabled | Required for macOS |
| Above 4G Decoding | Enabled | **Required for RX 6600 XT** |
| Hyper-Threading | Enabled | Even though i5-8400 doesn't have it |
| Execute Disable Bit | Enabled | Security |
| EHCI/XHCI Hand-off | Enabled | USB compatibility |
| OS Type | Windows 8.1/10 UEFI Mode | Proper UEFI boot |
| DVMT Pre-Allocated | 64MB or higher | iGPU stability |
| SATA Mode | AHCI | Required for macOS |

---

## Tools You Need

| Tool | Purpose | Download |
|------|---------|----------|
| **OpenCorePkg** | Bootloader | [GitHub](https://github.com/acidanthera/OpenCorePkg/releases) |
| **ProperTree** | Config.plist editor | [GitHub](https://github.com/corpnewt/ProperTree) |
| **GenSMBIOS** | Serial generator | [GitHub](https://github.com/corpnewt/GenSMBIOS) |
| **OcBinaryData** | Resources (HfsPlus.efi) | [GitHub](https://github.com/acidanthera/OcBinaryData) |
| **Python 3** | Required for tools | [python.org](https://www.python.org/downloads/) |
| **16GB+ USB Drive** | macOS installer | — |

---

## EFI Directory Structure

```
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/
    │   ├── SSDT-AWAC.aml
    │   ├── SSDT-EC-USBX.aml
    │   ├── SSDT-PLUG.aml
    │   └── SSDT-PMC.aml
    ├── Drivers/
    │   ├── AudioDxe.efi
    │   ├── HfsPlus.efi
    │   ├── OpenCanopy.efi
    │   ├── OpenRuntime.efi
    │   └── ResetNvramEntry.efi
    ├── Kexts/
    │   ├── Lilu.kext
    │   ├── VirtualSMC.kext
    │   ├── WhateverGreen.kext
    │   ├── RestrictEvents.kext
    │   ├── NVMeFix.kext
    │   ├── RealtekRTL8111.kext
    │   ├── USBMap.kext
    │   ├── VoodooHDA.kext         ← Modified with IOPCIMatch + IOProbeScore
    │   ├── SMCProcessor.kext
    │   └── SMCSuperIO.kext
    ├── OpenCore.efi
    ├── Resources/
    ├── Tools/
    │   └── OpenShell.efi
    └── config.plist
```

---

## Kexts Required

### Core

| Kext | Version | Why |
|------|---------|-----|
| `Lilu.kext` | 1.7.2 | Foundation kext |
| `VirtualSMC.kext` | 1.3.7 | Apple SMC emulation — **macOS won't boot without it** |
| `WhateverGreen.kext` | 1.7.0 | GPU patching, framebuffer fixes, DRM |
| `NVMeFix.kext` | 1.1.3 | Power management for Samsung 970 EVO |
| `RealtekRTL8111.kext` | 3.0.0 | Realtek Gigabit Ethernet |
| `USBMap.kext` | 1.0 | Custom USB port map — avoids 15-port limit |

### Audio (Tahoe-Specific)

> **Warning:** AppleALC Does NOT Work in macOS Tahoe
>
> Apple removed `AppleHDA.kext` in macOS 26. AppleALC hooks into AppleHDA — it is completely useless in Tahoe. You **must** use VoodooHDA.
>
> For the Sequoia version of this guide, see [H310 Sequoia Guide](../Sequoia/README.md) where AppleALC works natively.

| Kext | Version | Why |
|------|---------|-----|
| `VoodooHDA.kext` | 3.1.2 | Modified with IOPCIMatch + IOProbeScore — requires SIP partial disable |

### Optional

| Kext | Version | Why |
|------|---------|-----|
| `RestrictEvents.kext` | 1.1.6 | Required for Tahoe OTA updates |
| `SMCProcessor.kext` | 1.3.7 | CPU temperature monitoring |
| `SMCSuperIO.kext` | 1.3.7 | Fan speed monitoring |

### Kext Load Order

```
1. Lilu.kext
2. VirtualSMC.kext
3. NVMeFix.kext
4. RealtekRTL8111.kext
5. USBMap.kext
6. WhateverGreen.kext
7. RestrictEvents.kext
8. VoodooHDA.kext
9. SMCProcessor.kext
10. SMCSuperIO.kext
```

---

## SSDTs Required

| SSDT | Why |
|------|------|
| **SSDT-PLUG.aml** | Native CPU power management (XCPM) — required for Coffee Lake |
| **SSDT-EC-USBX.aml** | Embedded Controller fix + USB power delivery |
| **SSDT-AWAC.aml** | **H310 needs this** — RTC fix for 300-series boards |
| **SSDT-PMC.aml** | **H310 needs this** — NVRAM emulation (H310 has no native NVRAM) |

---

## Firmware Drivers

| Driver | Reason |
|--------|--------|
| `OpenRuntime.efi` | **Required** — NVRAM and memory management |
| `HfsPlus.efi` | **Required** — reads HFS+ volumes |
| `OpenCanopy.efi` | GUI boot picker |
| `AudioDxe.efi` | Boot chime |
| `ResetNvramEntry.efi` | NVRAM reset — essential for SIP changes |

---

## Config.plist — Complete Reference

### ACPI

**Add:** 4 SSDTs (PLUG, EC-USBX, AWAC, PMC).

**Quirks:** ResetLogoStatus = YES, all others default.

### Booter

> **Danger:** H310 Needs Legacy Booter Quirks
>
> The modern Dortania combo (`EnableWriteUnprotector=NO` + `RebuildAppleMemoryMap=YES` + `SyncRuntimePermissions=YES`) **causes boot failure on Frontech H310** due to older OEM firmware. You **must** use the legacy combo.

| Quirk | Value | Why |
|-------|-------|------|
| AvoidRuntimeDefrag | YES | Fixes UEFI runtime services |
| DevirtualiseMmio | YES | Reduces stolen memory footprint |
| EnableSafeModeSlide | YES | Slide variables in safe mode |
| **EnableWriteUnprotector** | **YES** | Legacy — modern combo breaks H310 |
| ProvideCustomSlide | YES | Ensures slide variable |
| **RebuildAppleMemoryMap** | **NO** | **H310 needs NO** |
| SetupVirtualMap | YES | Virtual address calls |
| **SyncRuntimePermissions** | **NO** | **H310 needs NO** |

### DeviceProperties — iGPU (Headless)

```
PciRoot(0x0)/Pci(0x2,0x0)
AAPL,ig-platform-id = 0300913E    (headless — compute only)
device-id           = 9B3E0000    (UHD 630 identification)
framebuffer-patch-enable = 01000000
framebuffer-stolenmem = 00003001  (19MB)
framebuffer-fbmem   = 00009000
framebuffer-unifiedmem = 00C00000 (192MB)
```

### Kernel Quirks

| Quirk | Value | Why |
|-------|-------|------|
| AppleXcpmCfgLock | YES | CFG-Lock can't be disabled in Frontech BIOS |
| DisableIoMapper | YES | Bypasses VT-D |
| PanicNoKextDump | YES | Readable panic logs |
| PowerTimeoutKernelPanic | YES | Fixes power panics |
| DisableLinkeditJettison | YES | Reliable Lilu |
| XhciPortLimit | NO | USBMap handles this |

### NVRAM — 7C436110-AB2A-4BBB-A880-FE41995C9F82

| Key | Type | Value |
|-----|------|-------|
| boot-args | String | `-v keepsyms=1 debug=0x100 agdpmod=pikera revpatch=sbvmm` |
| csr-active-config | Data | `AwAAAA==` (03000000) |
| prev-lang:kbd | String | `en-US:0` |
| run-efi-updater | String | `No` |

> **Warning:** NVRAM Reset Required — After changing `csr-active-config`, you **must** reset NVRAM from the OpenCore picker (Space → ResetNvramEntry). Old values persist otherwise.

### PlatformInfo

| Key | Value |
|-----|-------|
| SystemProductName | iMac20,2 |
| SystemSerialNumber | Generate with GenSMBIOS |
| MLB | Generate with GenSMBIOS |
| SystemUUID | Generate with GenSMBIOS |
| Automatic | YES |
| SpoofVendor | YES |

### Misc — Security

| Key | Value |
|-----|-------|
| SecureBootModel | Disabled (required for Tahoe OTA) |
| ScanPolicy | 0 |
| Vault | Optional |
| BlacklistAppleUpdate | YES |

---

## macOS Tahoe-Specific Changes

| # | Change | Priority |
|---|--------|----------|
| 1 | Replace AppleALC → VoodooHDA.kext | **REQUIRED** |
| 2 | Remove layout-id from DeviceProperties | Recommended |
| 3 | csr-active-config → 03000000 | **REQUIRED** |
| 4 | Add RestrictEvents.kext | **REQUIRED** for OTA |
| 5 | Add revpatch=sbvmm to boot-args | **REQUIRED** for OTA |
| 6 | APFS MinDate/MinVersion → -1 | Recommended |
| 7 | SMBIOS → iMac20,2 | Recommended |

---

## Installation Process (Step-by-Step)

### Phase 1: Preparation

```bash
# Create installer USB
sudo /Applications/Install\ macOS\ Tahoe.app/Contents/Resources/createinstallmedia \
  --volume /Volumes/Installer

# Mount USB EFI
diskutil mount diskXs1

# Copy EFI
cp -R ~/Desktop/EFI_Tahoe/EFI /Volumes/EFI/
```

### Phase 2: Install

1. Boot USB → select "Install macOS Tahoe" in OpenCore picker
2. Disk Utility → format target drive as APFS
3. Install — system reboots multiple times
4. Always select your drive name (not "Install macOS") on reboots

### Phase 3: Post-Install

- [ ] Copy EFI to internal drive's EFI partition
- [ ] Edit VoodooHDA.kext Info.plist (add IOPCIMatch + IOProbeScore)
- [ ] Reset NVRAM from OpenCore picker
- [ ] Reboot into macOS Tahoe
- [ ] Verify audio, Ethernet, GPU, USB

---

## Audio Fix Journey (The Hard Part)

> **This is the most challenging part of the macOS Tahoe build.**

### The Problem

After clean installing macOS Tahoe 26.2:
- DisplayPort/HDMI audio (via GPU) works
- Analog audio (Realtek ALC662 3.5mm jack) **doesn't work**

### Root Cause 1: SIP Not Applied

**Symptom:** `nvram csr-active-config` shows `00000000` despite config.plist having `03000000`.

**Fix:** Reset NVRAM from OpenCore picker.

### Root Cause 2: VoodooHDA Not Attaching

**Symptom:** VoodooHDA loads but `ioreg -r -c VoodooHDADevice` is empty.

**Why:** VoodooHDA uses `IONameMatch = "HDAS"` but in Tahoe the IOName changed to `"pci8086,a348"`.

**Fix:** Add `IOPCIMatch = "0xA3488086"` to Info.plist.

### Root Cause 3: AppleGFXHDA Blocking

**Symptom:** Even with IOPCIMatch, VoodooHDA won't attach.

**Why:** AppleGFXHDA matches the same device with `IOProbeScore = 1`, VoodooHDA defaults to 0.

**Fix:** Set `IOProbeScore = 2000` in Info.plist.

### Final Fix

Modify `/Volumes/EFI/EFI/OC/Kexts/VoodooHDA.kext/Contents/Info.plist`:

```xml
<key>IOPCIMatch</key>
<string>0xA3488086</string>
<key>IONameMatch</key>
<string>HDAS</string>
<key>IOProbeScore</key>
<integer>2000</integer>
```

> **Warning:** Modify BOTH copies:
> 1. `/Volumes/EFI/EFI/OC/Kexts/VoodooHDA.kext` — what OpenCore injects
> 2. `/Library/Extensions/VoodooHDA.kext` — for manual loading

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `[EB|#LOG:EXITBS:START]` | Switch booter quirk combo (H310 needs legacy) |
| Black screen after verbose | Verify `agdpmod=pikera`, CSM disabled |
| No audio | Follow Audio Fix Journey above |
| USB installer not in picker | ScanPolicy = 0, USB is GPT/HFS+ |
| Boot loop / freezes | NVMeFix loaded? USBMap correct? |
| OTA not showing | RestrictEvents + revpatch=sbvmm + SecureBootModel=Disabled? |

---

## Download Links

| Resource | URL |
|----------|-----|
| **OpenCode** | https://opencode.ai |
| OpenCorePkg | https://github.com/acidanthera/OpenCorePkg/releases |
| Lilu | https://github.com/acidanthera/Lilu/releases |
| VirtualSMC | https://github.com/acidanthera/VirtualSMC/releases |
| WhateverGreen | https://github.com/acidanthera/WhateverGreen/releases |
| NVMeFix | https://github.com/acidanthera/NVMeFix/releases |
| RestrictEvents | https://github.com/acidanthera/RestrictEvents/releases |
| RealtekRTL8111 | https://github.com/Mieze/RTL8111_driver_for_OS_X/releases |
| VoodooHDA | https://github.com/CloverHackyColor/VoodooHDA/releases |
| USBToolBox | https://github.com/USBToolBox/tool |
| ProperTree | https://github.com/corpnewt/ProperTree |
| GenSMBIOS | https://github.com/corpnewt/GenSMBIOS |

---

## Key Lessons Learned

- Apple removed `AppleHDA.kext` in macOS 26 → AppleALC is **non-functional** on Tahoe
- VoodooHDA needs `IOPCIMatch` + `IOProbeScore` fix for Tahoe
- H310 **must** use legacy booter quirks (EnableWriteUnprotector=YES, RebuildAppleMemoryMap=NO)
- Always reset NVRAM after changing csr-active-config
- No WiFi/BT hardware on this build — Ethernet only

---

## Farewell — A Final Word

> *Hackintoshing has been an incredible ride — from the early days of tonymacx86 and Multibeast, through Clover, to OpenCore. This guide is my **final, finalized version**. I will no longer update guides, EFIs, or configs from this point on.*
>
> *macOS Tahoe was a fun experiment, but Sequoia is where I'll stay for the long haul. Thank you to the Hackintosh community for the knowledge, the tools, and the journey. It's been wonderful.*
>
> *— Ankit Patel, July 2026*

---

> *Built with [OpenCode](https://opencode.ai) — This guide and the EFI it documents were created with OpenCode. OpenCode handled everything from initial EFI creation through every bug fix.*

---

*End of Document — H310 Hackintosh Guide (macOS Tahoe 26.2)*
*Built with: [OpenCode](https://opencode.ai)*
