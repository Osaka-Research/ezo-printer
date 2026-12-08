# EZO Printer

**Open-source Android app for printing 5 cm × 2 cm product, price, and name tags on 58mm Bluetooth thermal printers—direct ESC/POS over SPP with live preview, zero vendor SDKs, and zero internet permissions.**

[![Build APK](https://github.com/Osaka-Research/ezo-printer/actions/workflows/build.yml/badge.svg)](https://github.com/Osaka-Research/ezo-printer/actions/workflows/build.yml)
![Android MinSDK 21](https://img.shields.io/badge/Android-minSdk%2021%20%E2%86%92%2035-3DDC84?logo=android&logoColor=white)
![Kotlin 2.0](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)
[![GitHub Stars](https://img.shields.io/github/stars/Osaka-Research/ezo-printer?style=social)](https://github.com/Osaka-Research/ezo-printer/stargazers)

[Quick Start](#quick-start) · [Comparison](#why-ezo-printer) · [Features](#features) · [How It Works](#how-it-works) · [Templates & ESC/POS Reference](#templates--escpos-reference)

```mermaid
flowchart LR
    A["Tag Form + Optional Logo"] --> B["TagPreviewView (5:2 live canvas)"]
    A --> C["PrinterManager.buildTagJob()"]
    C --> D["EscPos.Builder (UTF-8 + GS v 0 raster)"]
    D --> E["Bluetooth RFCOMM Socket (SPP UUID)"]
    E --> F["58mm EZO Thermal Printer (384px max)"]
```

---

## Why EZO Printer

Most 58mm Bluetooth thermal printers ship with closed-source companion apps packed with ads, cloud sign-ins, or opaque native `.so` SDKs. **EZO Printer** replaces them with a small, auditable Kotlin codebase that speaks raw ESC/POS over standard Android Bluetooth Classic SPP.

| Capability | Typical Vendor Printer Apps | EZO Printer |
| :--- | :--- | :--- |
| **Network / Telemetry** | Often requires account or internet | **Offline-only** (no `INTERNET` permission) |
| **Printer Protocol** | Proprietary closed SDK blobs | **Pure-Kotlin ESC/POS** (`EscPos.kt`) |
| **Tag Layout Preview** | Guess-and-check test prints | **Live 5:2 (`5 cm × 2 cm`) WYSIWYG canvas** |
| **Logo Printing** | Vendor-specific image tools | **Any Android gallery image** → `GS v 0` 1-bit raster |
| **Device Lock-in** | Single brand / model | **Any bonded SPP printer** (auto-selects `EZO` / `58`) |
| **Build Footprint** | Heavy multi-module dependencies | **AndroidX + Material only**, `minSdk 21` to `targetSdk 35` |

---

## Features

- **Live 5 cm × 2 cm Tag Preview**: Custom `TagPreviewView` renders an aspect-locked `5:2` tag card in real time as you type, switch templates, or attach a logo.
- **4 Ready-to-Print Tag Templates**: Switch between **Product Tag**, **Price Label**, **Name Tag**, and **Custom** 3-line labels with template-aware input hints and automatic field hiding.
- **Automatic Raster Logo Thresholding**: Pick any image from your phone; `PrinterManager` scales it to fit `200 × 80` px (and `EscPos.bitmapBytes` caps bitmaps at 384 dots for 58mm thermal paper) and converts pixels to monochrome `GS v 0` ESC/POS bytes using luminance thresholding (`0.299R + 0.587G + 0.114B < 128`).
- **Auto-Selects Paired EZO / 58mm Printers**: Scans bonded Bluetooth devices and automatically selects the first device whose name matches `EZO` or `58` (case-insensitive), with a one-tap **Refresh** button.
- **Background Printing & Paper Feed**: Sends print jobs over RFCOMM (`00001101-0000-1000-8000-00805F9B34FB`) on a worker thread, appends a 4-line feed + partial cut after every tag, and includes a dedicated **FEED PAPER** (10-line feed) control.

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/Osaka-Research/ezo-printer.git
cd ezo-printer
```

### 2. Build the APK

Requires JDK 17 and the Android SDK (`compileSdk 35`).

```bash
chmod +x gradlew
./gradlew assembleDebug
```

> [!TIP]
> Pre-built `ezo-printer-debug` and `ezo-printer-release` APKs are also built automatically on every push to `main` via [GitHub Actions](https://github.com/Osaka-Research/ezo-printer/actions/workflows/build.yml).

### 3. Install, pair, and print

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

1. Pair your 58mm Bluetooth thermal printer in **Android Settings → Bluetooth**.
2. Open **EZO Printer** and grant Bluetooth permissions (`BLUETOOTH_CONNECT` / `BLUETOOTH_SCAN` on Android 12+).
3. Select your printer from the dropdown, pick a template, fill in your tag text (and optional logo), and tap **PRINT TAG**.

---

## How It Works

1. **Device Discovery (`MainActivity.kt`)**: Queries `BluetoothAdapter.bondedDevices`, populates the printer spinner, and pre-selects any device containing `EZO` or `58`.
2. **Live Preview (`TagPreviewView.kt`)**: Redraws a `500 × 200` aspect-ratio canvas whenever `line1`, `line2`, `line3`, `template`, or `logo` changes.
3. **Job Assembly (`PrinterManager.kt`)**: Formats the active `TagTemplate` with `EscPos.Builder`, initializes the printer (`ESC @`), sets tight line spacing (`24`) for 2 cm tags, emits UTF-8 text and optional `GS v 0` logo raster data, feeds 4 lines, and sends a partial cut (`GS V A 16`).
4. **Transport (`PrinterManager.connect` / `send`)**: Opens an RFCOMM socket using the standard Serial Port Profile UUID (`00001101-0000-1000-8000-00805F9B34FB`), flushes bytes on a background thread, waits `400 ms`, and closes the socket.

### Key Source Files

```text
app/src/main/java/com/osakaresearch/ezoprint/
├── MainActivity.kt      # UI bindings, runtime BT permissions, image picker, print thread
├── PrinterManager.kt    # RFCOMM SPP connection + tag job builders + logo scaling
├── EscPos.kt            # ESC/POS command constants, Builder, and GS v 0 raster encoder
├── TagTemplate.kt       # Enum defining PRODUCT, PRICE, NAME, and CUSTOM templates
└── TagPreviewView.kt    # Custom 5:2 aspect-ratio live preview View
```

---

## Templates & ESC/POS Reference

### Tag Templates (`TagTemplate.kt`)

| Template | Line 1 (Limit / Style) | Line 2 (Limit / Style) | Line 3 (Limit / Style) | Logo |
| :--- | :--- | :--- | :--- | :--- |
| **Product Tag** (`PRODUCT`) | Product Name (`24` chars, bold + 2× wide, left) | Price (`12` chars, bold + 2× wide/tall, left) | SKU / Barcode (`32` chars, spacing `20`, left) | Yes (centered, max `200×80`) |
| **Price Label** (`PRICE`) | Product Name (`24` chars, bold, centered) | Price (`12` chars, bold + 2× wide/tall, centered) | Note / Weight (`32` chars, centered) | No |
| **Name Tag** (`NAME`) | Name (`14` chars, bold + 2× wide/tall, centered) | Sub-title (`32` chars, centered) | Hidden in UI | No |
| **Custom** (`CUSTOM`) | Line 1 (`32` chars, bold, left) | Line 2 (`32` chars, regular, left) | Line 3 (`32` chars, regular, left) | No |

### ESC/POS Commands (`EscPos.kt`)

| Constant / Helper | Hex Sequence | Description |
| :--- | :--- | :--- |
| `INIT` | `1B 40` | Reset printer state (`ESC @`) |
| `ALIGN_LEFT` / `CENTER` / `RIGHT` | `1B 61 00` / `01` / `02` | Text and raster alignment |
| `BOLD_ON` / `BOLD_OFF` | `1B 45 01` / `00` | Emphasized text mode |
| `DOUBLE_ON` / `DOUBLE_OFF` | `1D 21 11` / `00` | 2× width + 2× height / reset |
| `WIDE_ON` / `TALL_ON` | `1D 21 10` / `01` | 2× width only / 2× height only |
| `lineSpacing(n)` | `1B 33 <n>` | Custom vertical dot spacing (`24` for tags, `20` for SKU) |
| `feedLines(n)` | `1B 64 <n>` | Feed `n` lines (`4` per tag, `10` for manual feed) |
| `CUT_PARTIAL` | `1D 56 41 10` | Partial paper cut (`GS V A 16`) |
| `bitmapBytes(bmp)` | `1D 76 30 00 ...` | `GS v 0` raster monochrome bitmap (max `384` px wide) |

### Android Permissions (`AndroidManifest.xml`)

| Permission | SDK Scope | Purpose |
| :--- | :--- | :--- |
| `BLUETOOTH`, `BLUETOOTH_ADMIN` | `maxSdkVersion="30"` | List and connect to paired printers on Android 11 and below |
| `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN` | Android 12+ | Connect to bonded thermal printers at runtime |
| `READ_MEDIA_IMAGES` | Android 13+ | Pick a logo bitmap from device media |
| `READ_EXTERNAL_STORAGE` | `maxSdkVersion="32"` | Pick a logo bitmap on Android 12 and below |

---

## Contributing

Issues and pull requests for additional tag sizes (e.g., 80mm paper), QR/barcode ESC/POS commands, or printer quirk fixes are welcome.

If this saved you from reverse-engineering thermal printer SDKs, consider starring the repo so others can find it.
