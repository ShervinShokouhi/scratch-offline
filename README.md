# Scratch Offline

**A bilingual (English / فارسی) Scratch-style visual programming IDE in a single HTML file — fully offline, zero dependencies, no build step.**

[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](LICENSE)
![Single file](https://img.shields.io/badge/app-single%20HTML%20file-855CD6)
![Dependencies](https://img.shields.io/badge/dependencies-none-59C059)
![Offline](https://img.shields.io/badge/works-offline-FFAB19)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-FF8C1A)

**English** | [فارسی](README.fa.md)

![English UI](docs/screenshot-en.png)

The default interface language is **Persian (فارسی)** with a fully mirrored right-to-left layout; switch to English (LTR) with one click on the language button in the top bar.

---

## Features

### Programming

- **96 drag-and-drop blocks** in 9 categories: Motion (17), Looks (14), Sound (6), Events (6), Control (11), Sensing (10), Operators (18), Variables (5), Pen (9)
- Multiple sprites + Stage, built-in sprite library, image upload, sprite import/export (`.sprite.json`)
- Built-in paint editor: brush, eraser, line, rectangle, oval, flood fill, color picker, **text tool, select & move, flip horizontal/vertical, set costume rotation center, canvas zoom**, undo
- Speech bubbles, ask & answer, on-stage variable monitors, message broadcasting
- Green flag / stop all, turbo mode, small / large / full-screen stage
- **Debugger** — pause & step buttons in the stage header (next to the green flag): pause all running scripts, then execute them **one block at a time** (step); while paused, the currently running block keeps its yellow glow and waiting blocks stay frozen (timers and glides freeze too)
- **Block help** — right-click any block in the workspace → *Help*: shows the block itself, its category and type, a plain-language description and a usage example — in Persian or English, following the UI language
- **Standalone HTML export** — File → *Export as HTML (standalone player)* saves the whole project as one self-contained web page that plays the project **without the editor** (green flag, stop, pause, step, full-screen) — perfect for class presentations
- **Backpack** — save blocks for reuse; persists on the device
- Two ready-made example projects (File → Examples)

### Editor

- Undo / redo, zoom (buttons or `Ctrl` + mouse wheel), block cleanup, comments, right-click context menus
- Block reference via right-click → *Help* (bilingual, with examples)
- Autosave to browser storage; save / load projects as `.json` files

### Languages & layout

- One-click language switch in the top bar: **فارسی ⇄ English**
- Persian is the default, with complete right-to-left mirroring of every UI element
- The Edit menu is available both as a dropdown and as quick icons in the top bar

### Mobile & tablets

- On screens narrower than ~900 px the layout stacks vertically: stage on top, code area in the middle, block palette at the bottom
- The category tabs become a horizontal chip row, and every panel (stage, sprites, blocks) is **collapsible** with one tap on its ▾ button
- Touch-friendly targets on the stage (drag sprites, click hats)

### Technical

- The whole application is **one self-contained `index.html`** (~250 KB)
- **No server, no installation, no internet connection, no build step**
- Vanilla HTML/CSS/JS — no frameworks, no external libraries
- Runs in any modern desktop or mobile browser
- Exported player pages are single self-contained `.html` files too — same engine, zero editor UI

## Run it

1. **Just open it** — download `index.html` and double-click it. That's all.
2. **Local server** (optional): `python3 -m http.server 8000` → http://localhost:8000
3. **Online** — deploy on GitHub Pages, see below.

Exported player pages (File → *Export as HTML*) open the same way — just double-click the downloaded `.html` file.

## Deploy to GitHub Pages

This repository ships with a ready-made workflow ([`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)):

1. Push this repository to your GitHub account (default branch: `main`).
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, set **Source: GitHub Actions**.
4. Wait for the *Deploy to GitHub Pages* workflow to finish (it runs automatically on every push to `main`).
5. Open `https://<your-username>.github.io/<repo-name>/`.

No build step is needed — the workflow publishes the repository root as a static site.

## Recommended repository settings — copy, fork & merge freely

Copying, forking and merging are **completely free** in this project. Check these GitHub settings once so it stays that way:

| Setting | Where on GitHub | Recommended value |
|---|---|---|
| Visibility | Settings → General | **Public** |
| Forking | Settings → General → Features | **Allow forking** ✓ |
| Issues | Settings → General → Features | ✓ (bug reports & ideas) |
| Pull requests | Settings → General → Pull Requests | ✓ Merge commits, ✓ Squash merging, ✓ Rebase merging |
| Branch updates | Settings → General → Pull Requests | ✓ Suggest updating pull request branches |
| Pages | Settings → Pages | Source: **GitHub Actions** |
| Actions | Settings → Actions → General | **Allow all actions and reusable workflows** |

With these settings anyone can **copy** the code (permitted by GPL-3.0), **fork** the repository with one click, and **open a Pull Request** — every merge into `main` happens through free, open PRs.

## Repository structure

```
.
├── index.html                        # the whole application (single file)
├── README.md                         # English introduction (this file)
├── README.fa.md                      # معرفی فارسی
├── LICENSE                           # GPL-3.0
├── CONTRIBUTING.md                   # how to contribute & merge changes back
├── docs/
│   ├── screenshot-en.png             # English (LTR) UI
│   └── screenshot-fa.png             # فارسی (RTL) UI
└── .github/
    ├── workflows/deploy.yml          # GitHub Pages deployment
    ├── ISSUE_TEMPLATE/               # bug report & feature request forms
    └── PULL_REQUEST_TEMPLATE.md
```

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Ctrl+C` / `Ctrl+V` | Copy / paste blocks |
| `Ctrl+A` | Select all scripts |
| `Delete` / `Backspace` | Delete selection |
| `Ctrl` + mouse wheel | Zoom the workspace |
| `Esc` | Clear selection / close menus |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

Fork → branch → change `index.html` → test in a browser → Pull Request. Improvements are merged back into this main repository so that everyone benefits.

## License

This project is licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).

In short: you are **free to copy, fork, modify and redistribute** this application. In return, the copyleft of GPL-3.0 requires that any modified version you share is **also published under GPL-3.0 together with its full source code** — and this project's policy is that changes be **merged back into the main repository** via Pull Request, so every improvement returns to everyone.

## Author

**Shokouhi Shervin** — شروین شکوهی
