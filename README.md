# HyperLaunch
A fast, modern, 100% ToS-safe Roblox desktop launcher with safe FastFlags, Discord RPC, server region tracking, and QoL tools.
<div align="center">

# ⚡ HyperLaunch

**A fast, modern, and 100% ToS-safe Roblox desktop launcher.**  
Verified CDN packages, safe FastFlags, Discord Rich Presence, read-only server region tracking, and built-in QoL tools—with **zero memory tampering**.

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows)
![Safety](https://img.shields.io/badge/ToS%20Safe-Zero%20Memory%20Touch-10B981?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

<br>

<img src="assets/screenshot.png" alt="HyperLaunch UI Preview" width="850">

</div>

---

## ✨ Features

- **🚀 Smart Bootstrapper & Version Management:** Downloads verified Roblox packages directly from official CDN endpoints over HTTPS with checksum verification and update tracking.
- **🛡️ Safe FastFlags Editor:** Edit `ClientAppSettings.json` via clean curated presets (FPS limit up to 360, Rendering API, DPI scaling) or a raw JSON editor with safety warnings.
- **🥔 One-Click "Potato Mode":** Instantly toggle between your normal preset and a safe low-spec configuration for maximum FPS.
- **💬 Discord Rich Presence (RPC):** Shows your live game, elapsed playtime, and optional server region without ever touching your Roblox login.
- **🌍 Read-Only Server Region & Status:** Monitors Roblox logs strictly in read-only mode to display server location toasts and live ping/status for Website, Games, API, and Studio.
- **🎨 Mods & Asset Customization:** Safely overlay custom death sounds, mouse cursors, and fonts inside the `content` folder with one-click vanilla restore.
- **📊 Playtime Tracker & Quick Launch:** Tracks weekly playtime, pins favorite `PlaceId`s, generates desktop shortcuts, and includes a `Ctrl + K` Command Palette.

---

## 🔒 Safety & Anti-Ban Compliance

HyperLaunch is built strictly around Roblox's Terms of Service and Hyperion/Byfron safety rules:

- ✅ **Zero memory reading, writing, or injection** into `RobloxPlayerBeta.exe`.
- ✅ **Zero binary modification** of Roblox executables or `.dll` files.
- ✅ **No multi-instance mutex bypassing** or anti-cheat workarounds.
- ✅ **Read-only log parsing** (`FileShare.ReadWrite`).
- ✅ **Zero credential access:** Never asks for or touches `.ROBLOSECURITY` cookies or passwords.

---

## 📥 Installation

1. Go to the [**Releases**](../../releases) page.
2. Download the latest `HyperLaunch.exe` (or installer).
3. Run it and enjoy a faster, cleaner Roblox launch experience.

---

## 🛠️ Building from Source

```bash
git clone [https://github.com/JackTheThomp/HyperLaunch.git](https://github.com/JackTheThomp/HyperLaunch.git)
cd HyperLaunch
# Add your build command here (e.g., dotnet build -c Release)
