<div align="center">
  <img src="./assets/banner.svg" alt="zy2755 — turning everyday friction into tiny tools" width="100%">
</div>

<br>

I'm the kind of person who, when I hit a small annoyance, doesn't think "I'll just live with it" — I think "let me write a tool for that."

Mostly **Android** (Kotlin + Compose), **Python** scripts, and **TypeScript** tooling, plus a steady stream of small desktop utilities for Windows.
One preference I can't hide: **Liquid Glass**. For that little bit of refraction and blur, I'll rebuild a bottom bar a dozen times over.

🌿 **[小睦聚合 (Xiaomu Hub)](https://zy2755.github.io/zy2755/)** — a small homepage of mine: handy links, dashboards, anime and notes. It's a static site served by GitHub Pages from the `docs/` folder of this repo.

<br>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=zy2755&show_icons=true&theme=tokyonight&rank_icon=github" alt="zy2755's GitHub stats">
</div>

<br>

### 🧊 Currently tinkering

- **小睦聚合** — my static homepage (links, dashboards, anime, notes), served by GitHub Pages from this repo
- **Project Hub** — keeping local project folders and their GitHub repos in sync: scan & import, live Git status, one-click jump
- **Liquid Glass & acrylic** — recreating that iOS 26 refraction in Android Compose and on the web, plus a Win11 Fluent Acrylic design language
- **AnonSchedule** — my own timetable app, wired into the school's academic system and Xuexitong
- **AI agent tooling** — MCP servers, usage scraping, browser automation, DeepSeek Harness plugins
- **Game dailies automation** — the MaaFramework stack

<br>

### 📦 Projects

**UI & visual**

| Project | What it is | Stack |
| :-- | :-- | :-- |
| [liquid-glass-bottom-bar](https://github.com/zy2755/liquid-glass-bottom-bar) | A reusable, cross-app take on the Liquid Glass bottom bar: production-grade Compose implementation plus SVG displacement-map refraction on the web, with a parameter cheat sheet and fallback strategy | Kotlin |
| [fluent-acrylic-ui](https://github.com/zy2755/fluent-acrylic-ui) | Win11 Fluent Acrylic dark glassmorphism design language — an agent skill plus live HTML specimens | HTML |

**Android**

| Project | What it is | Stack |
| :-- | :-- | :-- |
| [AnonSchedule](https://github.com/zy2755/AnonSchedule) | Timetable app: weekly view / academic-system import / Xuexitong / home-screen widget / Liquid Glass | Kotlin |
| [zhazi-editor](https://github.com/zy2755/zhazi-editor) | An open-source Android **.docx** editor: Chinese text breaks into word chips, tap to format font, size or colour — no long-press dragging | Kotlin |
| [splitpatch](https://github.com/zy2755/splitpatch) | Splits LSPatch / NPatch embedded-mode APKs back into the original app and its modules (Windows GUI + native Android) | Python |
| [MuFileTools-Android](https://github.com/zy2755/MuFileTools-Android) | The Android side of my file converter: page extraction / PDF toolbox / Word table-of-contents / image tools, fully local | Kotlin |

**Desktop utilities**

| Project | What it is | Stack |
| :-- | :-- | :-- |
| [project-hub](https://github.com/zy2755/project-hub) | Project Hub: maps local project folders to their GitHub repos — scan & import, live Git status, quick filters, plus commit/push and releases without opening a terminal. Zero dependencies | Python |
| [picline](https://github.com/zy2755/picline) | PicLine — pin every screenshot to a clothesline at the top of your screen | Rust |
| [video-frame-grab](https://github.com/zy2755/video-frame-grab) | Drop in a video, land on the exact frame, export it as an image. Frame-accurate (formula verified against full-decode ground truth), hover thumbnails along the timeline, batch interval export | Python |
| [MuFileTools](https://github.com/zy2755/MuFileTools) | File converter: PDF / Word / Excel → images or files, plus image → ICO | Python |
| [chunkdl](https://github.com/zy2755/chunkdl) | Multi-threaded, resumable downloader built on the standard library alone (Python 3.7+), with a drag-and-drop `.bat` entry and a portable exe | Python |
| [uu-custom-screensaver](https://github.com/zy2755/uu-custom-screensaver) | Swaps the UU Remote privacy screensaver for your own image: your screen shows what you want, the remote view still gets a normal desktop | Python |
| [apk-version-viewer](https://github.com/zy2755/apk-version-viewer) | Look inside an Android APK on Windows: version info, drag-and-drop import, side-by-side old/new comparison | Python |
| [pycharm-project-renamer](https://github.com/zy2755/pycharm-project-renamer) | Renames a PyCharm project folder and fixes the hardcoded absolute paths in `.venv` and `.idea` so you don't have to reinstall dependencies. Batch mode supported | Python |
| [m4s-merge](https://github.com/zy2755/m4s-merge) | Losslessly merges m4s video and audio streams (e.g. downloaded from Bilibili) into an mp4 — Windows GUI, zero install | PowerShell |
| [display-dimmer-zh](https://github.com/zy2755/display-dimmer-zh) | Unofficial Simplified Chinese localization toolkit for Display Dimmer (tools and dictionary only, no binaries bundled) | C# |

**AI agents & automation**

| Project | What it is | Stack |
| :-- | :-- | :-- |
| [browser-ref-mcp](https://github.com/zy2755/browser-ref-mcp) | A reliable browser-control MCP server for AI agents: click by ref, self-healing sessions, no browser download | TypeScript |
| [dsh-wb-timeline](https://github.com/zy2755/dsh-wb-timeline) | WorkBuddy-style question ruler navigator for DeepSeek Harness desktop (a Cordis plugin) | JavaScript |
| [wb-usage-fetchers](https://github.com/zy2755/wb-usage-fetchers) | Usage scraping for AI coding tools, with credit-expiry alerts | Python |
| [MaaBAHelper](https://github.com/zy2755/MaaBAHelper) | Daily-task automation for Blue Archive (CN), built on MaaFramework PI V2 | Python |

**Game tooling**

| Project | What it is | Stack |
| :-- | :-- | :-- |
| [arknights-ship-protocol-tool](https://github.com/zy2755/arknights-ship-protocol-tool) | A lookup tool for Arknights' Ship Protocol mode — pacts, operators and strategies, on Windows and Android | Dart |

<br>

### 🗂 What's in this repo

This repo does double duty: it renders the profile you're reading, and its `docs/` folder is the source of [小睦聚合](https://zy2755.github.io/zy2755/), served by GitHub Pages.

| Path | Role |
| :-- | :-- |
| `README.md` · `assets/banner.svg` | this profile page and its banner |
| `docs/index.html` | 小睦聚合 — page layout |
| `docs/data.js` | every line of site copy and every link (the file to edit) |
| `docs/theme.css` | theme styling |
| `docs/bg-pc*.svg` · `docs/bg-mobile*.svg` | four skins — default / dark / mint / warm — each in desktop and mobile variants |
| `docs/favicon*` · `docs/apple-touch-icon.png` · `docs/og-image.js` | icons and the link-preview image |

<br>

### 🧰 Toolbox

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)

<br>

### 🍃 A few things about me

- I believe **the best tool is the one that solves exactly your own problem** — which is why everything here is something I actually use
- If something is worth looking at, it's worth getting right; dropping a single frame of animation bothers me
- My habit: get it working locally first, then bring it up here
- Zero dependencies whenever possible — if the standard library can do it, I won't add a package

<br>

<div align="center">
  <sub>If nobody is going to write that tool for you, write it yourself.</sub>
</div>
