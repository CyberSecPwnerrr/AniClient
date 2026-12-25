 <div align="center">

# AniClient

**A fast, themeable Windows desktop client built on Microsoft Edge WebView2**

Liquid-glass toolbar · Lucide icons · Ad and tracker blocking · Watch history · Command palette

![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/python-3.9--3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![WebView2](https://img.shields.io/badge/engine-WebView2-7c5cff?style=for-the-badge&logo=microsoftedge&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Version](https://img.shields.io/badge/version-3.0.0-ff7ac6?style=for-the-badge)

[Features](#features) · [Themes](#themes) · [Installation](#installation) · [Build from Source](#build-from-source) · [Troubleshooting](#troubleshooting)

</div>

---

> **Disclaimer:** AniClient is an independent browser shell. It is not affiliated with any website, does not host or download media, and its home page and search URL are fully configurable. You are responsible for using it in accordance with applicable laws and service terms.

## Table of Contents

- [Why WebView2?](#why-webview2)
- [Features](#features)
- [Themes](#themes)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Installation](#installation)
- [Build from Source](#build-from-source)
- [Troubleshooting](#troubleshooting)
- [Project Structure](#project-structure)
- [Credits](#credits)
- [License](#license)

## Why WebView2?

Streaming players need **H.264 and AAC** support. Chromium builds bundled with PyQt and PySide wheels may not include these codecs, which can cause playback errors such as:

`This video file cannot be played (Error Code: 102630)`

AniClient uses **Microsoft Edge WebView2**, taking advantage of the Edge engine already available on Windows. This provides native codec support, hardware acceleration, and smooth scrolling without bundling a separate browser engine.

## Features

### Interface and Customization

- **Liquid-glass toolbar** with automatic hiding and an option to pin it.
- Animated start page, sliding library panel, and toast notifications.
- **16 built-in themes** with support for custom colors.
- Accent color presets, adjustable corner radius, glass opacity, blur, and font.
- Optional animations, hidden scrollbars, blurred thumbnails, and inverted colors.

### Privacy and Blocking

- **Ad and tracker request blocker** with 100+ blocked domains.
- Cosmetic filtering to hide ads and click traps.
- Popup blocker.
- Cookie-banner hider.
- **Domain lock** to restrict navigation to your chosen website.
- One-click cookie clearing.
- **Compatibility mode** to disable blocking and injected scripts for sites that need it.

### Library and Watch History

- Watch history and favorites.
- Personal statistics, including episodes watched, distinct anime, total watch time, and favorites.
- Continue watching, next episode, and random anime features.

### Player Helpers

- Resume playback from your last position.
- Autoplay and automatic next episode.
- Configurable **Skip Intro** button.
- Playback speed, seeking, mute, and Picture-in-Picture shortcuts.
- Configurable default playback speed and volume.

### Power Tools

- **Command palette** (`Ctrl+K`).
- Mini player.
- **Boss key** to instantly mute and minimize the app.
- Sleep timer that closes the app after a configured number of minutes.
- Zoom in, zoom out, and reset.
- Custom CSS and JavaScript injection.
- Configurable download folder with an optional save-location prompt.
- Always-on-top mode.
- **Safe mode** (`--safe`) to disable GPU acceleration on problematic systems.
- Debug mode (`--debug`) and log file support.

### Installer

- Custom-styled Windows installer: `AniClient-Setup.exe`.
- Configure the installation folder, download folder, theme, and shortcuts.
- Automatically installs the **WebView2 Runtime** if it is missing.
- No administrator rights required.

## Themes

AniClient includes 16 built-in themes:

`Midnight` · `AMOLED` · `Light` · `Nord` · `Sakura` · `Ocean` · `Forest` · `Dracula` · `Sunset` · `Cyberpunk` · `Mocha` · `Rose Pine` · `Solarized` · `Matcha` · `Ice` · `Crimson`

Switch between themes at any time using:

`Ctrl+Shift+L`

## Keyboard Shortcuts

### Application

| Shortcut | Action |
|---|---|
| `Ctrl+K` | Open command palette |
| `Ctrl+L` | Focus address bar |
| `Ctrl+H` | Open library |
| `Ctrl+D` | Toggle favorite |
| `Ctrl+,` | Open settings |
| `Alt+N` | Next episode |
| `Alt+C` | Continue watching |
| `Ctrl+Shift+L` | Cycle theme |
| `Ctrl+Shift+H` | Activate boss key |

### Video Player

| Key | Action |
|---|---|
| `S` | Skip intro |
| `N` | Next episode |
| `.` / `,` | Increase / decrease playback speed |
| `J` / `L` | Seek backward / forward |
| `M` | Mute / unmute |
| `P` | Picture-in-Picture |

## Installation

1. Download `AniClient-Setup.exe` from the [Releases page](../../releases).
2. Run the installer and choose your installation folder, download folder, theme, and shortcuts.
3. Launch AniClient.

The installer automatically installs the WebView2 Runtime if it is not already present.

## Build from Source

**Requirements:**
- Windows
- Python 3.9–3.13

Clone the repository:

```bash
git clone https://github.com/CyberSecPwnerrr/AniClient.git
cd AniClient
```

### Build and Run

| Goal | Command |
|---|---|
| Build the installer | Double-click `build.bat` |
| Run without building | `run.bat` |
| Run with debug logging | `debug.bat` |
| Run in safe mode | `python main.py --safe` |

The installer is generated at:

`dist\AniClient-Setup.exe`

### Logs

Errors and debug information are written to:

`%APPDATA%\AniClient\log.txt`

A GitHub Actions workflow at `.github/workflows/build.yml` automatically builds the installer when a `v*` tag is pushed and attaches it to the corresponding release.

## Troubleshooting

**A website displays "Access denied"**

Enable **Settings → Privacy → Compatibility mode**. This disables ad blocking and injected page scripts.

If the same website is also inaccessible in Microsoft Edge, the restriction may be caused by your network or IP address, such as VPN, DNS, or regional restrictions.

**Black screen or crashes on startup**

Launch AniClient with `--safe`, or enable Safe mode in settings to disable GPU acceleration.

**Something else is broken**

Run `debug.bat` and inspect the log file:

`%APPDATA%\AniClient\log.txt`

## Project Structure

```text
AniClient/
├── main.py                  # WebView2 host, request blocking, settings and data
├── overlay.js               # Toolbar, library, settings and command palette
├── frame.js                 # Player helpers: autoplay, skip and resume
├── installer.py             # PyQt6 installer
├── pack.py                  # Packages the app into payload.zip
├── make_icon.py             # Icon generator
├── build.bat
├── run.bat
├── debug.bat
├── requirements.txt
├── requirements-build.txt
└── .github/
    └── workflows/
        └── build.yml
```

## Credits

- **[cybersec pwner](https://github.com/CyberSecPwnerrr)** — design, development, and maintenance.
- [pywebview](https://github.com/r0x0r/pywebview) — WebView2 hosting.
- [pythonnet](https://github.com/pythonnet/pythonnet) — .NET interoperability.
- [PyInstaller](https://pyinstaller.org/) — application packaging.
- [PyQt6](https://www.riverbankcomputing.com/software/pyqt/) — installer interface.
- [Pillow](https://python-pillow.org/) — icon generation.
- [Lucide](https://lucide.dev/) — icon set.
- [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) — rendering engine.

## License

Released under the [MIT License](LICENSE).

<div align="center">

Made by **[cybersec pwner](https://github.com/CyberSecPwnerrr)**

</div>
