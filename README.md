<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/fx-dark.svg">
    <img src="docs/images/fx-light.svg" width="140" alt="Fx">
  </picture><br>
  Findx
</h1>

<p align="center">
  <strong>A native multi-pane file manager for macOS</strong><br>
  Manage files across panes and columns, with built-in Mac file tools.
</p>

<p align="center">
  <a href="README.zh-CN.md"><img src="docs/images/zh.svg" alt="中文" height="32"></a> &nbsp; <a href="https://github.com/levy-ql/Findx#readme"><img src="docs/images/en-active.svg" alt="English" height="32"></a>
</p>

<p align="center">
  <a href="https://github.com/levy-ql/Findx/releases/latest"><img src="https://img.shields.io/badge/release-v1.0-5082e6" alt="release v1.0"></a>
  <img src="https://img.shields.io/badge/macOS-26%2B%20Apple%20Silicon-000000" alt="macOS 26+ Apple Silicon">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-orange" alt="license GPL-3.0"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/levy-ql/Findx/releases/latest/download/Findx.dmg">Download Findx.dmg</a></strong> ·
  <a href="#installation">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#keyboard-shortcuts">Shortcuts</a> ·
  <a href="https://github.com/levy-ql/Findx/releases">Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#feedback">Feedback</a>
</p>

Findx is designed to feel native to macOS, with multi-pane browsing and built-in tools for archives, PDF processing, and more.

## One window, several folders

Keep Downloads on the left and open two destinations on the right. Drag invoices into Accounts and photos into Pictures without losing your place in Downloads.

<p align="center">
  <img src="docs/images/panes-en.webp" width="800" alt="Dragging a tab to split the window, then opening a third pane">
</p>

Drag a tab to any edge to split a pane, or start with one of **12 layouts**. Each pane has its own tabs and view. Browse photos in a gallery while keeping a list of filenames next to it. Save a workspace for each project and pick up where you left off.

## A shelf for files you need together

The slides are on your desktop, the budget is in Documents, and the latest draft is still in Downloads. Press <kbd>⌘J</kbd> as you find each file, then share all three from the **Shelf**.

<p align="center">
  <img src="docs/images/shelf-en.webp" width="800" alt="Adding a project plan, presentation, and budget to the Shelf">
</p>

Already dragging a file? Shake the pointer from side to side to bring up the floating Shelf. It works across Findx windows. Clearing the Shelf leaves the originals where they are.

## Everyday file tools, built right in

Managing files on a Mac often means juggling separate apps for archives, image compression, PDF merging, diffs, and Finder extensions. Findx puts those tasks directly inside your context menu and Inspector, so you can finish them right where your files live.

Reorder, group, and nest context menu commands however you like, and bring in installed Finder extensions when you need them. Double-click an archive to extract it in place, or inspect archives under 50 MB right inside the Inspector without extracting first.

## Features

### Browse and search

- **Quick Look.** Press Space to preview a file. Use the arrow keys to step through the current folder—or the active subfolder in Column View.
- **Filters.** Narrow the current folder by keyword, wildcard, or regular expression. Include subfolders when you need to look deeper.
- **Saved searches.** Combine file type, tags, dates, and contents in Spotlight. Save a search such as “PDFs modified this week” and reopen it as the results change.
- **Folder views.** Group files by kind, date, size, or Finder tag across List, Icon, Column, and Gallery views with per-view icon sizes. Save a view for one folder or apply it to its subfolders.

### Organize and edit

- **Custom context menus.** Reorder, group, and create submenus, and include third-party Finder extensions. Copy full paths, filenames, or shell-escaped paths; open in a split pane or Terminal; wrap selections in a new folder; lock files; or delete immediately.
- **Archives.** Automatically strips `.DS_Store`, `__MACOSX`, and other macOS clutter when compressing so Windows extracts cleanly without garbled filenames. Double-click to extract in place, and browse or open items inside archives under 50 MB directly in the Inspector.
- **Images and PDFs.** Compress by preset or target MB, convert between popular formats, merge Word / PDF / image files in order, extract text with OCR, strip privacy metadata, remove backgrounds, rotate or flip, and extract specific pages.
- **Diffs, rename, and editing.** Compare two text files or folders side by side; batch rename, verify checksums, and edit Markdown drafts in the Inspector.
- **Finder integration.** Use Finder’s Services menu to send files to the Shelf, rename a batch, or create an archive.

### Transfer and verify

- **Servers and cloud storage.** Browse SFTP, FTP, WebDAV, and S3 in a regular pane. Connect Google Drive, OneDrive, Dropbox, or Box through the cloud setup wizard.
- **Drag and drop.** Open two connections side by side and drag files between them, or drop a local file into a remote folder to upload it.
- **Folder sync.** Preview changes before updating a local folder. Files that exist only at the destination stay there.
- **Checksums.** Compare a copy with the original or paste a published hash to verify a download.

## Installation

Findx requires **macOS 26 or later** on a Mac with **Apple silicon**.

1. [Download Findx.dmg](https://github.com/levy-ql/Findx/releases/latest/download/Findx.dmg) and open the disk image.
2. Drag **Findx** into **Applications** and launch it from there.

The download includes 7-Zip and rclone. You don’t need Homebrew.

> The current build is locally signed and has not been notarized by Apple. macOS may display a warning on first launch.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Switch panes / switch tabs | <kbd>Tab</kbd> / <kbd>⌃Tab</kbd> |
| New tab / reopen a closed tab or pane | <kbd>⌘T</kbd> / <kbd>⇧⌘T</kbd> |
| Enter a folder path | <kbd>⌘L</kbd> |
| Filter this folder / search with Spotlight | <kbd>⌘F</kbd> / <kbd>⌥⌘F</kbd> |
| Copy / move to another pane | <kbd>⇧⌘C</kbd> / <kbd>⇧⌘M</kbd> |
| Add to the Shelf / toggle the floating Shelf | <kbd>⌘J</kbd> / <kbd>⌃⌘J</kbd> |
| Connect to a server | <kbd>⌘K</kbd> |

## FAQ

<details>
<summary>What happens if a file with the same name already exists?</summary>

For local copies and moves, Findx keeps both files. Folder sync works differently. It compares modification dates and shows you which files it will update before you proceed.

</details>

<details>
<summary>Can I undo a local file operation?</summary>

Press <kbd>⌘Z</kbd> during the same session. Findx won’t overwrite a new file that has taken the original name. If you’ve already quit, look in the Trash for deleted files.

</details>

## Feedback

[Search existing issues](https://github.com/levy-ql/Findx/issues) or [open a new one](https://github.com/levy-ql/Findx/issues/new). For a bug, include your macOS and Findx versions, what you did, and what happened. Please hide personal paths and server addresses in screenshots.

## Acknowledgements

Findx uses [rclone](https://rclone.org/) for remote storage, [7-Zip](https://www.7-zip.org/) for archives, and [Swift Markdown](https://github.com/swiftlang/swift-markdown) for Markdown previews.

Special thanks to [OpenAI Codex](https://openai.com/codex/) and [Google Antigravity](https://antigravity.google/) for assisting with development, debugging, and testing.

## License

The Findx source code in this repository is licensed under the [GNU General Public License v3.0 only](LICENSE) (`GPL-3.0-only`). [Third-party components](docs/THIRD-PARTY-NOTICES.md) retain their respective licenses.
