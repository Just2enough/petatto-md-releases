# Petatto.md

> **Language**: [日本語](README.md) / English

A Windows desktop app that pins Markdown files (.md files) from your Obsidian vault as **sticky notes on your desktop**.

- Editing is primarily done in **Obsidian**. Petatto.md is the place to **glance and check**.
- Light editing inside notes (plain text edits, checkbox toggles) is also supported.
- Designed for keeping TODOs, in-progress tasks, and notes you want to glance at on the desktop.

🌐 **Product site**: <https://just2enough.github.io/petatto-md-site/>

🆕 **What's new**: <https://just2enough.github.io/petatto-md-site/whatsnew.html>

## Privacy

Petatto.md **does not collect, transmit, or store any telemetry, usage data, or analytics. All data stays on your machine.**

Starting with v0.1.1, update checks are provided via `tauri-plugin-updater`. This only queries a `latest.json` to see whether a newer version exists and does not include any usage reporting. The startup check is off by default: only when you turn on **"Check for updates at startup"** in settings (v1.6.0 and later) does Petatto.md check once at startup. Otherwise, it connects only when you click the **"Check for updates"** button at the top right of the main window.

## Screenshots

**Sticky notes (3 palettes — Milky / Vivid / Dark — 4 colors each)**

![Milky palette](docs/screenshots/post_it_milky.png)
![Vivid palette](docs/screenshots/post_it_vivid.png)
![Dark palette](docs/screenshots/post_it_dark.png)

**Main window** (Vault / Sticky notes / Appearance / Language / Maintenance)

![Main window](docs/screenshots/main_en.png)

**Edit mode**

![Edit mode](docs/screenshots/post_it_edit.png)

**Collapsed notes** (the top two are collapsed to just their title bars)

![Collapsed notes](docs/screenshots/post_it_collapsed.png)

## Requirements

- Windows 10 / 11 (x64)
- [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (pre-installed on Windows 11 and recent Windows 10; if missing, the MSI installer auto-downloads it from Microsoft — requires an internet connection)
- [Obsidian](https://obsidian.md/) (not required, but assumed for creating and editing target Markdown files)

## Installation

1. Download the released `Petatto-md_x.x.x_x64_ja-JP.msi`.
2. Double-click the installer.
3. If SmartScreen warns you (the warning is displayed in Japanese: "**Windows によって PC が保護されました**" / "Microsoft Defender SmartScreen は認識されないアプリの起動を停止しました"), click **"詳細情報"** (More info) → **"実行"** (Run anyway). Because the MSI is not code-signed, the publisher field shows **"不明な発行元"** (Unknown publisher) — this is expected (use at your own risk).

   ![SmartScreen warning (actual screen)](docs/screenshots/windows_warning.png)
4. Follow the wizard (default install path: `C:\Program Files\Petatto-md\`).
5. Launch **Petatto.md** from the Start menu (Apps & Features and the Start menu show `Petatto-md`; the running window title is `Petatto.md`).

### Uninstallation

Uninstall **Petatto-md** from "Apps & features" or "Settings → Apps".
The DB and logs remain after uninstallation. To remove them completely, delete the folders listed under "Data Storage Locations" below.

## About the Microsoft Store (MSIX) Edition

> ✅ **Now available on the Microsoft Store** → **[Get it from the Microsoft Store](https://apps.microsoft.com/detail/9N77B4HPVRBB)**

In addition to the GitHub MSI edition, Petatto.md is offered as an **MSIX edition** through the Microsoft Store. The Store edition has the following characteristics:

- **No SmartScreen warning** (Microsoft signs the package, so the "Unknown publisher" prompt shown by the MSI edition does not appear).
- **Clean install/uninstall** (installed and removed through the Store).

### ⚠️ Running the MSI and Store editions together is not recommended

Please use only one of them. Installing both splits how the state data (DB) is handled:

- **If you install both fresh**: sticky-note state such as position and color is **managed separately** by each edition and is not synced between them.
- **If you install the Store edition on a machine that already has the MSI edition**: the two **share the same state data (DB)**. Running them at the same time can conflict—for example, the same note may appear twice.

### Migrating from the MSI edition to the Store edition

- **The autostart setting (launch at Windows login) is not carried over.** In the Store edition, turn on "Launch automatically at Windows startup" again from the **Maintenance** card in the main window (the Store edition manages login autostart via the Windows StartupTask, so the MSI edition's setting does not transfer).
- As noted above, on a machine where the MSI edition remains, the DB is shared. If you do not need to keep the MSI edition, uninstall it first and then install the Store edition to consolidate your state into one place.

## First Run and Vault Setup

1. The main window opens with no vault configured.
2. Click **"Choose vault folder"** and pick the root folder of your Obsidian vault.
3. Petatto.md scans the vault and displays any Markdown file whose frontmatter contains `petatto-md: true` as a sticky note.

To change vaults later, click **"Change vault..."** in the vault card of the main window (a restart will be prompted).

> Tip: You can switch the UI language between Japanese and English from the **Language** section in the main window (the app restarts to apply).

## Pinning a Markdown File

### Method 1: Pin via the tray menu

Right-click the Petatto.md tray icon → **"New sticky note..."** → pick a Markdown file from your vault.
The `petatto-md: true` flag is automatically inserted into the file's frontmatter.

![Tray menu](docs/screenshots/tasktray_en.png)

### Method 2: Edit the frontmatter directly (in Obsidian)

Add YAML frontmatter at the top of the target file:

```markdown
---
petatto-md: true
---

# This Week's Tasks

- [ ] Prepare Monday meeting materials
- [x] File expense reports
- [ ] Reply to person X
```

When saved, Petatto.md auto-detects it and shows the sticky note on your desktop.

### Method 3: Create a new md file and pin it right away

When you want to put a fresh note on your desktop right now, you can do everything in Petatto.md — no need to create the file elsewhere first.

Right-click the Petatto.md tray icon → **"New md file..."** to open the popup.

![New md file popup](docs/screenshots/new_md_en.png)

1. Enter a **file name** (`.md` is added automatically)
2. **Save to** defaults to the vault root. Click **"Change..."** to pick another folder inside the vault (the choice is not remembered — the next time you open the popup it starts from the vault root again)
3. Click **"Create"** — the md file is created with `petatto-md: true` and immediately appears as a sticky note on your desktop

If an md file with the same name already exists, nothing is created and an error is shown (the existing file is left unchanged). **"Cancel"** or **Esc** closes the popup at any time.

### Unpinning

Click the **"×"** button on the sticky note header. The note is unpinned and disappears from your desktop (**the md file itself remains**).

What happens to the frontmatter is up to you — pick one under **"When removing a sticky note with ×"** in the **Sticky notes** card of the main window.

| Choice | The md after unpinning |
|---|---|
| **Delete the `petatto-md:` frontmatter key from the md file** (default) | The key is removed (and the whole frontmatter block disappears if no other keys remain) |
| **Keep `petatto-md: false` in the file** | The key stays and only its value flips to `false`. Other frontmatter keys and comments are preserved |

Keeping the flag lets you search for `petatto-md: false` in Obsidian to find **notes you used to have on your desktop**. The choice persists for subsequent unpins.

Either way, you can pin the note again from **"New sticky note..."** in the tray menu (files with `petatto-md: false` can be selected too).

> ⚠️ The sticky note's position, size, and color are discarded the moment you unpin. Re-pinning does not bring them back — it starts from the defaults.

### Excluding a folder from watching (`.petatto-ignore`)

For places like a Templates folder — where the `.md` files carry `petatto-md: true` but you don't want them as sticky notes — you can exclude the whole folder from watching.

Put a single **empty, extensionless file named `.petatto-ignore`** inside the folder you want to exclude. Every `.md` under that folder (including nested subfolders, at any depth) is then skipped by the scan and never becomes a sticky note, even if it has `petatto-md: true`.

- **How to create it**: Obsidian cannot create dot-files, so use **Explorer** or another OS-level tool (e.g. right-click inside the target folder → New → Text Document → rename it to `.petatto-ignore` and drop the extension). The contents can be empty.
- **Correct order**: **place `.petatto-ignore` first**, then edit `petatto-md` on the notes. If you do it the other way around, the note appears as a sticky for a moment, but **restarting the app** makes it stay away (your `.md` is left untouched). Do not use the **"×"** button here — it rewrites the `petatto-md` flag in the note itself to un-stick it, which is a different intent.
- **Notes already on screen**: Adding `.petatto-ignore` later does not close sticky notes that are currently open. They simply **stop coming back from the next app start**.
- **Scope**: Placing the marker directly in the vault root excludes the entire vault. Files inside an excluded folder cannot be pinned from **"New sticky note..."** in the tray either (you'll see "This file is in a location excluded from monitoring and cannot be turned into a sticky note"). Excluded folders can't be chosen as the save-to folder in **"New md file..."** either (you'll see "This folder is excluded from monitoring").
- **Names starting with `.`**: Even without `.petatto-ignore`, `.md` files whose name starts with `.` and `.md` files inside folders whose name starts with `.` never become sticky notes (they are treated as Obsidian's system locations). Choosing one from **"New sticky note..."** shows the same "excluded from monitoring" message as above.
- **Undo**: Delete `.petatto-ignore` and the folder returns to being watched from the next startup (or the next change to a file under it).

> If you use Obsidian's template feature, dropping in a `.petatto-ignore` is the reliable option. Renaming the folder to something dot-prefixed like `.Templates` is **not recommended** — Obsidian itself ignores dot-prefixed folders, so it would stop working as a templates folder.

## Sticky Note Operations

| Operation | How |
|---|---|
| Move | Drag the header |
| Resize | Drag the edges/corners (min 180×80px; not available while collapsed) |
| Collapse / expand | Click the collapse button (a down arrow) in the header — the note shrinks to just its title bar; click again to restore its size. While collapsed, editing the body, renaming, changing the font size, and resizing are unavailable (moving, changing color, and × still work) |
| Change color | Click the color button in the header — cycles through the 4 colors of the current palette (Milky / Vivid / Dark) |
| Change font size | Click the `A±` button in the header — popover `▲ Size N/5 ▼` provides 5 steps |
| Rename file | Double-click the file name in the header — inline edit (Enter to confirm, Esc to cancel) |
| Enter edit mode | Double-click the body |
| Exit edit mode | Click outside the edit area / press `Esc` |
| Toggle checkbox | Click `- [ ]` / `- [x]` |
| Click URL | Click http/https URLs in the body — opens in your default browser |
| Close (= unpin) | Click the **"×"** button in the header |
| Right-click menu | Right-click a note — collapse / expand, change color, open settings, help (official site), and unpin. "Copy" also appears when text in the body is selected (over the input field while editing the body or renaming the file, the usual editing menu appears instead) |

> If you have increased "Text size" in Windows (Settings → Accessibility), only the body text of a note follows that setting. The header, padding, and notifications are shown at the standard size.

### Supported Markdown Elements

Elements rendered in view mode:

- Headings (`#` through `######`)
- Lists (`-` / `*` / numbered)
- Checkboxes (`- [ ]` / `- [x]`, clickable to toggle)
- Emphasis (`**bold**` / `*italic*` / `~~strikethrough~~` / `__bold__` / `_italic_` / `***bold italic***`)
- Links (`[text](url)`) + raw http/https URLs (click to open in default browser)
- Plain text

**Unsupported** elements (images, code blocks, tables, blockquotes, horizontal rules, etc.) are shown as plain text (no crash). For the intentionally out-of-scope areas, see [Non-Goals](non_goals.en.md).

## System Tray

**Left-click** the Petatto.md tray icon to temporarily lift all visible sticky notes to the foreground — a one-action shortcut to summon notes hidden behind other windows without opening the menu (same as **"Bring all to front"** in the menu below).

**Right-click** to open the following menu:

- **Note list** (visible `●` / hidden `○`): Click to toggle visibility
- **Gather all to center**: Cascade-arrange stray notes near the center of the primary monitor
- **Bring all to front**: Temporarily lift all visible notes to the foreground
- **New sticky note...**: Pick a Markdown file from your vault to pin
- **New md file...**: Enter a file name to create a new md file in your vault and pin it right away
- **Settings...**: Open the main window (vault operations, appearance, data folder access)
- **Quit**: Exit the app (all notes fade out and close)

## Data Storage Locations

| Type | Path |
|---|---|
| Note positions, sizes, colors, font size, collapsed state (DB) | `%LOCALAPPDATA%\com.just2enough.petatto-md\petatto.sqlite` |
| Logs | `%LOCALAPPDATA%\com.just2enough.petatto-md\logs\petatto.log` (5MB × 5 generations rotated) |

The DB and logs live under the same parent folder. Click **"Open data folder"** in the main window to open this folder in Explorer (for bug reports; see "Troubleshooting & Crash Reports" below).

Petatto.md does **not** write per-note state (position, color, etc.) into the Markdown files themselves. Only the `petatto-md: true` flag in the frontmatter is the source of truth for "is this pinned?".

## Troubleshooting & Crash Reports

Petatto.md **does not send crash reports automatically** (zero-telemetry policy). Instead, users manually collect local logs and report them.

### How to Collect Logs

1. Click **"Open data folder"** in the main window — Explorer opens `%LOCALAPPDATA%\com.just2enough.petatto-md\`.
2. Inside the folder, copy `logs\petatto.log` (and, if needed, older logs rotated out after 5MB, named `petatto_<date-time>.log`, e.g. `petatto_2026-11-14_10-30-00.log`).
3. **Check for personal information**: Logs replace your vault location with `<vault>` and your user folder (`C:\Users\<name>`) with `%USERPROFILE%`, but not every occurrence is caught (for example, lines written by versions before this replacement was added, or when your vault is a drive root or the parent of your user folder). The names of files and folders inside your vault also remain. Before sharing, check for user names, folder names, and file names, and redact as needed.
4. Report via one of the following:
   - **note article comments (Japanese)**: https://note.com/just2enough/n/n0e7c73253b99
   - **GitHub Issues (for bug reports with log attachments)**: https://github.com/Just2enough/petatto-md-releases/issues

### Common Issues

- **No notes shown**: Check that the vault is set correctly (Main window → vault card). Make sure files have `petatto-md: true` in the frontmatter.
- **A note went off-screen**: Use **"Gather all to center"** or **"Bring all to front"** in the tray menu (or **left-click** the tray icon to bring them to the front).
- **A note shows an error instead of its body**: The md can't be read (another app has it locked, a cloud-synced file is offline, etc.). The note's position and color are kept. Once the file is readable again, press **"Rescan"** in the main window to reload it. While it can't be read, "×" (unpin) doesn't work either (to get the note out of the way, hide it from the note list in the tray menu).
- **Old notes remain after vault change**: Restart the app (prompted by the main window).
- **SmartScreen warning**: When you first double-click the MSI, "**Windows によって PC が保護されました**" (Windows protected your PC) appears. Click **"詳細情報"** (More info) → **"実行"** (Run anyway). Because the MSI is not code-signed, the publisher field shows **"不明な発行元"** (Unknown publisher) — use at your own risk.

## License

Copyright © 2026 Just2enough. All rights reserved.

Petatto.md is **free for both personal and organizational use**. Redistribution, modification, and reverse engineering are prohibited.

See the bundled [LICENSE](LICENSE) file for full terms.

This software is built on top of many open-source components. For the full list of components and their license texts, see the bundled [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Support the Development ☕

If you find this tool useful, your support helps me keep building it.

<a href="https://github.com/sponsors/Just2enough">
  <img src="https://img.shields.io/badge/Sponsor-EA4AAA?style=flat&logo=github-sponsors&logoColor=white" alt="GitHub Sponsors" />
</a>
<a href="https://www.buymeacoffee.com/just2enough">
  <img src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee" />
</a>
