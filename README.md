<img width="2912" height="1440" alt="23847" src="https://github.com/user-attachments/assets/a4985651-3624-4b10-afe4-48ffdd8a6906" />



🌐 **Language:** [English](README.md) · [Bahasa Indonesia](README_ID.md) · 📦 [Download Releases](https://github.com/veLbin67/GISOev/releases)

# GISOev — Runtime Device, GPU, CPU & Bootloader Spoofer

![Latest Release](https://img.shields.io/badge/Latest%20Release-v1.0-C0392B?style=flat-square)
![Android](https://img.shields.io/badge/Android-11--17%20(arm64--v8a)-2EA043?style=flat-square)
![Root](https://img.shields.io/badge/Root-KernelSU%20%7C%20Magisk%20%7C%20APatch-1F6FEB?style=flat-square)
[![Donate](https://img.shields.io/badge/Donate-Tako.id-E0A458?style=flat-square)](https://tako.id/Aivel/gift)

**Per-App Isolated Spoofing • Clean-Room Bionic COW • Zero `/system` Edits**
Developed by **veL** ([Telegram](https://t.me/vlbin67) · [Discussion Group](https://t.me/vlbinchat67))

**Compatibility:** Android 11–17 (SDK 30+) · `arm64-v8a` · KernelSU / Magisk / APatch *(Zygisk Next / ReZygisk / NeoZygisk / Magisk Zygisk)*

---

## 1. Engine Breakdown (Per-App Isolation)

- **Device Identity (`Build.*` + COW Stealth):** Spoofs Java `android.os.Build.*` and isolated Bionic native properties (`getprop`) per app — including `ro.soc.model`, fingerprints, and multi-partition props — without touching global system properties.
- **Bootloader Green (COW):** Masks `ro.boot.verifiedbootstate=green`, `flash.locked=1`, `vbmeta.device_state=locked`, and `warranty_bit=0` strictly inside target apps.
- **Serial Spoof + 1-Tap Randomizer:** Generates unique per-app `Build.SERIAL`, `ro.serialno`, and `ro.boot.serialno` with instant randomization.
- **Hide USB / ADB Debug (COW):** Masks `sys.usb.*`, `FunctionFS`, `init.svc.adbd`, and `ro.debuggable` per app while keeping real ADB working elsewhere.
- **Opt-In GPU Spoof (OpenGL ES, EGL & Vulkan ICD):** Overrides renderer, vendor, PCI/Khronos IDs, official Qualcomm/ARM/Samsung driver properties, PSO `VkPipelineCache` headers (prevents shader re-compilation), and includes `GL-Only` mode.
- **Opt-In CPU Spoof (`/proc/cpuinfo`):** Isolates SoC & core layout per app via mount namespace bind-mount.

## 2. Cockpit WebUI & Quick Templates

- **1-Tap Quick Templates:** `Unlock FPS` (latest flagship GPU + GL-Only + Hide ADB), `Stealth` (Device + Bootloader Green + Hide ADB), `Full Flagship`, and `Reset`.
- **Safe Clear Shader Cache:** Clears stale GPU/shader caches (`cache/` & `code_cache/`) when switching GPU presets **without deleting logins or game assets**.
- **Preset Database & Tools:** 16 flagship Device presets, 10 GPU presets (Adreno 840–650, Immortalis-G925/G720, Xclipse 940), 6 CPU templates, non-destructive **Scan Games**, Live Last-Hit status, `GPU` filter, and JSON Backup/Restore (`/sdcard/GISOev/`).

## 3. Security & Compatibility

- **Zero `/system` Edits:** 100% runtime-only (`skip_mount`); `system_server`, child zygotes, and untargeted apps immediately unload the module.
- **Anti-Tamper Friendly:** Avoids inline binary hooking on game libraries and safely skips protection modules (`PairIP`, Tencent `ACE`).
- **Emergency Safe Mode:** Create `/sdcard/GISOev/SAFE` (or `/data/adb/giso_config/SAFE`) to halt all spoofs immediately without uninstalling.

## 4. Found a Bug or Need Help?

Open **System → Logs & Data → Export .txt** to save the live diagnostic report into `Download/`, then share it in the [Discussion Group](https://t.me/vlbinchat67).

All MRVL projects here are built as personal hobby projects. If you find them useful, feel free to support via donations or help improve stability by sending logs and bug reports. Strictly no copying, cloning, or mirroring/redistributing without linking the original release source.
