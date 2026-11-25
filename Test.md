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

   Expect every check to pass, including `app/yard/tests/`: `stages`, `gpl_boundary`, and `product_names`. Plain `cargo test` at the root tests the default member, your application after `new-app`.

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

## Packaging checks on GitHub's runners

`tooling/runner-checks/` checks the packages on real macOS, Linux, and Windows runners: it bundles the test configs (`plain`, `spaced`, `other`, `signed`), installs them, opens URLs with the app closed and open, runs two apps side by side, checks signing, and uninstalls. Every certificate and password is made during the run; nothing is stored. Two more cases run in a fresh clone:

- `northstar`: `cargo xtask new-app` makes North Star, which is bundled without `--package`, installed beside the sample, and checked for its identity, its own URLs, and no shared folders, sockets, or menus with the sample.
- `update`: the clone is reset to the previous commit, `new-app` makes Upstream Star, and that clone's `cargo xtask update` brings it to the current commit. The case checks the update branch, the application unchanged, and `default-members`, then bundles, installs, and checks the identity and URL. The jobs check out full history for it ([[Update from YARD|Update-from-YARD]]).

1. In a throwaway repository with a copy of YARD, copy `tooling/runner-checks/checks.yml` to `.github/workflows/`, then push.
2. Open the run's **Summary**: one table of `PASS` and `FAIL` lines per system, config, and check. The run fails on any `FAIL`, or when a report is missing or incomplete.
3. Each system's artifact holds its report, logs, and screenshots.

## Platform invariant tests (`app/yard/tests/`)

| Test | What it verifies |
|---|---|
| `stages` | `production.json` fingerprints match files outside `dev/`, root files hold no code, `dev` features pass through; your application under `app/<name>/` is skipped |
| `gpl_boundary` | Only `yard_ui` depends on Zed's GPL crates, across every workspace member including your application |
| `product_names` | Environment variable prefixes match across engines |
