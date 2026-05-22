# Mediaforge — Downloads

Public installer downloads for **Mediaforge**, a cross-platform desktop GUI
for **ffmpeg** by Red Swift Systems Ltd — convert, compress, trim, extract
audio, make GIFs and export video for any platform, without the command line.

## Download

Get the newest version from the [**Releases**](../../releases/latest) page,
then pick the file for your system:

| Platform | File |
|---|---|
| macOS — Apple Silicon (M1–M4) | `Mediaforge_<ver>_aarch64.dmg` |
| macOS — Intel | `Mediaforge_<ver>_x64.dmg` |
| Windows 10 / 11 | `Mediaforge_<ver>_x64-setup.exe` |
| Windows — MSI (managed deploy) | `Mediaforge_<ver>_x64_en-US.msi` |
| Linux — any distro | `Mediaforge_<ver>_amd64.AppImage` |
| Linux — Debian / Ubuntu | `Mediaforge_<ver>_amd64.deb` |
| Linux — Fedora / RHEL | `Mediaforge-<ver>-1.x86_64.rpm` |

## Installing

Mediaforge isn't code-signed yet, so your operating system shows a **one-time
warning** the first time you open it. Nothing is wrong — here is how to get
past it.

### macOS

You may see *"Mediaforge cannot be opened because the developer cannot be
verified."*

- **macOS 14 (Sonoma) and earlier** — right-click (Control-click) the app,
  choose **Open**, then **Open** again.
- **macOS 15 (Sequoia) and later** — try to open it once, then go to
  **System Settings → Privacy & Security** and click **Open Anyway**.
- **Any version, via Terminal** —
  `xattr -dr com.apple.quarantine /Applications/Mediaforge.app`

### Windows

SmartScreen may warn about an unrecognised publisher — click **More info**,
then **Run anyway**.

### Linux

- **AppImage** — make it executable (`chmod +x Mediaforge_*.AppImage`), then
  run it. No installation needed.
- **.deb** — `sudo apt install ./Mediaforge_*.deb`
- **.rpm** — `sudo dnf install ./Mediaforge-*.rpm`

You only need to do this once per machine.

## ffmpeg

Mediaforge uses ffmpeg. It prefers an `ffmpeg` already on your system and, if
none is found, downloads a prebuilt copy automatically on first use.

---

This repository hosts only the prebuilt installers. © Red Swift Systems Ltd.
