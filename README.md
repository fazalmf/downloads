# Fazalpad downloads

**Fazalpad is a fast, lightweight text and source-code editor for Mac and Linux**.
Version 1.2.3 ([what's new](CHANGELOG.md)) · Author: Fazal Feroze · License: MIT (see `LICENSE.md`) · Fazalpad™ name and logo: see `TRADEMARKS.md`

**macOS**

![Fazalpad on macOS](screenshots/fazalpad-mac.png)

**Linux (Zorin OS)**

![Fazalpad on Linux](screenshots/fazalpad-linux.png)


## Source code

The full source (Mac app in Swift/AppKit, Linux app in C++/GTK, plugins and build scripts) is at **[github.com/fazalmf/Inkdot](https://github.com/fazalmf/Inkdot)**. Report issues and suggestions there.

## Downloads

Click a file name to download it directly (all files are also on the [Releases page](https://github.com/fazalmf/downloads/releases/latest)).

| Platform | File | Install |
|---|---|---|
| **macOS** (Apple silicon, macOS 13+) | [`Fazalpad_mac_1.2.3.zip`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/Fazalpad_mac_1.2.3.zip) | Unzip, drag `Fazalpad.app` to Applications |
| **Linux** — Ubuntu / Debian | [`fazalpad_1.2.3_amd64.deb`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/fazalpad_1.2.3_amd64.deb) | `sudo apt install ./fazalpad_1.2.3_amd64.deb` |
| **Linux** — Fedora / RHEL / openSUSE | [`fazalpad-1.2.3-1.x86_64.rpm`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/fazalpad-1.2.3-1.x86_64.rpm) | `sudo dnf install ./fazalpad-1.2.3-1.x86_64.rpm` |
| **Linux** — any distro (x86_64) | [`fazalpad_linux_1.2.3_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/fazalpad_linux_1.2.3_x86_64.tar.gz) | `tar xzf fazalpad_linux_1.2.3_x86_64.tar.gz && ./fazalpad/fazalpad` (needs GTK3) |

Mac and Linux are separate builds; Mac files carry `_mac` and Linux files `linux` (or the package type) with the version number. After a Linux package install, run `fazalpad` or pick Fazalpad from the applications menu.

## Fazalpad for Mac
A native macOS editor (Swift/AppKit, Scintilla 5.6.9, Lexilla 5.5.5), no Wine or Electron.
Tabs, syntax highlighting for 17 languages, light/dark themes, find/replace (including in files), multi-cursor,
folding, session restore, Document Map, side-by-side Compare, macros, Run in Console (right-click on selected lines),
line tools (sort, numeric sort, line numbers, wrap text), Hex View, a full Window menu, and native plugins.

**Install:** double-click [`Fazalpad_mac_1.2.3.zip`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/Fazalpad_mac_1.2.3.zip), drag `Fazalpad.app` into **Applications**, open it.
Terminal: `ditto -x -k Fazalpad_mac_1.2.3.zip /Applications`.

**If macOS says "Fazalpad is damaged" or "can't be opened":** the app is not notarized by Apple (it is signed ad-hoc, with no paid developer account). Remove the download flag once and it opens normally:

    xattr -dr com.apple.quarantine /Applications/Fazalpad.app

Or open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to Fazalpad. Downloading with `curl` or from the Releases page in a browser works the same way.
Builds are unsigned: on first launch right-click > Open (or `xattr -dr com.apple.quarantine /Applications/Fazalpad.app`).

### Mac plugins — folder `plugins/mac/`
- [`MarkdownViewer_mac_1.1.0.nppplugin.zip`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/MarkdownViewer_mac_1.1.0.nppplugin.zip) — live Markdown preview, HTML export
- [`EncodeDecode_mac_1.1.0.nppplugin.zip`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/EncodeDecode_mac_1.1.0.nppplugin.zip) — Base64, URL, HTML entities, hex, Unicode, ROT13
- [`ComparePlugin_mac_1.1.0.nppplugin.zip`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/ComparePlugin_mac_1.1.0.nppplugin.zip) — Notepad++-style menu: Set as First to Compare, Compare, Clear, Diff since last Save, Git/SVN Diff, Ignore Spaces, Detect Moves, Navigation Bar, Previous/Next/First/Last (with shortcuts), Settings; also compare tabs, files, clipboard, selection
- [`SamplePlugin_mac_1.1.0.nppplugin.zip`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/SamplePlugin_mac_1.1.0.nppplugin.zip) — example plugin

Unzip into `~/Library/Application Support/Fazalpad/Plugins/` (Plugins > Open Plugins Folder) and restart Fazalpad.
Mac plugins only work in the Mac app.

## Fazalpad for Linux
A native GTK3 build using the same Scintilla/Lexilla engines, with the same main features as the Mac app:
tabs and session restore (unsaved text is kept), 18 languages with syntax colours, find/replace (case, whole word, regex),
find in files, bookmarks, code folding, Document Map, Folder as Workspace panel, line tools (sort, numeric sort, remove duplicates,
line numbers, wrap text, trim, case conversion, comment toggle), EOL and encoding conversion, macros, Encode/Decode tools,
Run… and Run in Console (right-click selected lines), Compare Tabs, Hex View, Summary, Window menu (maximise, move & resize,
move to display, keep on top, full screen), a clickable status bar (language, line endings, encoding, go to line, insert/overwrite), Preferences (font, size, tabs, dark theme) and drag-and-drop.
Requirements: x86_64 Linux with GTK 3 (`libgtk-3-0` / `gtk3`).

### Linux plugins — folder `plugins/linux/`
Linux plugins are separate from the Mac ones: they are `.so` libraries written against `fazalpad_plugin.h`.
The four plugins below are already included in the `.deb`, `.rpm` and `.tar.gz` (Plugins menu), so you only need these files to
update or reinstall one plugin.
- [`MarkdownViewer_linux_1.1.0_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/MarkdownViewer_linux_1.1.0_x86_64.tar.gz) — Markdown preview (opens an HTML preview in your browser)
- [`EncodeDecode_linux_1.1.0_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/EncodeDecode_linux_1.1.0_x86_64.tar.gz) — Base64, URL, HTML entities, hex, ROT13
- [`ComparePlugin_linux_1.1.0_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/ComparePlugin_linux_1.1.0_x86_64.tar.gz) — the same Notepad++-style menu as the Mac plugin: Set as First to Compare, Compare, Clear, Diff since last Save, Git/SVN Diff, Ignore Spaces, Detect Moves, Navigation Bar, Previous/Next/First/Last (with shortcuts), Settings; also compare tabs, files, clipboard, selection
- [`SamplePlugin_linux_1.1.0_x86_64.tar.gz`](https://github.com/fazalmf/downloads/releases/download/v1.2.3/SamplePlugin_linux_1.1.0_x86_64.tar.gz) — example plugin

Install: `tar xzf <plugin>.tar.gz -C ~/.config/fazalpad/plugins/` (Plugins > Open Plugins Folder), then restart Fazalpad.
Write your own: see `linux/fazalpad_plugin.h` and `linux/plugins/` in the source repo.

## About the author
Fazalpad and its bundled plugins are designed and written by Fazal Feroze.
Fazalpad is MIT licensed (`LICENSE.md`). Some toolbar icons are third-party GPL v3 artwork and Scintilla/Lexilla keep their own licenses; details in `LICENSE.md`.
Scintilla and Lexilla are vendored, unmodified, from their upstream projects (see their own licenses).
