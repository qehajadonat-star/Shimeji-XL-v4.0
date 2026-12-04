# Shimeji XL v4.0

A lightweight pixel-cat desktop pet for Windows 11, built with Python and `pygame-ce` and packaged as a standalone Windows installer.

![Shimeji XL Demo](kittys.png)


## Features
* **Standalone Windows App:** No Python installation or external dependencies required—just run the installer.
* **Lightweight & Offline:** Runs locally on your desktop with no accounts, logins, or background bloat.
* **Desktop Interaction:** Walks, idles, and hangs out right on your Windows 11 screen.
* **Full Source Included:** Includes the Python script (`shimeji_xl.py`), custom pixel-art icon (`favicon.ico`), and Inno Setup installer script (`ShimejiXL.iss`).

## Installation

### Option 1: Windows Installer (Recommended)
1. Download `shimeij-setup.zip` from this repository (or grab the installer from the **Releases** tab).
2. Extract the `.zip` archive.
3. Run `ShimejiXL_Setup.exe` and follow the setup wizard.
4. Launch **Shimeji XL** from your Desktop or Start Menu shortcut.

> **Note on Windows SmartScreen:** Because this is a new indie executable without a paid code-signing certificate, Windows Defender SmartScreen may show a *"Windows protected your PC"* popup. Click **More info** -> **Run anyway** to install.

### Option 2: Run From Source
If you want to modify or run the Python script directly:
```bash
pip install pygame-ce
python shimeji_xl.py
