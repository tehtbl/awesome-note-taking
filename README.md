<div align="center">
  <img src="media/logo.svg" alt="Awesome Note-Taking" width="400">
  <br><br>
  <p><strong>The most comprehensive, community-curated collection of note-taking tools.</strong><br>
  Open source &amp; proprietary — organized, rated, and actively maintained.</p>
  <br>
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <img src="https://img.shields.io/github/stars/tehtbl/awesome-note-taking?style=social" alt="Stars">
  <img src="https://img.shields.io/github/last-commit/tehtbl/awesome-note-taking" alt="Last Commit">
  <img src="https://img.shields.io/github/contributors/tehtbl/awesome-note-taking" alt="Contributors">
  <img src="https://img.shields.io/badge/projects-200%2B-blue" alt="Projects">
  <br><br>
</div>

> **What is this?** A hand-picked directory of 200+ note-taking apps, PKM tools,
> and knowledge management software — from simple markdown editors to full
> knowledge graphs. Whether you're a developer, student, writer, or researcher,
> you'll find the right tool here.
>
> *Know a great tool that's missing?*
> [Open a PR](contributing.md) — contributions are very welcome!

## Legend

| Icon | Meaning |
|:----:|:--------|
| 📖 | Notes stored in **plain text** (Markdown, org-mode, wiki, etc.) |
| 📕 | Notes stored in a **database** or proprietary format |
| 🤖 | **Android** support or app (see also [Termux](https://termux.dev/) for CLI tools) |
| 🍎 | **iOS** support or app |
| 👍 | **Recommended** — in active use for years by a PR author |
| 🔁 | Built-in **multi-device sync** (alternatively: [Syncthing](https://syncthing.net/) or any cloud provider) |
| 🔒 | **End-to-end encryption** support |
| ⚠️ | **Archived / abandoned** — kept for reference but no longer maintained |

## Contents

- [Open Source](#open-source)
  - [Native GUI](#native-gui)
  - [CLI](#cli)
  - [TUI](#tui)
  - [Editor Plugin](#editor-plugin)
  - [Electron](#electron)
  - [Tauri](#tauri)
  - [Web UI](#web-ui)
- [Proprietary](#proprietary)
- [Quick Comparison](#quick-comparison)
- [Contributing](#contributing)

## Open Source

### Native GUI

- 📖🤖 [Aether Omni](https://github.com/12kareem2323-png/aether-omni) - Local-first Markdown notebook for macOS with inline whiteboards and drawing, plus an Android preview. `MIT` `Swift/SwiftUI`
- 📕🍎🤖🔁 [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) - Open source alternative to Notion. Supports macOS, Windows, Linux, iOS, and Android. `AGPL-3.0` `Flutter/Dart`
- 📕 [Cherrytree](http://www.giuspen.com/cherrytree) - A hierarchical note-taking app featuring rich text and syntax highlighting. `GPL-3.0` `Qt/C++`
- 📕🍎🔁 [DailyVox](https://github.com/intrepidkarthi/dailyvox) - Free AI voice diary for iOS with on-device transcription, mood tracking, Digital Twin, and knowledge graph. 100% offline, optional iCloud sync. `MIT` `Swift/SwiftUI`
- 📕🍎🔁 [Flowie](https://github.com/wesleyel/flowie) - Fast, keyboard-first outliner with backlinks, live mirrors, and native LaTeX math; notes stay local with optional iCloud or self-hosted sync. `GPL-3.0` `Rust/GPUI`
- 📖 [Fluster](https://fluster-one.vercel.app) - All-in-one note-taking solution for modern students and academics, powered by Rust with integrated AI. `?` `Rust/TypeScript`
- 📖 [Folio](https://github.com/iK4w4/Folio) - Portable offline Markdown notes app for Windows with plain files on disk and instant autosave. `MIT` `Rust`
- 📖🍎🤖🔁 [GitJournal](https://github.com/GitJournal/GitJournal) - Open source markdown notes editor with integrated Git syncing. Supports iOS, Android, Linux, and macOS. `AGPL-3.0` `Flutter/Dart`
- 📖 [Knopo](https://github.com/alkalim/Knopo) - Native macOS outliner with block trees, page and block references, embeds, queries, backlinks, and plain Markdown storage. `AGPL-3.0` `Swift/SwiftUI`
- 📕🔁 [Koru](https://github.com/koruworks/mono) - Local-first workspace for notes, docs, and files with terminal tabs, direct device sync, and a local MCP server. Imports Evernote, Notion, OneNote, Google Docs, and Markdown. `MPL-2.0` `Rust`
- 📖 [Leafnote](https://github.com/chtj1024/leafnote) - Lightweight, offline, Notion-style block Markdown editor for Windows that edits local .md files directly. `MIT` `C#/WebView2/Node.js`
- 📖 [Leo](https://leo-editor.github.io/) - PIM, IDE, and outliner that accelerates the work flow of programmers, authors, and web designers. `MIT` `Python`
- 📖 [Liubai](https://liubai.echovic.com/en/) - Mac-first Markdown editor that keeps every note as a plain .md file, with wiki links, backlinks, math, and Word export. `MIT` `Go/TypeScript`
- 📖 [Loam](https://loam.md) - Native macOS Markdown notebook where every feature is a plugin and notes are kept as plain files on disk. `MIT` `Swift/SwiftUI`
- 📕 [Metis](https://github.com/crueber/metis) - Local-first knowledge workspace with block pages, embedded databases, diagrams, whiteboards, and a self-hosted team server. `MIT` `Go`
- 📕🤖🔁 [Noteelus](https://github.com/Noteelus/Noteelus) - Offline-first Markdown notes app for macOS, Windows, and Android with live math tables, charts, offline maps, Spaces, whiteboards, and optional Google Drive sync. `AGPL-3.0` `Kotlin Multiplatform/Compose`
- 📖🤖🔒🔁 [Numen](https://github.com/jiva-studio/numen) - Desktop app for notes and learning with plain Markdown files, linked notes, a graph, and spaced-repetition flashcards; plugins add OCR, speech-to-text, and an AI agent with an MCP server. `AGPL-3.0` `Wails/Go+Vue`
- 📖 [QOwnNotes](https://www.qownnotes.org/) - Open source plain-text file markdown note-taking application with Nextcloud / ownCloud integration. `GPL-2.0` `Qt/C++`
- 📖 [Red Notebook](https://rednotebook.app/) - Open source desktop journal using plain-text files. `GPL-2.0` `Python/GTK`
- 📕 [Revu](https://github.com/JuliusBrussee/revu-swift) - Local-first spaced repetition note-taking app for macOS with FSRS scheduling, Anki import, and study guides. `GPL-3.0` `Swift/SwiftUI`
- 📖 [Rivet Notes](https://github.com/rivetsoft/apps/tree/main/apps/rivet-notes) - Markdown notes in plain folders for Linux, with links between notes, properties, daily notes, and todos. `MIT OR Apache-2.0` `Rust/egui`
- 📕 [Rnote](https://rnote.flxzt.net/) - Open source vector-based drawing app for sketching, handwritten notes, and annotating documents and pictures. `GPL-3.0` `Rust/GTK`
- 📕🍎🤖🔒🔁 [Saber](https://saber.adil.hanney.org/) - The cross-platform open-source notes app built for handwriting. `GPL-3.0` `Flutter/Dart`
- 📖🤖🔁 [Silica](https://github.com/lw-xiong/Silica) - Native Rust/GPUI alternative to Obsidian that opens existing Obsidian vaults unchanged, with no import or conversion. `MIT` `Rust/GPUI`
- 🤖🔁⚠️ [Tomboy](https://wiki.gnome.org/Apps/Tomboy) - GNOME desktop note-taking application for Linux, Windows, and macOS. Original project abandoned; see [tomboy-ng](https://github.com/tomboy-notes/tomboy-ng) for the active successor. `LGPL-2.1` `C#/Mono`
- 📕 [treesheets](https://github.com/aardappel/treesheets) - Free form data organizer using hierarchical spreadsheet. `Zlib` `C++`
- 📕🤖🔒🔁 [Vynote](https://github.com/santiagofr1/Vynote) - Handwritten notes for Android tablets with a stylus, with Linux and Windows apps, PDF annotation, and optional end-to-end encrypted sync through your own Google Drive. `GPL-3.0` `Flutter/Dart`
- 📖 [Zim Desktop Wiki](https://zim-wiki.org/) - Open source multi-platform desktop GUI to manage a collection of local wiki pages. `GPL-2.0` `Python/GTK`

<p align="right"><a href="#contents">back to top</a></p>

### CLI

- 📖 [IWE](https://github.com/iwe-org/iwe) - A markdown-based knowledge management tool with CLI and LSP server. Turns markdown files into a navigable graph with backlinks and link completion. Works with VS Code, Neovim, Zed, and Helix. `Apache-2.0` `Rust`
- 📖 [jn](https://github.com/joereynolds/jn) - A CLI note taker and task manager with fuzzy finding at the forefront. `MIT` `Nim`
- 📕 [lifeos-cli](https://github.com/liujuanjuan1984/lifeos-cli) - A terminal-native LifeOS for notes, linked tasks, schedules, events, and timelogs. `Apache-2.0` `Python`
- 📖 [nb](https://github.com/xwmx/nb) - A command line and local web note-taking, bookmarking, archiving, and knowledge base application. `AGPL-3.0` `Shell`
- 📖 [todo-txt](https://github.com/todotxt/todo.txt-cli) - A simple and extensible shell script for managing your todo.txt file. `GPL-3.0` `Shell`
- 📖 [Wenlan](https://github.com/wenlan-app/wenlan) - Local source-backed AI knowledge base for agents, with maintained Markdown pages, citations, and CLI, MCP, and HTTP access. `Apache-2.0` `Rust`
- 📖 [zk](https://github.com/mickael-menu/zk) - A command-line tool helping you to maintain a plain text Zettelkasten or personal wiki. `GPL-3.0` `Go`

<p align="right"><a href="#contents">back to top</a></p>

### TUI

- 📖 [FuzPad](https://github.com/JianZcar/FuzPad) - A minimalistic note management solution powered by fzf. `GPL-3.0` `Shell`
- 📖 [Toney](https://github.com/SourcewareLab/Toney) - A fast, lightweight, terminal-based note-taking app for the modern developer. `MIT` `Go`

<p align="right"><a href="#contents">back to top</a></p>

### Editor Plugin

- 🤖 [Emacs](https://www.gnu.org/software/emacs/) - An open source, cross-platform, extensible, and customizable text editor. `GPL-3.0` `C/Emacs Lisp`
  - 📖 [Deft](https://github.com/jrblevin/deft) - An Emacs mode for quickly browsing, filtering, and editing directories of plain text notes, inspired by Notational Velocity. `BSD-3-Clause` `Emacs Lisp`
  - 📖 [howm](https://kaorahi.github.io/howm/) - Note-taking tool on Emacs that can be combined with any format. `GPL-2.0` `Emacs Lisp`
  - 📖 [Hyperbole/Koutliner](https://www.gnu.org/software/hyperbole/) - Multi-level autonumbered hypertextual outliner for Emacs. `GPL-3.0` `Emacs Lisp`
  - 📖⚠️ [Org-brain](https://github.com/Kungsgeten/org-brain) - Concept mapping in Emacs using org-mode. Last commit 2023; appears unmaintained. `MIT` `Emacs Lisp`
  - 📖 [Org-mode](https://orgmode.org/) - Plain-text markup and major mode for keeping notes, authoring documents, computational notebooks, and literate programming. `GPL-3.0` `Emacs Lisp`
  - 📖 [Org-roam](https://www.orgroam.com/) - Plain-text personal knowledge management system inspired by Roam Research. `GPL-3.0` `Emacs Lisp`
- 📖 [Sanemark](https://github.com/nkitsaini/sanemark) - Markdown language server for note-taking in VS Code, Zed, and other LSP clients, with file links, daily notes, and formatting. `MIT` `Rust`
- 📖 [See the Forest Atlas](https://github.com/SeeTForest/seetheforest-obsidian-plugin) - Obsidian plugin that renders local vault links as an interactive knowledge constellation with Personal Knowledge Card PNG export and two star mini-games. `MIT` `TypeScript`
- 📖 [vim-wiki](https://github.com/vimwiki/vimwiki) - A personal wiki for Vim — a number of linked text files with their own syntax highlighting. `MIT` `Vim Script`
- Visual Studio Code - Microsoft text editor.
  - 📖 [Emanote](https://github.com/srid/emanote) - A structured view of your plain-text notes. Successor to Neuron. `AGPL-3.0` `Haskell`
  - 📖 [Foam](https://foambubble.github.io/) - VSCode plugin for personal knowledge management inspired by Roam Research. `MIT` `TypeScript/VSCode`

<p align="right"><a href="#contents">back to top</a></p>

### Electron

- 📕 [Acard](https://github.com/Hakubisual/open-notion-acard) - Local-first, self-hostable Notion-style workspace with a block editor, databases, and a built-in MCP/REST API for AI agents. `AGPL-3.0` `Electron/TypeScript`
- 📕🔁 [AFFiNE](https://github.com/toeverything/AFFiNE) - Next-gen knowledge base that brings planning, sorting, and creating all together. Privacy first, open-source, customizable and ready to use. `MIT` `Electron/TypeScript`
- 📕🍎🤖🔒🔁 [AnyType](https://anytype.io/) - Open source local-first app for tasks, notes, and more with E2EE and cross-platform sync. `Source-available` `Electron/TypeScript`
- 📖 [Bangle.io](https://bangle.io) - A free alternative to Notion that takes markdown notes saved right on your computer. `AGPL-3.0` `Web/TypeScript`
- 📖 [btw](https://github.com/btw-so/btw) - Open source personal website builder. `GPL-3.0` `Electron/JavaScript`
- 📕 [ChatCrystal](https://github.com/ZengLiangYi/ChatCrystal) - Local-first AI PKM for coding conversations that imports Claude Code, Cursor, Codex CLI, Trae, and GitHub Copilot chats into notes, with semantic search, tag graphs, Markdown export, and MCP memory. `Apache-2.0` `Electron/TypeScript`
- 📖 [Linked](https://github.com/lostdesign/linked) - Forget less by daily journaling, completely offline, secure, and free. Supports macOS, Windows, and Linux. `GPL-3.0` `Electron/TypeScript`
- 📖🍎🤖🔁 [Logseq](https://github.com/logseq/logseq) - Local-first, non-linear, outliner notebook for organizing and sharing your personal knowledge base. `AGPL-3.0` `Electron/ClojureScript`
- 📖🔁 [Lydie](https://github.com/lydiehq/lydie) - Open-source writing app for a folder of Markdown files, with Notion-style blocks, wiki links, and databases, plus optional cloud sync and real-time collaboration. `AGPL-3.0` `Electron/TypeScript`
- 📕🔁 [Nesso](https://nesso.how/) - Local-first desktop app for connecting ideas and building understanding through a personal knowledge graph. `MIT` `Electron/TypeScript`
- 📕🍎🤖🔒🔁 [Nod](https://hellonod.app/) - Local-first AI meeting notetaker with on-device transcription, encrypted per-meeting files, and end-to-end encrypted sync. `Apache-2.0` `Electron/TypeScript`
- ⚠️ [Notable](https://notable.app/) - Simple note-taking app based on VS Code Editor. No longer open source as of v1.6. `Proprietary` `Electron/TypeScript`
- 📖🔁 [PinSlip](https://github.com/homerious/pinslip) - Local-first sticky note desktop app with Markdown support, Git sync, and a built-in MCP server. `MIT` `Electron/TypeScript+Go`
- 📖 [Ritemark](https://ritemark.app) - Markdown writing app where an AI agent (Claude Code, Codex, or OpenCode) works directly in your local notes and documents. `MIT` `Electron/TypeScript`
- 📕🍎🤖🔁 [SiYuan](https://github.com/siyuan-note/siyuan) - A privacy-first, self-hosted, fully open source personal knowledge management software. `AGPL-3.0` `Electron/TypeScript+Go`
- 📖🍎🤖🔒🔁 [Standard Notes](https://github.com/standardnotes/app) - A free, open-source, and completely encrypted notes app for macOS, Windows, Linux, iOS, and Android. `AGPL-3.0` `Electron/TypeScript`
- 📖 [SwarmVault](https://github.com/swarmclawai/swarmvault) - Local-first RAG knowledge base compiler with persistent markdown wiki, knowledge graph, hybrid SQLite FTS and embeddings, contradiction detection, and built-in MCP server. `MIT` `Node.js/TypeScript`
- 📖 [Tangent Notes](https://www.tangentnotes.com/) - An open source, local-first markdown note taking application designed to let you write the way you think. `Apache-2.0` `Electron/TypeScript`
- 📖🤖🔁 [TidGi](https://github.com/tiddly-gittly/TidGi-Desktop) - Customizable personal knowledge-base with git as backup manager and blogging platform, based on TiddlyWiki. `MPL-2.0` `Electron/TypeScript`
- 📖 [Zettlr](https://www.zettlr.com/) - Markdown editor for academics and researchers. `GPL-3.0` `Electron/TypeScript`

<p align="right"><a href="#contents">back to top</a></p>

### Tauri

- 📖 [Binderus](https://github.com/binderus/binderus) - Local-first note-taking app with Notion-style WYSIWYG editing for plain text and Markdown, optional encrypted vaults, plugins, and themes. `MIT` `Tauri/Rust+TypeScript`
- 📖🍎 [Char](https://github.com/fastrepl/char) - Open-source AI notepad for meetings with flexible AI stack and on-device storage. `GPL-3.0` `Tauri/Rust+TypeScript`
- 📕🍎🔒🔁 [Devot](https://devot.online) - Local-first Markdown notes for Mac, iPhone, and iPad backed by local SQLite with two-way Markdown folder mirror, E2E encrypted sync, and a scoped local MCP server. `FSL-1.1-MIT` `Tauri/Rust+TypeScript`
- 📖 [Glyph](https://glyphformac.com/) - Offline-first macOS notes app built around local Markdown files, with search, tasks, and optional AI tools. Official builds are a one-time purchase after a 7-day trial. `AGPL-3.0` `Tauri/Rust+TypeScript`
- 📖 [Glyph](https://github.com/hamidfzm/glyph) - Cross-platform Markdown viewer and editor with wikilinks, backlinks, multi-file workspaces, KaTeX math, Mermaid diagrams, and AI assistance. `MIT` `Tauri/Rust+TypeScript`
- 📖 [Inkwell](https://github.com/4worlds4w-svg/inkwell) - Portable Markdown editor with split view, live preview, themes, templates, focus mode, and diff viewer. `Source-available` `Tauri/Rust`
- 📖🔁 [InkyCap](https://inkycap.org/) - Typst-based personal knowledge management and linked-notes app for writing and academic research, with Zotero/BibTeX citations and import/export. `LiLiQ-P-1.1` `Tauri/Rust+TypeScript`
- 📕 [Knovum](https://github.com/madebyzan/knovum) - Local-first knowledge workspace with on-device transcription and answers cited to the page or timestamp. `MIT` `Tauri/Rust+Vue 3`
- 📖🔒🔁 [Kuku](https://kuku.mom) - Open-source local-first Markdown workspace for macOS with AI-assisted edits, backlinks, graph navigation, and encrypted sync. `MIT` `Tauri/Rust+TypeScript`
- 📖 [Loofah](https://loofah.io/) - Local-first notes and meeting transcription for Apple Silicon Macs, with on-device transcription and ordinary Markdown files. `MIT` `Tauri/Rust+TypeScript`
- 📖 [Markup](https://github.com/oratis/Markup) - Reader-first native macOS Markdown editor that renders notes like a web page and edits on demand, with a plain .md vault, wikilinks, backlinks, graph view, and full-text search. `MIT` `Tauri/Rust+TypeScript`
- 📕 [NookNook](https://mrrealorg.github.io/NookNook/) - 100% offline note-taking desk for Windows with rich markdown notes, tasks, kanban board, meeting recorder, and optional AI chat with your own key. `MIT` `Tauri/Rust+JavaScript`
- 📖🤖🔁 [NoteGen](https://github.com/codexu/note-gen) - Open-source, local-first Markdown note-taking app that captures scattered information and organizes it into structured notes with AI. `GPL-3.0` `Tauri/Rust+TypeScript`
- 📖🤖🔁 [Noteriv](https://github.com/thejacedev/Noteriv) - Markdown note-taking app with wiki-links, backlinks, graph view, kanban, plugins, themes, and Git/WebDAV sync. `MIT` `Tauri/Rust+TypeScript`
- 📖 [oats](https://github.com/ariso-ai/oats) - Open-source local-first macOS meeting-notes app with live transcription, speaker labels, AI summaries, and a fully offline on-device mode. `MIT` `Tauri/Rust+Vue`
- 📕🤖🔁 [OmniVault](https://github.com/webtools-dotcom/OmniVault) - Local-first vault for notes, links, and screenshots that syncs between Android and Windows over Wi-Fi, with no server or account. `MIT` `Tauri/Rust+TypeScript`
- 📖 [Phygital Memory](https://github.com/Phygital-Brain/Phygital-Memory) - Open-source notes app that becomes your second brain: plain Markdown files, optional encryption, no tracking, and your AI apps can search and read your notes. `AGPL-3.0` `Tauri/Python+Rust`
- 📖 [rustmd](https://github.com/riverzhou/rustmd) - Local-first notes for Markdown, HTML, CSV, TXT, and JSON with full-page HTML rendering in a built-in WebView. `GPL-3.0-or-later` `Tauri/Rust`
- 📖 [Sarala](https://github.com/solancer/sarala) - WYSIWYG Markdown editor that renders in place with no preview pane, on desktop and in the browser. `GPL-3.0` `Tauri/Rust+TypeScript`
- 📖🍎🤖🔒🔁 [SoloMD](https://github.com/zhitongblog/solomd) - Local-first WYSIWYG Markdown editor and knowledge workspace with mind maps, whiteboards, E2EE sync across macOS, Windows, Linux, iOS, and Android, and MCP support. `MIT` `Tauri/Rust+TypeScript`
- 📖 [Stik](https://github.com/0xMassi/stik_app) - Instant thought capture for macOS. Global hotkey summons a post-it note, type and close. Notes stored as plain markdown files. `MIT` `Tauri/TypeScript+Rust`
- 📖🔒🔁 [Tisty](https://www.tisty.app/) - Local-first workspace for plain Markdown notes, documents, and tasks on Windows and macOS, with optional end-to-end encrypted sync over your own storage and a local MCP server. `AGPL-3.0` `Tauri/Rust+TypeScript`
- 📕 [Treedome](https://codeberg.org/solver-orgz/treedome) - Open-source and local-first, encrypted note-taking application organized in tree-like structures. `AGPL-3.0` `Tauri/Rust`

<p align="right"><a href="#contents">back to top</a></p>

### Web UI

- 📖⚠️ [CodiMD](https://github.com/hackmdio/codimd) - The free software version of HackMD. See [HedgeDoc](https://hedgedoc.org/) for the active community fork. `AGPL-3.0` `Web/JavaScript`
- 📖 [Docmost](https://github.com/docmost/docmost) - Open-source collaborative wiki and documentation software. Notion/Confluence alternative with real-time collaboration. `AGPL-3.0` `Web/TypeScript`
- 📕 [DocsMint](https://github.com/HiAi-gg/docsmint) - Self-hosted document workspace with rich-text editing, hybrid search, and MCP access for AI agents. `Apache-2.0` `Web/TypeScript`
- 📖 [Dokuwiki](https://www.dokuwiki.org/dokuwiki) - A simple to use and highly versatile open source wiki software that doesn't require a database. `GPL-2.0` `Web/PHP`
- 📕🍎🤖🔁 [EdgeEver](https://github.com/tianma-if/edgeever) - AI-native notes and knowledge base workspace with a classic three-pane layout, rich notes, multi-device sync, web clipper, MCP, and self-hosted deployment. `AGPL-3.0` `Web/TypeScript`
- 📖 [Ephe](https://github.com/unvalley/ephe) - A Markdown paper for daily todo and thoughts. Privacy first, OSS, local-only. `MIT` `Web/TypeScript`
- 📖 [Escriba](https://github.com/AlvaroGarrido10/escriba) - Chrome extension that records meetings and turns them into Markdown transcripts and minutes using your own AI key. `MIT` `Browser Extension/JavaScript`
- 📖 [Flatnotes](https://github.com/dullage/flatnotes) - Self-hosted, database-less, plain-text markdown note-taking app. `MIT` `Python/Vue`
- 📖 [Fossil](https://www2.fossil-scm.org/home/doc/trunk/www/index.wiki) - Source control software with built-in standalone wiki pages. `BSD-2-Clause` `C`
- 📖 [HedgeDoc](https://github.com/hedgedoc/hedgedoc) - Real-time collaborative markdown notes. Community successor to CodiMD. `AGPL-3.0` `Web/TypeScript`
- 📕 [Hypothes.is](https://hypothes.is/) - Annotate anything online. `BSD-2-Clause` `Web/Python`
- 📖🍎🤖🔒🔁 [Joplin](https://joplinapp.org/) - Open source note taking app that supports synchronization with E2EE. Available on Windows, Linux, macOS, iOS, Android, and CLI. Supports import from Evernote. `AGPL-3.0` `Electron+React Native/TypeScript`
- 📕⚠️ [Laverna](https://laverna.cc) - Evernote-like note-taking web application with a Markdown editor. Abandoned since 2018. `MPL-2.0` `Web/JavaScript`
- 📖 [localmd](https://localmd.app) - Browser-only knowledge base over a local folder of Markdown, PDFs, and EPUBs, with a built-in AI agent whose citations link back to the exact paragraph. `MIT` `Web/TypeScript`
- 📖🔁 [Memos](https://github.com/usememos/memos) - Lightweight, self-hosted memo hub. Privacy first. `MIT` `Go/React`
- 📕🔁 [MonoMap](https://monomap.app/) - Keyboard-first, local-first mind map and kanban board; maps live in IndexedDB on your device with optional cross-device sync. `MIT` `Svelte/TypeScript`
- 📖 [NattyNote](https://github.com/ahmedelq/NattyNote) - A free, open-source browser extension to take time-stamped YouTube notes. `GPL-3.0` `Browser Extension/JavaScript`
- 📖⚠️ [Neuron](https://neuron.zettel.page/) - Open-source app for managing plain-text notes in Zettelkasten style. Superseded by Emanote. `AGPL-3.0` `Haskell`
- 📖🍎🤖🔒🔁 [Notesnook](https://github.com/streetwriters/notesnook) - Fully open source and end-to-end encrypted note-taking app available on all platforms. `GPL-3.0` `Web/TypeScript`
- 📕🍎🤖🔒🔁 [Open Keep](https://github.com/HotshotJacko1/Open-Keep) - Privacy-focused, open source notes app with Markdown support, encrypted cloud sync, and no ads or tracking. Available on Windows, Linux, Android, iOS, and web. `AGPL-3.0` `Web/TypeScript`
- 📖 [Outline](https://github.com/outline/outline) - Fast, collaborative team knowledge base. Self-hosted or cloud. `BSL-1.1` `Web/TypeScript`
- 📖 [Personal Markdown Library](https://github.com/Beig-Rules/Personal-Markdown-Library) - Local-first library for scattered Markdown folders with explainable Persian/English search, inbox classification, and duplicate/broken-link reports. `MIT` `Python/React`
- 📖 [SilverBullet](https://github.com/silverbulletmd/silverbullet) - Free, open-source self-hosted PWA for markdown notes. `MIT` `TypeScript/Go`
- 📕 [Solo](https://github.com/johnSamilin/solo) - Minimalistic private note-taking app with focus on typography. `MIT` `Web/TypeScript`
- 📕🤖🔁 [Spunto](https://github.com/vitofico/spunto) - Self-hosted Markdown notes and checklists app with an offline Android app, labels, sharing, and optional AI search. `AGPL-3.0` `Python/React`
- 📖 [tela](https://telawiki.com) - Self-hostable, markdown-native team wiki with a built-in MCP server so AI agents can read and write it, plus live collaboration and semantic search. `AGPL-3.0` `Go/React`
- 📖 [TiddlyWiki](https://github.com/TiddlyWiki/TiddlyWiki5) - A self-contained JavaScript wiki for the browser, Node.js, AWS Lambda, and more. `BSD-3-Clause` `Web/JavaScript`
- 📖🔁 [Write Wall](https://github.com/gcko/Write-Wall) - Free, open-source Chrome extension markdown scratchpad that syncs via your Chrome account with no servers or accounts. `CC-BY-SA-4.0` `Browser Extension/TypeScript`

<p align="right"><a href="#contents">back to top</a></p>

## Proprietary

- 📕🍎 [100 Notes Studio](https://apps.apple.com/app/id6798813048) - Handwriting, typed notes, and PDF markup for iPad and iPhone, with page-attached audio and on-device handwriting and PDF text recognition. Free with a one-time upgrade.
- 📕🔁 [3DMindNet](https://3dmindnet.com/) - Web app that lays out notes as a 3D graph (groups become clusters, typed links become edges), with optional two-way Notion sync and embed. Free during early access.
- 📖🍎🔁 [Abyss](https://abyss.md) - Native Mac Markdown editor that styles plain .md files in place, with wikilinks, JSON Canvas boards, iCloud Drive sync, and an iPhone and iPad app.
- 📕 [Barside](https://www.barside.space/) - Local-first desktop app for Windows, macOS, and Linux with linked notes, a note map, tasks, a reading inbox, and an AI assistant that uses your own AI account.
- 📖🍎 [Bear](https://bear.app/) - Beautiful, flexible writing app for notes and prose. Apple platforms only (Mac, iPhone, iPad). Sync via iCloud with Bear Pro.
- 📕🔁 [CallBro](https://callbro.ai/) - AI note taker, focus on meetings and online lectures without bots. Available on Mac.
- 📕 [Can](https://can.zeeland.studio/) - Local-first infinite canvas for macOS and web combining notes, documents, mind maps, and flowcharts with zero login required.
- 📕🍎🤖🔁 [Capacities](https://capacities.io/) - Object-based note-taking app for networked thinking. Available on macOS, Windows, Linux, web, iOS, and Android.
- 📖 [Chat to Markdown](https://chattomarkdown.com) - Chrome extension that turns ChatGPT, Claude, and Gemini chats into Markdown notes in a local folder or Obsidian vault, and keeps them updated as the chat continues.
- 📕🔁 [Codexum](https://codexum.ai/) - Team wiki and knowledge base with live co-editing, comments, version history, and search by meaning; spaces can be published as a docs site.
- 📖🍎 [Coffee](https://coffeetext.app) - Native Markdown notes app for Mac, Windows, iPhone, and iPad that keeps notes as plain .md files in a folder you choose, with sums, currencies, and time zones answered beside the line.
- 📕 [Cotton for Independent Researchers](https://www.heycotton.app/for/independent-researchers) - Research assistant for independent researchers that collects quotes with their links and dates, writes up open tabs, and shares findings as one link.
- 📕🍎🤖🔁 [Craft](https://www.craft.do/) - Beautiful native document editor for Mac, iPad, iPhone, Android, and Windows with real-time collaboration.
- 📕 [Creatos](https://creatos.io) - Desktop AI canvas for macOS and Windows that puts PDFs, notes, and web pages on one board, so you can ask GPT, Claude, Gemini, or local Ollama models about them side by side.
- 📕🍎🔁 [DEVONthink](https://www.devontechnologies.com/apps/devonthink) - macOS and iOS app for storing, organizing, and working on documents and notes.
- 📕🍎 [Dicta](https://actnow.dev/dicta) - Native macOS and iPhone voice notes, meeting recording, and local transcription app (15-day free trial, one-time purchase, beta).
- 📕 [echo99](https://www.echo99.app/) - Free AI note taker for Mac that records calls and lets you search your notes and transcripts.
- 📕🍎🤖🔁 [Evernote](https://www.evernote.com) - An app designed for note-taking, organizing, task management, and archiving of different formats.
- 📕🍎🤖🔁 [Ferry](https://ferrynotes.com) - Sticky notes that float on the desktop on Windows, macOS, and Linux, in sync with home-screen widgets on iOS and Android.
- 📕🍎🤖🔁 [Flexnote](https://myflexnote.com) - Local-first visual workspace with YouTube video timestamp notes, an infinite canvas, PDF annotation, AI assistance, and optional WebDAV, S3, or OneDrive sync.
- 📕🍎🤖 [Fond](https://keepfond.com) - Voice journal you talk to: transcribes what you say, keeps the people, places, and days of your life, and answers questions grounded in your own entries.
- 📕🍎🤖🔁 [Gistr](https://gistr.so) - AI notebook that turns videos, articles, PDFs, and podcasts into cited notes, flashcards, and quizzes. Chrome and Firefox extension, iOS and Android apps.
- 📕🍎🤖🔁 [Google Keep](https://keep.google.com) - Google Keep is a note-taking service developed by Google. Available on the web and as a mobile app.
- 📖 [HackMD](https://hackmd.io) - Helps developers write better documents and build active communities with open collaboration.
- 📕🍎🤖🔒🔁 [Harbor](https://harbor.my) - Notes and document archive with OCR across scans, photos, and handwriting, plus searchable transcripts of recordings. Optional per-note end-to-end encryption, Evernote ENEX import, and an open-source CLI.
- 📕🍎🔁 [Helicon](https://helicon.pages.dev/) - PDF and EPUB reader for iPhone and iPad with margin notes you type or draw in, spaced review of your notes, Markdown export, and iCloud sync.
- 📕🍎🤖🔁 [Heptabase](https://heptabase.com/) - Visual note-taking tool for learning complex topics, with whiteboard-based card organization.
- 📕🍎🤖🔒🔁 [Inkdrop](https://www.inkdrop.info) - An app for organizing Markdown notes with E2EE sync. Available on macOS, Windows, Linux, iOS, and Android.
- 📖 [Inkstone](https://inkstone.md) - WYSIWYG Markdown editor for macOS that works directly on plain .md files in any folder, including those written by coding agents.
- 📕🔁 [JournalCalls](https://journalcalls.com) - Voice journal and note-taking over a phone call. Exports to Markdown and Notion.
- 📕🍎🤖🔒🔁 [Kerno EPUB Reader](https://readkerno.com) - Ebook reader that runs in the browser and installs on desktop, iOS, and Android, for highlights and notes on EPUB and PDF books, with Markdown/Obsidian export and optional E2EE sync on the paid plan.
- 📕 [Leftline](https://github.com/tomarai85/leftline) - macOS sticky-note app (formerly Flote): Option+Space opens a note, and one click organizes scribbles into a title, key points, and a checklist using on-device AI or Claude.
- 📕🍎🤖 [LocArk](https://locark.com/) - Local-first personal workspace with free Markdown notes, password records, and Inbox on macOS, Windows, iPhone, iPad, and Android; new workspaces are locally encrypted, and kanban boards and mind maps require Pro.
- 📕 [Markly](https://markly.io) - Browser extension for Chrome and Edge that saves highlighted text into boards with tags, reminders, and to-dos, each passage with a link back to its source; notes stay on your device and export to Markdown or JSON.
- 📕🤖🔁 [Mayinab](https://mayinab.com/) - Offline-first chat-style study and note-taking app backed by local SQLite, with FSRS-5 spaced repetition, image occlusion, knowledge graph, BYOK/local Ollama AI assistant, and optional cloud sync. Available on Web (PWA), Android, Windows, and Linux.
- 📖🍎🔁 [MDDock](https://mddock.com) - Local-first Markdown editor and AI knowledge base for macOS, Windows, iPhone, and iPad; opens any folder of .md files directly with optional cloud sync.
- 📖 [MDLook](https://mdlook.com) ([GitHub](https://github.com/djosci/MDLook)) - Portable offline Markdown editor for Windows using WebView2, with live preview, dark mode, KaTeX math, and Mermaid diagrams.
- 📕🍎🔁⚠️ [Mem](https://get.mem.ai/) - AI-powered self-organizing workspace for notes and knowledge. Available on web and iOS. Read-only from December 18, 2026; shutting down on January 15, 2027.
- 📕🍎 [Mental](https://getmental.app/) - Mood journal for iPhone with typed and speech-to-text notes, tags, and calendar views.
- 📕🔁 [Mind Elixir](https://app.mind-elixir.com/) - Mind mapping app for Mac, Windows, and Linux that organizes ideas and knowledge into interactive maps, with outline mode, tags, optional S3 sync, and MCP support.
- 📕 [Mindly AI](https://mindly-ai.com) - AI-powered second brain for macOS that auto-organizes notes, links, files, and voice with AI tags, summaries, and visual mind maps.
- 📕🤖 [MindMap Chat](https://mindmapchat.app/) - Visual knowledge map where every node is its own AI chat context, with offline semantic search and local storage encrypted at rest. Available on Windows, macOS, Linux, and Android.
- 📕🔁 [mindmap.io](https://mindmap.io/) - Capture and develop ideas visually on a mindmap where any node can be an AI chat. Web app with cloud sync.
- 📕🍎🔁 [MindMirror](https://mindmirror.app) - Note app for busy minds with AI search and smart organization. iOS available, Android coming soon.
- 📕🔁 [MindWork](https://mindwork.it.com/) - A Cursor-like AI workspace for deep and focused personal knowledge management.
- 📖 [Minibase](https://www.minibase.md) - Chrome and Firefox extension plus macOS menu bar app that saves any webpage as clean Markdown to a local vault, with a built-in MCP server exposing the vault to Claude.
- 📕🍎🔁 [MirrorNotes](https://mirrornotes.org) - Private AI journaling app for iPhone. All AI — daily reflection prompts, mood tracking, and Ask-your-journal queries — runs entirely on-device, and journal text never leaves your device.
- 📖 [monthlet](https://monthlet.ai) - AI note-taking app for macOS and Windows that writes the whole note, layout included, and saves it as a plain HTML file in a local folder you choose. Free with your own AI API key.
- 📕 [Musuw](https://musuw.com/) - AI knowledge workspace with cited answers, connected Wiki pages, and a knowledge graph. Web app with free and paid plans.
- 📕🍎🤖🔁 [Notebook](https://www.zoho.com/notebook) - Mobile, web, and desktop app to take multiple forms of notes, from Zoho.
- 📖 [NoteCafe](https://getapps.cafe/app/notecafe) - Notes app for macOS and Windows that keeps every note as a plain Markdown file in a folder you choose, with tables, math, and diagrams.
- 📖 [NoteLoom](https://noteloom.cc) - Browser-based note editor that works on top of a local folder of plain Markdown files, with wiki links, backlinks, and a graph view; no install or account needed.
- 📖🍎🔁 [NotePlan](https://noteplan.co) - Combines tasks, notes, and calendar all in one place. Available on Mac and iOS.
- 📕🍎🤖🔁 [Notion](https://notion.so) - All-in-one workspace for notes, docs, wikis, projects, and collaboration.
- 📖 [Notula](https://notula.org) - Free desktop editor for the Markdown kept in a git repository, with comment threads committed beside the documents. Available on macOS, Windows, and Linux.
- 📖🍎🔒🔁 [Obsidian](https://obsidian.md/) - Free for personal use app that works on top of a local folder of plain text Markdown files. Optional E2EE sync via Obsidian Sync.
- 📖 [Octarine](https://octarine.app/) - A fast, lightweight tool for writing, planning, and organizing in Markdown that stays yours.
- ⚠️ [OktoNote](https://oktonote.app) - An AI-first note-taking app that auto-organizes notes into searchable cards. Website unreachable; status unclear.
- 📕🔁 [Omphalis](https://omphalis.ai) - Workspace to finish dense articles, PDFs, podcasts, and video you saved; mark passages and keep notes on the source.
- 📕🍎🤖🔁 [OneNote](https://www.onenote.com) - Microsoft OneNote is a program for free-form information gathering and multi-user collaboration.
- 📕🍎🤖🔁 [oosync](https://oosync.com/) - AI study notebook that builds notes from your lecture PDFs and slides, with handwriting, read-aloud, flashcards, and translation into your own language.
- 📕🔒🔁 [Outsmart Notes](https://outsmartnotes.com) - Fast, private online notepad. Free for 5 notes, with a 60-minute no-signup trial; Pro adds a vault, wiki links, reminders, and sync.
- 📖 [PageToMD](https://microsoftedge.microsoft.com/addons/detail/oeffejidgackdoldkcnkekgbmcpmbmdd) - Microsoft Edge extension that converts the current web page, including WeChat articles, into clean Markdown locally; free tier covers 3 conversions a day, Pro removes the limit.
- 📕🍎🤖🔁 [Panawe](https://panawe.com/) - AI meeting notes without a bot joining the call, voice dictation into any app, and transcription of audio and video files. Available on Mac, Windows, web, iOS, and Android.
- 📖🔁 [Paperloom](https://apps.apple.com/us/app/paperloom/id6777606993?mt=12) - Private Markdown notes and writing app for Mac with Scratch capture, optional iCloud sync, on-device autocomplete, and local CLI/MCP tools.
- 📕🍎🤖🔁 [Plainer](https://plainer.app/) - Workspace for notes, documents, and files with Markdown import and export, on the web, iPhone, iPad, and Android.
- ⚠️ [Polar](https://getpolarized.io/) - An integrated reading environment to build your knowledge base. Website unreachable; appears abandoned.
- 📕🍎 [PrivatePad](https://lakesnowtech.com/privatepad/) - Secure local notes app with privacy-focused design for Mac and iOS.
- 📕🔁 [RecallTree](https://recalltree.com/) - Web-based notebook that turns an editable outline into a visual knowledge tree, with notes-grounded review and optional AI-assisted creation.
- 📕🍎🔒🔁 [Reflect](https://reflect.app/) - Fast, AI-powered note-taking app with end-to-end encryption. Available on Mac, Windows, web, and iOS.
- 📕🍎🔁 [Remindly](https://www.remindly.com/) - Light, fast notes with reminders for Mac, iPhone, iPad, and the web. Quick capture from any app, Evernote import, Markdown export, and Claude/ChatGPT access over MCP.
- 📕🔁 [Renota](https://www.werenota.com) - Chrome extension that answers questions about selected text with numbered citations and saves the answers to a searchable knowledge base, exportable as Markdown, HTML, or PDF.
- 📕 [RoadMax](https://roadmax.dskforge.com/) - Desktop whiteboard for linking notes to source documents and annotating PDFs locally on Windows and macOS.
- 📖🔁 [Roam](https://roamresearch.com/) - A note-taking tool for networked thought.
- 📕🔒🔁 [Scrinium](https://scrinium-note.com/) - Browser-based Markdown notes with client-side encryption, encrypted device sync, and local full-text search.
- 📖🔁 [SeqLog](https://seqlog.com/) - Native macOS outliner that keeps every note as a plain Markdown file on disk, with backlinks and ripgrep-backed search; history and sync run through an embedded Git client.
- 📖🍎 [Simple Memo](https://simplememofast.com/) - iPhone quick-capture app that emails a short note to your own inbox and appends it to an Obsidian vault as Markdown, with Apple Watch, Siri, and on-device voice capture.
- 📖🍎🤖🔁 [Simplenote](http://simplenote.com) - Available for iOS, Android, macOS, Windows, Linux, and the web. Supports Markdown.
- 📕🍎🤖🔁 [Somnote](http://somcloud.com/about/somnote) - Record and save important information, ideas, and moments. Available for multiple platforms.
- 🤖 [Squid](http://squidnotes.com) - Android app to take digital handwritten notes for class, work, or fun. Markup PDFs and sign documents.
- 📕 [SteepJournal](https://getapps.cafe/app/steepjournal) - Password-encrypted journal for macOS and Windows that keeps each journal as a single file you store anywhere.
- 📕🍎🤖🔁 [Stickily](https://bravely.dev/stickily) - One sticky note, synced across every device you own, with text plus one attached file per sticki. Available on macOS, Windows, Linux, iOS, Android, and the web.
- 📖🍎 [Sumi](https://sumi.mikaili.io) - Native outliner for Mac, iPhone, and iPad that works on a Logseq graph or Obsidian vault folder in place. Apple platforms only.
- 📕🍎🤖🔁 [Supernotes](https://supernotes.app) - A multi-platform notes app built around markdown notecards and card nesting with real-time collaborative features.
- 📕🍎🤖🔁 [Tana](https://tana.inc/) - Supertag-based knowledge tool with powerful structuring and AI-meeting features.
- 📕🍎🤖🔁 [Taskade](https://www.taskade.com) - A tree-structured note-taking and productivity app with real-time collaboration, AI agents, and multiple views. Available on web, macOS, Windows, iOS, Android, and browser extensions.
- 📕🍎🤖🔁 [TheBrain](https://www.thebrain.com/) - Mind mapping and personal knowledge base software application.
- 📕 [Typehall](https://typehall.com) - Free browser-based note-taking app with local browser storage, Markdown preview, linked notes, and templates. No account required.
- 📖🍎🔁 [Ulysses](https://ulysses.app/) - Premium writing app for Mac, iPad, and iPhone with Markdown support. Apple platforms only.
- 📕 [VidFoil AI](https://vidfoil.app/) - Web app that converts local videos (MP4, MKV, MOV) and YouTube or Bilibili links into structured Markdown notes and timestamped SRT subtitles using AI vision and speech recognition, ready to import into Obsidian or local Markdown vaults. Free tier with no credit card required; optional credit packs and subscriptions.
- 📕🍎🤖🔁 [Workflowy](https://workflowy.com) - Web-based organizational tool to create todo lists, notes, team projects, and more.
- ⚠️ [Wridea](http://wridea.com) - Web service to organize and improve ideas and notes by sharing with friends. Website appears dead.
- 📕 [ZoomMap](https://zoommap.app) - Layered knowledge map with nested cards, canvas links, and citations from imported sources.

<p align="right"><a href="#contents">back to top</a></p>

## Quick Comparison

A side-by-side overview of the most popular tools to help you choose:

| Tool | Type | Storage | Sync | E2EE | Platforms | Plugins | Price |
|------|------|---------|------|------|-----------|---------|-------|
| [Obsidian](https://obsidian.md/) | PKM | Markdown | paid add-on | optional | Win/Mac/Linux/iOS/Android | 1800+ | Freemium |
| [Joplin](https://joplinapp.org/) | Notes | Markdown | yes | yes | Win/Mac/Linux/iOS/Android/CLI | yes | Free |
| [Logseq](https://github.com/logseq/logseq) | PKM/Outliner | Markdown | yes | — | Win/Mac/Linux/iOS/Android | yes | Free |
| [SiYuan](https://github.com/siyuan-note/siyuan) | PKM | Database | yes | — | Win/Mac/Linux/iOS/Android/Web | yes | Freemium |
| [AFFiNE](https://github.com/toeverything/AFFiNE) | Workspace | Database | yes | — | Win/Mac/Linux/Web | yes | Freemium |
| [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | Workspace | Database | yes | — | Win/Mac/Linux/iOS/Android | yes | Free |
| [Standard Notes](https://github.com/standardnotes/app) | Notes | Encrypted | yes | yes | Win/Mac/Linux/iOS/Android/Web | yes | Freemium |
| [AnyType](https://anytype.io/) | PKM | Database | yes | yes | Win/Mac/Linux/iOS/Android | — | Free |
| [Notesnook](https://github.com/streetwriters/notesnook) | Notes | Encrypted | yes | yes | Win/Mac/Linux/iOS/Android/Web | — | Freemium |
| [TiddlyWiki](https://tiddlywiki.com/) | Wiki | HTML/JSON | 3rd-party | — | Web/Node.js | yes | Free |
| [Org-mode](https://orgmode.org/) | PKM | Org files | 3rd-party | — | Emacs | yes | Free |
| [Notion](https://notion.so/) | Workspace | Cloud | yes | — | Win/Mac/iOS/Android/Web | yes | Freemium |
| [Evernote](https://evernote.com/) | Notes | Cloud | yes | — | Win/Mac/iOS/Android/Web | limited | Freemium |
| [Google Keep](https://keep.google.com/) | Quick Notes | Cloud | yes | — | iOS/Android/Web | — | Free |
| [OneNote](https://onenote.com/) | Notes | Cloud | yes | — | Win/Mac/iOS/Android/Web | limited | Free |

> This table covers the most-searched tools. See the full list above for 200+ options.

## Contributing

Contributions are very welcome! Please, read the [contribution guidelines](contributing.md) first.
