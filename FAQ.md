# FAQ

This page answers the questions people ask first about YARD: the licence, platforms, plugins, and how it compares with other frameworks.

## What licence will my app have?

**GPL-3.0-or-later.** The workspace declares `license = "GPL-3.0-or-later"` in its root `Cargo.toml`, because `yard_ui` depends on Zed's `ui` and `theme` crates, which are GPL-3.0-or-later, and holds UI code adapted from Zed's GPL crates. Every app built from the template links `yard_ui`, so the combined program is GPL-3.0-or-later: if you distribute it, you must offer its complete source under the GPL. This is a summary, not legal advice.

The GPL code is confined to `yard_ui` (a test enforces it), and `yard_ui` re-exports no Zed types. In principle, replacing the inside of `yard_ui` with permissively licensed code would free the rest; nobody has done that yet.

## Why GPUI and not a webview?

GPUI draws the whole UI on the GPU in Rust, as Zed does: fast startup, low memory, native text rendering, and one language for UI and logic. There is no HTML, CSS, or JavaScript layer and no browser engine to ship. If you want web UI technology, Tauri or Electron fit better. A webview is explicitly not planned.

## Does it run on Windows or Linux?

Not yet. Everything has been run on macOS only. GPUI supports Linux and Windows, and `gpui_platform` is built with its `wayland` and `x11` features, but window buttons, packaging (AppImage, deb, MSI), updates, and single-instance handling are missing there ([platform roadmap](Roadmap) #22).

## Can extensions be loaded at runtime?

No. Extensions are Rust crates compiled into the app and listed in its composition root. Turning a compiled-in extension off through a setting is planned (#13). Loading extensions as WebAssembly, as Zed does, is not planned.

## Can I use Zed's editor (or terminal, project panel, git)?

Not as dependencies. Those crates are GPL and pull in most of Zed (its `editor` crate alone needs about 96 of Zed's crates). An editor, file tree, terminal, or git view is an extension you build on GPUI and permissively licensed crates.

## Can I ship to the Mac App Store?

Not supported. There are no sandbox entitlements or `.pkg`, and the updater and URL handling assume an unsandboxed app (#23).

## Can I ship to users today?

To yourself and testers, yes: `script/bundle-macos --zip` makes the app and a release zip, and the app updates itself. To the public, not comfortably: builds are signed ad hoc, so Gatekeeper blocks downloaded copies until Developer ID signing and notarization exist (#5), and update metadata carries a SHA-256 but no publisher signature (#6).

## Is YARD a library I add to `Cargo.toml`?

No. It is a template repository: you own the whole workspace. See [[Upgrade YARD|How-to-Upgrade-YARD]] for taking later fixes.

## Why do I have to stamp files into `production.json`?

That is YARD's review workflow: production code is exactly what was approved. You can keep it, loosen it, or remove it: see [[Stages|Concepts-Stages]].

## Where is the API documentation?

In the doc comments, and in this wiki's reference pages. Run `cargo doc -p yard_shell --open` locally. Published rustdoc is planned (#12).

## Why does everything say "never write a color or pixel size"?

So that every view follows the theme, the UI font size, and the density the user chooses, and looks like Zed. Use `yard_ui`'s components, `TextColor`, and `palette(cx)`.
