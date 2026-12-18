<p align="center">
  <img src="assets/aidm-pro-banner.jpg" alt="Alien Internet Download Manager (AIDM) Pro Banner" width="100%" />
</p>

<h1 align="center">Alien Internet Download Manager (AIDM) — Pro Edition</h1>

<p align="center">
  <strong>64-Segment HTTP/HTTPS Accelerator &nbsp;•&nbsp; Full BitTorrent &amp; Magnet Client &nbsp;•&nbsp; Chrome Auto-Catch &nbsp;•&nbsp; 100% Portable Offline</strong>
</p>

<p align="center">
  <a href="https://github.com/alien-software-development/AIDM-Releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/alien-software-development/AIDM-Releases?style=for-the-badge&label=Latest%20Release&color=0EA5E9" alt="Latest Release" />
  </a>
  <a href="https://github.com/alien-software-development/AIDM-Releases/releases">
    <img src="https://img.shields.io/github/downloads/alien-software-development/AIDM-Releases/total?style=for-the-badge&label=Total%20Downloads&color=10B981" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-2563EB?style=for-the-badge&logo=windows" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Connections-64%20MAX%20Default-38BDF8?style=for-the-badge" alt="64 Max Connections" />
  <img src="https://img.shields.io/badge/License-30--Day%20Free%20Trial-8B5CF6?style=for-the-badge" alt="30-Day Trial" />
</p>

---

## Direct Downloads (v1.0.0 — Windows x64)

<p align="center">
  <a href="https://github.com/alien-software-development/AIDM-Releases/releases/download/v1.0.0/AIDM-Pro-Setup-v1.0.0.exe">
    <img src="https://img.shields.io/badge/Download%20Pro%20Installer-.EXE%20(132.32%20MB)-0EA5E9?style=for-the-badge&logo=windows11&logoColor=white" alt="Download Pro Installer" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/alien-software-development/AIDM-Releases/releases/latest/download/AIDM-Pro-win-x64-portable.zip">
    <img src="https://img.shields.io/badge/Download%20Portable%20Offline-.ZIP%20(63.98%20MB)-10B981?style=for-the-badge&logo=files&logoColor=white" alt="Download Portable ZIP" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/alien-software-development/AIDM-Releases/releases">
    <img src="https://img.shields.io/badge/All%20Releases-Archive-334155?style=for-the-badge&logo=github" alt="All Releases" />
  </a>
</p>

### Choose Your Edition

| Option | Package | Size | Best For | Direct Download |
| :--- | :--- | :--- | :--- | :--- |
| **Pro Windows Installer** | `AIDM-Pro-Setup-v1.0.0.exe` | `132.32 MB` | Full setup with Desktop & Start Menu shortcuts, `aidm://` protocol, auto-startup option & Uninstaller | [**Download Installer**](https://github.com/alien-software-development/AIDM-Releases/releases/download/v1.0.0/AIDM-Pro-Setup-v1.0.0.exe) |
| **Portable Offline Edition** | `AIDM-Pro-win-x64-portable.zip` | `63.98 MB` | Zero installation — extract anywhere & run `AIDM-Pro.exe` directly offline (USB / portable) | [**Download Portable ZIP**](https://github.com/alien-software-development/AIDM-Releases/releases/latest/download/AIDM-Pro-win-x64-portable.zip) |

> **No external runtime required:** Both editions are 100% self-contained for Windows 10 / 11 (x64) and include a **30-Day Free Trial** out of the box (no internet needed to run offline).

### SHA-256 Verification Checksums

| File | SHA-256 |
| :--- | :--- |
| `AIDM-Pro-Setup-v1.0.0.exe` | `c79a4eebab413700e834860704c154ce603246f9ddd4e3aa9fe02ef0af2788a6` |
| `AIDM-Pro-win-x64-portable.zip` | `e9e2a9792408c73ab4372149068f0ed21928e1ab87ac3a4261dd8d4aff13e70a` |

---

## Automatic Chrome / Edge / Brave Download Setup

AIDM includes the **`browser-extension/`** folder inside every install and portable ZIP so Chrome, Microsoft Edge, Brave, Opera, and Vivaldi automatically hand off downloads to AIDM's 64-segment accelerator.

- **Video Tutorial**: [`assets/how-to-install-browser-extension.mp4`](https://github.com/alien-software-development/AIDM-Releases/raw/main/assets/how-to-install-browser-extension.mp4)

### 4-Step Setup (Takes 30 Seconds)
1. Launch **AIDM Pro** and click **`Chrome Ext`** in the Title Bar → **`Copy & Open Folder`**.
2. Open **`chrome://extensions`** in Google Chrome (or `edge://extensions` / `brave://extensions`).
3. Turn **ON** **Developer mode** (top-right toggle).
4. Click **`Load unpacked`** and select the **`browser-extension`** folder — verify the extension popup shows **Online**.

---

## Pro Features

### High-Speed Download & Torrent Engines
- **64-Segment HTTP/HTTPS Accelerator (Default: 64 MAX)**: Automatic `Accept-Ranges` probing, dynamic **work-stealing segment splitting**, 256 KB I/O buffers, `TCP_NODELAY`, pause/resume (`.aidm.part`), automatic retries, custom headers/cookies, proxy support, and SHA-256 / SHA-1 / MD5 verification.
- **Full BitTorrent & Magnet Client**: `.torrent` files and `magnet:` links with **DHT**, **PEX**, **Local Peer Discovery (LSD)**, selective file downloads, **Sequential Streaming Mode**, live peer list, and target seed-ratio auto-stop.
- **Live Bandwidth & Speed Control**: Throttle global or per-task download/upload speed in real time (`Unlimited`, `512 KB/s`, `1 MB/s`, `2 MB/s`, `5 MB/s`, `10 MB/s`, `25 MB/s`, or custom `KB/s`) without restarting transfers.
- **Batch / Site Grabber**: Expand numeric patterns (`https://host/file_[01-10].zip`) and queue bulk HTTP or Magnet links in one step.

### Pro Desktop UI & Background Experience
- **Pro Title Bar & Live KPI Dashboard**: Sleek dark `Segoe UI Variable` UI with slim dark scrollbars, live `↓ / ↑` telemetry, 4 real-time KPI cards, 64-segment visual block map, and live bandwidth sparkline graph.
- **Single-Task Pro Details Window**: Dedicated per-download window (`Details` / `Ctrl+I` or auto-open on start) featuring a live task speed chart, 64-segment breakdown, live speed & connection controls, and per-task post-completion actions.
- **Pro Windows Taskbar & System Tray**: Live taskbar progress bar, dynamic active-count badge overlay, thumbnail toolbar buttons (**New Download**, **Resume All**, **Pause All**, **Open Downloads Folder**), Windows Jump List, dark System Tray menu, and continuous background downloading when closed to tray (while Minimize keeps AIDM on the Taskbar).
- **Smart Automation**: Default save path to Windows **`Downloads`** with optional category subfolders, **Floating Drop Basket**, **Clipboard Auto-Catch**, wake-lock while downloading, **Post-Task Power Actions** (`Sleep`, `Hibernate`, `Shutdown PC`, `Exit AIDM`), and **Automatic GitHub Updates**.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + N` | Add HTTP/HTTPS Download (auto-fills clipboard link) |
| `Ctrl + T` | Add Torrent or Magnet Link |
| `Ctrl + I` | Open Single-Task Pro Details Window |
| `Ctrl + ,` | Open Pro Settings |
| `F1` | Open About & Developer Info |
| `Delete` | Remove selected download |

---

## System Requirements
- **OS**: Windows 10 / Windows 11 (64-bit `x64`)
- **Dependencies**: None required (fully self-contained offline build)
- **Disk Space**: ~150 MB

---

## Developer, Pro Licenses & Support

- **Developer**: **Alien Software Development**
- **WhatsApp (Pro License Keys & Support)**: **+8801710978997 (WhatsApp)** — [**Chat on WhatsApp**](https://wa.me/8801710978997)
- **GitHub**: [https://github.com/alien-software-development](https://github.com/alien-software-development)

---

<p align="center">
  <em>Engineered with precision by <strong>Alien Software Development</strong>.</em>
</p>
