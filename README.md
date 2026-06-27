<div align="center">

# 🧠 DV Brain

### The AI-native life operating system, built on plain Markdown files.

[![Latest release](https://img.shields.io/github/v/release/mdeglatos/dv-brain-releases?label=latest&sort=semver&color=4f46e5)](https://github.com/mdeglatos/dv-brain-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mdeglatos/dv-brain-releases/total?color=22c55e)](https://github.com/mdeglatos/dv-brain-releases/releases)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555)](#-download)
[![Auto-update](https://img.shields.io/badge/updates-automatic-4f46e5)](#-automatic-updates)

### [⬇️ Download the latest version](https://github.com/mdeglatos/dv-brain-releases/releases/latest)

</div>

---

> **This repository hosts the official desktop builds and the auto-update feed for DV Brain.**
> It contains the installers and the signed `latest.json` update manifest only — the
> application source code lives in a separate, private repository.

DV Brain keeps your notes, tasks, and knowledge as ordinary Markdown files on your own
disk — fully local-first and yours to keep — while layering AI agents, structured views,
and optional collaborative workspaces on top.

## ⬇️ Download

Pick the installer for your system from the **[latest release](https://github.com/mdeglatos/dv-brain-releases/releases/latest)**:

| Platform | Download the file ending in… | Notes |
| --- | --- | --- |
| **Windows 10 / 11** (64‑bit) | `_x64-setup.exe` | Recommended installer — receives automatic updates |
| **macOS** — Apple Silicon (M1–M4) | `_aarch64.dmg` | |
| **macOS** — Intel | `_x64.dmg` | |
| **Linux** (x86‑64) | `_amd64.AppImage` | `chmod +x` then run — receives automatic updates |
| **Linux** (Debian/Ubuntu) | `_amd64.deb` | Alternative; update manually |

> On Windows, prefer the `-setup.exe`; on Linux, prefer the `.AppImage` — those are the
> builds wired for automatic updates.

## 🔓 First‑launch security prompt

DV Brain installers are **not** signed with a paid OS code‑signing certificate, so your
operating system shows a one‑time "unknown publisher" warning on first install. This is
expected — and every **update** is still cryptographically verified against a key pinned
inside the app.

- **Windows (SmartScreen):** click **More info → Run anyway**.
- **macOS (Gatekeeper):** **right‑click** the app → **Open** → **Open**.

## 🔄 Automatic updates

Once installed, DV Brain keeps itself up to date:

1. It checks this release feed on launch and periodically in the background.
2. When a newer version is available, an **"Update available"** prompt appears in the app.
3. One click **downloads, verifies, installs, and relaunches** — no manual reinstall.

Updates are signed with [minisign](https://jedisct1.github.io/minisign/) and verified
against the public key embedded in the app, so a build can only be installed if it was
produced by the official release pipeline.

## 💻 System requirements

| | |
| --- | --- |
| **Windows** | 10 or 11, 64‑bit |
| **macOS** | 12 (Monterey) or newer — Apple Silicon or Intel |
| **Linux** | x86‑64 with WebKitGTK 4.1 (e.g. Ubuntu 22.04+, Fedora 36+) |
| **Disk** | ~150 MB; no separate runtime required |

## 🛟 Support & feedback

Found a bug or have a request? **[Open an issue](https://github.com/mdeglatos/dv-brain-releases/issues)** in this repository.

## 📦 About this repository

- ✅ Official installers + the `latest.json` auto‑update feed.
- 🔒 Application source code is **private**; this repository is for distribution only.
- 🤖 Releases are built, signed, and published automatically by CI on every version tag.

## 📄 License

DV Brain is proprietary software. © 2026 Degla Ventures. All rights reserved.
The installers provided here are licensed for personal use of the application; the
source code is not included or licensed by this repository.

---

<div align="center">
Made by <a href="https://deglaventures.com">Degla Ventures</a>
</div>
