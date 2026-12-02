# Changelog

## v1.0 — Initial Public Release
- **Runtime-Only Zygisk Engine (~44KB):** Zero `/system` edits (`skip_mount`),
  auto-unloads when only Device/COW spoofing is enabled, and includes strict
  UID/process exemptions.
- **Device & Native Stealth (COW):** Per-app `android.os.Build.*` and isolated
  Bionic COW properties (`ro.product.*`, `ro.soc.model`, `ro.build.fingerprint`,
  multi-partition `system_ext`/`odm`/`product`).
- **VIP Spoof Features (100% Free):**
  - **Bootloader Green (COW):** Masks `verifiedbootstate`, `flash.locked`, and
    `vbmeta.device_state` per app without global `resetprop`.
  - **Serial Spoof + 1-Tap Randomizer:** Per-app deterministic or randomized
    `Build.SERIAL` & `ro.serialno` / `ro.boot.serialno`.
  - **Hide USB / ADB Debug (COW):** Masks `sys.usb.*`, `FunctionFS`, `adbd`,
    and `ro.debuggable` per app.
- **Opt-In GPU & CPU Spoof:**
  - OpenGL ES, EGL & Vulkan ICD spoofing (official Qualcomm, ARM & Samsung
    driver IDs), PSO `VkPipelineCache` sync, `GL-Only` mode, and loader rescan.
  - Per-app isolated `/proc/cpuinfo` bind-mount (`unshare`).
- **Cockpit WebUI & Safeguards:**
  - Makima Cinnabar Obsidian & Warm Paper UI with 1-tap Quick Templates
    (`Unlock FPS`, `Stealth`, `Full Flagship`, `Reset`).
  - Safe **Clear Shader Cache** (preserves logins & game data), Live Last-Hit
    status, `GPU` filter, uninstalled target cleaner, and non-destructive
    **Scan Games**.
  - **16 Device Presets**, **10 GPU Presets**, **6 CPU Templates**, backup &
    restore (`/sdcard/GISOev/`), and Emergency Safe Mode (`/sdcard/GISOev/SAFE`).
  - Anti-tamper friendly (`PairIP`, Tencent `ACE`) without inline binary hooks.
