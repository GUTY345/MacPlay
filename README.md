<h1 align="center">MacPlay</h1>

<p align="center">
  <strong>Run iPhone &amp; iPad <code>.ipa</code> apps and games on your Mac</strong><br>
  Convert decrypted IPAs into Mac Catalyst apps — with a game library, per-app settings, frame generation, and thermal-aware Metal optimization.
</p>

<p align="center">
  <a href="https://github.com/GUTY345/MacPlay/releases/latest"><img src="https://img.shields.io/github/v/release/GUTY345/MacPlay?style=flat-square&label=release" alt="Latest release"></a>
  <a href="https://github.com/GUTY345/MacPlay/releases"><img src="https://img.shields.io/github/downloads/GUTY345/MacPlay/total?style=flat-square&label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/arch-arm64-orange?style=flat-square" alt="arm64">
  <img src="https://img.shields.io/badge/macOS-26.0%2B-blue?style=flat-square" alt="macOS 26.0+">
</p>

<p align="center">
  <a href="#english">English</a> &nbsp;|&nbsp; <a href="#ภาษาไทย">ภาษาไทย</a>
</p>

> **Note:** This repository distributes **Release installer builds only**. No source code is hosted here.

---

## English

### Download

| Version | Installer | Notes |
| :--- | :--- | :--- |
| **v1.1.0** (Latest) | [**MacPlay-1.1.0.dmg**](https://github.com/GUTY345/MacPlay/releases/download/v1.1.0/MacPlay-1.1.0.dmg) | Apple Silicon · ad-hoc signed |
| v1.0.0 | [MacPlay-1.0.0.dmg](https://github.com/GUTY345/MacPlay/releases/download/v1.0.0/MacPlay-1.0.0.dmg) | Apple Silicon · ad-hoc signed |

Or browse all builds on the [Releases](https://github.com/GUTY345/MacPlay/releases) page.

### Requirements

| | |
| :--- | :--- |
| **Mac** | Apple Silicon (`arm64` — M1 or newer) |
| **OS** | macOS 26.0 or later |
| **Input** | Decrypted `.ipa` files (FairPlay-encrypted App Store binaries are not supported) |

### Installation

1. Download **`MacPlay-1.1.0.dmg`** from [Releases](https://github.com/GUTY345/MacPlay/releases/tag/v1.1.0).
2. Open the `.dmg` and drag **`MacPlay.app`** into your **Applications** folder.
3. On first launch, right-click `MacPlay.app` → **Open** (the build is ad-hoc signed, not notarized), or run:

```bash
xattr -cr /Applications/MacPlay.app
```

### Features

**Converter & Library**
- Drag & drop any decrypted `.ipa` to patch, re-sign, and install it into `~/Applications/IPA2Mac`.
- Launch games, inspect app info, open save folders, or deep-delete (app + folder link + sandbox container) from the Library grid.
- Input capability icons on Library cards: keyboard / gamepad / touch for Mac Native (from catalog metadata), touch + gamepad for iOS.

**Per-App Settings** — right-click any game → **Settings…**

| Setting | What it does |
| :--- | :--- |
| **Device Spoof** | Emulate iPad profiles from iPad Air (M1) to iPad Pro (M5), with custom CPU cores and RAM. Spoof library is bundled and installed automatically. |
| **Frame Generation** | Toggle frame generation on/off per app (written to the app's `environment.txt`). |
| **Performance Presets** | Balanced or Performance (render scale, low textures/shadows/grass, game quality). |
| **Frame Limit** | Per-app frame cap (or off). |
| **Metal HUD Override** | Follow Settings / On / Off per app. |

**Performance & Store**
- **Thermal-Aware Performance Mode:** applies low-overhead Metal runtime flags tuned to your Mac's `thermalState`, plus an optional Metal FPS HUD.
- **MacPlay Store:** browse apps from a JSON repository URL, or paste a direct `.ipa` / GoFile (`gofile.io/d/…`) link to download, convert, and install (https only), with a progress bar and pause / resume / cancel controls.
- **Sandbox & Entitlements:** toggle sandbox, network, user-selected files/folders, Bluetooth/USB controllers, microphone, and iPad mode.

**Localization**
- Full **English** and **ไทย (Thai)** UI, with auto system-language detection or manual switching in Settings.

### What's new in 1.1.0

- **GoFile downloads:** paste a `gofile.io/d/…` link (single file, or a folder with one `.ipa`/`.dmg`) into the Store or direct-URL loader.
- **Store progress card:** percentage bar with pause / resume and cancel controls.
- **Store fixes:** relative badports.com download links resolve correctly; HTML entities in titles render properly.
- **Library input icons:** keyboard / gamepad / touch for Mac Native (catalog metadata), touch + gamepad for iOS.

### What's new in 1.0.0

- First stable **1.0.0** release.
- **Per-App Settings** modal replaces the old Keyboard & Device Spoof menu (keyboard/mouse mapping removed).
- Added **Frame Generation** toggle per app.
- Added **Performance preset**, per-app **frame limit**, and **Metal HUD override**.
- **MacPlay Store** enabled (JSON repository URL or direct `.ipa` URL).
- **CPU spoof library** (`IPA2MacSpoof.dylib`) bundled in the app and installed automatically on launch.
- Complete **English / Thai** localization across all screens.
- Security hardening: sandbox container paths are sanitized (bundle ID validation) and downloads require **https**.

### Support the project

<p align="center">
  <img src="support-qr.jpg" alt="Thai QR Payment — support MacPlay development" width="280">
  <br>
  <strong>PromptPay / Thai QR Payment</strong> — accepts all Thai banks<br>
  Scan with your banking app to send any amount. Thank you!
</p>

### Disclaimer

MacPlay is provided as-is for personal use with your own legally obtained, decrypted `.ipa` files. Always back up your game data and saves.

---

## ภาษาไทย

### ดาวน์โหลด

| เวอร์ชัน | ตัวติดตั้ง | หมายเหตุ |
| :--- | :--- | :--- |
| **v1.1.0** (ล่าสุด) | [**MacPlay-1.1.0.dmg**](https://github.com/GUTY345/MacPlay/releases/download/v1.1.0/MacPlay-1.1.0.dmg) | Apple Silicon · เซ็นชื่อแบบ ad-hoc |
| v1.0.0 | [MacPlay-1.0.0.dmg](https://github.com/GUTY345/MacPlay/releases/download/v1.0.0/MacPlay-1.0.0.dmg) | Apple Silicon · เซ็นชื่อแบบ ad-hoc |

ดู build ทั้งหมดได้ที่หน้า [Releases](https://github.com/GUTY345/MacPlay/releases)

> **หมายเหตุ:** Repository นี้แจกจ่าย **เฉพาะตัวติดตั้ง (Release builds)** เท่านั้น ไม่มีการเผยแพร่ source code

### ความต้องการของระบบ

| | |
| :--- | :--- |
| **Mac** | Apple Silicon (`arm64` — M1 ขึ้นไป) |
| **ระบบปฏิบัติการ** | macOS 26.0 ขึ้นไป |
| **ไฟล์นำเข้า** | ไฟล์ `.ipa` ที่ถอดรหัสแล้ว (ไม่รองรับไฟล์ที่ติด FairPlay จาก App Store) |

### วิธีติดตั้ง

1. ดาวน์โหลด **`MacPlay-1.1.0.dmg`** จากหน้า [Releases](https://github.com/GUTY345/MacPlay/releases/tag/v1.1.0)
2. เปิดไฟล์ `.dmg` แล้วลาก **`MacPlay.app`** ไปวางในโฟลเดอร์ **Applications**
3. เปิดครั้งแรกให้คลิกขวาที่ `MacPlay.app` → **Open** (build นี้เซ็นชื่อแบบ ad-hoc ยังไม่ notarize) หรือรันคำสั่ง:

```bash
xattr -cr /Applications/MacPlay.app
```

### ฟีเจอร์หลัก

**แปลงไฟล์และคลังเกม**
- ลากไฟล์ `.ipa` (ที่ถอดรหัสแล้ว) มาวางเพื่อ patch, re-sign และติดตั้งลง `~/Applications/IPA2Mac` ได้ทันที
- เปิดเกม ดูข้อมูล เปิดโฟลเดอร์เซฟ หรือลบแบบลึก (ตัวแอพ + ลิงก์โฟลเดอร์ + sandbox container) ได้จากหน้าคลังเกม
- ไอคอนรองรับการควบคุมบนการ์ดในคลังเกม: คีย์บอร์ด / เกมแพด / ทัช สำหรับ Mac Native (ตาม metadata ของ catalog), ทัช + เกมแพด สำหรับ iOS

**ตั้งค่ารายแอพ** — คลิกขวาที่เกม → **ตั้งค่า…**

| การตั้งค่า | รายละเอียด |
| :--- | :--- |
| **Device Spoof** | จำลองรุ่น iPad ตั้งแต่ iPad Air (M1) ถึง iPad Pro (M5) ปรับจำนวน CPU cores และ RAM ได้ (มีไลบรารี spoof ในตัวและติดตั้งอัตโนมัติ) |
| **Frame Generation** | เปิด/ปิด frame generation รายแอพ (เขียนลง `environment.txt` ของแอพ) |
| **Performance Presets** | โหมดสมดุล หรือ Performance (render scale, texture/shadow/grass ต่ำ, game quality) |
| **Frame Limit** | กำหนด frame cap รายแอพ (หรือปิด) |
| **Metal HUD Override** | ตามค่าตั้งค่า / เปิด / ปิด แยกตามแอพ |

**ประสิทธิภาพและ Store**
- **Performance Mode (ปรับตามความร้อน):** ปรับ Metal runtime flags ให้เหมาะกับ `thermalState` ของเครื่อง พร้อมตัวเลือกเปิด Metal HUD (FPS)
- **Store:** เลือกรายการแอพจากลิงก์ JSON repository หรือวางลิงก์ `.ipa` / GoFile (`gofile.io/d/…`) โดยตรงเพื่อดาวน์โหลด แปลง และติดตั้ง (รองรับเฉพาะ https) พร้อมหลอดความคืบหน้าและปุ่มหยุดชั่วคราว / เล่นต่อ / ยกเลิก
- **Sandbox & Entitlements:** เปิด/ปิด sandbox, อินเทอร์เน็ต, การเลือกไฟล์/โฟลเดอร์, คอนโทรลเลอร์ Bluetooth/USB, ไมโครโฟน และโหมด iPad

**หลายภาษา**
- รองรับ **English** และ **ไทย** ครบทั้ง UI ตรวจจับภาษาจากเครื่องอัตโนมัติ หรือเลือกเองได้ในหน้าตั้งค่า

### มีอะไรใหม่ใน 1.1.0

- **รองรับลิงก์ GoFile:** วางลิงก์ `gofile.io/d/…` (ไฟล์เดี่ยว หรือโฟลเดอร์ที่มี `.ipa`/`.dmg` เดียว) ในช่องโหลดของ Store หรือ URL ตรง
- **การ์ดความคืบหน้าการดาวน์โหลดใน Store:** หลอดเปอร์เซ็นต์ พร้อมปุ่มหยุดชั่วคราว / เล่นต่อ / ยกเลิก
- **แก้บั๊ก Store:** ลิงก์ดาวน์โหลดแบบ relative ของ badports.com ใช้งานได้ถูกต้อง และชื่อเกมแสดง HTML entity ถูกต้อง
- **ไอคอนรองรับการควบคุมในคลังเกม:** คีย์บอร์ด / เกมแพด / ทัช สำหรับ Mac Native (ตาม metadata ของ catalog), ทัช + เกมแพด สำหรับ iOS

### มีอะไรใหม่ใน 1.0.0

- เปิดตัวเวอร์ชัน stable **1.0.0** อย่างเป็นทางการ
- **หน้าต่างตั้งค่ารายแอพ (Settings modal)** แทนเมนู Keyboard & Device Spoof เดิม (นำฟีเจอร์ keyboard/mouse mapping ออก)
- เพิ่ม **Frame Generation** เปิด/ปิดได้รายแอพ
- เพิ่ม **Performance presets** (สมดุล / Performance), **frame limit** และ **Metal HUD override** รายแอพ
- เปิดใช้งาน **MacPlay Store** (JSON repository URL หรือลิงก์ `.ipa` โดยตรง)
- **ไลบรารี CPU spoof** (`IPA2MacSpoof.dylib`) อยู่ในตัวแอพและติดตั้งอัตโนมัติตอนเปิดเกม
- แปลข้อความ **English / ไทย** ครบทุกหน้าจอ
- เพิ่มความปลอดภัย: ตรวจสอบ bundle ID ก่อนสร้าง path ใน sandbox container และบังคับดาวน์โหลดผ่าน **https**

### สนับสนุนการพัฒนา

<p align="center">
  <img src="support-qr.jpg" alt="Thai QR Payment — สนับสนุนการพัฒนา MacPlay" width="280">
  <br>
  <strong>PromptPay / Thai QR Payment</strong> — รองรับทุกธนาคารในไทย<br>
  สแกนด้วยแอปธนาคารเพื่อโอนตามจำนวนที่ต้องการ ขอบคุณครับ!
</p>

### ข้อควรระวัง

MacPlay จัดทำขึ้นเพื่อใช้งานส่วนตัวกับไฟล์ `.ipa` ที่คุณมีสิทธิ์ใช้งานอย่างถูกต้องเท่านั้น กรุณาสำรองข้อมูลเกมและไฟล์เซฟไว้เสมอ
