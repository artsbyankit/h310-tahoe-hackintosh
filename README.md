# H310 macOS Tahoe Hackintosh: OpenCore EFI

A tested **OpenCore 1.0.8** EFI for **macOS Tahoe 26** (tested on 26.7.2) on a budget Intel Coffee Lake desktop, with **working onboard audio**, even though Apple removed its audio driver in Tahoe.

> **New to hackintoshing?** Read **[HOW-TO-INSTALL.md](HOW-TO-INSTALL.md)**. It explains every step in plain language.

## Documentation

| Guide | What's in it |
| :--- | :--- |
| 📘 [HOW-TO-INSTALL.md](HOW-TO-INSTALL.md) | Step-by-step install for beginners: BIOS, serial numbers, USB stick, moving to the SSD |
| 🛠 [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | How to fix problems yourself: a general method, plus network, audio, USB, graphics, boot, updates, iCloud |
| 🔍 [docs/WHAT-WE-CHANGED-AND-WHY.md](docs/WHAT-WE-CHANGED-AND-WHY.md) | Every problem found, how it was found, what changed and why, plus a glossary |
| 🧱 [docs/BUILD-FROM-SCRATCH.md](docs/BUILD-FROM-SCRATCH.md) | Every file in the EFI with its exact download link |
| 🧪 [docs/TESTING-AND-DEBUGGING.md](docs/TESTING-AND-DEBUGGING.md) | How the EFI was tested and how to read the logs |
| 📦 [Kexts/README.md](Kexts/README.md) | Every kext, version, purpose and source, plus the USB map |
| 📝 [CHANGELOG.md](CHANGELOG.md) | Version history |
| ⚙️ [config-reference/](config-reference/) | The full config.plist of both EFIs (placeholder serials) |

---

## Download

Get the EFI from the **[Releases page](../../releases/latest)**. There are two versions:

| Download | Use it when… | What's different |
| :--- | :--- | :--- |
| **`EFI-SSD-Stable.zip`** | You're installing on your **internal drive (SSD/NVMe)** for everyday use | Fast, quiet boot with the Apple logo. No logging. |
| **`EFI-USB-Debug.zip`** | You're **booting from a USB stick**: testing, installing, or something is broken | Same settings, plus **detailed logs** written to the USB stick and verbose text on screen, so problems can be diagnosed |

**Rule of thumb:** test with **USB-Debug** from a USB stick first. Once it boots and everything works, put **SSD-Stable** on your SSD.

> ⚠️ Both zips use **placeholder serial numbers**. Before booting, you **must** generate your own (it takes 2 minutes; see [HOW-TO-INSTALL.md, Step 3](HOW-TO-INSTALL.md#step-3--give-the-efi-your-own-serial-numbers)). Never use someone else's serials.

---

## Hardware

| Component | Model |
| :--- | :--- |
| Motherboard | Frontech H310 (FT-0482), Intel H310 chipset, micro-ATX |
| CPU | Intel Core i5-8400 (Coffee Lake, 6 cores) |
| Integrated GPU | Intel UHD 630, used *headless* (video encode/decode only) |
| Graphics card | AMD Radeon RX 6600 XT (works natively) |
| RAM | 32 GB DDR4-2666 |
| Audio | Realtek ALC662 (rear + front-panel jacks) |
| Ethernet | Realtek RTL8111H |
| Storage | SATA SSD (Tahoe) + Samsung 970 EVO NVMe (Sequoia, dual boot) |
| Wi-Fi / Bluetooth | None installed |
| SMBIOS | iMac20,2 |

Other **Intel 8th/9th gen + H310/B360/H370 boards** with an AMD GPU will likely work with small changes (mostly the USB map and audio layout). If your hardware differs, read the [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) before using this EFI.

---

## What works

| Feature | Status |
| :--- | :--- |
| Boot, macOS updates (OTA) | ✅ |
| **Onboard audio**: rear line-out, front headphones, mic/line-in | ✅ via SimpleHDA + AppleALC (layout 11) |
| Boot chime | ✅ |
| HDMI/DisplayPort audio (through the GPU) | ✅ |
| Graphics acceleration (RX 6600 XT, Metal 3) | ✅ |
| Intel Quick Sync (iGPU headless) | ✅ |
| Ethernet | ✅ |
| All USB ports used on this board | ✅ (USBToolBox map) |
| TRIM on SATA SSD | ✅ |
| CPU power management (XCPM) | ✅ |
| SIP (System Integrity Protection) | ✅ fully enabled |
| iCloud | ✅ |
| Sleep/wake, iMessage/FaceTime | Not tested |
| Wi-Fi / Bluetooth | No hardware |

---

## Contents of the EFI

| Type | Files |
| :--- | :--- |
| OpenCore | 1.0.8 (RELEASE in SSD-Stable, DEBUG in USB-Debug) |
| ACPI | SSDT-AWAC, SSDT-EC-USBX, SSDT-PLUG, SSDT-PMC |
| Drivers | OpenRuntime, HfsPlus, OpenCanopy, AudioDxe, ResetNvramEntry |
| Kexts (load order) | Lilu 1.7.2 → VirtualSMC 1.3.8 → NVMeFix 1.1.3 → RealtekRTL8111 3.0.0 → USBToolBox 1.2.0 → UTBMap → WhateverGreen 1.7.1 → RestrictEvents 1.1.6 → AppleALC 1.9.8 → SimpleHDA 1.0.0 → SMCProcessor 1.3.8 → SMCSuperIO 1.3.8 |
| boot-args (SSD-Stable) | `keepsyms=1 debug=0x100 agdpmod=pikera revpatch=sbvmm` |

All OpenCore files and acidanthera kexts are unmodified official releases. Details for each kext are in [Kexts/README.md](Kexts/README.md). The full configs are in [config-reference/](config-reference/) if you want to read them without downloading.

---

## How onboard audio works on Tahoe

macOS Tahoe **removed `AppleHDA.kext`**, the driver that analog audio on hackintoshes (AppleALC) depends on. Digital audio (HDMI/DisplayPort/USB) still works, but the motherboard's jacks go silent.

This EFI uses **[SimpleHDA](https://github.com/laobamac/SimpleHDA)**, which restores Apple's original audio driver through OpenCore. It does **not** modify macOS and doesn't need SIP disabled. **AppleALC** then configures the Realtek ALC662 with **layout-id 11** (rear green/pink/blue + front headphone/mic), which matches this board's jacks exactly (checked against a codec dump).

After installing, open **System Settings → Sound → Output** and choose **Built-in Output** (it may be labelled "Internal Speakers").

Why not VoodooHDA? It can't be loaded by OpenCore on macOS 11+ (it depends on `IOAudioFamily`, which OpenCore can't link against), it needs SIP lowered, and its quality is lower.

---

## Key decisions (and why)

Each choice was checked against the [Dortania guide](https://dortania.github.io/OpenCore-Install-Guide/) and proven with boot tests using the debug EFI.

| Setting | Value | Why |
| :--- | :--- | :--- |
| Booter memory quirks | `EnableWriteUnprotector = YES`, `RebuildAppleMemoryMap = NO`, `SyncRuntimePermissions = NO` | The firmware *reports* MAT support, but Dortania's modern combo **froze at the kernel handoff** in testing. This is Dortania's documented fallback for such firmware. |
| USB map | USBToolBox.kext + UTBMap (15 ports) | A classic USBMap-style map (with `kUSBMuxEnabled`) made the USB controller shut down: every port went dead. USBToolBox injects the map before Apple's driver starts. |
| `AppleXcpmCfgLock` | `NO` | The OpenCore log shows CFG-Lock is **unlocked** on this board, so the patch isn't needed. |
| Boot chime | `AudioCodec = 1`, `AudioOutMask = 17` | The Realtek codec is at address 1. Outputs: rear green + front headphone. |
| SIP | Fully enabled (`00000000`) | Nothing here needs it lowered. |
| `SecureBootModel` | `Disabled` + `revpatch=sbvmm` | What Dortania's Tahoe page requires for OTA updates. |
| iGPU | `AAPL,ig-platform-id = 0300913E`, `device-id = 9B3E0000` | Headless UHD 630, as Dortania specifies. |
| TRIM | NVRAM `EnableTRIM = 01000000` | Same as `sudo trimforce enable`, applied by OpenCore. |
| WhateverGreen | Kept | Dortania warns it can panic some AMD setups on Tahoe; there are none here. A **disabled fallback patch** (AGDP `board-id` → `board-ix`) is in `Kernel → Patch` in case you ever need to remove WhateverGreen. |

---

## Known limitations

- **USB:** the map enables the 15 ports macOS uses by default. The 4th USB 3 lane (SS04, xHCI port 20) isn't mapped yet. Re-map with [USBToolBox](https://github.com/USBToolBox/tool) if your board's ports differ.
- **SimpleHDA is new** (v1.0.0, October 2026). After each macOS update, check that sound still works, and watch for updates to SimpleHDA.
- **Sleep/wake and iMessage/FaceTime** haven't been tested.

---

## Troubleshooting

Full guide: **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)**. It teaches a general method for any problem, then covers each area in detail. Quick fixes:

| Problem | Try |
| :--- | :--- |
| Black screen / stuck right after the boot menu | Boot the **USB-Debug** EFI from a USB stick. The log file it writes (`opencore-*.txt`) shows where it stopped. |
| No analog sound | Choose **Built-in Output** in Sound settings. Then try other layouts by adding `alcid=5`, `alcid=7` or `alcid=17` to boot-args. |
| USB ports dead | Your board's ports differ: disable `USBToolBox.kext` and `UTBMap.kext` in config.plist, then re-map with USBToolBox. |
| Kernel panic mentioning WhateverGreen/AMD | Disable WhateverGreen and enable the AGDP fallback patch in `Kernel → Patch`. |

| No Ethernet | Check `RealtekRTL8111.kext` is loaded; other chips need other kexts (see the troubleshooting guide). |

See [docs/TESTING-AND-DEBUGGING.md](docs/TESTING-AND-DEBUGGING.md) for how this EFI was tested and what each log revealed.

---

## Credits

- [Acidanthera](https://github.com/acidanthera): OpenCore, Lilu, AppleALC, WhateverGreen, VirtualSMC, RestrictEvents, NVMeFix
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA): AppleHDA restoration for Tahoe
- [USBToolBox](https://github.com/USBToolBox): USB mapping
- [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X): Realtek Ethernet driver
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/): the guide everything here follows
- [5T33Z0](https://github.com/5T33Z0/OCLP4Hackintosh/blob/main/Enable_Features/Audio_Tahoe.md): Tahoe audio research

*Hackintoshing means running macOS on non-Apple hardware. Apple's license only permits macOS on Apple hardware. Use at your own risk.*
