# Troubleshooting

This page lists common build, stage, configuration, deep-link, and update failures and how to fix them. Start by checking `logs/<name>.log` and `logs/lifecycle.jsonl` (see [[Files and directories|Files-and-Directories]]).

## Where logs live

| Run mode | Diagnostic log | Lifecycle trace |
|---|---|---|
| `YARD_HOME=/tmp/x cargo run` | `/tmp/x/logs/yard.log` | `stderr` and `/tmp/x/logs/lifecycle.jsonl` |
| `cargo run` (no home set) | `~/Library/Logs/yard/yard.log` | `stderr` and `~/Library/Logs/yard/lifecycle.jsonl` |
| Bundled `.app` (release) | `~/Library/Logs/<name>/<name>.log` | Off unless launched with `open --env <NAME>_LIFECYCLE=info dist/<name>.app` |

## Metal shader build errors

GPUI compiles Metal shaders during build. If `cargo` reports missing `metal`, `xcrun`, or Metal toolchain errors:

1. Install full Xcode (not Command Line Tools alone) and select it:

   ```sh
   sudo xcode-select -s /Applications/Xcode.app
   ```

2. Download the Metal toolchain component:

   ```sh
   xcodebuild -downloadComponent MetalToolchain
   ```

3. If multiple toolchains exist, export `TOOLCHAINS=<identifier>` before building.

## `stages` test fails

- **`fingerprint differs`, `is new`, or `is gone`:** A file outside `src/dev/` changed without stamping `production.json`. Either revert the change or, once reviewed, stamp the part:

  ```sh
  YARD_PROMOTE=<crate>/<part> cargo test -p yard --test stages what_is_outside_dev_is_in_production
  ```

- **`rule 4`:** `feature = "dev"` appears outside a crate root or `dev.rs`.
- **`rule 5`:** A crate lacks a default `dev` feature, omits `default-features = false` on a workspace dependency, or fails to forward `<dep>/dev`.
- **`root holds code of its own`:** Move functions, structs, or enums out of `lib.rs`, `<crate>.rs`, `main.rs`, or `dev.rs` into a part module.

See [[Stages]] for details.

## `gpl_boundary` or `cargo metadata --offline` fails

- **`gpl_boundary`:** A workspace crate other than `yard_ui` depends on Zed's GPL crates. Route UI types through `yard_ui` instead.
- **`cargo metadata --offline`:** Run `cargo fetch` or a normal `cargo build` first so Cargo caches git dependencies locally.

## `settings.json` or `keymap.json` changes are ignored

- Confirm you are editing the config directory for the active `<NAME>_HOME` (or `~/.config/<name>/` if unset).
- Check `yard.log` or the trace for `WARN`: `settings.json` must be valid JSON without comments or trailing commas, and an invalid field causes that whole section to keep its defaults or previous valid values.

## Deep links or updates fail

| Symptom | Cause and fix |
|---|---|
| URL does nothing with `cargo run` | macOS routes schemes only to `.app` bundles; build and open via `cargo xtask bundle macos` ([[Deep links|Deep-Links]]) |
| Linux: a second start exits with code 1 | The running instance did not take the request within 2 seconds, or the message is over 64 KiB. The reason is printed |
| Linux: `WARN` and the app runs as a second instance | The data folder or `<data>/instance` is not private to the user (owned by another user, or writable by others or by a group that is not the user's own), or a file that is not a socket sits at `instance.sock`. Fix the folder's owner or mode, or remove that file |
| Linux: `xdg-open <scheme>://…` does nothing | Run `install.sh` so the menu entry is in `~/.local/share/applications`, and check `xdg-mime query default x-scheme-handler/<scheme>` names `<identifier>.desktop`. An install path with a space or `%` may not work with GIO and xdg-utils 1.1.3 ([[Bundle for Linux|Bundle-for-Linux]]) |
| Linux: the window does not come to the front | The window manager or compositor refused focus (focus-stealing prevention). The request is logged as `activation requested` |
| Windows: a second start exits with code 1 | The running instance did not take the request within 2 seconds, or its owner could not be checked (for example it runs as administrator). The reason is printed on stderr (not visible in a release build) and logged as `WARN` in `instance-check` |
| Windows: `WARN` and the app runs as a second instance | Another process holds the pipe name `\\.\pipe\<identifier>-instance-<session>`; the app releases the mutex and runs on its own |
| `refused {reason=...}` in trace | Wrong scheme, missing host, unknown extension name, or missing `ext.on_open_url` |
| Gatekeeper blocks downloaded `.app` | the app is ad hoc or not notarized; sign and notarize it with `[release.macos.signing]` ([[Bundle for macOS|Bundle-for-macOS]]), or clear quarantine locally with `xattr -dr com.apple.quarantine <name>.app` |
| `no update address` in trace | `update_url` is not set in `product.toml` |
| Redirect failure (`302`) on update check | `yard_update` refuses redirects; host `latest.json` and the `.zip` on a direct URL ([[Updates]]) |
| `not installable` toast (`is available`) | Running via `cargo run` or from a read-only folder instead of a writable `<name>.app` |
| `WARN update install ... failed` | Digest, zip path safety, `Info.plist` identifier/version, or `codesign --verify` check failed; bundle stays unchanged |

## Window opens off-screen or in an old layout

Quit the app and remove `data/window.json`, `data/session.json`, and `data/layout.json`, or run with a fresh `YARD_HOME=$(mktemp -d)`.

## `ERROR` lines marked `[known: …]`

A few errors come from GPUI itself, not from YARD, and are marked as known in the trace (`⚠`):

| Slug | When |
|---|---|
| `gpui-active-status-after-close` | macOS and Windows: a window is closed while it is losing focus |
| `gpui-windows-redraw-after-destroy` | Windows: GPUI asks a window that was just closed to redraw (`Invalid window handle`, `0x80070578`) |
| `gpui-x11-no-xinput-pointers` | Linux X11 without an xinput mouse pointer, such as a virtual display |

Any other `ERROR` is a real failure.

## Panics

Panics log a backtrace to `<name>.log`, and main-thread panics mark open trace groups with `✗`. Re-run with `<NAME>_LIFECYCLE=info,<crate>=debug` to inspect the preceding steps.
