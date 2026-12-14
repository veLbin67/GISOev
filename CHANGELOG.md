# GISOev v1.1 — Crimson Stealth Edition

- Full MRVL Design System 6.0/6.5 overhaul (Crimson Stealth Edition) with HIT badges
- Borderless Asymmetric Segmented Cards, spring-loaded switches, subtle rims, and translucent glass cards
- Live Sandbox preview for UI styles & corner softness (Sharp / Studio / Plush) with sticky preview mode
- 6 background textures (Grid, Glow, Matte, Dots, Rings, Abyss) with Intensity wave slider + Power Saving mode
- Capsule & Full Navigation Bar options, Search Hub, Picker, Matrix Gauge, vertical Timeline, and isolated Danger Zone
- 4-filter Logs with search, hook statistics, and swipe-down sheet dismissal
- Bento 2x2 telemetry with Squircle Badges, Settings Hub, glowing About page, and [OFF|ON] segmented pills
- Opt-in Settings.Global proxy (device_name / ADB), Vulkan driver info, marketname & Settings.Global fixes, and DenyList detector
- Separated Hardware vs. Debug exports and crash logcat capture


# GISOev v1.0 — Initial Release

**Runtime Device, GPU, CPU & Bootloader Spoofer (Android 11–17 ARM64)**

## Architecture & Compatibility
- Ultra-lightweight native Zygisk module (~48 KB) — 100% free, no companion APK, and no paywall
- **100% Runtime-Only** with zero modifications to `/system` (bootloop-safe), enforced with strict ARM64 & Android 11+ (SDK 30+) installation checks
- Full support for **KernelSU**, **Magisk** (standard ZIP installer & Action button auto-WebUI), **APatch**, and `updateJson`

## Stealth, Spoofing & Graphics Engine
- **Stealth Mode (Default):** Per-app isolated spoofing for both Java `Build.*` fields and Native System Properties (COW); automatically unloads itself from memory once active (0 apps enabled out of the box)
- **System & Integrity Spoofing:** Automatic Security Patch spoof, Bootloader Green state (COW), independent Serial spoof (with 1-Tap Randomizer), and USB/ADB hiding
- **Opt-in GPU Spoof (OpenGL ES, EGL & Vulkan ICD):** Spoofs Renderer, Vendor, GPU ID, official Qualcomm/ARM/Samsung driver profiles, cross-vendor & same-vendor Shader/Pipeline Cache synchronization, GL Extensions filtering, GL-Only mode, and cross-user Shader Cache cleanup — tested to unlock **120 FPS** in Valorant Mobile
- **Opt-in CPU Spoof:** Per-app `/proc/cpuinfo` spoofing backed by strict SELinux rules
- **Safety & Anti-Tamper:** Instant Safe Mode (`/sdcard/GISOev/SAFE`), Boot Anti-Lag, FUSE Safe, and engineered to pass strict anti-tamper checks (PairIP, Tencent ACE) without inline hooks

## Cockpit WebUI v2.1 (Cinnabar Obsidian & Ash Alabaster)
- English default UI, compatible with Android 11–17, featuring a unified **3-Tab layout** (*Home*, *Apps*, *System*)
- **25 Device Presets**, **18 GPU Presets**, and **12 CPU Presets**, paired with separate Quick Templates (*FPS Dev* vs *FPS GPU*), ROM build identity masking, and profile compatibility checks
- **Built-in Utilities:** Complete Shader Cache cleaner, Auto-Scan + safe stale-target cleanup, hardware probe, live log diagnostics, full configuration backup/restore, and clean Factory Reset
- Lightweight matte UI with improved responsiveness, interactive app-card tips, and quick links for Tako donations & Telegram support
