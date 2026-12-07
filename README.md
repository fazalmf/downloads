# downloads
Application downloads.

## Inkdot
**Inkdot is a native text editor for Mac** — a fast, lightweight source-code and plain-text editor
in the spirit of Notepad++, built for macOS (Swift/AppKit, Scintilla 5.6.9, Lexilla 5.5.5).
It is not a port or wrapper: it runs natively on macOS, with no Wine or Electron.

Good for: editing code and config files, quick notes, log viewing, comparing two files,
and bulk find/replace across folders.

Tabs, syntax highlighting, light/dark themes, find/replace (incl. in files), multi-cursor,
folding, session restore, side-by-side compare, macros, and native plugins.
Syntax highlighting for 17 languages, encoding/BOM preservation, and a plugin API for extending it.
Source: `inkdot` repo.

Requirements: a Mac with Apple silicon (arm64 build), macOS 13 or later.

- `Inkdot.app.zip` — the app (Release build).

### Install Inkdot
1. Download `Inkdot.app.zip` and double-click it to extract `Inkdot.app`.
2. Drag `Inkdot.app` into your **Applications** folder (`/Applications`).
3. Open it from Applications or Launchpad. First launch: right-click > Open (see the note below).

From Terminal: `ditto -x -k Inkdot.app.zip /Applications`

- `inkdot-linux-x86_64.tar.gz` — Inkdot for Linux (GTK3 build, separate from the Mac app): `tar xzf inkdot-linux-x86_64.tar.gz && ./inkdot/inkdot`. Needs `libgtk-3-0`. Basic editor: tabs, syntax colours, find, go to line.
- `inkdot-1.0.0-1.x86_64.rpm` — Linux package for Fedora / RHEL / openSUSE: `sudo dnf install ./inkdot-1.0.0-1.x86_64.rpm`, then run `inkdot`.
- `inkdot_1.0.0_amd64.deb` — Linux package for Ubuntu / Debian: `sudo apt install ./inkdot_1.0.0_amd64.deb`, then run `inkdot`.
- `plugins/` — zipped plugins (Mac only):
  - `MarkdownViewer.nppplugin.zip` — live Markdown preview, HTML export
  - `EncodeDecode.nppplugin.zip` — Base64, URL, HTML entities, hex, Unicode, ROT13, etc.
  - `ComparePlugin.nppplugin.zip` — diff of files, document vs file/clipboard
  - `SamplePlugin.nppplugin.zip` — example plugin

Install a plugin: unzip it into `~/Library/Application Support/Inkdot/Plugins/` (Plugins > Open Plugins Folder) and restart Inkdot.
Windows DLL plugins are not compatible.

Note: builds are unsigned; on first launch right-click > Open (or clear quarantine with `xattr -dr com.apple.quarantine Inkdot.app`).

## Author
Inkdot and its bundled plugins are designed and written by Fazal Feroze.
Scintilla and Lexilla are vendored, unmodified, from their upstream projects (see their own licenses).
