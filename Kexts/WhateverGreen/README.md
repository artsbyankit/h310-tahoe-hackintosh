# WhateverGreen.kext

**Version:** 1.7.0
**Source:** [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen/releases)
**Required by:** All builds

## Purpose

GPU patching and display fix framework. WhateverGreen handles:

- **iGPU framebuffer patching** — injects correct `AAPL,ig-platform-id` and `device-id`
- **dGPU compatibility** — fixes AMD/NVIDIA GPU issues
- **DRM support** — enables Apple DRM content playback
- **Display connectors** — fixes connector types, HDMI audio, display sleep
- **`agdpmod=pikera`** — required boot-arg for Navi 21/23 GPUs (RX 6600 XT)

## Notes

- Works as a Lilu plugin
- Most configuration is done via DeviceProperties in config.plist, not the kext itself
- Provides boot-arg overrides for common GPU issues
