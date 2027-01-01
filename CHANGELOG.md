# Changelog

## 1.3.8 — 2027-01-01

### Mac and Linux
- All tools now sit in one glass bar, with the original toolbar icons.
- Glossy glass tabs under the bar.
- Removed the see-through areas: the window, menu row and status bar are solid.

## 1.3.7 — 2027-01-01

### Mac and Linux
- New Liquid Glass design: each group of tools floats in its own rounded capsule, tabs are pill shaped, and the toolbar uses modern line icons. Turn off Liquid Glass to get the classic icons back.

### Mac
- The title bar blends into the menu row and toolbar.

### Linux
- On a narrow window the toolbar scrolls sideways instead of forcing the window wider.

## 1.3.6 — 2027-01-01

### Mac and Linux
- Fixed files containing NUL bytes losing everything after the first one, including in unsaved tabs restored after a restart.
- Code folding now works (it was silently switched off).
- Changing the language restyles the whole file without colouring it all at once.

### Mac
- Fixed the damaged icon shown in Finder's "Open With" menu.
- Much faster start-up and tab switching with many tabs open, and no background CPU use while idle.
- A language chosen by hand is no longer reset when the file is saved.
- Fixed a possible crash when copying several selections into Find.

### Linux
- Saving replaces the file safely and reports failures instead of marking the tab as saved.
- Opening folders, printing and the console no longer break on file names containing quotes.

## 1.3.5 — 2026-12-14

### Mac
- The editor's right-click menu now enables Cut and Copy only when text is selected, Paste only when the clipboard has content, and Select All only when the document has text.

### Linux
- No functional changes (version bump to match Mac).

## 1.3.4 — 2026-12-14

### Mac
- Fixed the right-click menu sometimes not appearing, mostly in a new blank tab: the editor is now focused first and always shows a Cut / Copy / Paste / Select All menu.

### Linux
- No functional changes (version bump to match Mac).

## 1.3.3 — 2026-12-14

### Mac
- Tabs can be reordered by dragging them along the tab strip (drag a tab left or right and drop it). Pinned tabs stay first. Dragging a tab down or out of the strip still opens it in its own window.

### Linux
- No functional changes (version bump to match Mac).

## 1.3.2 — 2026-12-14

### Linux
- Pin button on every tab, with the same icons as the Mac. A pinned tab moves to the front, shows the filled pin and loses its close button; click the pin again (or use Window > Pin / Unpin Tab) to unpin.
- Scrollbars appear only when the text does not fit: vertical when there are more lines than the window shows, horizontal when a line is wider than the window.

### Mac
- No functional changes (version bump to match Linux).

## 1.3.1 — 2026-12-14

- Liquid Glass can now be switched from the Settings menu (Mac and Linux) and from Preferences (Mac and Linux). The Settings menu item shows a check mark while it is on.

## 1.3.0 — 2026-12-14

### Liquid Glass look (Mac and Linux)
- Mac: the menu row, toolbar, tab strip, status bar and workspace panel sit on glass (real Liquid Glass on macOS 26 and later, frosted blur on macOS 13-25). Tabs are rounded glass pills and toolbar buttons get a glass hover. Switch it in Preferences > "Liquid Glass look" (on by default).
- Linux: translucent menu bar, toolbar, tab strip, status bar and popup menus with rounded, light-edged controls; adapts to light and dark GTK themes. Needs a compositor for the see-through window. Switch it in View > Liquid Glass (on by default).
- The editor area stays opaque for readability.

## 1.2.3 — 2026-12-10

### Linux
- Fixed Fazalpad using 100% of one CPU core while idle on plain-text documents. Idle styling is now only enabled when the language has a lexer.

### Mac
- No functional changes (version bump to match Linux).

## 1.2.2 — 2026-12-10

### Compare plugin (Mac and Linux)
- Notepad++-style menu: Set as First to Compare, Compare, Clear Active / Clear All Compares, Diff since last Save, Git Diff, SVN Diff, Ignore Spaces, Detect Moves, Navigation Bar, Previous / Next / First / Last, Settings and About. Shortcuts follow Notepad++ (Ctrl+Alt on Windows is Ctrl+Option on Mac).
- Moved lines are shown in blue, and a navigation strip on the right marks every difference (click it to jump).
- Settings: ignore spaces, ignore case, ignore blank lines, detect moves, show differences only, navigation bar. They are remembered between runs.
- Plugin API: plugins can now declare shortcuts and check-mark items (Mac API extension, Linux plugin API v3).

### Tabs in their own window (Mac and Linux)
- Drag a tab off the tab strip to open it in a window of its own. The other tabs stay together in the original window.
- Drag it back onto another window's tab strip to merge it again. Window > Move All Tabs to Main Window (Linux) or Window > Merge All Windows (Mac) brings every tab back.
- The red window button on such a window closes only that window's tabs; the main window keeps running.
- Linux: the free window has the same menu bar, toolbar and status bar as the main window.
- Next/Previous Tab on Mac now cycle within the current window.

### Linux
- New top-level **Settings** and **Run** menus (Preferences, Run…, Get PHP help, Wikipedia Search), as on Mac.
- File > Recent Files, drag and drop of files onto the editor, and a side-by-side Compare window (from 1.2.1) are unchanged.
- Package: icons at 16 to 256 px and a longer MIME list, so Fazalpad appears in "Open With" for more file types.

### macOS
- Install Plugin from Zip… (Plugins menu) and all bundled plugins (from 1.2.1).
- Open With and Spotlight now show a single Fazalpad.

### Known limits
- The Mac app is ad-hoc signed and not notarized: on first launch use Open Anyway (System Settings > Privacy & Security) or `xattr -dr com.apple.quarantine /Applications/Fazalpad.app`.
- Compare compares a snapshot; it does not re-compare while you edit.

## 1.2.1 — 2026-12-07
- Renamed to Fazalpad. Trademark notice in About, third-party notices (Scintilla, Lexilla), Linux Recent Files and file drag and drop, Mac plugin install from zip, deep ad-hoc signature fixing the "damaged" message.

## 1.1.1 — 2026-12-07
- Adds the trademark symbol to the About dialog.
