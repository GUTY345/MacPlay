# MacPlay

[English](#english) | [ภาษาไทย](#ภาษาไทย)

---

## English

**MacPlay** is a macOS utility (Apple Silicon) that converts decrypted iPhone & iPad `.ipa` apps into runnable Mac apps using Mac Catalyst — complete with a built-in game library, per-app profiles, and thermal-aware Metal optimization.

> **Note:** This repository distributes **Release installer builds only**. No source code is hosted here.

### Download

Get the latest installer from the [Releases](https://github.com/GUTY345/MacPlay/releases) page:

- **Latest dev build:** [`v0.0.1-dev`](https://github.com/GUTY345/MacPlay/releases/tag/v0.0.1-dev) (`MacPlay-0.0.1-dev.dmg`)

### Requirements

- **Mac:** Apple Silicon (`arm64` — M1 or newer)
- **OS:** macOS 26.0 or later
- **Input:** Decrypted `.ipa` files (FairPlay-encrypted App Store binaries are not supported)

### Installation

1. Download **`MacPlay-0.0.1-dev.dmg`** from [Releases](https://github.com/GUTY345/MacPlay/releases/tag/v0.0.1-dev).
2. Open the `.dmg` file and drag **`MacPlay.app`** into your **Applications** folder.
3. Because this is an unsigned/ad-hoc dev build, on first launch you may need to right-click `MacPlay.app` → **Open**, or run:
   ```bash
   xattr -cr /Applications/MacPlay.app
   ```

### Features

- **Drag & Drop Converter:** Drop any decrypted `.ipa` to patch, re-sign, and install it straight into `~/Applications/IPA2Mac`.
- **Game Library:** Launch, inspect, locate save data, or deep-delete (app + folder link + sandbox container) directly from the Library grid.
- **Per-App Keyboard & Mouse Profiles:** Right-click any game → **Keyboard & Device Spoof…** to configure `WASD` / `Arrow Keys` / custom keys, mouse look, and sensitivity.
- **Per-App Device Spoof:** Choose target iPad profiles from **iPad Air (M1)** up to **iPad Pro (M5)** with customizable CPU cores and RAM.
- **Thermal-Aware Performance Mode:** Automatically applies zero-overhead Metal runtime flags tuned to your Mac's `thermalState` alongside an optional Metal FPS HUD.
- **Sandbox & Entitlements Controls:** Toggle app sandbox, network access, user-selected files/folders, Bluetooth/USB controllers, microphone input, and iPad mode.
- **Multi-Language UI:** Supports **English** and **ไทย (Thai)** with automatic system language detection (`Auto (System)`) or manual switching in Settings.

### Disclaimer

MacPlay is provided as-is for personal use with your own legally obtained, decrypted `.ipa` files. Always back up your game data and saves.

---

## ภาษาไทย

**MacPlay** คือโปรแกรมสำหรับ macOS (Apple Silicon) ที่ช่วยแปลงไฟล์ `.ipa` ของ iPhone และ iPad (ที่ถอดรหัสแล้ว) ให้สามารถเปิดใช้งานบน Mac ได้ผ่าน Mac Catalyst พร้อมคลังเกมในตัว โปรไฟล์ตั้งค่าแยกตามเกม และการปรับแต่ง Metal ตามความร้อนเครื่อง

> **หมายเหตุ:** Repository นี้แจกจ่าย **เฉพาะตัวติดตั้ง (Release builds)** เท่านั้น ไม่มีการเผยแพร่ source code

### ดาวน์โหลด

ดาวน์โหลดตัวติดตั้งเวอร์ชันล่าสุดได้ที่หน้า [Releases](https://github.com/GUTY345/MacPlay/releases):

- **เวอร์ชัน dev ล่าสุด:** [`v0.0.1-dev`](https://github.com/GUTY345/MacPlay/releases/tag/v0.0.1-dev) (`MacPlay-0.0.1-dev.dmg`)

### ความต้องการของระบบ

- **Mac:** Apple Silicon (`arm64` — M1 ขึ้นไป)
- **ระบบปฏิบัติการ:** macOS 26.0 ขึ้นไป
- **ไฟล์นำเข้า:** ไฟล์ `.ipa` ที่ถอดรหัสแล้ว (ไม่รองรับไฟล์ที่ติด FairPlay จาก App Store)

### วิธีติดตั้ง

1. ดาวน์โหลดไฟล์ **`MacPlay-0.0.1-dev.dmg`** จากหน้า [Releases](https://github.com/GUTY345/MacPlay/releases/tag/v0.0.1-dev)
2. เปิดไฟล์ `.dmg` แล้วลาก **`MacPlay.app`** ไปวางในโฟลเดอร์ **Applications**
3. เนื่องจากเป็น dev build ที่ไม่ได้เซ็นชื่อกับ Apple Developer ในการเปิดครั้งแรกอาจต้องคลิกขวาที่ `MacPlay.app` → **Open** หรือรันคำสั่ง:
   ```bash
   xattr -cr /Applications/MacPlay.app
   ```

### ฟีเจอร์หลัก

- **แปลงไฟล์แบบ Drag & Drop:** ลากไฟล์ `.ipa` มาวางเพื่อ patch, re-sign และติดตั้งลง `~/Applications/IPA2Mac` ทันที
- **คลังเกม (Library):** เปิดเกม ดูข้อมูล เปิดโฟลเดอร์เซฟ หรือลบแบบลึก (ตัวแอพ + ลิงก์โฟลเดอร์ + sandbox container) ได้จากหน้าคลังเกม
- **โปรไฟล์ Keyboard & Mouse แยกตามเกม:** คลิกขวาที่เกม → **Keyboard & Device Spoof…** เพื่อตั้งค่า `WASD` / `Arrow Keys` / ปุ่มเอง การหันกล้องด้วยเมาส์ และความไวเมาส์
- **Device Spoof แยกตามเกม:** เลือกจำลองรุ่น iPad ตั้งแต่ **iPad Air (M1)** จนถึง **iPad Pro (M5)** พร้อมปรับจำนวน CPU cores และ RAM
- **Performance Mode (ปรับตามความร้อน):** ปรับ Metal runtime flags เพื่อลด overhead ให้เหมาะกับ `thermalState` ของเครื่อง พร้อมตัวเลือกเปิด **Metal HUD (FPS)**
- **ตั้งค่า Sandbox & Entitlements:** เปิด/ปิด sandbox, อินเทอร์เน็ต, การเลือกไฟล์/โฟลเดอร์, คอนโทรลเลอร์ Bluetooth/USB, ไมโครโฟน และโหมด iPad
- **รองรับหลายภาษา:** สลับได้ระหว่าง **English** และ **ไทย** โดยตรวจจับจากภาษาเครื่องอัตโนมัติ (`Auto (System)`) หรือเลือกเองได้ในหน้าตั้งค่า

### ข้อควรระวัง

MacPlay จัดทำขึ้นเพื่อใช้งานส่วนตัวกับไฟล์ `.ipa` ที่คุณมีสิทธิ์ใช้งานอย่างถูกต้องเท่านั้น กรุณาสำรองข้อมูลเกมและไฟล์เซฟไว้เสมอ
