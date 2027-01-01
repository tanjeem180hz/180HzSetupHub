![180Hz Setup Hub](docs/BrandArtwork.png)

# 🖥️ 180Hz Setup Hub

![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows)
![Version](https://img.shields.io/badge/version-2.5.8-brightgreen?style=flat-square)

**180Hz Setup Hub** is a one-click Windows setup tool: pick the apps and tools you want, and it downloads and installs them for you — perfect for a fresh Windows install. *Only for Windows users.*

[![Download 180Hz Setup Hub](https://img.shields.io/badge/⬇_Download_Setup_Hub-Installer-2ea44f?style=for-the-badge)](https://raw.githubusercontent.com/tanjeem180hz/180HzSetupHub/main/installer/180HzSetupHubSetup.exe)

> **Latest version: v2.5.8** — Download the installer above, or use the PowerShell one-liner below.

---

## ⚡ Quick Install (PowerShell)

Open **PowerShell** and run:

```powershell
irm https://raw.githubusercontent.com/tanjeem180hz/180HzSetupHub/main/scripts/install.ps1 | iex
```

This downloads the latest Setup Hub, installs it, and creates shortcuts.

---

## ✨ Features

- **One-click app installs** — Choose from a curated catalog and install everything in one go
- **Apps download on demand** — No bundled bloat; each app is fetched when you install it
- **Fast & reliable installs** — Improved download and install pipeline
- **Automatic updates** — Setup Hub checks for new versions and prompts you to update
- **Clean, modern UI** — Simple setup flow for fresh Windows machines

---

## 📥 Installation

**Option 1 — Installer (recommended):**

1. Click the **Download** button above to get **180HzSetupHubSetup.exe**
2. Run it — if Windows SmartScreen appears: **More info → Run anyway**
3. Finish the wizard and launch Setup Hub

**Option 2 — PowerShell:** use the one-liner above.

**Option 3 — Portable:** download **180HzSetupHub.exe** and run it directly, no install needed:
https://github.com/tanjeem180hz/180HzSetupHub/releases/latest/download/180HzSetupHub.exe

**SHA256 (v2.5.8):**
- `180HzSetupHub.exe`: `E86071C2555AD00C4BC70DCD2EEC2300A942AB4DE115EFA75FFB6AECEB414D26`
- `180HzSetupHubSetup.exe`: `E4EAEEF8C576B3D0DC43F6E7C0D4699222446111A00DE61123BECC63A119B00F`

---

## 🚀 How to Use

1. Launch **180Hz Setup Hub**
2. Browse the catalog and tick the apps/tools you want
3. Click install and let Setup Hub download and set everything up
4. Restart if prompted, and your PC is ready

---

## 💻 System Requirements

- Windows 10 / 11 (64-bit)
- Internet connection (apps download on demand)
- Administrator permission for installing apps

---

## 📝 Changelog

### v2.5.8 (latest)
- Fixed portable app download (HTTP 404) — fresh install and self-update work again
- Portable and installer published as release assets and in the repo
- SHA256 verification for downloads

### v2.5.7
- Fixed app update not prompting (version check + download)
- Removed bundled apps; apps now download on demand
- Faster, more reliable installs

---

## 💬 Support

- 🐛 Found a bug or have a request? Open an [Issue](https://github.com/tanjeem180hz/180HzSetupHub/issues)
- 💡 Questions and ideas are welcome in [Discussions](https://github.com/tanjeem180hz/180HzSetupHub/discussions)

---

Developed by **180 Hz**
