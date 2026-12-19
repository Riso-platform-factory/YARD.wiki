# Run and Debug

This guide explains how to run production and dev builds safely, filter lifecycle traces, inspect logs, and run the example extensions.

## Prerequisites

A built workspace from [[Create an app|Create-an-App]].

## Steps

1. Run your application with an isolated home directory:

   ```sh
   MY_APP_HOME=$(mktemp -d) cargo run
   ```

   `cargo run` runs the workspace's default member: your application in `app/<name>/` after `cargo xtask new-app`, or the sample in a plain YARD checkout. Its variables use the prefix derived from its `name` (`My App` → `MY_APP_HOME`, `MY_APP_LIFECYCLE`); the sample's are `YARD_HOME` and `YARD_LIFECYCLE`. Expect an empty window with your product title bar and `info`-level lifecycle trace lines on stderr. A temporary home keeps your real config and data folders clean.

   Run the sample with `cargo run -p yard`.

2. Run YARD's review mode when exercising a part in `src/dev/` (the sample's dev build; your application has no `dev` feature or review mode):

   ```sh
   YARD_HOME=$(mktemp -d) cargo run -p yard dev
   ```

   `cargo run -p yard dev` runs the sample's extensions plus those wired into `app/yard/src/dev/review.rs`, automatically setting `<NAME>_LIFECYCLE` to `info,<crate>=debug` for crates listed in `UNDER_REVIEW` unless you override it. It shows the **Tours** view in the left side bar, with its icon in the Activity Bar: every tour in `examples/` opens as a tab from that view or from the command palette (**Tours: Open <title>**), and does nothing until its tab is first selected. A tour's variable, such as `CACHE_TOUR=1`, opens its tab on that case at start; tours about the window or the startup have a **Run in its own window** button.

   Each tour also has a GIF recorded off screen from its `storyboard.toml`; they open the tour's feature page in the docs and are listed together in [Every tour, recorded](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/tours.md). After a tour's look changes, record them all again on macOS with `cargo run -p screenshot --features record -- record --all` ([Tour GIFs](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/tour-gifs.md)).

3. Filter the lifecycle trace or diagnostic log for specific crates:

   ```sh
   MY_APP_HOME=$(mktemp -d) MY_APP_LIFECYCLE=info,yard_shell=debug cargo run
   MY_APP_HOME=$(mktemp -d) MY_APP_LIFECYCLE=trace cargo run
   MY_APP_HOME=$(mktemp -d) MY_APP_LOG=yard_update=debug cargo run
   ```

   Expect `stderr` and `$MY_APP_HOME/logs/lifecycle.jsonl` to record matching spans and events, and `$MY_APP_HOME/logs/<name>.log` to hold persistent diagnostic lines.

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
   YARD_HOME=$(mktemp -d) UI_GALLERY=all cargo run -p yard dev
   ```

   Expect the gallery tabs to fill the window. Remove the temporary dependency and entry from `review.rs` when finished so plain `cargo run -p yard dev` stays clean.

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
