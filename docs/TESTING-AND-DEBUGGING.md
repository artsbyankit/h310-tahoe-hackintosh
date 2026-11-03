# Testing and debugging

How this EFI was validated, and how to use the debug EFI to find problems yourself.

## The method
1. Every change was made in **both** EFIs: SSD-Stable and USB-Debug differ only in logging.
2. Each change was first booted **from a USB stick** with `EFI-USB-Debug`, never straight on the SSD.
3. After each boot, the logs were read:
   - **OpenCore log** (`opencore-YYYY-MM-DD-HHMMSS.txt` on the stick's EFI partition): which kexts were injected, memory/booter details, CPU lock state.
   - **SysReport folder** (same place): ACPI tables, PCI devices, and an audio **codec dump**.
   - **Lilu log** (`/var/log/Lilu_*.txt`, written ~90 s after login): what Lilu, AppleALC, SimpleHDA and WhateverGreen did.
   - **macOS kernel log** (`/usr/bin/log show --predicate 'process == "kernel"'`).
4. Only after a clean run was the stable EFI put on the SSD.

## What the debug EFI changes
| Setting | Stable | Debug |
| :--- | :--- | :--- |
| OpenCore + 5 kexts | RELEASE | DEBUG builds |
| `Misc → Debug → Target` | `3` | `67` (log to file + screen) |
| `Misc → Debug → SysReport` | `NO` | `YES` |
| boot-args | `keepsyms=1 debug=0x100 agdpmod=pikera revpatch=sbvmm` | adds `-v -liludbgall liludump=90 -shdadbg msgbuf=1048576` |

## Test runs for v2.0.0

### Run 1: logging enabled, first attempt
- ✅ All kexts injected. AppleALC found layout 11 and the ALC662, and SimpleHDA restored AppleHDA.
- ❌ **Every USB port dead.** The kernel log showed the USB controller driver creating ports, then **closing the controller and powering it off** a millisecond later. Cause: a USBMap-style map (with `kUSBMuxEnabled`) built from guessed port numbers. **Fix:** USBToolBox + a map of exactly the ports macOS enumerates natively.
- 🔎 The log also revealed `MAT support is 1`, `EIST CFG Lock 0` (CFG-Lock unlocked), and the Realtek codec at **address 1** (the boot chime pointed at 0).

### Run 2: modern Booter quirks
- ❌ **Froze at the kernel handoff.** The OpenCore log ended at `EXITBS:START`, and macOS logged nothing. Dortania's modern memory-map combo doesn't work on this firmware despite MAT support. **Fix:** back to the legacy combo.

### Run 3: success
- ✅ Boot, USB, all audio devices (Built-in Output, Line In, Mic, Digital Out), boot chime, TRIM, SIP enabled, correct CPU name, XCPM without the CFG-Lock patch.
- ✅ Then booted from the SSD with `EFI-SSD-Stable`. Everything works.

## Reading an OpenCore log yourself
Search the `opencore-*.txt` file for:

| Look for | Meaning |
| :--- | :--- |
| `Prelinked injection XYZ.kext - Success` | That kext was loaded. Anything other than `Success` is a problem. |
| `EXITBS:START` as the **last** line, then a freeze | Hang at the kernel handoff, usually Booter quirks |
| `OCCPU: EIST CFG Lock 1` | CFG-Lock is locked, so `AppleXcpmCfgLock` must be `YES` |
| `OCABC: MAT support is 0/1` | Firmware memory attribute table support |
| `Audio connection failed` | Wrong `AudioCodec`/`AudioDevice` for the boot chime |
