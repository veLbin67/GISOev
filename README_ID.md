<img width="2912" height="1440" alt="23847" src="https://github.com/user-attachments/assets/21033d0d-38e6-4059-99ed-1067ab5b041f" />




🌐 **Bahasa:** [English](README.md) · [Bahasa Indonesia](README_ID.md) · 📦 [Download Releases](https://github.com/veLbin67/GISOev/releases)

# GISOev — Spoofer Device, GPU, CPU & Bootloader Per-App

![Latest Release](https://img.shields.io/badge/Latest%20Release-v1.0-C0392B?style=flat-square)
![Android](https://img.shields.io/badge/Android-11--17%20(arm64--v8a)-2EA043?style=flat-square)
![Root](https://img.shields.io/badge/Root-KernelSU%20%7C%20Magisk%20%7C%20APatch-1F6FEB?style=flat-square)
[![Donate](https://img.shields.io/badge/Donate-Tako.id-E0A458?style=flat-square)](https://tako.id/Aivel/gift)

**Isolasi Per-Aplikasi • Bionic COW Stealth • 100% Runtime Tanpa Edit `/system`**
Dikembangkan oleh **veL** ([Telegram](https://t.me/vlbin67) · [Grup Diskusi](https://t.me/vlbinchat67))

**Kompatibilitas:** Android 11–17 (SDK 30+) · `arm64-v8a` · KernelSU / Magisk / APatch *(Zygisk Next / ReZygisk / NeoZygisk / Magisk Zygisk)*

---

## 1. Fitur Utama & Engine Spoof

- **Identitas HP (`Build.*` + COW Stealth):** Memalsukan `android.os.Build.*` dan properti sistem native (`getprop`) khusus di aplikasi target tanpa mengubah properti global HP.
- **Bootloader Green (COW):** Menyamarkan status UBL (`verifiedbootstate=green`, `flash.locked=1`, `vbmeta.device_state=locked`, `warranty_bit=0`) khusus di dalam app target.
- **Serial Spoof + Acak 1-Tap:** Memalsukan nomor seri (`Build.SERIAL` & `ro.serialno`) per aplikasi dengan tombol acak instan.
- **Hide USB / ADB Debug (COW):** Menyamarkan status USB Debugging, `FunctionFS`, dan `adbd` per aplikasi tanpa mematikan ADB asli HP.
- **Opt-In GPU Spoof (OpenGL ES, EGL & Vulkan ICD):** Mengubah Renderer, Vendor, GPU ID, driver resmi Qualcomm/ARM/Samsung, sinkronisasi PSO `VkPipelineCache` anti-compile ulang, dan mode `GL-Only`.
- **Opt-In CPU Spoof (`/proc/cpuinfo`):** Mengisolasi rincian core & nama SoC khusus aplikasi target.

## 2. Cockpit WebUI & Template Cepat

- **Quick Templates 1-Tap:** `Unlock FPS` (GPU flagship terbaru + GL-Only + Hide ADB), `Stealth` (Device + Bootloader Green + Hide ADB), `Full Flagship`, dan `Reset`.
- **Clear Shader Cache (Aman):** Hapus cache grafis lama (`cache/` & `code_cache/`) saat ganti preset GPU **tanpa menghapus data login & aset game**.
- **Database Lengkap:** 16 Preset Device, 10 Preset GPU (Adreno 840–650, Immortalis-G925/G720, Xclipse 940), 6 Template CPU, **Scan Game** anti-timpa, status **Terakhir Aktif**, filter `GPU`, & Backup/Restore (`/sdcard/GISOev/`).

## 3. Keamanan & Kompatibilitas

- **Bebas Bootloop:** 0% edit `/system` (`skip_mount`); `system_server` dan aplikasi lain dilewati otomatis (lepas dari memori jika GPU Spoof mati).
- **Aman Anti-Tamper:** Tanpa inline-hook biner game & melewati modul proteksi (`PairIP`, Tencent `ACE`).
- **Safe Mode Darurat:** Buat file/folder `/sdcard/GISOev/SAFE` untuk menghentikan seluruh spoof seketika.

## 4. Menemukan Bug?

Buka **Sistem → Log & Data → Ekspor .txt** untuk menyimpan log diagnostik ke folder `Download/`, lalu kirim ke [Grup Diskusi](https://t.me/vlbinchat67).

Semua project MRVL di sini dibuat sebagai proyek hobi pribadi. Jika terasa bermanfaat, silakan dukung lewat donasi atau bantu tingkatkan stabilitas dengan mengirim log dan laporan bug. Dilarang keras menyalin mentah, menjiplak, atau mirror/re-upload tanpa mencantumkan sumber rilis asli.
