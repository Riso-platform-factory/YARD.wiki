# Test

This guide covers running workspace checks, writing GPUI integration tests over `yard_shell`, and testing lifecycle/diagnostic logging without flakiness.

## Prerequisites

A working workspace from [[Create an app|Create-an-App]].

## Steps

1. Run the full workspace test and lint suite:

   ```sh
   cargo fmt --all --check
   cargo clippy --workspace --all-targets -- -D warnings
   cargo clippy --workspace --all-targets --no-default-features -- -D warnings
   cargo test --workspace
   cargo test --workspace --no-default-features
   cargo check -p yard --no-default-features
   ```

   Expect every check to pass, including `app/yard/tests/`: `stages`, `gpl_boundary`, `product_config`, and `product_names`.

2. Add a headless GPUI integration test in `extensions/<your_ext>/tests/<name>.rs` (prefix with `#![cfg(feature = "dev")]` while the tested part lives in `src/dev/`):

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
   fn action_updates_focused_node(cx: &mut TestAppContext) {
       let window = open_app(cx);
       let mut visual = gpui::VisualTestContext::from_window(window.into(), cx);
       visual.simulate_keystrokes("ctrl-alt-g");
   }
   ```

   Run it with `cargo test -p hello`. Tests using `TestAppContext` run headless without opening OS windows.

3. Test `tracing` and `log` output in a dedicated integration test file (`tests/<name>_logging.rs`):
   - Use `tracing::subscriber::with_default` inside a single-purpose binary (`tests/<name>_logging.rs`), or guard all tests in that binary with one shared mutex, because `tracing` caches callsite interest globally per process.
   - Put any test calling `log::set_logger` in its own `tests/<name>.rs` binary.
   - See `extensions/command_palette/tests/palette_logging.rs` for the pattern.

4. Repeat new logging tests 20 times to catch parallel callsite caching races:

   ```sh
   for i in $(seq 20); do cargo test -p command_palette --test palette_logging -q || break; done
   ```

   Expect all 20 runs to pass cleanly.

## Platform invariant tests (`app/yard/tests/`)

| Test | What it verifies |
|---|---|
| `stages` | `production.json` fingerprints match files outside `dev/`, root files hold no code, `dev` features pass through |
| `gpl_boundary` | Only `yard_ui` depends on Zed's GPL crates |
| `product_config` | `product.toml` validation rules and `app/yard/product.toml` validity |
| `product_names` | Environment variable prefixes match across engines |
