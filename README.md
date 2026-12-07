# Inkdot downloads

**Inkdot is a fast, lightweight text and source-code editor for Mac and Linux**.
Version 1.1.0 · Author: Fazal Feroze · Source: https://github.com/fazalmf/Inkdot · License: MIT (see `LICENSE.md`) · Inkdot™ name and logo: see `TRADEMARKS.md`

| Platform | File | Install |
|---|---|---|
| **macOS** (Apple silicon, macOS 13+) | `Inkdot_mac_1.1.0.zip` | Unzip, drag `Inkdot.app` to Applications |
| **Linux** — Ubuntu / Debian | `inkdot_1.1.0_amd64.deb` | `sudo apt install ./inkdot_1.1.0_amd64.deb` |
| **Linux** — Fedora / RHEL / openSUSE | `inkdot-1.1.0-1.x86_64.rpm` | `sudo dnf install ./inkdot-1.1.0-1.x86_64.rpm` |
| **Linux** — any distro (x86_64) | `inkdot_linux_1.1.0_x86_64.tar.gz` | `tar xzf inkdot_linux_1.1.0_x86_64.tar.gz && ./inkdot/inkdot` (needs GTK3) |

Mac and Linux are separate builds; Mac files carry `_mac` and Linux files `linux` (or the package type) with the version number. After a Linux package install, run `inkdot` or pick Inkdot from the applications menu.

## Inkdot for Mac
A native macOS editor (Swift/AppKit, Scintilla 5.6.9, Lexilla 5.5.5), no Wine or Electron.
Tabs, syntax highlighting for 17 languages, light/dark themes, find/replace (including in files), multi-cursor,
folding, session restore, Document Map, side-by-side Compare, macros, Run in Console (right-click on selected lines),
line tools (sort, numeric sort, line numbers, wrap text), Hex View, a full Window menu, and native plugins.

**Install:** double-click `Inkdot_mac_1.1.0.zip`, drag `Inkdot.app` into **Applications**, open it.
Terminal: `ditto -x -k Inkdot_mac_1.1.0.zip /Applications`.
Builds are unsigned: on first launch right-click > Open (or `xattr -dr com.apple.quarantine /Applications/Inkdot.app`).

### Mac plugins — folder `plugins/mac/`
- `MarkdownViewer_mac_1.1.0.nppplugin.zip` — live Markdown preview, HTML export
- `EncodeDecode_mac_1.1.0.nppplugin.zip` — Base64, URL, HTML entities, hex, Unicode, ROT13
- `ComparePlugin_mac_1.1.0.nppplugin.zip` — diff of files, document vs file/clipboard
- `SamplePlugin_mac_1.1.0.nppplugin.zip` — example plugin

Unzip into `~/Library/Application Support/Inkdot/Plugins/` (Plugins > Open Plugins Folder) and restart Inkdot.
Mac plugins only work in the Mac app.

## Inkdot for Linux
A native GTK3 build using the same Scintilla/Lexilla engines, with the same main features as the Mac app:
tabs and session restore (unsaved text is kept), 18 languages with syntax colours, find/replace (case, whole word, regex),
find in files, bookmarks, code folding, Document Map, Folder as Workspace panel, line tools (sort, numeric sort, remove duplicates,
line numbers, wrap text, trim, case conversion, comment toggle), EOL and encoding conversion, macros, Encode/Decode tools,
Run… and Run in Console (right-click selected lines), Compare Tabs, Hex View, Summary, Window menu (maximise, move & resize,
move to display, keep on top, full screen), a clickable status bar (language, line endings, encoding, go to line, insert/overwrite), Preferences (font, size, tabs, dark theme) and drag-and-drop.
Requirements: x86_64 Linux with GTK 3 (`libgtk-3-0` / `gtk3`).

### Linux plugins — folder `plugins/linux/`
Linux plugins are separate from the Mac ones: they are `.so` libraries written against `inkdot_plugin.h`.
The four plugins below are already included in the `.deb`, `.rpm` and `.tar.gz` (Plugins menu), so you only need these files to
update or reinstall one plugin.
- `MarkdownViewer_linux_1.1.0_x86_64.tar.gz` — Markdown preview (opens an HTML preview in your browser)
- `EncodeDecode_linux_1.1.0_x86_64.tar.gz` — Base64, URL, HTML entities, hex, ROT13
- `ComparePlugin_linux_1.1.0_x86_64.tar.gz` — compare two files (file 1 and file 2), a document with a file, the clipboard, or the saved copy
- `SamplePlugin_linux_1.1.0_x86_64.tar.gz` — example plugin

Install: `tar xzf <plugin>.tar.gz -C ~/.config/inkdot/plugins/` (Plugins > Open Plugins Folder), then restart Inkdot.
Write your own: see `linux/inkdot_plugin.h` and `linux/plugins/` in the source repo.

## About the author
Inkdot and its bundled plugins are designed and written by Fazal Feroze.
Inkdot is MIT licensed (`LICENSE.md`). Some toolbar icons are third-party GPL v3 artwork and Scintilla/Lexilla keep their own licenses; details in `LICENSE.md`.
Scintilla and Lexilla are vendored, unmodified, from their upstream projects (see their own licenses).
