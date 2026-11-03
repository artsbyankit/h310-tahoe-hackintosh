# What we changed, and why (the full story)

This document explains **every problem found, how it was found, what was changed, and why**, in simple language. If a word is unfamiliar, check the [glossary](#glossary) at the bottom.

The work followed one rule: **[Dortania's OpenCore guide](https://dortania.github.io/OpenCore-Install-Guide/) is the reference**, and every risky change was **tested from a USB stick with a debug EFI** before going near the SSD.

---

## Contents
1. [Where we started](#1-where-we-started)
2. [How problems were found](#2-how-problems-were-found)
3. [Problem 1: No sound from the motherboard jacks](#problem-1-no-sound-from-the-motherboard-jacks)
4. [Problem 2: The USB map never worked](#problem-2-the-usb-map-never-worked)
5. [Problem 3: SIP was partly switched off](#problem-3-sip-was-partly-switched-off)
6. [Problem 4: TRIM was off on the SATA SSD](#problem-4-trim-was-off-on-the-sata-ssd)
7. [Problem 5: Empty ROM (Apple ID identity)](#problem-5-empty-rom-apple-id-identity)
8. [Problem 6: "Core i9" in About This Mac](#problem-6-core-i9-in-about-this-mac)
9. [Problem 7: The boot chime aimed at the wrong place](#problem-7-the-boot-chime-aimed-at-the-wrong-place)
10. [Problem 8: An unnecessary CPU patch (CFG-Lock)](#problem-8-an-unnecessary-cpu-patch-cfg-lock)
11. [Problem 9: The Booter quirks: tried modern, kept legacy](#problem-9-the-booter-quirks-tried-modern-kept-legacy)
12. [Smaller clean-ups](#smaller-clean-ups)
13. [Things checked and left alone](#things-checked-and-left-alone)
14. [Mistakes made along the way (and lessons)](#mistakes-made-along-the-way-and-lessons)
15. [Glossary](#glossary)

---

## 1. Where we started

The first EFI (release "Hackitosh", Aug 2026) booted macOS Tahoe fine, but:

- Sound only worked through the **monitor's** headphone jack (DisplayPort audio). The motherboard's jacks were silent.
- `ocvalidate` (OpenCore's config checker) reported **5 errors** after updating to OpenCore 1.0.8: `Missing key HideVerbose, context <Drivers>`. OpenCore 1.0.8 added a new per-driver setting, `HideVerbose`. Adding it to each driver entry fixed this.
- A full audit turned up several hidden problems, listed below.

All OpenCore files and kexts were compared **byte for byte** against the official downloads. They were already the newest versions and unmodified, so the problems were all in the *settings* and in *which* files were used.

## 2. How problems were found

Three tools did most of the work:

1. **Reading the live system** in Terminal: which drivers are loaded (`kmutil showloaded`), what hardware macOS sees (`ioreg`, `system_profiler`), and settings stored in NVRAM (`nvram`).
2. **A debug EFI on a USB stick.** It's the same settings with DEBUG builds and logging switched on. Every boot writes a log file and a "system report" (hardware dump) to the stick. If something breaks, the log shows where.
3. **macOS's own kernel log** (`log show`), which records what drivers did during startup.

---

## Problem 1: No sound from the motherboard jacks

### What was wrong
- **Apple deleted its audio driver in macOS Tahoe.** `AppleHDA.kext` is the driver for analog audio chips (like the Realtek ALC662 on this board). Every Intel Mac that runs Tahoe has an Apple T2 chip that handles audio itself, so Apple no longer needed AppleHDA and removed it.
- **AppleALC needs AppleHDA.** AppleALC is the kext hackintoshes normally use for sound, but it only *configures* AppleHDA for your chip. With AppleHDA gone, AppleALC does nothing.
- **The old fix, VoodooHDA, never actually loaded.** VoodooHDA was in the EFI and enabled, but `kmutil` showed it wasn't running at all.

### How it was found
- `ls /System/Library/Extensions` showed no `AppleHDA.kext` or `IOHDAFamily.kext`.
- VoodooHDA wasn't in the list of loaded drivers, and wasn't even in the boot kernel collection, meaning OpenCore never managed to add it.
- **Why OpenCore couldn't add it:** VoodooHDA depends on `IOAudioFamily`. Since macOS 11, Apple splits drivers into a *boot* collection and a *system* collection. OpenCore can only add drivers to the **boot** collection, but `IOAudioFamily` lives in the **system** collection. So VoodooHDA can't be loaded by OpenCore at all.
- The registry showed a different driver, `AppleGFXHDA`, had claimed the onboard audio controller instead.

### What we changed
- **Removed VoodooHDA.**
- **Added AppleALC 1.9.8 + [SimpleHDA](https://github.com/laobamac/SimpleHDA) 1.0.0.** SimpleHDA brings back Apple's original audio driver through OpenCore. It does this without modifying macOS and without switching off SIP. Load order: Lilu → AppleALC → SimpleHDA. SimpleHDA is limited to Tahoe (`MinKernel 25.0.0`).
- **Set `layout-id = 11`** for the audio controller (`PciRoot(0x0)/Pci(0x1F,0x3)`).

### Why layout 11
A "layout" tells AppleALC which jack is which. The ALC662 has several. Layout 11 is described as *"5 ports: Green, Pink, Green, Pink, Blue"*: rear line-out (green), rear mic (pink), rear line-in (blue), front headphone (green) and front mic (pink). The debug EFI's **codec dump** showed this board's chip has exactly those five jacks. The owner's earlier Sequoia install also used layout 11.

> ⚠️ **A common trap:** layout-id is stored as 4 bytes, little-endian. Layout 11 is written `0B000000`. Writing `11000000` actually means layout **17**.

### Result
macOS now shows **Built-in Output, Built-in Line Input, Built-in Microphone and Built-in Digital Output**. Sound works from the rear green jack and front headphones.

---

## Problem 2: The USB map never worked

### Background
macOS only allows **15 USB ports per controller**. A *USB map* is a small kext that tells macOS which ports physically exist and what type they are. Dortania says every hackintosh should have one.

### What was wrong
- The old `USBMap.kext` was written for the controller class **`AppleUSBXHCISPT`**, but on this board macOS uses **`AppleIntelCNLUSBXHCI`**. They didn't match, so **the map was ignored**. macOS just used its default "first 15 ports".
- Even if it had worked, it had **every USB 3 port disabled**, so USB 3 devices would have run at USB 2 speed.
- The map's name ("iMacPro1,1-XHC") suggests it was copied from another machine.

### First attempt (failed)
A corrected map was written in the same old style (CorpNewt's format), enabling 14 ports guessed from Intel's H310 specification. **Booting it from the USB stick, every USB port was dead.** No keyboard, no mouse.

The kernel log showed why: the USB controller driver read the map, created the ports, then **closed the controller and powered it off** a millisecond later. The map included a setting copied from the old template, `kUSBMuxEnabled` (which tells macOS the ports are managed by a USB-C switching chip this board doesn't have), and guessed port numbers. The controller rejected it.

### The fix
- Switched to **USBToolBox.kext + UTBMap.kext**, the method Dortania currently recommends. USBToolBox attaches the map to the device *before* Apple's USB driver starts, and doesn't use `kUSBMuxEnabled`.
- The map now lists **exactly the 15 ports macOS was already using successfully**, at their real port numbers (read from the live system, not guessed): xHCI ports 1–8, 10–13 (USB 2) and 17–19 (USB 3). Port 8 is marked *internal* (the AIO cooler).

### Result
All USB devices work, and the map is genuinely applied. The controller has 20 ports in total; port 20 (the 4th USB 3 lane, "SS04") can be added later with a physical mapping pass.

---

## Problem 3: SIP was partly switched off

**SIP (System Integrity Protection)** is macOS's protection against changes to system files. It was set to `03000000`, which turns off kext signing checks and filesystem protection. That was only needed for the old VoodooHDA install in `/Library/Extensions`.

- **Changed:** `csr-active-config` → `00000000` (fully on). Nothing in this EFI needs it lowered.
- **Also:** added `csr-active-config` to `NVRAM → Delete`. Without this, OpenCore won't overwrite an old value already stored in NVRAM, which is why the old guide once saw SIP "stuck" at a different value.

## Problem 4: TRIM was off on the SATA SSD

**TRIM** lets an SSD clean up deleted data in the background, keeping it fast. macOS only turns it on automatically for Apple SSDs. System Information showed `TRIM Support: No` for the SATA SSD.

- **Changed:** added NVRAM variable `EnableTRIM = 01000000`. That's exactly what Apple's `sudo trimforce enable` command writes (confirmed in OpenCore's documentation), but OpenCore sets it at every boot, so no command is needed.
- **Result:** `TRIM Support: Yes`.

## Problem 5: Empty ROM (Apple ID identity)

`ROM` is one of the values Apple uses to identify a Mac for iCloud, iMessage and FaceTime. It was empty in config.plist, so NVRAM held `00 00 00 00 00 00`.

- **Changed:** set `ROM` to the Ethernet card's MAC address, as Dortania recommends. In the public download it's a placeholder: put **your own** MAC address there.

## Problem 6: "Core i9" in About This Mac

`ProcessorType` was set to `4105` (hex `0x1009`), which tells macOS the CPU is a Core i9. The real CPU is an i5-8400.

- **Changed:** `ProcessorType = 0` (auto-detect, Dortania's value). About This Mac now shows **"6-Core Intel Core i5"**.

## Problem 7: The boot chime aimed at the wrong place

OpenCore can play the Mac startup chime using `AudioDxe.efi`. The log said: `Audio connection failed - Not Found`.

- The codec dump showed the Realtek chip is at **codec address 1**, but the config said `AudioCodec = 0` (nothing there).
- `AudioOutMask = 2` pointed at output #2, which is the **rear microphone jack**.
- **Changed:** `AudioCodec = 1`, `AudioOutMask = 17` (1 = rear green line-out + 16 = front headphone).
- **Result:** the boot chime plays.

## Problem 8: An unnecessary CPU patch (CFG-Lock)

**CFG-Lock** is a BIOS setting that locks a CPU register macOS wants to write for power management. If it's locked and you can't unlock it in BIOS, OpenCore's `AppleXcpmCfgLock` quirk patches around it. It was enabled "just in case".

- The debug OpenCore log printed `OCCPU: EIST CFG Lock 0`, meaning **not locked**.
- **Changed:** `AppleXcpmCfgLock = NO`. One less kernel patch.
- **Result:** no crash, and CPU power management (`machdep.xcpm.mode = 1`) works.

## Problem 9: The Booter quirks: tried modern, kept legacy

"Booter quirks" control how OpenCore hands the computer's memory over to macOS. Dortania lists two combinations:
- **Modern** (for newer firmware with a "Memory Attributes Table", or MAT): `RebuildAppleMemoryMap` + `SyncRuntimePermissions` on, `EnableWriteUnprotector` off.
- **Legacy** (for firmware where that fails): the opposite.

The debug log said `OCABC: MAT support is 1`, so the modern combo was tried. **The Mac froze right after the boot menu**, with a black screen. The OpenCore log ended at `EXITBS:START` (the moment it hands over to macOS), and macOS recorded nothing.

- **Changed back:** the legacy combo, Dortania's documented fallback for this exact symptom. The original guide had seen the same failure before; now it's confirmed by a log.

---

## Smaller clean-ups

| Change | Why |
| :--- | :--- |
| Removed `framebuffer-patch-enable`, `-stolenmem`, `-fbmem`, `-unifiedmem` and `enable-hdmi20` from the iGPU | The iGPU is *headless* (no monitor attached). Dortania says these display patches aren't needed in that mode. Kept: `AAPL,ig-platform-id = 0300913E` and `device-id = 9B3E0000`. |
| APFS `MinDate`/`MinVersion`: `-1` → `0` | `-1` accepts *any* APFS driver, even very old ones. `0` is OpenCore's secure default and works for Big Sur and newer. |
| `KernelArch`: `Auto` → `x86_64` | Dortania's value for macOS 10.8+. |
| `HideAuxiliary = YES` | Hides Recovery, Reset NVRAM and the shell from the boot menu (press **Space** to show them). |
| `-v` removed from the stable EFI's boot-args | Quiet Apple-logo boot. The debug EFI keeps it. |
| Disabled `Kernel → Patch` entry added (AGDP `board-id → board-ix`) | Dortania's Tahoe page warns WhateverGreen can crash some AMD setups on Tahoe. This board has no crashes, so WhateverGreen stays, but the replacement patch is ready if you ever need to remove WhateverGreen. |
| `ProvideCustomSlide` | The log said it could be turned off, but `ocvalidate` showed `EnableSafeModeSlide` depends on it. Left on (Dortania default). |

## Things checked and left alone

| Item | Verdict |
| :--- | :--- |
| SSDT-AWAC, EC-USBX, PLUG, PMC | All four confirmed working in the live system (EC device present, USB power values applied, RTC active, PMCR present, `plugin-type = 1`). Byte-identical to Dortania's prebuilt files. |
| SMBIOS iMac20,2 | On Dortania's list of Tahoe-supported models. |
| `SecureBootModel = Disabled` + `revpatch=sbvmm` | Exactly what Dortania's Tahoe page requires for OTA updates. |
| `agdpmod=pikera` | Needed for AMD Navi GPUs (RX 6600 XT) with iMac SMBIOS. |
| `DisableIoMapper`, `DisableLinkeditJettison`, `PanicNoKextDump`, `PowerTimeoutKernelPanic` | Dortania Coffee Lake values. |
| RealtekRTL8111 | Already the newest release (3.0.0). |

---

## Mistakes made along the way (and lessons)

1. **Guessing USB ports from a spec sheet killed all USB.** Lesson: map the ports macOS actually shows, using the current tool (USBToolBox), and test from a USB stick.
2. **Trusting "MAT support is 1" froze the boot.** Lesson: a firmware *claiming* a feature doesn't mean it works. Test it.
3. **A temporary download folder in `/tmp` disappeared on reboot.** Lesson: keep tools like `ocvalidate` somewhere permanent.
4. **Disk numbers (`disk2`, `disk3`…) changed between boots.** Lesson: always identify a disk by its **name and size** in `diskutil list` before mounting or copying anything.
5. **The debug USB stick saved the day twice.** Lesson: always test on USB first. The SSD was never touched until everything worked.

---

## Glossary

| Term | Meaning |
| :--- | :--- |
| **ACPI / SSDT** | Tables in the BIOS describing hardware to the operating system. SSDTs are small add-on tables; OpenCore can add our own to fix things for macOS. |
| **AppleALC** | Kext that configures Apple's audio driver for non-Apple audio chips. |
| **AppleHDA** | Apple's driver for analog audio chips. Removed in Tahoe; restored here by SimpleHDA. |
| **boot-args** | Extra startup options for macOS, e.g. `-v` (verbose text) or `alcid=11` (audio layout). |
| **Booter quirks** | OpenCore settings that fix how memory is handed to macOS at startup. |
| **CFG-Lock** | A BIOS lock on a CPU power-management register. |
| **Codec** | The audio chip itself (here, Realtek ALC662). |
| **config.plist** | OpenCore's settings file. |
| **DEBUG / RELEASE build** | Two versions of the same software. DEBUG writes detailed logs (slightly slower); RELEASE is for daily use. |
| **EFI partition** | A small hidden partition on each disk where bootloaders live. |
| **Kext** | A macOS driver ("kernel extension"). |
| **Layout-id** | Number telling AppleALC how your audio jacks are wired. |
| **MAT** | Memory Attributes Table, a firmware feature some Booter quirks rely on. |
| **NVRAM** | Small storage on the motherboard for settings that survive restarts (boot-args, SIP, etc.). |
| **ocvalidate** | OpenCore's tool that checks config.plist for mistakes. |
| **OpenCore** | The bootloader that starts macOS on a PC. |
| **OTA update** | "Over the air": normal updates from System Settings. |
| **SIP** | System Integrity Protection, macOS's protection for system files. |
| **SMBIOS** | The Mac model and serial numbers your PC presents (here iMac20,2). |
| **TRIM** | SSD maintenance that keeps it fast. |
| **USB map** | Kext listing which USB ports exist, needed because macOS allows only 15 per controller. |
| **xHCI** | The USB 3 controller standard. |
