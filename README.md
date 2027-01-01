# Fazalpad

**A fast, native source-code and text editor for macOS and Linux**, built on the Scintilla 5.6.9 and Lexilla 5.5.5 editing components.

Version **1.3.7** · [Changelog](CHANGELOG.md) · [Source code](https://github.com/fazalmf/Inkdot) · MIT licence ([`LICENSE.md`](LICENSE.md)) · Author: Fazal Feroze

| macOS (Swift / AppKit) | Linux (C++ / GTK 3) |
|---|---|
| ![Fazalpad on macOS](screenshots/fazalpad-mac.png) | ![Fazalpad on Linux](screenshots/fazalpad-linux.png) |

This repository hosts the **release binaries**. Source, issue tracker and build instructions are in [fazalmf/Inkdot](https://github.com/fazalmf/Inkdot).

---

## Contents

1. [Downloads](#downloads)
2. [System requirements](#system-requirements)
3. [Installation](#installation)
4. [Verifying a download](#verifying-a-download)
5. [Features](#features)
6. [Plugins](#plugins)
7. [Configuration and data locations](#configuration-and-data-locations)
8. [Licensing](#licensing)

---

## Downloads

All assets are attached to the [latest release](https://github.com/fazalmf/downloads/releases/latest). Mac and Linux are independent builds; file names carry the platform and version.

| Platform | Package | Size | Install command |
|---|---|---|---|
| macOS 13+, Apple silicon (arm64) | [`Fazalpad_mac_1.3.7.zip`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/Fazalpad_mac_1.3.7.zip) | 3.0 MB | Unzip, move `Fazalpad.app` to `/Applications` |
| Debian / Ubuntu / Zorin (x86_64) | [`fazalpad_1.3.7_amd64.deb`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/fazalpad_1.3.7_amd64.deb) | 2.2 MB | `sudo apt install ./fazalpad_1.3.7_amd64.deb` |
| Fedora / RHEL / openSUSE (x86_64) | [`fazalpad-1.3.7-1.x86_64.rpm`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/fazalpad-1.3.7-1.x86_64.rpm) | 2.2 MB | `sudo dnf install ./fazalpad-1.3.7-1.x86_64.rpm` |
| Any Linux distribution (x86_64) | [`fazalpad_linux_1.3.7_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/fazalpad_linux_1.3.7_x86_64.tar.gz) | 2.1 MB | `tar xzf fazalpad_linux_1.3.7_x86_64.tar.gz && ./fazalpad/fazalpad` |

## System requirements

| | macOS | Linux |
|---|---|---|
| Architecture | Apple silicon (arm64) | x86_64 |
| Operating system | macOS 13 Ventura or later | Any current distribution with GTK 3 (packages are built on Ubuntu 22.04) |
| Runtime dependency | None (system frameworks only) | `libgtk-3-0` (`gtk3` on Fedora) |
| Liquid Glass look | Native Liquid Glass on macOS 26+; frosted blur on macOS 13 – 25 | Translucent chrome; needs a compositing window manager |

## Installation

### macOS

1. Download `Fazalpad_mac_1.3.7.zip`, unzip it and move `Fazalpad.app` to `/Applications`. From a terminal: `ditto -x -k Fazalpad_mac_1.3.7.zip /Applications`.
2. The app is **ad-hoc signed and not notarised** (no paid Apple Developer account), so Gatekeeper may report that it is damaged or from an unidentified developer. Clear the download quarantine flag once:

   ```sh
   xattr -dr com.apple.quarantine /Applications/Fazalpad.app
   ```

   Alternatively, open **System Settings > Privacy & Security** and choose **Open Anyway** next to Fazalpad, or right-click the app and choose **Open**.

### Linux

After installing a `.deb` or `.rpm`, start Fazalpad from the applications menu or run `fazalpad`. The tarball is self-contained: it ships the application binary, `liblexilla.so` and `THIRD-PARTY-NOTICES.txt`; run `./fazalpad/fazalpad` directly (GTK 3 required).

## Verifying a download

SHA-256 checksums for version 1.3.7:

```
1cd5d9939924773df37be5051e0c93717b9f52dabdd7899a6265de77fae320c8  Fazalpad_mac_1.3.7.zip
9b1bc6aeaf1de004ecbd22e526693d614cd2b29a300ab63216fcb3574586de97  fazalpad_1.3.7_amd64.deb
2ad80a94145b4af183d9826c51b4f27eb6d5092d665b34f00dd524db54d54ea4  fazalpad-1.3.7-1.x86_64.rpm
6a59a2b3663046a765fbb1a95ff13324366511c8135b706cab5a90831aa198e7  fazalpad_linux_1.3.7_x86_64.tar.gz
```

Check with `shasum -a 256 <file>` (macOS) or `sha256sum <file>` (Linux). The Linux packages are built by the public [GitHub Actions workflow](https://github.com/fazalmf/Inkdot/actions/workflows/linux.yml) from the tagged source; the Mac build is produced locally with Xcode.

## Features

The two applications share the same editing engine and feature set. Differences are noted.

**Editing**
- Tabbed documents with pinning, drag-to-reorder and drag-out to a separate window; session restore including unsaved text
- Syntax highlighting through Lexilla (17 languages on macOS, 18 on Linux), light and dark themes, code folding, multi-cursor editing, line numbers
- Find / replace with case, whole-word and regular-expression options; find and replace in files; bookmarks; go to line
- Line tools: sort, numeric sort, line numbers, word wrap; on Linux also remove duplicates, trim, case conversion and comment toggle
- Encoding and end-of-line conversion

**Navigation and views**
- Document Map (minimap), Folder as Workspace panel, Hex View, whitespace display, zoom, clickable status bar, Window menu
- Scrollbars appear only when the text does not fit (Linux)

**Automation**
- Macro record, playback, save and load
- *Run in Console* (right-click selected lines) on both platforms; *Run…* on Linux
- Side-by-side Compare of tabs, files, clipboard and selection (via the Compare plugin)

**Appearance**
- *Liquid Glass look* (Settings menu and Preferences): floating glass capsules for the toolbar, pill-shaped tabs, line icons and translucent bars. The editor surface stays opaque.

## Plugins

Plugins are published separately per platform and are **not interchangeable**. Both APIs are documented in the source repository.

### macOS — `plugins/mac/`

Native `.nppplugin` bundles implementing the `NPPlugin` protocol ([`PluginAPI/FazalpadPluginAPI.h`](https://github.com/fazalmf/Inkdot/blob/main/PluginAPI/FazalpadPluginAPI.h)).

| Plugin | Description |
|---|---|
| [`MarkdownViewer_mac_1.1.0.nppplugin.zip`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/MarkdownViewer_mac_1.1.0.nppplugin.zip) | Live Markdown preview, HTML export |
| [`EncodeDecode_mac_1.1.0.nppplugin.zip`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/EncodeDecode_mac_1.1.0.nppplugin.zip) | Base64, URL, HTML entities, hex, Unicode, ROT13 |
| [`ComparePlugin_mac_1.1.0.nppplugin.zip`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/ComparePlugin_mac_1.1.0.nppplugin.zip) | Side-by-side diff with a Notepad++-style menu: compare, clear, diff since last save, Git/SVN diff, ignore spaces, detect moves, navigation bar |
| [`SamplePlugin_mac_1.1.0.nppplugin.zip`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/SamplePlugin_mac_1.1.0.nppplugin.zip) | Minimal example plugin |

Install with **Plugins > Install Plugin from Zip…**, or unzip into `~/Library/Application Support/Fazalpad/Plugins/` (Plugins > Open Plugins Folder), then restart Fazalpad. Mac plugins work only in the Mac app.

### Linux — `plugins/linux/`

Shared libraries (`.so`) written against the C API in [`linux/fazalpad_plugin.h`](https://github.com/fazalmf/Inkdot/blob/main/linux/fazalpad_plugin.h) (API version 3). The four plugins below are already bundled in the `.deb`, `.rpm` and tarball; download them only to update or reinstall one.

| Plugin | Description |
|---|---|
| [`MarkdownViewer_linux_1.1.0_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/MarkdownViewer_linux_1.1.0_x86_64.tar.gz) | Markdown preview (HTML opened in the browser) |
| [`EncodeDecode_linux_1.1.0_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/EncodeDecode_linux_1.1.0_x86_64.tar.gz) | Base64, URL, HTML entities, hex, ROT13 |
| [`ComparePlugin_linux_1.1.0_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/ComparePlugin_linux_1.1.0_x86_64.tar.gz) | The same compare menu as the Mac plugin |
| [`SamplePlugin_linux_1.1.0_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.3.7/SamplePlugin_linux_1.1.0_x86_64.tar.gz) | Minimal example plugin |

Install: `tar xzf <plugin>.tar.gz -C ~/.config/fazalpad/plugins/` (Plugins > Open Plugins Folder), then restart.

## Configuration and data locations

| | macOS | Linux |
|---|---|---|
| Preferences | `defaults` domain `com.example.Fazalpad` | `~/.config/fazalpad/settings.ini` |
| Session (open tabs, unsaved text) | `~/Library/Application Support/Fazalpad/session.json` | `~/.config/fazalpad/session/` |
| Plugins | `~/Library/Application Support/Fazalpad/Plugins/` | `~/.config/fazalpad/plugins/` |

## Licensing

Fazalpad is released under the **MIT licence** ([`LICENSE.md`](LICENSE.md)). Scintilla and Lexilla are vendored unmodified from their upstream projects and keep their own licences. Some toolbar icons are third-party GPL v3 artwork. Full attributions are in [`LICENSE.md`](LICENSE.md) and [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt). The Fazalpad™ name and logo are covered by [`TRADEMARKS.md`](TRADEMARKS.md).

Fazalpad and its bundled plugins are designed and written by Fazal Feroze.
