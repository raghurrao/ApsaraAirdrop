<p align="center">
  <img src="docs/images/app-icon.png" alt="ApsaraAirdrop Icon" width="96" />
</p>

<h1 align="center">ApsaraAirdrop</h1>

<p align="center">
  <strong>Seamless AirDrop-style photo, 4K video, audio & file transfers between iPhone and Windows — over your local Wi-Fi.</strong><br/>
  No cloud uploads. No cables. No iPhone app install required.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0a84ff?style=flat-square" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/iPhone-iOS%20Safari%20%2B%20Shortcuts-38bdf8?style=flat-square" alt="iOS Safari" />
  <img src="https://img.shields.io/badge/Transfer-Local%20Wi--Fi%20Only-30d158?style=flat-square" alt="Local Wi-Fi" />
  <img src="https://img.shields.io/badge/App-Standalone%20EXE-6e7681?style=flat-square" alt="Standalone EXE" />
</p>

<p align="center">
  <img src="docs/images/hero-banner.jpg" alt="ApsaraAirdrop — Wireless iPhone to Windows File Transfer" width="100%" />
</p>

---

## Why ApsaraAirdrop?

Apple's native **AirDrop** relies on a proprietary Wi-Fi Direct protocol called **AWDL** (Apple Wireless Direct Link), which standard Windows Wi-Fi adapters and drivers do not support. As a result, moving photos, 4K videos, or documents from an iPhone to a Windows PC usually forces you to use slow cloud services, messaging apps that compress images, or USB cables.

**ApsaraAirdrop** solves this cleanly on your local Wi-Fi network:
- **Zero app install on iPhone** — just point the iPhone Camera at the QR code on Windows.
- **Full original quality** — streams HEIC/JPG photos, 4K MOV/MP4 videos, audio, and any files directly to disk with zero compression.
- **100% private & offline** — nothing ever leaves your home or office Wi-Fi router.
- **Two-way sharing** — send files and clipboard text in **both directions** (iPhone ↔ Windows).
- **Optional iPhone Share Sheet integration** — set up a 2-minute Apple Shortcut to get **Share → Send to Windows** right inside the iPhone **Photos** and **Files** apps.

---

## How It Works

<p align="center">
  <img src="docs/images/how-it-works.jpg" alt="3-Step Transfer Flow: Launch on PC, Scan QR Code, Instant Transfer" width="100%" />
</p>

1. **Launch on Windows** — Open `dist\ApsaraAirdrop.exe` (or `Start ApsaraAirdrop.bat`). A glowing radar screen and scannable QR code appear instantly.
2. **Scan the QR Code** — Open the **iPhone Camera** (on the same Wi-Fi network) and tap the Safari banner. Your access token is saved automatically so you don't need to re-scan every time.
3. **Instant Transfer** — Tap **Send Photos & Videos**, **Send Files**, or **Take Photo**. Files stream straight to your Windows folder at full Wi-Fi speed with live progress bars on both screens.

---

## Interface Showcase

### Windows Desktop App
Modern dark glassmorphic interface with a live AirDrop radar, built-in QR code generator, smart Wi-Fi adapter detection, firewall helper, transfer feed with photo thumbnails, drag-and-drop **Send to iPhone** tray, **Clipboard** beam, **iPhone Shortcut** setup guide, and **Settings**.

<p align="center">
  <img src="docs/images/desktop-ui.png" alt="ApsaraAirdrop Windows Desktop UI" width="100%" />
</p>

### iPhone Safari Mobile UI
Designed specifically for one-handed iOS Safari use (with safe-area inset support and **Add to Home Screen** web app mode). Pick multiple full-quality photos/videos, browse the iOS Files app, snap a photo directly, download files sent from Windows, or beam clipboard links.

<p align="center">
  <img src="docs/images/mobile-ui.png" alt="ApsaraAirdrop iPhone Safari Mobile UI" width="380" />
</p>

---

## Key Features

| Feature | Description |
| :--- | :--- |
| **Instant QR Pairing** | Zero-dependency built-in ISO/IEC 18004 QR encoder (`windrop/qr.py`) displays a crisp, high-contrast QR code right in the desktop window. |
| **4K Video & Large File Streaming** | Streams raw binary uploads straight to disk in **1 MB chunks** using atomic `.part` temporary files — zero RAM bloat and no corrupted partial files. |
| **AirDrop Accept / Decline Prompt** | Toggle **Ask first** to require manual approval on Windows before incoming files are saved, or keep **Auto-accept** enabled for trusted personal use. |
| **Smart Folder Sorting** | Automatically organizes incoming transfers into `Photos`, `Videos`, `Audio`, `Documents`, and `Other` subfolders (can be toggled off to save flat). |
| **Duplicate Filename Safety** | Never overwrites existing files — automatically renames collisions to `IMG_0001 (1).JPG`, `IMG_0001 (2).JPG`, etc. |
| **Two-Way Transfer (Windows → iPhone)** | Drag and drop files into the **Send to iPhone** tab (or use the native file picker) and they appear immediately in **From Windows PC** on your iPhone. |
| **Shared Clipboard** | Beam URLs, OTP codes, notes, or addresses instantaneously between your iPhone and Windows PC in real time via Server-Sent Events (SSE). |
| **iPhone Share Sheet Shortcut** | Built-in `/api/upload` multipart endpoint works directly with Apple Shortcuts for native **Share → Send to Windows** transfers. |
| **Smart Wi-Fi Adapter Detection** | Automatically selects your physical **Wi-Fi / Ethernet** IP (`192.168.x.x`) and ignores VPN/virtual adapters like **Cloudflare WARP**, **WSL**, or **Docker**. |
| **One-Click Firewall Helper** | Detects whether Windows Firewall allows the transfer port and adds the inbound TCP rule with a single UAC prompt. |
| **Optional HEIC → JPG Conversion** | Keeps original HEIC photos losslessly and optionally saves a JPG copy when `pillow-heif` is installed. |
| **LAN Security & Privacy** | Protects LAN endpoints with an access token embedded in the QR code while locking all desktop control APIs (`/api/desktop/*`) strictly to `127.0.0.1`. |
| **Standalone Windows `.exe`** | Ships as a single **~24 MB** executable (`dist\ApsaraAirdrop.exe`) with a custom embedded multi-resolution icon — no Python install needed to run. |

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph iPhone["iPhone (Same Wi-Fi)"]
        CAM["Camera App\n(QR Scan)"]
        SAF["iOS Safari UI\n(mobile.html / .js)"]
        SC["Apple Shortcut\n(Share Sheet)"]
    end

    subgraph Win["Windows PC — ApsaraAirdrop"]
        SRV["Threaded Flask Server\n(0.0.0.0:8765)"]
        AUTH["Token Guard &\nAccept/Decline Queue"]
        SSE["Real-Time SSE Bus\n(Progress & Clipboard)"]
        STORE["Atomic Stream Writer\n+ Subfolder Sorter"]
        DB["SQLite History\n(history.db)"]
        UI["Desktop Window\n(pywebview / Edge WebView2)"]
        DISK["Downloads\\ApsaraAirdrop\\\nPhotos | Videos | Audio | Documents"]
    end

    CAM -->|"Opens URL + token"| SAF
    SAF -->|"Raw binary stream\nPOST /api/upload/raw"| SRV
    SC -->|"Multipart form\nPOST /api/upload"| SRV
    SRV --> AUTH --> STORE --> DISK
    STORE --> DB
    SRV <--> SSE <--> UI
    UI -->|"Shared files & clipboard\n(localhost only)"| SRV
    SRV -->|"One-tap download\nGET /api/shared/<id>"| SAF
```

---

## Quick Start Guide

### Option 1: Standalone Executable (Recommended)
1. Double-click **`dist\ApsaraAirdrop.exe`**.
   - You can also pin it to your **Taskbar** or create a **Desktop shortcut**.
2. Make sure your **iPhone** and **Windows PC** are connected to the **same Wi-Fi network**.
3. If the sidebar shows **Allow Firewall** (amber badge), click it once and approve the Windows UAC prompt so your iPhone can reach TCP port `8765`.
4. Point your **iPhone Camera** at the QR code → tap the Safari notification banner.
5. Start sending photos, videos, and files!

### Option 2: Run from Python Source
```powershell
pip install -r requirements.txt
python main.py
```
Or simply double-click **`Start ApsaraAirdrop.bat`**.

### Useful Command-Line Options
```text
python main.py [--browser] [--port 8765] [--save-dir "D:\MyDrops"] [--no-token]
```
| Flag | Purpose |
| :--- | :--- |
| `--browser` | Opens the desktop UI in Edge/Chrome app mode instead of `pywebview`. |
| `--port <num>` | Sets the preferred TCP port (default `8765`; auto-selects next free port if busy). |
| `--save-dir <path>` | Overrides the folder where received files are saved. |
| `--no-token` | Disables access-token verification on your local Wi-Fi. |

---

## Saved Folder Organization

By default, incoming files are saved and organized automatically at:

```text
%USERPROFILE%\Downloads\ApsaraAirdrop\
├── Photos\       # .jpg, .jpeg, .png, .heic, .heif, .webp, .gif, .dng, .raw, ...
├── Videos\       # .mov, .mp4, .m4v, .mkv, .avi, .webm, .3gp, ...
├── Audio\        # .mp3, .m4a, .wav, .aac, .flac, .ogg, ...
├── Documents\    # .pdf, .docx, .xlsx, .pptx, .txt, .csv, .zip, ...
└── Other\        # Any other file type
```

You can change the destination folder or turn off subfolder sorting at any time inside the app.

---

## Bonus: Add "Send to Windows" to Your iPhone Share Sheet

Want to send photos directly from the **Photos** app without opening Safari?

1. Open the **iPhone Shortcut** tab inside ApsaraAirdrop on Windows.
2. On your iPhone, open the **Shortcuts** app → tap **+** → rename it **Send to Windows**.
3. Tap **(i)** at the bottom → enable **Show in Share Sheet** → allow *Images, Media, and Files*.
4. Add **Repeat with Each** (*Shortcut Input*).
5. Inside the loop, add **Get Contents of URL**:
   - **URL**: Copy directly from ApsaraAirdrop's **iPhone Shortcut** tab (e.g. `http://192.168.x.x:8765/api/upload`)
   - **Method**: `POST`
   - **Headers**: Copy `X-ApsaraAirdrop-Token: <your-token>` from the tab
   - **Request Body**: `Form` → add field **`file`** (type: *File*) → set value to **Repeat Item**
6. *(Optional)* Add **Show Notification** → *"Sent to Windows!"* after the loop.

Now select any photos or videos in **Photos** → tap **Share** → tap **Send to Windows**!

> **Tip:** In Safari, you can also tap **Share → Add to Home Screen** on the connected ApsaraAirdrop page to install it as a sleek one-tap icon on your iPhone.

---

## Security & Privacy Model

- **Local-only networking** — Transfers move strictly over your local LAN. No external servers, telemetry, or cloud relays are used.
- **Access Token Protection** — A random token is persisted in `%LOCALAPPDATA%\ApsaraAirdrop\config.json` and embedded into the QR code URL. Devices without the token receive `401 Unauthorized`. You can regenerate the token at any time in **Settings**.
- **Localhost-only Desktop API** — All management routes (`/api/desktop/*`, settings, folder opener, Accept/Decline responses, and QR generation) reject non-localhost requests with `403 Forbidden`.
- **Safe Filenames & Atomic Writes** — Incoming filenames are sanitized against directory traversal (`../`), Windows reserved device names (`CON`, `NUL`, etc.), and invalid characters, and streamed to `.part` files before atomic rename.

---

## Building `dist\ApsaraAirdrop.exe` Yourself

If you modify the code or icon and want to rebuild the standalone executable:

1. Ensure PyInstaller is installed: `pip install pyinstaller`
2. Double-click **`Build EXE.bat`**
3. Your freshly built single-file executable will be generated at **`dist\ApsaraAirdrop.exe`** with the embedded multi-resolution icon (`windrop/icons/windrop.ico`).

### Optional: Automatic HEIC → JPG Photo Conversion
```powershell
pip install pillow-heif
```
Once installed, toggle **Auto-convert HEIC photos to JPG** in **Settings** (keeps the original `.HEIC` file and saves an extra `.JPG` copy alongside it). Alternatively, set your iPhone camera to **Settings → Camera → Formats → Most Compatible**.

---

## Project Structure

```text
011 Airdrop/
├── main.py                      # Application entry point & CLI flags
├── Start ApsaraAirdrop.bat      # One-click Python launcher (no console window)
├── Build EXE.bat                # PyInstaller script to build dist\ApsaraAirdrop.exe
├── requirements.txt             # Runtime dependencies (Flask, Pillow, pywebview)
├── docs/images/                 # Hero banner, infographic, icon & real UI screenshots
├── tests/
│   └── test_windrop.py          # Automated tests (QR, storage, security, API flows)
├── dist/
│   └── ApsaraAirdrop.exe        # Standalone built Windows executable
└── windrop/
    ├── __init__.py              # App metadata & version
    ├── config.py                # Persistent JSON config manager
    ├── paths.py                 # Source & PyInstaller --onefile resource path helper
    ├── network.py               # Smart LAN IP selector (skips VPN/WARP) & firewall helper
    ├── qr.py                    # Zero-dependency ISO/IEC 18004 QR encoder (SVG + PNG)
    ├── storage.py               # Safe streaming writer, subfolder sorter & SQLite history
    ├── server.py                # Flask HTTP server, SSE event bus & approval queue
    ├── desktop.py               # Native pywebview window launcher + browser fallback
    ├── icons/                   # Multi-resolution .ico & .png app icons
    └── static/
        ├── desktop.html / .css / .js   # Windows desktop AirDrop UI
        └── mobile.html  / .css / .js   # iPhone Safari AirDrop UI
```

---

## Troubleshooting

| Issue | Solution |
| :--- | :--- |
| **iPhone cannot open the QR URL** | Ensure both devices are on the **same Wi-Fi** (not cellular or a guest network with client isolation). Click **Allow Firewall** in ApsaraAirdrop to open TCP port `8765`. |
| **Wrong IP shown because of VPN / WARP** | ApsaraAirdrop automatically ignores virtual adapters (like Cloudflare WARP). If you still need a different adapter, select it manually under **Settings → Network Interface**. |
| **Windows Explorer shows an old cached icon** | Press `F5` in Explorer or restart `explorer.exe` after moving/copying `ApsaraAirdrop.exe`. |
| **Want JPG instead of HEIC photos** | Either install `pillow-heif` and enable **Auto-convert HEIC photos to JPG** in Settings, or switch iPhone **Settings → Camera → Formats → Most Compatible**. |
| **Large 4K videos seem slow** | Use a **5 GHz Wi-Fi** network and keep your iPhone screen awake until the transfer bar completes. |

---

## Running Automated Tests

```powershell
python -m unittest tests/test_windrop.py -v
```
Tests cover ISO/IEC 18004 QR encoding & Reed-Solomon syndromes, filename sanitization, duplicate renaming, subfolder sorting, physical LAN adapter selection, localhost security boundaries, raw & multipart uploads, Accept/Decline approval flow, Windows → iPhone sharing, and clipboard sync.
