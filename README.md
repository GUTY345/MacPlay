# MacPlay

[English](#english) | [ภาษาไทย](#ภาษาไทย)

---

## English

**MacPlay** is a macOS utility (Apple Silicon) that converts decrypted iPhone & iPad `.ipa` apps into runnable Mac apps using Mac Catalyst — complete with a built-in game library, per-app settings, frame generation, and thermal-aware Metal optimization.

> **Note:** This repository distributes **Release installer builds only**. No source code is hosted here.

### Download

Get the latest installer from the [Releases](https://github.com/GUTY345/MacPlay/releases) page:

- **Latest stable:** [`v1.0.0`](https://github.com/GUTY345/MacPlay/releases/tag/v1.0.0) (`MacPlay-1.0.0.dmg`)

### Requirements

- **Mac:** Apple Silicon (`arm64` — M1 or newer)
- **OS:** macOS 26.0 or later
- **Input:** Decrypted `.ipa` files (FairPlay-encrypted App Store binaries are not supported)

### Installation

1. Download **`MacPlay-1.0.0.dmg`** from [Releases](https://github.com/GUTY345/MacPlay/releases/tag/v1.0.0).
2. Open the `.dmg` file and drag **`MacPlay.app`** into your **Applications** folder.
3. Because this is an ad-hoc signed build (not notarized), on first launch you may need to right-click `MacPlay.app` → **Open**, or run:
   ```bash
   xattr -cr /Applications/MacPlay.app
   ```

### Features

- **Drag & Drop Converter:** Drop any decrypted `.ipa` to patch, re-sign, and install it straight into `~/Applications/IPA2Mac`.
- **Game Library:** Launch, inspect, locate save data, or deep-delete (app + folder link + sandbox container) directly from the Library grid.
- **Per-App Settings:** Right-click any game → **Settings…** to open a modal with per-app options:
  - **Device Spoof:** Choose target iPad profiles from **iPad Air (M1)** up to **iPad Pro (M5)** with customizable CPU cores and RAM (spoof library is bundled and installed automatically).
  - **Frame Generation:** Toggle frame generation on/off per app (written to the app's `environment.txt`).
  - **Performance Presets:** Balanced / Performance presets (render scale, low textures/shadows/grass, game quality).
  - **Frame Limit & Metal HUD Override:** Per-app frame cap and Metal performance HUD override (Follow Settings / On / Off).
- **Thermal-Aware Performance Mode:** Automatically applies zero-overhead Metal runtime flags tuned to your Mac's `thermalState` alongside an optional Metal FPS HUD.
- **Store:** Browse apps from a JSON repository URL, or paste a direct `.ipa` link to download, convert, and install (https only).
- **Sandbox & Entitlements Controls:** Toggle app sandbox, network access, user-selected files/folders, Bluetooth/USB controllers, microphone input, and iPad mode.
- **Multi-Language UI:** Supports **English** and **ไทย (Thai)** with automatic system language detection (`Auto (System)`) or manual switching in Settings.

### What's new in 1.0.0

- First stable **1.0.0** release.
- **Per-App Settings modal** replaces the old Keyboard & Device Spoof menu (keyboard/mouse mapping feature removed).
- Added **Frame Generation** toggle per app.
- Added **Performance presets** (Balanced / Performance), per-app **frame limit**, and **Metal HUD override**.
- **MacPlay Store** is now enabled (JSON repository URL or direct `.ipa` URL).
- **CPU spoof library** (`IPA2MacSpoof.dylib`) is now bundled in the app and installed automatically on launch.
- Completed **English / Thai** localization across all screens.
- Security hardening: sandbox container paths are sanitized (app bundle ID validation) and downloads require **https**.

### Support the project

If MacPlay is useful to you, you can support its development via **PromptPay / Thai QR Payment** (accepts all Thai banks):

<img src="support-qr.jpg" alt="Thai QR Payment — support MacPlay development" width="300">

Scan the QR code with your banking app to send any amount. Thank you!

### Disclaimer

MacPlay is provided as-is for personal use with your own legally obtained, decrypted `.ipa` files. Always back up your game data and saves.

---

## ภาษาไทย

**MacPlay** คือโปรแกรมสำหรับ macOS (Apple Silicon) ที่ช่วยแปลงไฟล์ `.ipa` ของ iPhone และ iPad (ที่ถอดรหัสแล้ว) ให้สามารถเปิดใช้งานบน Mac ได้ผ่าน Mac Catalyst พร้อมคลังเกมในตัว ตั้งค่ารายแอพ Frame Generation และการปรับแต่ง Metal ตามความร้อนเครื่อง

> **หมายเหตุ:** Repository นี้แจกจ่าย **เฉพาะตัวติดตั้ง (Release builds)** เท่านั้น ไม่มีการเผยแพร่ source code

### ดาวน์โหลด

ดาวน์โหลดตัวติดตั้งเวอร์ชันล่าสุดได้ที่หน้า [Releases](https://github.com/GUTY345/MacPlay/releases):

- **เวอร์ชัน stable ล่าสุด:** [`v1.0.0`](https://github.com/GUTY345/MacPlay/releases/tag/v1.0.0) (`MacPlay-1.0.0.dmg`)

### ความต้องการของระบบ

- **Mac:** Apple Silicon (`arm64` — M1 ขึ้นไป)
- **ระบบปฏิบัติการ:** macOS 26.0 ขึ้นไป
- **ไฟล์นำเข้า:** ไฟล์ `.ipa` ที่ถอดรหัสแล้ว (ไม่รองรับไฟล์ที่ติด FairPlay จาก App Store)

### วิธีติดตั้ง

1. ดาวน์โหลดไฟล์ **`MacPlay-1.0.0.dmg`** จากหน้า [Releases](https://github.com/GUTY345/MacPlay/releases/tag/v1.0.0)
2. เปิดไฟล์ `.dmg` แล้วลาก **`MacPlay.app`** ไปวางในโฟลเดอร์ **Applications**
3. เนื่องจากเป็น build ที่เซ็นชื่อแบบ ad-hoc (ยังไม่ notarize) ในการเปิดครั้งแรกอาจต้องคลิกขวาที่ `MacPlay.app` → **Open** หรือรันคำสั่ง:
   ```bash
   xattr -cr /Applications/MacPlay.app
   ```

### ฟีเจอร์หลัก

- **แปลงไฟล์แบบ Drag & Drop:** ลากไฟล์ `.ipa` มาวางเพื่อ patch, re-sign และติดตั้งลง `~/Applications/IPA2Mac` ทันที
- **คลังเกม (Library):** เปิดเกม ดูข้อมูล เปิดโฟลเดอร์เซฟ หรือลบแบบลึก (ตัวแอพ + ลิงก์โฟลเดอร์ + sandbox container) ได้จากหน้าคลังเกม
- **ตั้งค่ารายแอพ:** คลิกขวาที่เกม → **ตั้งค่า…** เพื่อเปิดหน้าต่าง modal ตั้งค่าเฉพาะแอพ:
  - **Device Spoof:** เลือกจำลองรุ่น iPad ตั้งแต่ **iPad Air (M1)** ถึง **iPad Pro (M5)** พร้อมปรับจำนวน CPU cores และ RAM (มีไลบรารี spoof ในตัวและติดตั้งอัตโนมัติ)
  - **Frame Generation:** เปิด/ปิด frame generation รายแอพ (เขียนลง `environment.txt` ของแอพ)
  - **Performance Presets:** โหมดสมดุล / Performance (render scale, texture/shadow/grass ต่ำ, game quality)
  - **Frame Limit และ Metal HUD:** กำหนด frame cap และ Metal HUD แยกตามแอพ (ตามค่าตั้งค่า / เปิด / ปิด)
- **Performance Mode (ปรับตามความร้อน):** ปรับ Metal runtime flags เพื่อลด overhead ให้เหมาะกับ `thermalState` ของเครื่อง พร้อมตัวเลือกเปิด **Metal HUD (FPS)**
- **Store:** เลือกรายการแอพจากลิงก์ JSON repository หรือวางลิงก์ `.ipa` โดยตรงเพื่อดาวน์โหลด แปลง และติดตั้ง (รองรับเฉพาะ https)
- **ตั้งค่า Sandbox & Entitlements:** เปิด/ปิด sandbox, อินเทอร์เน็ต, การเลือกไฟล์/โฟลเดอร์, คอนโทรลเลอร์ Bluetooth/USB, ไมโครโฟน และโหมด iPad
- **รองรับหลายภาษา:** สลับได้ระหว่าง **English** และ **ไทย** โดยตรวจจับจากภาษาเครื่องอัตโนมัติ (`Auto (System)`) หรือเลือกเองได้ในหน้าตั้งค่า

### มีอะไรใหม่ใน 1.0.0

- เปิดตัวเวอร์ชัน stable **1.0.0** อย่างเป็นทางการ
- **หน้าต่างตั้งค่ารายแอพ (Settings modal)** แทนเมนู Keyboard & Device Spoof เดิม (นำฟีเจอร์ keyboard/mouse mapping ออก)
- เพิ่ม **Frame Generation** เปิด/ปิดได้รายแอพ
- เพิ่ม **Performance presets** (สมดุล / Performance), **frame limit** และ **Metal HUD override** รายแอพ
- เปิดใช้งาน **MacPlay Store** (JSON repository URL หรือลิงก์ `.ipa` โดยตรง)
- **ไลบรารี CPU spoof** (`IPA2MacSpoof.dylib`) ถูกใส่ไว้ในตัวแอพและติดตั้งอัตโนมัติตอนเปิดเกม
- แปลข้อความ **English / ไทย** ครบทุกหน้าจอ
- เพิ่มความปลอดภัย: ตรวจสอบ bundle ID ก่อนสร้าง path ใน sandbox container และบังคับดาวน์โหลดผ่าน **https**

### สนับสนุนการพัฒนา

ถ้า MacPlay มีประโยชน์กับคุณ สามารถสนับสนุนการพัฒนาผ่าน **PromptPay / Thai QR Payment** (รองรับทุกธนาคารในไทย):

<img src="support-qr.jpg" alt="Thai QR Payment — สนับสนุนการพัฒนา MacPlay" width="300">

สแกน QR ด้วยแอปธนาคารเพื่อโอนตามจำนวนที่ต้องการ ขอบคุณครับ!

### ข้อควรระวัง

MacPlay จัดทำขึ้นเพื่อใช้งานส่วนตัวกับไฟล์ `.ipa` ที่คุณมีสิทธิ์ใช้งานอย่างถูกต้องเท่านั้น กรุณาสำรองข้อมูลเกมและไฟล์เซฟไว้เสมอ
