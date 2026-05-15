# Angel Beats! -1st beat- Android Wrapper (MediaTek Mali Optimized)

This is a standalone, one-click Android wrapper built specifically to run the Visual Novel **"Angel Beats! -1st beat-"** (SiglusEngine) on Android devices. It is heavily optimized for MediaTek Helio chipsets and Mali GPUs.

Forked and extensively modified from the amazing [WinlatorMali](https://github.com/GunaCharanTeja/WinlatorMali) by GunaCharanTeja.

## Features
* **One-Click Boot:** Bypasses the standard emulator container UI and directly launches `SiglusEngine.exe` upon initialization.
* **Mali GPU Optimization:** Hardcoded VirGL environment variables to prevent thermal throttling and texture glitches on MediaTek chipsets.
* **Silent Auto-Deploy:** Silently extracts the necessary rootfs (`files.tar.gz`) and wine container in the background during the first launch without user intervention.
* **Custom Branding:** Replaced native UI strings and mipmap launcher icons with dedicated Angel Beats! assets.

## Disclaimer
This repository only contains the modified wrapper source code. You must provide your own game files (`SiglusEngine.exe`) and place them in the correct internal storage directory (`Download/Angel Beats! -1st beat-/`) for the wrapper to execute properly.
