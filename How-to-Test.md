# How to Test

This page explains how YARD code is tested: unit and GPUI tests in a crate, logging tests, and test extensions in `examples/` that exercise a part through the running app. It also shows how to wire an example into the dev build to run its cases.

## Commands

```sh
cargo test --workspace                        # everything, with dev code
cargo test --workspace --no-default-features  # production parts' tests alone
cargo test -p hello                           # one crate
cargo test -p yard                            # stages, GPL boundary, product config, product names
```

## Tests in a crate

- Unit tests sit next to the code (`#[cfg(test)] mod tests`, or a `tests.rs` file). Test files have no stage.
- Integration tests go in `tests/<name>.rs`. A test of a part that is still dev starts with `#![cfg(feature = "dev")]`; the line is dropped when the part is promoted.
- Code without GPUI (`yard_layout`, `yard_paths`, `yard_state`, `yard_product`) is tested as plain Rust.

## GPUI tests over the shell

Add `gpui = { workspace = true, features = ["test-support"] }` to `[dev-dependencies]`. Then do what the startup does, with your extension, and open a window over `yard_shell::new_shell`. From `extensions/command_palette/tests/palette.rs`:

```rust
use gpui::TestAppContext;
use yard_shell::Extension;

fn open_app(cx: &mut TestAppContext) -> gpui::WindowHandle<yard_shell::Shell> {
    cx.update(yard_ui::init);
    cx.update(|cx| {
        yard_shell::bind_default_keys(cx);
        yard_ui::bind_text_input_keys(cx);
        let ext = Extension::new(cx, "hello").unwrap();
        hello::init(cx, &ext);
    });
    let window = cx.update(|cx| {
        cx.open_window(gpui::WindowOptions::default(), yard_shell::new_shell).unwrap()
    });
    cx.simulate_window_resize(window.into(), gpui::size(gpui::px(800.), gpui::px(600.)));
    window
}

#[gpui::test]
fn the_key_increments_the_focused_counter(cx: &mut TestAppContext) {
    let window = open_app(cx);
    let mut visual = gpui::VisualTestContext::from_window(window.into(), cx);
    // click or focus a node, then:
    visual.simulate_keystrokes("ctrl-alt-i");
    // assert on yard_shell::focused_node, the view's state, has_modal, ...
}
```

Useful pieces: `visual.simulate_keystrokes("cmd-shift-p")`, `visual.simulate_input("text")`, `yard_shell::focused_node`, `yard_shell::has_modal`, `yard_shell::has_toast`, `yard_shell::inspect` (the tree), `debug_selector` on elements to find them. A test that needs settings calls `yard_settings::init(cx)` first, as the startup does.

## Logging tests

Logging is behaviour, so test that main operations open their groups and log at the right levels.

- Capture `tracing` output with `tracing::subscriber::with_default(subscriber, || ...)`, never a process-wide subscriber in a binary shared with other tests (tests run in parallel; a global subscriber makes them flaky).
- `tracing` caches, per log line, whether anyone listens. A test that captures output must not run in parallel with another test reaching the same lines. Put it **alone in its own file**, `tests/<name>_logging.rs`, or make every test of that binary take one shared lock.
- A test that installs a process-wide `log` logger (`log::set_logger`) goes in its own file too.
- Run new logging tests about 20 times before trusting them:

```sh
for i in $(seq 20); do cargo test -p hello --test card_logging -q || break; done
```

See `extensions/command_palette/tests/palette_logging.rs` for a complete example.

## Test extensions (`examples/`)

A test extension exercises a part through the real running app. It has no stage, is never shipped, and does nothing unless its own environment variable names a case, so a plain `cargo run dev` still shows what the app really does. Each has a `README.md` listing every case, its command, and what to look for on screen and in the trace.

| Crate | Variable | Exercises |
|---|---|---|
| `layout_tour` | `LAYOUT_TOUR=<case>` | Every layout feature (`row`, `tabs`, `user-layer`, `props`, `contexts`, `named-layouts`, ...), plus state and window cases |
| `layout_guest` | `LAYOUT_GUEST=<case>` | A second extension placing into `layout_tour`'s slots |
| `layout_inspector` | `LAYOUT_INSPECTOR=1` | The live tree beside a `layout_tour` case |
| `keys_tour` | `KEYS_TOUR=all` | Extension actions and keys |
| `settings_tour` | `SETTINGS_TOUR=<case>` | Settings sections, the user file, live reload, writing, user themes, the theme list |
| `theme_tour` | `THEME_TOUR=card` | Theme mode, switching, system appearance, UI font, density |
| `ui_gallery` | `UI_GALLERY=all` | Every UI kit component |
| `window_tour` | `WINDOW_TOUR=<case>` | Title bar, status bar, modals, toasts, prompts |
| `log_tour` | `LOG_TOUR=<case>` | Groups, levels, panics, interruptions |

None is wired into the app right now. To run one, add it to the dev build. For `ui_gallery`:

**`app/yard/Cargo.toml`**

```toml
[features]
dev = [ ..., "dep:ui_gallery"]

[dependencies]
ui_gallery = { path = "../../examples/ui_gallery", optional = true }
```

**`app/yard/src/dev/review.rs`**, in the list passed to `startup::run`:

```rust
("ui_gallery", ui_gallery::init),
```

Then:

```sh
YARD_HOME=$(mktemp -d) UI_GALLERY=all cargo run dev
```

Remove both lines again when you are done: the app must run as it should without any example.

## Checks of the app crate

| Test | Fails when |
|---|---|
| `cargo test -p yard --test stages` | A production file differs from `production.json`, a part is unlisted or gone, a root file holds code, `feature = "dev"` appears outside root files, or a crate does not pass `dev` on |
| `cargo test -p yard --test gpl_boundary` | A crate other than `yard_ui` depends on Zed's GPL crates |
| `cargo test -p yard --test product_config` | The build's product-config rules regress (it also checks the app's own `product.toml`) |
| `cargo test -p yard --test product_names` | Engines derive different environment prefixes |
