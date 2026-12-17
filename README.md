<p align="center">
  <!-- Replace the src URL below with your direct image link (must end in .jpg, .png, or .webp) -->
  <img src="https://raw.githubusercontent.com/Jestoni888/MTK-AI-Engine/refs/heads/main/screenshots/b3a81812aa4c7a7b03e806a0dcd519d6.jpg" alt="Extreme Manager Banner" width="100%" style="max-width: 600px; border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.5);" />
  <h1 align="center">Extreme Manager</h1>
  <p align="center"><strong>All-in-one root toolkit for MediaTek and modern Android — Game Space, floating apps, system tweaks, and more.</strong></p>
</p>

<p align="center">
  <a href="https://github.com/Jestoni888/MTK-AI-Engine"> <img src="https://img.shields.io/badge/GitHub-Extreme--Manager-blue?logo=github" alt="GitHub"> </a>
  <a href="mailto:jestoniarnado@gmail.com"> <img src="https://img.shields.io/badge/Gmail-jestoniarnado@gmail.com-D14836?logo=gmail" alt="Gmail"> </a>
  <a href="https://discord.com/users/jestoni888"> <img src="https://img.shields.io/badge/Discord-jestoni888-5865F2?logo=discord" alt="Discord"> </a>
  <a href="https://t.me/mikamisaturo"> <img src="https://img.shields.io/badge/Telegram-@mikamisaturo-2CA5E0?logo=telegram" alt="Telegram"> </a>
  <a href="https://www.tiktok.com/@jestonicenabre"> <img src="https://img.shields.io/badge/TikTok-@jestonicenabre-000000?logo=tiktok" alt="TikTok"> </a>
  <a href="https://www.facebook.com/jestonicenabre888"> <img src="https://img.shields.io/badge/Facebook-Jestoni%20Ceniza%20Cenabre-1877F2?logo=facebook" alt="Facebook"> </a>
  <a href="https://youtube.com/@jestonicenabre"> <img src="https://img.shields.io/badge/YouTube-@jestonicenabre-FF0000?logo=youtube" alt="YouTube"> </a>
</p>

## 📖 Overview

**Extreme Manager** is a full-featured Android app (package `com.mtkai.nativeui`) built for rooted devices — especially MediaTek — that combines performance tuning, gaming tools, floating multitasking, system utilities, and a customizable launcher experience in one place.

It pairs with the optional **MTK AI Engine** Magisk / KernelSU module for deeper kernel and hardware control, while the app itself provides a modern UI for Game Space, freeform floating apps, edge sidebar quick actions, Smart Island-style overlays, process management, and advanced root tools.

> Root (Magisk / KernelSU / KSU-Next) is required for most advanced features. Overlay, accessibility, and notification access are used where noted.

---

## ✨ Full Feature List

### 🎮 Game Space
Per-app gaming profile engine with real-time monitoring and one-tap activation.

- **Per-app profiles** — refresh rate, resolution scaling, CPU governor & frequency, render mode (SkiaGL / SkiaVK), VSync, voltage offset, custom commands
- **Live monitors** — average FPS, power draw, battery temperature, CPU usage, performance graphs
- **Overlay tools** — HUD, status float, tools tab, kernel tab, display tab, theme tab
- **Foreground detection** via accessibility (no continuous dumpsys)
- **Thermal / charging** options aimed at sustained gaming sessions
- **Game Space recorder** — screen record and live stream hooks from the gaming UI

### 🪟 Floating Apps
True freeform-style windows on a root virtual display — multitask without leaving your game or home screen.

- Open almost any app in a **movable, resizable floating window**
- **Edge sidebar dock** — swipe to open the control center; pin apps by category
- System controls on the sidebar: brightness, volume, torch, Wi‑Fi, Bluetooth, mobile data, rotation, DND, airplane mode, Private DNS, Encore / CPU profile, refresh rate, screen record
- Minimize to **bubble stack**, park / restore sessions
- Root virtual display host with focus and surface workarounds for stock ROMs
- Floating camera and related chrome overlays

### ⚡ Quick Actions Overlay
Fast system panel reachable from the sidebar, status bar, or shortcuts.

- Brightness / volume / torch (including level control)
- Connectivity toggles, Private DNS picker, refresh rate menu
- Screen record & live stream entry points
- Auto-clicker and related automation shortcuts
- Long-press / radial-style launcher helpers where enabled

### 🏝️ Smart Island
Dynamic island-style overlay for media, notifications, timers, and live activities.

- Media session controls and artwork
- Notification-driven cards and filters
- Timers, stopwatch, and utility widgets
- Gesture sensitivity, haptics, and swipe behaviors
- OEM-aware rules and hotspot / transfer helpers

### 🧠 System & Performance
- **CPU control** — governors, cluster awareness, graphs, stress tools
- **GPU / rendering** — render mode, renderer info overlay, probe tools
- **ZRAM** — size and swappiness management
- **Undervolt / EEM-style** offsets where the device and module support them
- **Kernel features** — sysctl-oriented tweaks, IO boost
- **Thermal zone** readouts and related helpers
- **Process manager** — inspect and control running processes
- **RAM clean / proximity** helpers and freeze automation
- **App freezer** — freeze apps during gaming or screen-off, unfreeze on normal use
- **Disable apps** tools and package helpers

### 🧰 Tools & Utilities
- **Tweak Finder** — search and edit system files / permissions on a rooted device
- **Flasher** — firmware / image related workflows (use with care)
- **Storage tester** — storage performance checks
- **Font changer**
- **Sound equalizer**
- **Voice tools** — voice commands, voice changer, proximity listen, two-finger voice helpers
- **Crosshair / aim assist** overlays for supported games
- **Auto-clicker** service
- **Pixelify** and related compatibility helpers
- **Crypto alerts** (price / alert service)
- **Boot animation** features
- **Activity launcher** and shortcut launcher (radial / service-based)
- **Screen record** and **live stream** services (media projection)
- **Notification popup** and unified notification integration
- **Home monitor** and advanced / experimental feature panels

### 🏠 Minimal Launcher
Optional lightweight launcher experience.

- Minimal home layout and depth effects
- Custom widgets and category dock (pie-style)
- Video live wallpaper support
- Quick access into Extreme Manager tools

### 🔧 Engine & Integration
- **MTK AI Engine** bridge — profiles, updates, and module-oriented settings
- **Shizuku** support paths where available
- **Xposed / LSPosed** hooks (device spoof profiles, game unlocker compatibility) when the module is present
- **License / update checker**
- Boot receiver and persistent service orchestration
- Unified foreground notification for active features

---

## ⚠️ Requirements & Disclaimer

| Requirement | Notes |
|-------------|--------|
| **Root** | Magisk, KernelSU, or KSU-Next recommended |
| **Android** | Modern Android with overlay permission |
| **Optional module** | [MTK AI Engine](https://github.com/Jestoni888/MTK-AI-Engine) for deeper kernel / MediaTek tuning |
| **Permissions** | Overlay, accessibility (game detection), notifications, media projection (record/stream) |

- **Use at your own risk.** Wrong tweaks can cause heat, lag, reboots, bootloops, or missed notifications.
- Research your device before applying aggressive CPU/GPU/voltage or flasher actions.
- This is a **hobby project**, shared free for the community. No warranty.

---

## 🚀 Getting Started

1. Install **Extreme Manager** and grant root when prompted.
2. Allow **Display over other apps** for sidebar, floating windows, and overlays.
3. Enable the **Game Detection** accessibility service if you use Game Space auto-detect.
4. (Optional) Install the **MTK AI Engine** Magisk / KernelSU module for full hardware profiles.
5. Open **Game Space** to add games, or swipe the **edge sidebar** to launch floating apps and quick actions.
6. Use **Tweak Finder** and Engine settings only after you understand what each path does on your ROM.

**Safety tip:** Prefer conservative / universal profiles first. Test one change at a time after major kernel or voltage edits.

---

## 📸 Screenshots

<details>
<summary>Click to expand/collapse sample screenshots</summary>

![Sample Picture 1](https://raw.githubusercontent.com/Jestoni888/MTK-AI-Engine/main/screenshots/Screenshot_20260930-004404.jpg)
![Sample Picture 2](https://raw.githubusercontent.com/Jestoni888/MTK-AI-Engine/main/screenshots/Screenshot_20260930-004411.jpg)
![Sample Picture 3](https://raw.githubusercontent.com/Jestoni888/MTK-AI-Engine/main/screenshots/Screenshot_20260930-004416.jpg)
![Sample Picture 4](https://raw.githubusercontent.com/Jestoni888/MTK-AI-Engine/main/screenshots/Screenshot_20260930-004421.jpg)
![Sample Picture 5](https://raw.githubusercontent.com/Jestoni888/MTK-AI-Engine/main/screenshots/Screenshot_20260930-004426.jpg)

</details>

---

## 💖 Support the Project

Extreme Manager and MTK AI Engine are developed in free time. If they help your device:

- Star ⭐ the [GitHub repository](https://github.com/Jestoni888/MTK-AI-Engine)
- Share the project with other MediaTek / root users
- Send feedback or collaboration ideas through the channels below

Donations are optional — contact any channel below for details. The project remains free.

---

## 📬 Contact & Links

- 🔧 **Repository**: [MTK-AI-Engine / Extreme Manager on GitHub](https://github.com/Jestoni888/MTK-AI-Engine)
- 📧 **Gmail**: [jestoniarnado@gmail.com](mailto:jestoniarnado@gmail.com)
- 🎮 **Discord**: [jestoni888](https://discord.com/users/jestoni888)
- ✈️ **Telegram**: [@mikamisaturo](https://t.me/mikamisaturo)
- 🎵 **TikTok**: [@jestonicenabre](https://www.tiktok.com/@jestonicenabre)
- 📘 **Facebook**: [Jestoni Ceniza Cenabre](https://www.facebook.com/jestonicenabre888)
- 📺 **YouTube**: [@jestonicenabre](https://youtube.com/@jestonicenabre)

---

<p align="center">Made with ❤️ by <strong>Jestoni Ceniza Cenabre 🇵🇭</strong></p>
