# config.plist reference

The exact `config.plist` from each release zip, with **placeholder serial numbers**. You can read them here without downloading anything.

| File | Used in |
| :--- | :--- |
| [EFI-SSD-Stable.config.plist](EFI-SSD-Stable.config.plist) | `EFI-SSD-Stable.zip` |
| [EFI-USB-Debug.config.plist](EFI-USB-Debug.config.plist) | `EFI-USB-Debug.zip` |

They're identical except for logging: `Misc → Debug → Target` (3 vs 67), `SysReport` (NO vs YES), and extra debug boot-args. To use one, copy it to `EFI/OC/config.plist` and add your own serials ([HOW-TO-INSTALL.md, Step 3](../HOW-TO-INSTALL.md#step-3--give-the-efi-your-own-serial-numbers)). Every setting is explained in [docs/WHAT-WE-CHANGED-AND-WHY.md](../docs/WHAT-WE-CHANGED-AND-WHY.md).
