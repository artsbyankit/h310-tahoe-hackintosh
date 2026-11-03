# Build this EFI from scratch

You don't *have* to do this: the zips on the [Releases page](../../../releases/latest) are ready to use. But if you want to build the EFI yourself (to learn, to verify, or to update a part later), everything is listed here with its **exact download link**. Every file below was checked byte-for-byte against the copy in the released EFI.

---

## What the finished EFI folder looks like

```
EFI
├── BOOT
│   └── BOOTx64.efi                ← from OpenCore
└── OC
    ├── OpenCore.efi               ← from OpenCore
    ├── config.plist               ← settings (copy from config-reference/)
    ├── ACPI
    │   ├── SSDT-AWAC.aml          ← Dortania prebuilt
    │   ├── SSDT-EC-USBX.aml       ← Dortania prebuilt (SSDT-EC-USBX-DESKTOP.aml, renamed)
    │   ├── SSDT-PLUG.aml          ← Dortania prebuilt (SSDT-PLUG-DRTNIA.aml, renamed)
    │   └── SSDT-PMC.aml           ← Dortania prebuilt
    ├── Drivers
    │   ├── AudioDxe.efi           ← from OpenCore
    │   ├── HfsPlus.efi            ← from OcBinaryData
    │   ├── OpenCanopy.efi         ← from OpenCore
    │   ├── OpenRuntime.efi        ← from OpenCore
    │   └── ResetNvramEntry.efi    ← from OpenCore
    ├── Kexts
    │   ├── Lilu.kext
    │   ├── VirtualSMC.kext
    │   ├── NVMeFix.kext
    │   ├── RealtekRTL8111.kext
    │   ├── USBToolBox.kext
    │   ├── UTBMap.kext            ← this repo (Kexts/UTBMap.kext)
    │   ├── WhateverGreen.kext
    │   ├── RestrictEvents.kext
    │   ├── AppleALC.kext
    │   ├── SimpleHDA.kext
    │   ├── SMCProcessor.kext      ← inside the VirtualSMC zip
    │   └── SMCSuperIO.kext        ← inside the VirtualSMC zip
    ├── Resources                  ← from OcBinaryData (boot-menu icons, sounds, fonts)
    └── Tools
        └── OpenShell.efi          ← from OpenCore
```

---

## 1. OpenCore (bootloader core)

| File | Download | Take from inside the zip |
| :--- | :--- | :--- |
| OpenCore 1.0.8 **RELEASE** (for SSD-Stable) | [OpenCore-1.0.8-RELEASE.zip](https://github.com/acidanthera/OpenCorePkg/releases/download/1.0.8/OpenCore-1.0.8-RELEASE.zip) | `X64/EFI/BOOT/BOOTx64.efi`, `X64/EFI/OC/OpenCore.efi`, `X64/EFI/OC/Drivers/{AudioDxe, OpenCanopy, OpenRuntime, ResetNvramEntry}.efi`, `X64/EFI/OC/Tools/OpenShell.efi` |
| OpenCore 1.0.8 **DEBUG** (for USB-Debug) | [OpenCore-1.0.8-DEBUG.zip](https://github.com/acidanthera/OpenCorePkg/releases/download/1.0.8/OpenCore-1.0.8-DEBUG.zip) | Same files, DEBUG versions |
| `ocvalidate` (checks your config.plist) | in the same zip | `Utilities/ocvalidate/ocvalidate` |

**Tip:** use the `X64` folder only. Delete every other driver and tool you don't see in the tree above; extras just slow the boot down or cause problems.

## 2. ACPI files (SSDTs), Dortania prebuilts

| File in EFI | Download | What it does |
| :--- | :--- | :--- |
| `SSDT-AWAC.aml` | [SSDT-AWAC.aml](https://github.com/dortania/Getting-Started-With-ACPI/raw/master/extra-files/compiled/SSDT-AWAC.aml) | Turns off the 300-series "AWAC" clock and enables the old RTC clock macOS understands |
| `SSDT-EC-USBX.aml` | [SSDT-EC-USBX-DESKTOP.aml](https://github.com/dortania/Getting-Started-With-ACPI/raw/master/extra-files/compiled/SSDT-EC-USBX-DESKTOP.aml), **rename** to `SSDT-EC-USBX.aml` | Adds a fake Embedded Controller (macOS needs one to boot) and USB power settings |
| `SSDT-PLUG.aml` | [SSDT-PLUG-DRTNIA.aml](https://github.com/dortania/Getting-Started-With-ACPI/raw/master/extra-files/compiled/SSDT-PLUG-DRTNIA.aml), **rename** to `SSDT-PLUG.aml` | Turns on Apple's native CPU power management |
| `SSDT-PMC.aml` | [SSDT-PMC.aml](https://github.com/dortania/Getting-Started-With-ACPI/raw/master/extra-files/compiled/SSDT-PMC.aml) | Makes native NVRAM work on true 300-series boards (H310/B360/H370/Z390) |

More background: [Dortania: Getting Started With ACPI](https://dortania.github.io/Getting-Started-With-ACPI/).

## 3. Extra driver and boot-menu resources (OcBinaryData)

| File/folder | Download | Notes |
| :--- | :--- | :--- |
| `Drivers/HfsPlus.efi` | [HfsPlus.efi](https://github.com/acidanthera/OcBinaryData/raw/master/Drivers/HfsPlus.efi) | Lets OpenCore read HFS+ drives (macOS installers, Recovery) |
| `Resources/` (Audio, Font, Image, Label) | [OcBinaryData-master.zip](https://github.com/acidanthera/OcBinaryData/archive/refs/heads/master.zip) → copy its `Resources` folder | Icons, fonts and sounds for the graphical boot menu (OpenCanopy) and boot chime |

## 4. Kexts (drivers for macOS)

| # | Kext | Version | RELEASE download | DEBUG download (USB-Debug) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Lilu | 1.7.2 | [Lilu-1.7.2-RELEASE.zip](https://github.com/acidanthera/Lilu/releases/download/1.7.2/Lilu-1.7.2-RELEASE.zip) | [Lilu-1.7.2-DEBUG.zip](https://github.com/acidanthera/Lilu/releases/download/1.7.2/Lilu-1.7.2-DEBUG.zip) |
| 2 | VirtualSMC (+ SMCProcessor, SMCSuperIO) | 1.3.8 | [VirtualSMC-1.3.8-RELEASE.zip](https://github.com/acidanthera/VirtualSMC/releases/download/1.3.8/VirtualSMC-1.3.8-RELEASE.zip) (all three are in `Kexts/`) | RELEASE used in both |
| 3 | NVMeFix | 1.1.3 | [NVMeFix-1.1.3-RELEASE.zip](https://github.com/acidanthera/NVMeFix/releases/download/1.1.3/NVMeFix-1.1.3-RELEASE.zip) | RELEASE used in both |
| 4 | RealtekRTL8111 | 3.0.0 | [RealtekRTL8111-V3.0.0.zip](https://github.com/Mieze/RTL8111_driver_for_OS_X/releases/download/v3.0.0/RealtekRTL8111-V3.0.0.zip) (in `Release/`) | RELEASE used in both |
| 5 | USBToolBox | 1.2.0 | [USBToolBox-1.2.0-RELEASE.zip](https://github.com/USBToolBox/kext/releases/download/1.2.0/USBToolBox-1.2.0-RELEASE.zip) | [USBToolBox-1.2.0-DEBUG.zip](https://github.com/USBToolBox/kext/releases/download/1.2.0/USBToolBox-1.2.0-DEBUG.zip) |
| 6 | UTBMap | — | [Kexts/UTBMap.kext](../Kexts/UTBMap.kext) in this repo (this board's USB map) | same |
| 7 | WhateverGreen | 1.7.1 | [WhateverGreen-1.7.1-RELEASE.zip](https://github.com/acidanthera/WhateverGreen/releases/download/1.7.1/WhateverGreen-1.7.1-RELEASE.zip) | [WhateverGreen-1.7.1-DEBUG.zip](https://github.com/acidanthera/WhateverGreen/releases/download/1.7.1/WhateverGreen-1.7.1-DEBUG.zip) |
| 8 | RestrictEvents | 1.1.6 | [RestrictEvents-1.1.6-RELEASE.zip](https://github.com/acidanthera/RestrictEvents/releases/download/1.1.6/RestrictEvents-1.1.6-RELEASE.zip) | RELEASE used in both |
| 9 | AppleALC | 1.9.8 | [AppleALC-1.9.8-RELEASE.zip](https://github.com/acidanthera/AppleALC/releases/download/1.9.8/AppleALC-1.9.8-RELEASE.zip) | [AppleALC-1.9.8-DEBUG.zip](https://github.com/acidanthera/AppleALC/releases/download/1.9.8/AppleALC-1.9.8-DEBUG.zip) |
| 10 | SimpleHDA | 1.0.0 | [SimpleHDA-Tahoe-v1.0.0-RELEASE.zip](https://github.com/laobamac/SimpleHDA/releases/download/v1.0.0/SimpleHDA-Tahoe-v1.0.0-RELEASE.zip) | [SimpleHDA-Tahoe-v1.0.0-DEBUG.zip](https://github.com/laobamac/SimpleHDA/releases/download/v1.0.0/SimpleHDA-Tahoe-v1.0.0-DEBUG.zip) |

**Optional:** `SimpleHDA-HAL-1.0.0.pkg` (Apple's audio control plug-in) is inside the SimpleHDA zip. Install it in macOS after audio works.

Only copy the `.kext` folders. Ignore the `.dSYM` folders and extra kexts in the zips, such as `AppleALCU.kext` or `UTBDefault.kext`.

## 5. config.plist (the settings)

- **SSD-Stable:** [config-reference/EFI-SSD-Stable.config.plist](../config-reference/EFI-SSD-Stable.config.plist) → copy to `EFI/OC/config.plist`
- **USB-Debug:** [config-reference/EFI-USB-Debug.config.plist](../config-reference/EFI-USB-Debug.config.plist) → copy to `EFI/OC/config.plist`

Then add **your own serial numbers** ([HOW-TO-INSTALL.md, Step 3](../HOW-TO-INSTALL.md#step-3--give-the-efi-your-own-serial-numbers)). Every setting and the reason for it is in [WHAT-WE-CHANGED-AND-WHY.md](WHAT-WE-CHANGED-AND-WHY.md).

## 6. Helper tools

| Tool | What it's for | Link |
| :--- | :--- | :--- |
| ProperTree | Edit `config.plist` safely | [corpnewt/ProperTree](https://github.com/corpnewt/ProperTree) |
| GenSMBIOS | Generate your serial numbers (iMac20,2) | [corpnewt/GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) |
| ocvalidate | Check config.plist for mistakes | In the OpenCore zip, `Utilities/ocvalidate` |
| USBToolBox tool | Make your own USB map if your board differs | [USBToolBox/tool](https://github.com/USBToolBox/tool) |
| MaciASL | Open and read ACPI (`.aml`) files | [acidanthera/MaciASL](https://github.com/acidanthera/MaciASL) |

## 7. Check your work

Run `ocvalidate` on your config:

```bash
./ocvalidate EFI/OC/config.plist
```

It must end with **"No issues found."** Then follow [HOW-TO-INSTALL.md](../HOW-TO-INSTALL.md) from Step 5.
