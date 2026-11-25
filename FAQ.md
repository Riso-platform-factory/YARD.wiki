# FAQ

This page answers common questions about YARD's license, architecture, platform support, and boundaries.

## What license applies to apps built from YARD?

**GPL-3.0-or-later.** The root `Cargo.toml` sets `license = "GPL-3.0-or-later"` because `yard_ui` depends on Zed's GPL `ui` and `theme` crates and contains adapted Zed UI code. Every application built from the template links `yard_ui`, so distributing the combined binary requires offering its full source under GPL-3.0-or-later (`LICENSE`). The `gpl_boundary` test enforces that no other workspace crate depends on Zed's GPL crates.

## Why GPUI instead of a webview?

GPUI renders the UI on the GPU directly in Rust without shipping HTML, CSS, JavaScript, or a browser engine. If your application needs web technologies, webview frameworks such as Tauri fit better; a webview is not planned for YARD.

## Does YARD run on Linux or Windows?

Linux: YARD builds, passes its tests, and runs on Ubuntu 22.04 (X11 and Wayland), checked on GitHub's runner. Its window draws its own controls and frame, as Zed's does. It runs as one instance, and takes URLs from the command line ([[Deep links|Deep-Links]]). `cargo xtask bundle linux` makes its `.tar.gz` ([[Bundle for Linux|Bundle-for-Linux]]); self-updates on Linux come with `release-updates` ([[Roadmap]]). Windows: YARD builds, passes its tests, and runs on Windows (checked on GitHub's `windows-latest`). Its `.exe` carries the config's icon and version, and a release build runs without a console. Its window draws its own caption buttons, as Zed's does, and Windows acts on them. It runs as one instance and takes URLs from the command line ([[Deep links|Deep-Links]]). `cargo xtask bundle windows` makes its installer and `.zip`, signed with Authenticode when `product.toml` has `[release.windows.signing]` ([[Bundle for Windows|Bundle-for-Windows]]).

## Can extensions load dynamically at runtime?

No. Extensions are Rust crates compiled into the application and listed in your application's `app/<name>/src/main.rs` (the sample's are in `app/yard/src/startup.rs`). Toggling compiled-in extensions via settings is planned (`extension-toggle`); WebAssembly or dynamic plugin loading is not planned.

## Can I depend on Zed's `editor`, terminal, or git crates?

No. Those Zed crates are GPL and pull in most of Zed's workspace dependency graph (`editor` pulls roughly 96 crates). Build application features as extensions using GPUI, `yard_ui`, and permissively licensed crates.

## Can I distribute to the Mac App Store?

Not supported. Sandboxed `.pkg` builds with entitlements are not implemented (`mac-app-store` in [[Roadmap]]).

## Can I distribute bundles to end users today?

Only for local use or testers willing to bypass Gatekeeper. `cargo xtask bundle macos` signs with your Developer ID, notarizes, and makes a signed disk image when `product.toml` has `[release.macos.signing]` ([[Bundle for macOS|Bundle-for-macOS]]); without it the app is signed ad hoc. `latest.json` still carries a SHA-256 digest without a publisher signature; signed manifests come with `release-updates` ([[Roadmap]]).

## Is YARD a library on crates.io or a template?

YARD is a template repository (`publish = false` across all crates). You clone it with **Use this template** (or clone or fork it), make your application with `cargo xtask new-app`, and own the workspace. `cargo xtask update` brings later YARD fixes into a review branch by ownership: see [[Update from YARD|Update-from-YARD]].

## Why does `production.json` fingerprint files?

`production.json` enforces that every file outside `src/dev/` matches what the project owner reviewed and stamped. See [[Stages]] for how to keep, simplify, or remove the ledger in your own fork.

## Where is the Rust API documentation?

In crate doc comments and [[Extension API|Extension-API]]. Generate local HTML docs with `cargo doc -p yard_shell --open`. Published rustdoc (`api-docs`) is planned in [[Roadmap]].

## Why avoid hardcoded colors and pixel font sizes?

Hardcoded styles break theme switching, UI font scaling, and UI density settings. Use `yard_ui` widgets, `TextColor`, `palette(cx)`, and rem units.
