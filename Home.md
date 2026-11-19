# YARD

This page says what YARD is, what state it is in, and where to start reading.

**YARD (Yet Another Rust Desktop)** is an end-to-end Rust desktop platform featuring GPU rendering, native OS APIs, plugin architecture, and seamless bundling. It draws every pixel with [GPUI](https://gpui.rs/), the GPU UI framework of the [Zed](https://zed.dev/) editor, and it looks and behaves like Zed. An application is a set of **engines** (layout, settings, theme, keymap, window frame, state, logging, updates) plus **extensions**: Rust crates compiled into the app that register components and place them in a layout tree.

![The UI gallery: Zed's text styles drawn by YARD's UI kit](images/gallery.png)

## Who it is for

- You want a native desktop app in Rust that looks like Zed: tabs, splits, a command palette, a title bar and a status bar, themes, keyboard-first.
- You want the boring parts done: where files live, a settings file that reloads while the app runs, a keymap file, logs, a saved layout and session, a macOS bundle, and self-updates.

## What it is not

- **Not a webview framework.** There is no HTML, no JavaScript, and no browser engine. Compare Tauri and Electron, which draw with a webview.
- **Not a library on crates.io.** Every crate has `publish = false`. YARD is a **template repository**: you press "Use this template" and own the whole workspace. See [[Upgrading from YARD|How-to-Upgrade-YARD]] for what that means later.
- **Not loaded at runtime.** Extensions are compiled in. There is no plugin loading from disk.

## Status

| Area | State |
|---|---|
| macOS | Runs, bundles (`.app`, `.zip`), opens URLs, checks for and installs updates |
| Linux, Windows | Not run yet. `gpui_platform` has its `wayland` and `x11` features on, but nothing has been tried |
| Code signing | Ad hoc only (`codesign --sign -`). A downloaded app is blocked by Gatekeeper until Developer ID signing and notarization exist ([platform roadmap](Roadmap) #5) |
| CI | No workflow files ship in the template yet ([platform roadmap](Roadmap) #1). [[CI|How-to-CI]] gives the commands and a suggested workflow |
| Update integrity | A SHA-256 beside the download URL in `latest.json`; no publisher signature yet ([platform roadmap](Roadmap) #6) |

## Licence: read this first

The workspace is **GPL-3.0-or-later** (`license = "GPL-3.0-or-later"` in the root `Cargo.toml`). The reason is `yard_ui`: it depends on Zed's `ui` and `theme` crates, which are GPL-3.0-or-later, and it holds code adapted from Zed's GPL `workspace` crate. Every app built from the template links `yard_ui`, so **every app made from this template is GPL-3.0-or-later too**. If you need a proprietary licence, YARD in its current form is not for you. The full text is in [`LICENSE`](https://github.com/Riso-platform-factory/YARD/blob/main/LICENSE). See the [[FAQ]].

The GPL code is fenced in on purpose: only `yard_ui` may depend on Zed's GPL crates, and a test (`gpl_boundary`) fails if any other crate does. Replacing the inside of `yard_ui` would free everything outside it.

## Start here

1. [[Getting Started|Getting-Started]]: clone, run, and write a first extension.
2. [[Project Structure|Project-Structure]]: what is in the repository and what you edit.
3. Concepts: [[Engines|Concepts-Engines]], [[Extensions|Concepts-Extensions]], [[Layout tree|Concepts-Layout-Tree]], [[Stages|Concepts-Stages]].
4. Shipping: [[Rebrand|How-to-Rebrand]], [[CD|How-to-CD]], [[Release server|How-to-Release-Server]].

Always run with a throwaway home, so that nothing touches your real settings, layout, or logs:

```sh
YARD_HOME=$(mktemp -d) cargo run
```
