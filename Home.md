# What is YARD?

YARD (Yet Another Rust Desktop) is a Rust template platform for building native, GPU-rendered desktop applications with [GPUI](https://gpui.rs/), following [Zed](https://zed.dev/)'s architecture and visual design. An application combines platform **engines** (layout, settings, theme, keymap, window frame, state, logging, paths, updates) with compiled-in **extensions** that register UI components and arrange them in a layout tree.

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/yard-tour.gif" alt="The YARD sample app: the command palette, the settings editor, a live switch to the dark theme, and a live switch to Vietnamese" width="960" /></p>

The sample app (`cargo run -p yard`): the command palette, the settings editor, the dark theme and Vietnamese, each switched live. [Every tour, recorded](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/tours.md): one GIF for each tour of `cargo run -p yard dev`.

## Why YARD

- **Native GPU rendering in Rust:** GPUI renders the entire interface directly without HTML, JavaScript, or a browser webview.
- **Zed's components and ergonomics:** Tabs, draggable splits, a command palette, live-reloaded JSON settings and keymaps, and light/dark themes come built in.
- **Platform plumbing included:** Product identity, OS directories, atomic file writes, diagnostic logs, lifecycle tracing, session restoration, bundling for macOS, Linux, and Windows, deep links, and self-updates.
- **Template repository:** You clone the template, make your application in `app/<name>/` with `cargo xtask new-app`, and own the full workspace; crates use `publish = false`. `cargo xtask update` takes later YARD fixes ([[Update from YARD|Update-from-YARD]]).

## Platform support and license

- **Platforms:** macOS builds, bundles (`.app`, `.zip`, `.dmg`), handles custom URL schemes, and updates itself. Linux builds, passes its tests, runs with drawn window controls as one instance, handles its URL scheme, and bundles (`.tar.gz`). Windows builds, passes its tests, runs with drawn window controls as one instance, handles its URL scheme, and bundles (Inno Setup installer and `.zip`, Authenticode signing). Self-updates on Linux and Windows are planned ([[Roadmap]]).
- **Signing:** `cargo xtask bundle macos` signs ad hoc, or with your Developer ID and notarization when `product.toml` says so. Update manifests use SHA-256 checksums without publisher signatures. See [[Roadmap]] for planned distribution features.
- **License (GPL-3.0-or-later):** `yard_ui` depends on Zed's GPL `ui` and `theme` crates and holds adapted Zed UI code. Every application built from the template links `yard_ui` and is licensed GPL-3.0-or-later (`LICENSE`). The `gpl_boundary` test enforces that no other workspace crate depends on Zed's GPL crates.

## Next steps

1. Install the toolchain in [[Prerequisites]].
2. Create and run your app in [[Create an app|Create-an-App]].
3. Explore the workspace in [[Project structure|Project-Structure]].
