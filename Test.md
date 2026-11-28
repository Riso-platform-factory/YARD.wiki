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

2. Test an extension with the kit, `yard_test`, as a dev-dependency (`yard_test = { workspace = true, default-features = false }`, with `gpui` and its `test-support` feature). `TestApp` boots your extensions as the real application starts, in a temporary home, with memory backends for secrets, the tray, and launch at login, and deletes the home after:

   ```rust
   use gpui::TestAppContext;
   use serde_json::json;
   use yard_test::{TestApp, capture_trace};

   #[gpui::test]
   fn the_card_shows_the_saved_name(cx: &mut TestAppContext) {
       let app = TestApp::builder()
           .extension("notes", notes::init)
           .settings(json!({ "notes": { "title": "Inbox" } }))
           .boot(cx);
       let mut window = app.visual(cx);
       window.simulate_keystrokes("cmd-shift-p");
       app.write_settings(cx, json!({ "notes": { "title": "Later" } })); // observers have run when it returns
   }
   ```

   One `TestApp` per test, on a fresh `TestAppContext`. GPUI's `simulate_*`, notifications, file dialogs, and prompts stay available on `cx`. Run it with `cargo test -p notes`. `extensions/command_palette/tests/palette_kit.rs` is a complete example.

3. Check what your code logs with `capture_trace` (the lifecycle trace) or `capture_logs` (also the diagnostic log):

   ```rust
   yard_test::capture_trace(|trace| {
       // run the operation
       let group = trace.group("notes-save").expect("the save group");
       assert_eq!(group.fields["count"], "1");
       trace.assert_no_errors();
   });
   ```

   - Captures take one shared lock, so tests that capture can share a binary. The kit installs one inert router and logger per binary: such a binary installs no global subscriber or logger of its own.
   - A capture sees only its own thread, which is where GPUI's test dispatcher runs the app.
   - Boot outside the capture when you check one operation; boot inside it when you check startup as a whole.
   - Without the kit, follow the rules in `AGENTS.md` ("Testing logs"): `tracing::subscriber::with_default`, and a `log::set_logger` test alone in its own `tests/<name>.rs` binary.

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
