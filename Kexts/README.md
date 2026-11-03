# Kexts used in this EFI

Load order matters: OpenCore loads them top to bottom (`Kernel → Add` in config.plist).

| # | Kext | Version | What it does | Source |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Lilu | 1.7.2 | Patching framework that the other kexts build on | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) |
| 2 | VirtualSMC | 1.3.8 | Emulates the Mac's SMC chip (required) | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) |
| 3 | NVMeFix | 1.1.3 | Better power management for NVMe SSDs | [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) |
| 4 | RealtekRTL8111 | 3.0.0 (macOS shows its build number, 3.0.4) | Ethernet (Realtek RTL8111H) | [Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X) |
| 5 | USBToolBox | 1.2.0 | Applies the USB port map | [USBToolBox/kext](https://github.com/USBToolBox/kext) |
| 6 | UTBMap | — | This board's USB port map (needs USBToolBox) | Made for this board |
| 7 | WhateverGreen | 1.7.1 | Graphics fixes (AMD Navi `agdpmod=pikera`, iGPU) | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) |
| 8 | RestrictEvents | 1.1.6 | Enables OTA updates (`revpatch=sbvmm`) | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) |
| 9 | AppleALC | 1.9.8 | Configures the Realtek ALC662 codec (layout-id 11) | [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC) |
| 10 | SimpleHDA | 1.0.0 | Restores Apple's audio driver (AppleHDA), which Tahoe removed. Must load **after** AppleALC. Tahoe only (`MinKernel 25.0.0`) | [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA) |
| 11 | SMCProcessor | 1.3.8 | CPU temperature sensors (optional) | VirtualSMC package |
| 12 | SMCSuperIO | 1.3.8 | Fan speed sensors (optional) | VirtualSMC package |

`EFI-USB-Debug` uses the DEBUG builds of Lilu, AppleALC, WhateverGreen, SimpleHDA and USBToolBox (same versions), which write detailed logs.

## The USB map

| Port name | xHCI port | Type |
| :--- | :--- | :--- |
| HS01–HS04 | 1–4 | USB 3 (USB 2 half) |
| HS05–HS07 | 5–7 | USB 2 |
| HS08 | 8 | Internal header (AIO cooler) |
| HS10–HS13 | 10–13 | USB 2 |
| SS01–SS03 | 17–19 | USB 3 (USB 3 half) |

The controller has 20 ports in total (USB 2: 1–16, USB 3: 17–20). macOS allows 15 per controller. Port 20 (SS04) isn't mapped yet. If your board differs, make your own map with the [USBToolBox tool](https://github.com/USBToolBox/tool).

## No longer used
- **VoodooHDA:** can't be loaded by OpenCore on macOS 11+. Replaced by SimpleHDA + AppleALC.
- **USBMap.kext:** targeted the wrong controller class and never applied. Replaced by USBToolBox + UTBMap.
