# Troubleshooting: how to fix problems yourself

Hackintosh problems feel scary, but they almost always follow the same pattern: **something isn't loading, or loads with the wrong setting.** Part 1 teaches a method that works for *any* problem. Part 2 covers specific areas (network, audio, USB, and so on).

---

# Part 1: The general method (works for anything)

### Step 1: Describe the problem precisely
"Network is broken" is hard to fix. "Ethernet shows *Cable unplugged* even though the cable is in" is easy to search for. Write down:
- **What** doesn't work, and what exactly you see (error text, a photo of the screen)
- **When** it started: after a macOS update? After changing config.plist? Out of nowhere?
- **What changed** just before. This is usually the answer.

### Step 2: Is it the hardware, the driver, or the setting?
| Check | How |
| :--- | :--- |
| Does it work in Windows or Linux on the same PC? | If not, it's hardware (a cable, port or BIOS setting), not macOS |
| Does macOS see the hardware at all? | **System Information** (hold ⌥ Option → Apple menu → System Information) → look under PCI, USB, Audio, Network |
| Is the driver (kext) loaded? | Terminal: `kmutil showloaded --list-only \| grep -v com.apple` lists all non-Apple kexts that are running |

Seen by macOS but no driver → driver problem (missing kext, wrong order, wrong version).
Driver loaded but still broken → setting problem (config.plist, boot-args, layout, map).

### Step 3: Boot the debug EFI and read the logs
Boot from the USB stick with **`EFI-USB-Debug`**. It writes:
- `opencore-….txt` on the stick's EFI partition. Search it for `Prelinked injection`: every kext should say **`Success`**.
- `/var/log/Lilu_….txt` about 90 seconds after login: what Lilu, AppleALC, SimpleHDA and WhateverGreen did.
- The macOS kernel log. In Terminal, search for a driver name:
  ```bash
  /usr/bin/log show --last boot --predicate 'process == "kernel"' | grep -i "realtek"
  ```
  Replace `realtek` with whatever you're investigating: `usb`, `alc`, `amd`, `nvme`…

How to read the OpenCore log is explained in [TESTING-AND-DEBUGGING.md](TESTING-AND-DEBUGGING.md#reading-an-opencore-log-yourself).

### Step 4: Change ONE thing at a time
Make a single change, test it (from the USB stick if it's risky), and note the result. Changing five things at once means you'll never know which one fixed or broke it.

### Step 5: Always validate config.plist
After every edit, run OpenCore's checker, which comes in the OpenCore zip:
```bash
./ocvalidate EFI/OC/config.plist
```
It must say **"No issues found."** A typo in config.plist can stop the Mac from booting.

Edit config.plist with a plain plist editor such as [ProperTree](https://github.com/corpnewt/ProperTree). Dortania advises against "configurator" apps like OpenCore Configurator. They are often built for an older OpenCore version, so they can silently add, remove or reset keys.

### Step 6: Search smart, ask well
1. Search **[Dortania's troubleshooting pages](https://dortania.github.io/OpenCore-Install-Guide/troubleshooting/troubleshooting.html)** first. Most problems are listed there.
2. Search the exact error text plus "OpenCore" or "hackintosh".
3. Ask on [r/hackintosh](https://www.reddit.com/r/hackintosh/) or the [InsanelyMac forum](https://www.insanelymac.com/forum/). Include your hardware, macOS version, OpenCore version, your config.plist (**with serial numbers removed**) and the logs. You'll get help much faster.

### Step 7: Always have a way back
- Keep a **backup** of your last working `EFI` folder.
- Keep the **USB stick** with the debug EFI. If the SSD won't boot, the stick will.
- In the OpenCore boot menu, press **Space** → **Reset NVRAM** if settings seem "stuck".

---

# Part 2: Problems by area

## 🔌 Network (Ethernet)

**Symptoms:** no Ethernet in System Settings, "Cable unplugged", connected but no internet, slow speeds.

| Check | Fix |
| :--- | :--- |
| Is the driver loaded? `kmutil showloaded --list-only \| grep -i realtek` | If nothing shows, check that `RealtekRTL8111.kext` is in `EFI/OC/Kexts` **and** enabled in config.plist (`Kernel → Add`). |
| Is it the right driver for your chip? | Find the chip in System Information → PCI, or in Windows Device Manager. RTL8111/8168 → RealtekRTL8111. **RTL8125 (2.5 GbE)** → [LucyRTL8125Ethernet](https://github.com/Mieze/LucyRTL8125Ethernet). **Intel I219/I211** → [IntelMausi](https://github.com/acidanthera/IntelMausi) / AppleIGB. |
| Interface exists but no internet | System Settings → Network → Ethernet → **Details → TCP/IP → Renew DHCP Lease**. Try another cable or router port. |
| Ethernet missing from the list entirely | System Settings → Network → **⋯ → Add Service → Ethernet**. Or delete `/Library/Preferences/SystemConfiguration/NetworkInterfaces.plist` and `preferences.plist` (back them up first), then restart. |
| Slow or drops out | In the kext's `Info.plist`, try `enableEEE = false` (Energy Efficient Ethernet can be unstable with some switches). |
| iCloud/App Store won't sign in | Make sure Ethernet is **en0**: `networksetup -listallhardwareports` should show it as the first device. If not, reset the network config as above. |

## 🔊 Audio (motherboard jacks)

**Symptoms:** no sound from rear/front jacks, no "Built-in Output" in Sound settings, crackling, front jack not switching.

| Check | Fix |
| :--- | :--- |
| Is **Built-in Output** selected? | System Settings → Sound → Output. The monitor (DisplayPort) is often selected by default. |
| Are AppleALC **and** SimpleHDA loaded? `kmutil showloaded --list-only \| grep -iE "alc\|shda\|simplehda"` | Both must appear. Check that the order in `Kernel → Add` is **Lilu → AppleALC → SimpleHDA**, and that `keepsyms=1` is in boot-args. |
| Built-in devices exist but are silent | Try other layouts: add `alcid=5`, `alcid=7`, `alcid=12` etc. to boot-args (one at a time, restart each time). When one works, put it in DeviceProperties `layout-id` and remove `alcid`. See [AppleALC's supported codecs](https://github.com/acidanthera/AppleALC/wiki/Supported-codecs). |
| Different audio chip than ALC662? | Find your codec in the debug EFI's `SysReport/Audio/` folder and pick a layout from the AppleALC list. |
| No sound after a **macOS update** | Check for a newer [SimpleHDA](https://github.com/laobamac/SimpleHDA/releases) and [AppleALC](https://github.com/acidanthera/AppleALC/releases). |
| Crackling | System Settings → Sound: lower the volume. Try another layout. Install the optional `SimpleHDA-HAL` package. |
| Boot chime missing | `UEFI → Audio`: `AudioCodec` must be your codec's address (from the debug log: `HDA: Connecting codec 0x…`); `AudioOutMask = -1` tries all outputs. |

## 🔌 USB

**Symptoms:** some or all ports dead, USB 3 drives slow, devices disconnecting, keyboard not working in the boot menu.

| Check | Fix |
| :--- | :--- |
| **All** ports dead | The USB map doesn't match your board. Temporarily disable `UTBMap.kext` (and `USBToolBox.kext`) in config.plist: macOS then uses its default 15 ports. Then make your own map with the [USBToolBox tool](https://github.com/USBToolBox/tool). |
| One port dead | That port isn't in the map. Add it (and keep the total ≤ 15). |
| USB 3 drive only at "480 Mb/s" | Its USB 3 half (an `SS` port) isn't mapped. Check System Information → USB. |
| Keyboard doesn't work in the OpenCore menu | Use a **USB 2.0** port. Check BIOS: XHCI Hand-off = Enabled. |
| A USB microphone/audio device crackles or drops out | Plug it straight into a rear port instead of a hub (keyboard/monitor hubs are often USB 1.1/2.0). `/usr/bin/log show --last 1h --predicate 'eventMessage contains "babble"'` shows transfer errors if the hub is the cause. |
| Devices disconnect after sleep | Wrong port types in the map (USB 3 ports must be type 3 on both halves; internal headers 255). |

Learn more: [Dortania USB mapping guide](https://dortania.github.io/OpenCore-Post-Install/usb/).

## 🖥 Graphics / black screen

| Symptom | Fix |
| :--- | :--- |
| Black screen after the Apple logo / verbose text | AMD Navi (RX 5000/6000) needs `agdpmod=pikera` in boot-args. Make sure CSM is **off** in BIOS. Try another DisplayPort/HDMI port on the card. |
| Kernel panic mentioning WhateverGreen or AMD on Tahoe | Disable `WhateverGreen.kext` and **enable** the prepared AGDP patch in `Kernel → Patch` (it replaces `agdpmod=pikera`). |
| Only 7 MB VRAM, no acceleration | The GPU driver isn't loading: check that your GPU is supported in the [GPU Buyers Guide](https://dortania.github.io/GPU-Buyers-Guide/). |
| Stuck right after the boot menu, before any macOS text | Booter quirks. See "Won't boot" below. |

## 🚫 Won't boot

| Where it stops | Likely cause | Fix |
| :--- | :--- | :--- |
| No OpenCore menu at all | BIOS boot order / Secure Boot / USB formatting | Use the BIOS boot menu; turn off Secure Boot; the USB stick must be GPT with a FAT32 EFI partition. |
| OpenCore menu shows no macOS entry | Missing `HfsPlus.efi`, or `ScanPolicy` too strict | Keep `ScanPolicy = 0`; check `HfsPlus.efi` is in Drivers and enabled. |
| Freezes right after choosing macOS; OpenCore log ends at `EXITBS:START` | Booter memory quirks | Try the other combo: legacy (`EnableWriteUnprotector = YES`, `RebuildAppleMemoryMap = NO`, `SyncRuntimePermissions = NO`) ⇄ modern. See [Dortania kernel-space issues](https://dortania.github.io/OpenCore-Install-Guide/troubleshooting/extended/kernel-issues.html). |
| Kernel panic mentioning `XCPM` or `MSR` | CFG-Lock is locked on your board | `Kernel → Quirks → AppleXcpmCfgLock = YES`. |
| Stuck on `Waiting for Root Device` | Storage controller or USB problem | SATA mode must be AHCI; check the USB map. |
| Boots with the old settings | A value is "stuck" in NVRAM | OpenCore menu → Space → **Reset NVRAM**. |

Take a photo of the last lines on screen: they usually name the culprit.

## ⬆️ macOS updates

| Problem | Fix |
| :--- | :--- |
| Updates don't show up | Needs `RestrictEvents.kext` + `revpatch=sbvmm` in boot-args, with `SecureBootModel = Disabled`. |
| Something breaks after updating | Boot the USB-Debug EFI and check the logs. Update kexts, especially AppleALC, SimpleHDA, Lilu and WhateverGreen, to their newest releases. |
| Before any major update | Make sure your debug USB stick still boots. Update OpenCore and kexts **first**, then macOS. |

## ☁️ iCloud / App Store / iMessage

| Problem | Fix |
| :--- | :--- |
| Can't sign in | Your SMBIOS must be **your own** (GenSMBIOS), ROM set to your Ethernet MAC, and Ethernet must be `en0`. Follow [Dortania's iServices guide](https://dortania.github.io/OpenCore-Post-Install/universal/iservices.html). |
| "Customer code" error in iMessage | Common with new serials. Use the account normally on a real Apple device for a while, or contact Apple support with the code. |

## 🧊 Sleep / wake

Not tested on this build. If you need it, start with [Dortania's sleep guide](https://dortania.github.io/OpenCore-Post-Install/universal/sleep.html). Most sleep problems come from the USB map and these settings (run them yourself in Terminal):
```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0
```

---

**Still stuck?** Collect your hardware list, macOS and OpenCore versions, the OpenCore log, the Lilu log and your config.plist (serials removed), and ask on r/hackintosh. Or [open an issue](../../../issues) on this repo.
