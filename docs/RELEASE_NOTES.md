## ✦ KiraTuber v0.2.0 — Major UI & Studio Frame Update (Windows & Linux)

Welcome to **KiraTuber v0.2.0** — the ultra-lightweight 2D Anime PNGTuber Broadcast Studio built with **Rust + Tauri v2** for **OBS Studio**, **Discord**, **YouTube**, and **Twitch**.

### 🆕 What's New in v0.2.0
- **🖼️ 4-Sided Broadcast Studio Layer Frame:** Completely redesigned desktop shell with bold 4-sided studio borders (top, bottom, left, and right broadcast stripes) framing the recessed `#stage` viewport while staying 100% pure for Chroma Key & transparent capture.
- **📐 Fixed-Left Responsive Resizable Panel:** The control deck is now cleanly anchored on the left with a draggable splitter, CSS Container Queries for smooth scaling across desktop, compact (`580×460`), and stacked portrait windows, plus a one-click drawer collapse button (`◫`).
- **🎥 OBS Borderless Mode + Optional Reminder Note:** Closing the panel (`H`) preserves a clean symmetrical 4-sided studio monitor frame while testing. Enable **Hide border for OBS** under **Stage & App → Application window** to make the border 100% invisible for OBS capture (and toggle **Show OBS note** anytime in settings).
- **🌐 English by Default:** Now launches in **English** out of the box, with full **Bahasa Indonesia** support selectable anytime under **Stage & App → Theme & language**.
- **✨ New KiraTuber Logo & Icon Suite:** Brand-new anime studio cat-ear headphones + sparkle star emblem embedded across the app header, Windows `.ico` / `.exe`, and Linux desktop bundles.

---

### 📥 Choose Your Download

#### 🪟 Windows (Windows 10 & Windows 11)
| Package | Filename | Notes |
| :--- | :--- | :--- |
| **Windows 64-bit Setup (Recommended)** | `KiraTuber_0.2.0_windows_x64-setup.exe` | Lightweight 64-bit NSIS installer (`1.22 MB`) |
| **Windows 64-bit MSI** | `KiraTuber_0.2.0_windows_x64.msi` | Standard 64-bit MSI installer (`1.77 MB`) |
| **Windows 64-bit Portable** | `KiraTuber_0.2.0_windows_x64_portable.exe` / `.zip` | Run directly with no installation (`3.16 MB` / `1.39 MB`) |
| **Windows 32-bit (`x86`)** | `KiraTuber_0.2.0_windows_x86-setup.exe` / `.msi` / `.zip` | For 32-bit Windows systems (`1.23 MB` / `1.76 MB`) |

#### 🐧 Linux (`x86_64` / `amd64`)
| Distro / Format | Filename | Install / Run |
| :--- | :--- | :--- |
| **Ubuntu / Debian / Mint / Pop!_OS** | `KiraTuber_0.2.0_linux_amd64.deb` | `sudo apt install ./KiraTuber_0.2.0_linux_amd64.deb` |
| **Fedora / RHEL / openSUSE** | `KiraTuber_0.2.0_linux_x86_64.rpm` | `sudo dnf install ./KiraTuber_0.2.0_linux_x86_64.rpm` |
| **Universal Linux (AppImage)** | `KiraTuber_0.2.0_linux_amd64.AppImage` | `chmod +x KiraTuber_*.AppImage && ./KiraTuber_*.AppImage` |
| **Portable Archive (`tar.gz`)** | `KiraTuber_0.2.0_linux_x64_portable.tar.gz` | Extract and run `./kiratuber` |

---

> 🔐 **Security Verification:** SHA-256 checksums for all release files are included in `SHA256SUMS.txt`.
