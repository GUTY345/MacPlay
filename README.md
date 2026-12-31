# MacPlay

**MacPlay** is a macOS utility (Apple Silicon) that converts decrypted iPhone & iPad `.ipa` apps into runnable Mac apps using Mac Catalyst — complete with a built-in game library, per-app profiles, and thermal-aware Metal optimization.

> **Note:** This repository distributes **Release installer builds only**. No source code is hosted here.

---

## Download

Get the latest installer from the [Releases](https://github.com/GUTY345/MacPlay/releases) page:

- **Latest dev build:** [`v0.0.1-dev`](https://github.com/GUTY345/MacPlay/releases/tag/v0.0.1-dev) (`MacPlay-0.0.1-dev.dmg`)

---

## Requirements

- **Mac:** Apple Silicon (`arm64` — M1 or newer)
- **OS:** macOS 13.0 or later
- **Input:** Decrypted `.ipa` files (FairPlay-encrypted App Store binaries are not supported)

---

## Installation

1. Download **`MacPlay-0.0.1-dev.dmg`** from [Releases](https://github.com/GUTY345/MacPlay/releases/tag/v0.0.1-dev).
2. Open the `.dmg` file and drag **`MacPlay.app`** into your **Applications** folder.
3. Because this is an unsigned/ad-hoc dev build, on first launch you may need to right-click `MacPlay.app` → **Open**, or run:
   ```bash
   xattr -cr /Applications/MacPlay.app
   ```

---

## Features

- **Drag & Drop Converter:** Drop any decrypted `.ipa` to patch, re-sign, and install it straight into `~/Applications/IPA2Mac`.
- **Game Library:** Launch, inspect, locate save data, or deep-delete (app + folder link + sandbox container) directly from the Library grid.
- **Per-App Keyboard & Mouse Profiles:** Right-click any game → **Keyboard & Device Spoof…** to configure `WASD` / `Arrow Keys` / custom keys, mouse look, and sensitivity.
- **Per-App Device Spoof:** Choose target iPad profiles from **iPad Air (M1)** up to **iPad Pro (M5)** with customizable CPU cores and RAM.
- **Thermal-Aware Performance Mode:** Automatically applies zero-overhead Metal runtime flags tuned to your Mac's `thermalState` alongside an optional Metal FPS HUD.
- **Sandbox & Entitlements Controls:** Toggle app sandbox, network access, user-selected files/folders, Bluetooth/USB controllers, microphone input, and iPad mode.
- **Multi-Language UI:** Supports **English** and **ไทย (Thai)** with automatic system language detection (`Auto (System)`) or manual switching in Settings.

---

## Disclaimer

MacPlay is provided as-is for personal use with your own legally obtained, decrypted `.ipa` files. Always back up your game data and saves.
