# WheelGesture 2.0 — Native Win32 8-Way Mouse Gestures for Windows

> **0% Idle CPU · 60fps Direct-DIB Trail & Live HUD · CAD Hold-to-Pass · Per-App Profiles · 100% Offline**

🌐 **Live Interactive 8-Way Browser Playground & Website:** https://wheelgesture.pages.dev  
⬇️ **Direct Windows x64 Download (v2.0.0):** [WheelGesture-v2.0.0-win-x64.zip](https://github.com/RedSugarMilkTea108303/wheelgesture-releases/releases/download/v2.0.0/WheelGesture-v2.0.0-win-x64.zip)  
🔐 **SHA-256 Verification:** Included in [Release v2.0.0](https://github.com/RedSugarMilkTea108303/wheelgesture-releases/releases/tag/v2.0.0) (`WheelGesture-SHA256SUMS.txt`)

---

## Why WheelGesture?

Most Windows mouse gesture suites either require 300MB+ vendor bloatware, hang inside `WH_MOUSE_LL` when hovering over frozen windows, or break middle-click orbit/panning in **AutoCAD, Blender, Figma, and games**.

WheelGesture 2.0 is built cleanly on native Win32 APIs (`.NET 10`, zero external dependencies):

- **Dedicated Hook & Sender Threads**: Low-level `WH_MOUSE_LL` runs on its own `AboveNormal` thread while `SendInput` executes asynchronously — zero cursor stutter under load.
- **Smart Hold-to-Pass (350ms)**: Hold middle-click briefly before dragging and WheelGesture replays native middle-drag seamlessly for Blender, AutoCAD, SolidWorks, Figma, and Google Maps.
- **Zero Idle Overlay RAM**: 60fps smooth anti-aliased `CreateDIBSection` + `UpdateLayeredWindow` trail with Per-Monitor V2 DPI scaling; bitmap memory is released immediately when the gesture fades.
- **UAC & Multi-Monitor Safe**: Never swallows clicks on elevated admin windows; watchdog automatically recovers hooks after sleep/lock.
- **100% Offline & Zero Telemetry**: No account, no background cloud sync, offline ECDSA P-256 Pro key verification (`WG1.`).

---

## Free vs Pro Editions

| Feature | Free Forever ($0) | Pro Early Bird ($2.90 one-time · reg $4.90) | Team Pack ($19 one-time) |
|---|---|---|---|
| **4-Way Gestures** (`← → ↑ ↓`) & Custom Shortcuts | ✅ Included | ✅ Included | ✅ Included |
| **Middle-Click / Right-Click Trigger & Hold-to-Pass** | ✅ Included | ✅ Included | ✅ Included |
| **App Exclusion List & 60fps Classic Trail** | ✅ Included | ✅ Included | ✅ Included |
| **8-Way Diagonal Gestures** (`↖ ↗ ↙ ↘`) | — | ✅ Included | ✅ Included |
| **Unlimited Per-App Profiles** (Chrome, VS Code, Explorer presets) | — | ✅ Included | ✅ Included |
| **Live Floating Action HUD Pill & 20+ Power Actions** | — | ✅ Included | ✅ Included |
| **5 Trail Themes + Stroke Width Slider** | — | ✅ Included | ✅ Included |
| **PC Seats & Updates** | Unlimited | Up to 3 Personal PCs (Lifetime) | Up to 15 Team PCs (Lifetime) |

👉 **Try the 8-way trail live in your browser or upgrade:** https://wheelgesture.pages.dev

---

## Quick Start (Windows 10 / 11 x64)

1. Download and unzip [`WheelGesture-v2.0.0-win-x64.zip`](https://github.com/RedSugarMilkTea108303/wheelgesture-releases/releases/download/v2.0.0/WheelGesture-v2.0.0-win-x64.zip).
2. Run `WheelGesture.exe` (portable or with Windows Auto-Start).
3. Right-click the system tray icon → **Settings** to customize triggers, exclusions, Per-App Profiles, or paste an offline Pro key.

*(Note: This repository hosts official compiled release binaries and SHA-256 checksums only.)*

📧 **Support / Feedback:** `108303love@gmail.com`
