# Chroma Pulse — Smart LED Studio

A desktop controller for Bluetooth RGB LED strips (Lotus Lantern, ELK-BLEDOM, Triones and similar). Set colours, run lighting styles, sync lights to music or your microphone, mirror your screen colours (Ambilight), and set timers. It works offline and needs no account or API key.

## Install

Download the installer for your system from the **Releases** page of this repository (the latest release, under "Assets").

### Windows 10 / 11

1. Download `ChromaPulse-Setup-<version>.exe`.
2. Double-click it. Windows may show a blue "Windows protected your PC" screen because the installer is not code-signed. Click **More info**, then **Run anyway**.
3. Choose an install folder and finish the installer.
4. Open **Chroma Pulse** from the Start menu or desktop shortcut.

Make sure Bluetooth is turned on (Settings → Bluetooth & devices).

### Linux (x86_64)

1. Download `ChromaPulse-<version>-linux-x64.AppImage`.
2. Make it executable and run it:

   ```bash
   chmod +x ChromaPulse-*-linux-x64.AppImage
   ./ChromaPulse-*-linux-x64.AppImage
   ```

   Or right-click the file → Properties → allow executing as a program, then double-click it.
3. Bluetooth must be on and the `bluez` service running (`sudo systemctl start bluetooth`).

If it will not start:

- **"FUSE" / "libfuse.so.2" error** (Ubuntu 22.04 and newer): install it with `sudo apt install libfuse2` (on Ubuntu 24.04: `libfuse2t64`), or run `./ChromaPulse-*.AppImage --appimage-extract-and-run`.
- **"sandbox" error**: run `./ChromaPulse-*.AppImage --no-sandbox`.

Note: the Linux build has had less testing than the Windows one. Music sync from system audio and screen-colour mirroring are built for Windows and may not work on Linux (especially on Wayland). Microphone sync and manual colour control should work.

## First use

1. Power on your LED strip and keep it close to your computer.
2. Open the **Devices** tab (Ctrl+6) and click the button to scan for a real Bluetooth strip.
3. The app connects to the first strip it finds (names usually start with `ELK`, `Triones`, `Lotus`, `LED`, `Ble` or `QHM`). To add a second strip, scan again; strips already connected are skipped.
4. Use the other tabs: **Color** (Ctrl+1), **Style** (Ctrl+2), **Music** (Ctrl+3), **Mic** (Ctrl+4), **Schedule** (Ctrl+5).

Previously paired strips reconnect automatically when the app starts. If colours look wrong (for example red and green swapped), change **Color channel order** in the settings menu in the top bar.

Only one app can talk to a strip at a time. Close the phone app (such as Lotus Lantern) first if the strip won't connect.

## Run from source (developers)

**Prerequisites:** Node.js 22 or newer

```bash
npm install
npm run dev            # browser version at http://localhost:3000 (Chrome or Edge)
npm run desktop:dev    # desktop window (Electron)
```

On Windows you can also double-click `run-locally.bat`.

### Build installers

```bash
npm run desktop:package          # Windows installer (.exe), on Windows
npm run desktop:package:linux    # Linux AppImage, must be run on Linux
```

Output goes to `release/`. Pushing a tag such as `v2.0.0` makes GitHub Actions build both installers and attach them to a Release (see `.github/workflows/release.yml`).
