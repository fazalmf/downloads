# downloads
Application downloads.

## Inkdot
A native macOS source-code editor (Swift/AppKit, Scintilla 5.6.9, Lexilla 5.5.5).
Tabs, syntax highlighting, light/dark themes, find/replace (incl. in files), multi-cursor,
folding, session restore, side-by-side compare, macros, and native plugins.
Source: `inkdot` repo.

- `Inkdot.app.zip` — the app (Release build). Unzip and move to Applications.
- `plugins/` — zipped plugins:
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
