<p align="center">
  <img src="./assets/readme/hero-en.svg" width="100%" alt="RefKey: Turn your keyboard into a visual shortcut pad with every shortcut printed right on its keycap">
</p>

<p align="center">
  <a href="#installation"><img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Platform: Windows 10/11 x64"></a>
  <a href="#installation"><img src="https://img.shields.io/badge/platform-macOS%20Universal-000000.svg" alt="Platform: macOS Universal"></a>
  <a href="https://github.com/CTfish0101/RefKey-readme/releases"><img src="https://img.shields.io/badge/version-0.2.2-informational.svg" alt="Version"></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> | <a href="./README.zh-TW.md">繁體中文</a> | <strong>English</strong> | <a href="./README.ja.md">日本語</a> | <a href="./README.ko.md">한국어</a>
</p>

<p align="center">
  <a href="assets/screenshots/main.png"><img src="assets/screenshots/main.png" alt="RefKey main window: scenes and firmware list on the left, visual keymap in the center, and key action editor on the right" width="100%"></a>
</p>
<p align="center"><sub>Click any key on the visual map to bind actions—every shortcut is printed directly on its keycap. Press the typing key anytime to switch back to normal typing.</sub></p>

## Why RefKey

No need to buy a dedicated left-hand keypad or learn unfamiliar hardware and drivers. RefKey turns your existing keyboard and gamepad into a left-hand shortcut pad: click keys on a visual keymap to configure them, with every shortcut printed right on its keycap.

Under the hood, remapping is handled directly by RefKey's built-in Rust engine, with no external remapping process, no virtual gamepad driver, and no hand-written config files.

- **Platform**: Windows 10 / 11 x64, macOS (Apple Silicon & Intel Universal)
- **Tech Stack**: Tauri 2 + React 19 + TypeScript + Rust
- **Privacy**: 100% local, completely offline, zero telemetry or uploads
- **Scope**: Focused on shortcut remapping and visual configuration—no macro recording or mouse gestures

## What It Can Do

<p align="center">
  <img src="./assets/readme/capabilities-en.svg" width="100%" alt="RefKey capabilities: visual keymapping, auto scene switching, 4 actions per key, shortcut import, gamepad support, and IME guard">
</p>

**Visual Keymapping & Scenes**

- Bind up to four independent actions to a single physical key: **Tap** (tap or hold-through), **Double-Tap** (or **On-Release**), **Hold**, and **Chord** (pressing two keys together)
- WYSIWYG keymap and action panel: Tap and Hold labels sit side-by-side in the center of each keycap, Double-Tap / On-Release appears in the bottom-left corner, and Chords use an exclusive 16-color badge in the top-right corner; click any key to edit on the right, with 8 keycap color groups
- Clean separation of **Firmware Layers** and **App Scenes**: record physical keys, knobs, wheels, and joysticks in the main **Firmware** view, and follow your keyboard's active firmware layer live via **KeyPeek (0xFF60 Raw HID)**
- Automatically switches shortcut scenes based on the active foreground app, falling back to the Global scene when unmatched; supports per-scene Fn sub-layers, top-bar keyboard preset switching, built-in 30%–100% standard layouts, split layouts (left/right/both views), and extra layouts—plus a layout editor to tweak positions and save custom layouts
- Includes a read-only floating **HUD overlay** (click-through) to reference the current layer and IME state while working, with customizable scale, opacity, screen anchor, and display behavior

**Shortcut Import & Text Parsing**

- Automatically scans local shortcut configs from installed creative apps, falling back to official defaults when unavailable: **Clip Studio Paint**, **UDM (优动漫)**, **Photoshop**, **Illustrator**, **InDesign**, **After Effects**, **SAI**, **Huashijie Pro**, **Krita**, and **Affinity (`.afshort`)**
- Built-in official default tables for **Premiere Pro**, **Blender**, **3ds Max**, and **Rhino**
- Paste OCR-extracted text from shortcut cheat-sheet images to parse them into structured keybindings automatically
- Import keyboard firmware configs from **QMK** (`info.json` + `keymap.c`), **Vial** (`.vil`), and **ZMK** (`.keymap` / `.dtsi`), mapping extra layers as scene sub-layers

**Gamepad Support**

- Native Xbox controller support, plus a built-in HID bridge for **PS5 DualSense**, **Switch Pro**, and **Joy-Con** (single or paired view) without external tools
- Map A/B/X/Y, D-pad, thumbstick directions, bumpers, and triggers; pushing a stick opens an 8-way radial ring that follows the active Fn layer
- Configurable 4/8-way stick modes, D-pad opposite-axis cancellation, stick/trigger thresholds, and paddle keycodes; automatically switches the main canvas between keyboard and gamepad views on connect/disconnect
- Independent haptic feedback for Tap, Hold, and Chord (including Switch HD Rumble and DualSense rumble tuning), plus Switch player indicator LEDs

**IME Guard**

- Driven strictly by **Scene + Typing Key** state: locks the foreground IME to English while a mapped scene is active, and restores your previous IME (Chinese / Japanese supported) when switching to the typing layer, pausing mapping, or stopping the engine; the Global scene can opt in or out independently

## How It Works

RefKey bundles the visual configuration UI and its built-in remapping engine in a single application. It automatically switches scenes based on the active foreground window, remaps keyboard and gamepad input into tap, double-tap, hold, on-release, or chord actions, and keeps the IME state in sync.

## Installation

Download the installer for your platform from [Releases](https://github.com/CTfish0101/RefKey-readme/releases).

**Windows (`RefKey_0.2.2_x64-setup.exe`)**

- Installs to `%ProgramFiles%\RefKey`. Both installation and runtime require **administrator privileges** so shortcuts work reliably in elevated creative apps and the app exits cleanly during upgrades or uninstallation.
- No third-party virtual drivers are required or installed. If upgrading from an older version, RefKey includes built-in legacy cleanup and an optional ViGEmBus uninstall entry in Settings.
- Uninstall via Windows **Settings → Apps**, which exits the app and removes its startup task cleanly.

> Keyboard capture relies on low-level Windows hooks, which some antivirus tools may flag or block. If keys stop responding, add RefKey to your antivirus allowlist.

**macOS (`RefKey_0.2.2_universal.dmg`)**

- Universal build supporting both Apple Silicon and Intel Macs. Open the `.dmg` and drag RefKey into **Applications**.
- On first launch, grant **Accessibility** and **Input Monitoring** permissions in **System Settings → Privacy & Security**. If macOS blocks the unsigned app, click **Open Anyway** in **Privacy & Security**.

## Disclaimer

RefKey is an independent personal project and is not affiliated with or endorsed by Adobe, CELSYS, Autodesk, Maxon, Rhino, Microsoft, Sony, or Nintendo.
All product names and trademarks mentioned here are used solely to describe compatibility and belong to their respective owners.
