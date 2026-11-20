# Run and Debug

This guide explains how to run production and dev builds safely, filter lifecycle traces, inspect logs, and run the example extensions.

## Prerequisites

A built workspace from [[Create an app|Create-an-App]].

## Steps

1. Run the production composition root with an isolated home directory:

   ```sh
   YARD_HOME=$(mktemp -d) cargo run
   ```

   Expect an empty window with your product title bar and `info`-level lifecycle trace lines on stderr. Using `YARD_HOME=$(mktemp -d)` keeps `~/.config/yard` and `~/Library/Application Support/yard` clean.

2. Run the dev build when exercising a part in `src/dev/`:

   ```sh
   YARD_HOME=$(mktemp -d) cargo run dev
   ```

   `cargo run dev` runs everything in `main.rs` plus the extensions wired into `app/yard/src/dev/review.rs`, automatically setting `<NAME>_LIFECYCLE` to `info,<crate>=debug` for crates listed in `UNDER_REVIEW` unless you override it.

3. Filter the lifecycle trace or diagnostic log for specific crates:

   ```sh
   YARD_HOME=$(mktemp -d) YARD_LIFECYCLE=info,yard_shell=debug cargo run
   YARD_HOME=$(mktemp -d) YARD_LIFECYCLE=trace cargo run
   YARD_HOME=$(mktemp -d) YARD_LOG=yard_update=debug cargo run
   ```

   Expect `stderr` and `$YARD_HOME/logs/lifecycle.jsonl` to record matching spans and events, and `$YARD_HOME/logs/<name>.log` to hold persistent diagnostic lines.

4. Inspect the live layout tree or UI components by temporarily wiring an example from `examples/` into `app/yard/Cargo.toml` and `app/yard/src/dev/review.rs`:

   ```toml
   # app/yard/Cargo.toml
   [features]
   dev = [..., "dep:ui_gallery"]

   [dependencies]
   ui_gallery = { path = "../../examples/ui_gallery", optional = true }
   ```

   ```rust
   // app/yard/src/dev/review.rs
   ("ui_gallery", ui_gallery::init),
   ```

   Run with the example's trigger environment variable:

   ```sh
   YARD_HOME=$(mktemp -d) UI_GALLERY=all cargo run dev
   ```

   Expect the gallery tabs to fill the window. Remove the temporary dependency and entry from `review.rs` when finished so plain `cargo run dev` stays clean.

## Available examples

| Example | Env variable | What it exercises |
|---|---|---|
| `examples/layout_tour` | `LAYOUT_TOUR=<case>` | Layout containers, props, contexts, named layouts, state, sessions |
| `examples/layout_guest` | `LAYOUT_GUEST=<case>` | Cross-extension slot placement beside `layout_tour` |
| `examples/layout_inspector` | `LAYOUT_INSPECTOR=1` | Live layout tree panel beside `layout_tour` |
| `examples/keys_tour` | `KEYS_TOUR=all` | Component focus, extension actions, and keybindings |
| `examples/settings_tour` | `SETTINGS_TOUR=<case>` | Settings sections, live reload, writes, user themes |
| `examples/theme_tour` | `THEME_TOUR=card` | Theme modes, system appearance, UI font, density |
| `examples/ui_gallery` | `UI_GALLERY=all` | Every `yard_ui` widget and variant |
| `examples/window_tour` | `WINDOW_TOUR=<case>` | Title bar, status bar, modals, toasts, OS prompts |
| `examples/log_tour` | `LOG_TOUR=<case>` | Span nesting, log levels, panics, interruptions |

Each example's `README.md` lists all valid `<case>` values and expected output.
