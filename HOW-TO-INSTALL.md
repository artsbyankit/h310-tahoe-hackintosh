# How to install this EFI (beginner guide)

This guide assumes you've **never built a hackintosh before**. Take it slowly; most problems come from skipped steps. Plan for 1–2 hours.

---

## First, a few words explained

| Word | What it means |
| :--- | :--- |
| **Hackintosh** | A normal PC running macOS |
| **OpenCore** | The "bootloader": a small program that starts before macOS and makes your PC look like a Mac to it |
| **EFI folder** | The folder holding OpenCore and its settings. It lives on a small hidden partition of a disk, the **EFI partition** |
| **config.plist** | OpenCore's settings file, inside `EFI/OC/` |
| **Kext** | A driver for macOS (e.g. for audio or Ethernet) |
| **SMBIOS / serial numbers** | The identity your PC shows to macOS and Apple (model, serial number). Yours must be unique |
| **BIOS** | Your motherboard's setup screen (press `Del` or `F2` while the PC starts) |

---

## What you need

- A PC with **the same or very similar hardware** (see the hardware table in the [README](README.md))
- A **USB stick of 16 GB or more** (it will be erased)
- A Mac, or a working macOS install, to prepare things (Windows also works for some steps)
- An internet connection
- Patience ☕

---

## Step 1: Pick the right download

From the **[Releases page](../../releases/latest)**:

- **`EFI-USB-Debug.zip`**: use this **first**, on a **USB stick**. It shows text while booting and saves log files, so if something goes wrong you (or someone helping you) can see why.
- **`EFI-SSD-Stable.zip`**: use this **later**, on your **internal SSD**, once everything works. It boots quietly with the Apple logo.

Download both and unzip them.

---

## Step 2: BIOS settings

Restart and press `Del` (or `F2`) to enter the BIOS. Change these (names vary a little between boards):

**Turn OFF:** Fast Boot · Secure Boot · CSM (Compatibility Support Module) · Intel SGX · Intel Platform Trust (PTT) · Serial/COM port

**Turn ON:** VT-x (virtualization) · Above 4G Decoding · Hyper-Threading (if your CPU has it) · Execute Disable Bit · EHCI/XHCI Hand-off

**Set:** OS Type → *Windows 8.1/10 UEFI* · SATA Mode → *AHCI* · DVMT Pre-Allocated (iGPU memory) → *64 MB* or more

Save and exit (usually `F10`).

---

## Step 3: Give the EFI your own serial numbers

**Don't skip this.** Both downloads come with fake placeholder serials. You need your own, generated for the **iMac20,2** model.

1. Download **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)** (green **Code** button → **Download ZIP**) and unzip it.
2. Double-click **`GenSMBIOS.command`**. On Windows, run `GenSMBIOS.bat`.
3. Choose **Install/Update MacSerial**, then **Generate SMBIOS**, and type **`iMac20,2`**.
4. It shows four values. Keep this window open:
   - **Serial**
   - **Board Serial**
   - **SmUUID**
   - **Apple ROM** (or use your Ethernet MAC address, see below)
5. Download **[ProperTree](https://github.com/corpnewt/ProperTree)** (a plist editor) the same way, and open `ProperTree.command`.
6. In ProperTree, open **`EFI/OC/config.plist`** from the unzipped download.
7. Go to **PlatformInfo → Generic** and replace:

   | Key in config.plist | Paste this |
   | :--- | :--- |
   | `SystemSerialNumber` | Serial |
   | `MLB` | Board Serial |
   | `SystemUUID` | SmUUID |
   | `ROM` | Your Ethernet MAC address without colons, e.g. `0AE0AFA221B5` |

8. Save. **Do this for both downloads** (USB-Debug and SSD-Stable), using the **same values**, so the USB and SSD versions are the same "Mac".

> **Where's my MAC address?** On macOS: **System Settings → Network → Ethernet → Details → Hardware**. On Windows: open Command Prompt and run `ipconfig /all`, then look for **Physical Address** under Ethernet.

> **Tip:** paste the Serial into [checkcoverage.apple.com](https://checkcoverage.apple.com). It should say the serial is **not valid**. That's what you want: it means no real Mac uses it.

---

## Step 4: Make a macOS USB installer (skip if macOS is already installed)

Follow Dortania's guide. It's the most reliable:

- **On a Mac:** [Making the installer in macOS](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/mac-install.html)
- **On Windows:** [Making the installer in Windows](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/windows-install.html)

---

## Step 5: Put the EFI on the USB stick

**On a Mac:**

1. Plug in the USB stick and open **Terminal**.
2. Run `diskutil list` and find your USB stick (look at the size). Note its name, e.g. `disk4`.
3. Mount its EFI partition (it asks for your Mac password):
   ```
   sudo diskutil mount disk4s1
   ```
   An **EFI** drive appears in Finder.
4. Copy the **`EFI`** folder from inside `EFI-USB-Debug` onto that EFI drive, so you end up with `EFI/BOOT` and `EFI/OC` on it.

**On Windows (Dortania's Windows installer method):** the stick is formatted FAT32, so just copy the `EFI` folder to the stick's root.

---

## Step 6: Boot from the USB stick

1. Plug the stick into a **USB 2.0 port** if you can (black, not blue). These work most reliably before macOS loads.
2. Restart and press the **boot menu key** repeatedly: often `F11`, `F12`, `F8` or `Esc`, depending on your board.
3. Choose the entry that says **UEFI: (your USB stick)**.
4. The **OpenCore menu** appears. Pick **macOS** (or **Install macOS**). Press **Space** to show hidden entries such as Recovery.
5. Text scrolls by for a while. That's normal for the debug version. The first boot can take a few minutes.

**If it gets stuck:** note the last lines on screen (take a photo), then check the `opencore-....txt` file that appeared on the USB stick's EFI partition. It shows exactly what OpenCore did.

---

## Step 7: Install macOS (if needed)

Follow Dortania's [Installation Process](https://dortania.github.io/OpenCore-Install-Guide/installation/installation-process.html). It covers formatting the drive in Disk Utility and the reboots during install. Keep choosing the macOS entry in OpenCore after each restart.

---

## Step 8: Move to your SSD (so you don't need the USB stick)

Once macOS boots fine from the USB stick and sound, USB and Ethernet work:

1. In macOS, open Terminal and run `diskutil list`. Find your **internal** drive (the one macOS is installed on). Note its name, e.g. `disk2`.
2. Mount its EFI partition:
   ```
   sudo diskutil mount disk2s1
   ```
3. Copy the **`EFI`** folder from **`EFI-SSD-Stable`** (with **your** serials from Step 3) onto it. If an `EFI` folder is already there, **back it up first**, then replace it.
4. Remove the USB stick and restart. In the BIOS, make sure your internal drive is first in the boot order.

You should now see the OpenCore menu, then the Apple logo, then macOS. Keep the USB stick: if anything ever breaks, booting from it with the debug EFI is your rescue tool.

---

## Step 9: Turn on the sound

1. Open **System Settings → Sound → Output**.
2. Choose **Built-in Output** (it may be called "Internal Speakers"). That's the green jack on the back, and also the front headphone jack.
3. *(Optional)* In `EFI-SSD-Stable/Extras/`, double-click **`SimpleHDA-HAL-1.0.0.pkg`** to install Apple's extra audio controls. Sound works without it. Restart afterwards.

Plugged headphones into your monitor instead? Choose the monitor in the same menu. HDMI/DisplayPort audio works too.

---

## When something goes wrong

1. Boot from the USB stick with **EFI-USB-Debug**.
2. Collect:
   - the `opencore-....txt` file from the stick's EFI partition
   - a photo of the screen where it stops
   - anything in `/var/log/Lilu_*.txt` (if macOS booted)
3. Check Dortania's [Troubleshooting](https://dortania.github.io/OpenCore-Install-Guide/troubleshooting/troubleshooting.html) pages, or ask in [r/hackintosh](https://www.reddit.com/r/hackintosh/) with those files attached.
4. Common fixes are in the [README's Troubleshooting table](README.md#troubleshooting).

---

## Good habits

- **Before every macOS update:** make sure your USB stick with the debug EFI still boots, just in case.
- **After every macOS update:** check that sound still works (Step 9).
- **Never share your config.plist with your real serials.** Remove them first.
- Keep a backup of your working `EFI` folder somewhere safe (cloud drive, second USB stick).

Good luck, and welcome to hackintoshing! 🍏
