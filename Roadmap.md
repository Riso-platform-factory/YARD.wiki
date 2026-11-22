# Roadmap

This page summarizes what YARD ships today and what is planned next. Detailed contracts and per-engine tables live in the repository under `docs/roadmap.md`, `docs/<engine>/roadmap.md`, `docs/platform/roadmap.md`, and `docs/platform/release-system.md`.

## Built engines

| Engine | Crates | Status |
|---|---|---|
| Product identity | `yard_product`, `app/yard/build.rs` | Built (`yard_build_config` in `dev`) |
| Logging | `yard_log` | Built |
| Paths and atomic writes | `yard_paths` | Built |
| Startup | `app/yard` | Built |
| Layout | `yard_layout`, `yard_shell` | Built |
| Settings | `yard_settings` | Built |
| Theme and UI kit | `yard_ui` | Built (additional widgets added by need) |
| Keymap and palette | `yard_keymap`, `yard_shell`, `command_palette` | Built |
| Window frame and sessions | `yard_shell`, `yard_ui` | Built |
| State and extension store | `yard_state`, `yard_shell` | Built |
| Packaging and updates | `cargo xtask bundle macos`, `yard_update` | Built for macOS: ad hoc or Developer ID signing, notarization, disk image (xtask in `dev/`) |

## Planned platform features (`docs/platform/roadmap.md`)

The first seven items form the planned cross-platform release system (`docs/platform/release-system.md`):

| Slug | Summary |
|---|---|
| `packaging` | In progress. Done: `yard_build_config`, and `cargo xtask bundle macos` with Developer ID signing, notarization, and the disk image. Linux runs with drawn window controls and frame, as one instance, with URLs from the command line. `cargo xtask bundle linux` makes the `.tar.gz`. Windows builds, passes its tests, and runs, with drawn caption buttons, as one instance, with URLs from the command line. `cargo xtask bundle windows` makes the installer (Inno Setup) and the `.zip`, signed with Authenticode when configured. Next: runner checks of the three systems |
| `ci` | Generated `.github/workflows/ci.yml` via `cargo xtask workflows` across macOS, Linux, and Windows runners |
| `release-local` | `[release]` section in `product.toml` and local `cargo xtask release plan` / `build` (`--dry-run`, `manifest.json`) |
| `release-workflow` | Generated tag-driven `.github/workflows/release.yml` building per OS and creating draft GitHub releases |
| `release-updates` | `yard_feed`, Ed25519-signed `latest.json`, GitHub Pages feed updates, pruning, and Linux/Windows self-updates |
| `channels` | Preview app identity and feeds derived from pre-release semver versions |
| `release-hosts` | S3/R2, SSH (`rsync`), and custom command release publishers |
| `new-app` | `script/new-app <name> <identifier>` to rename template artifacts in one command |
| `upstream-updates` | Scripted/documented workflow to pull later YARD fixes into template forks |
| `file-dialogs` | Open and save file dialogs via `Extension` |
| `os-notifications` | Native OS notification center alerts via `Extension` |
| `crash-reports` | Native crash dumps and opt-in crash reporting |
| `api-docs` | Published `cargo doc` pages for engine APIs |
| `extension-toggle` | Settings toggle to disable compiled-in extensions without rebuilding |
| `secrets` | OS keychain credential storage via `Extension` |
| `telemetry-consent` | Opt-in telemetry consent setting and prompt |
| `tray` | System tray / menu-bar icon with action menus |
| `autostart` | Launch-at-login support via `Extension` |
| `accessibility` | AccessKit roles and labels on `yard_ui` widgets |
| `settings-ui` | Graphical settings editor and JSON schema for sections |
| `i18n` | String catalog for UI kit and menus |
| `universal-binary` | `arm64` + `x86_64` macOS universal bundle via `lipo` |
| `mac-app-store` | Sandboxed `.pkg` build with entitlements (without self-updater) |

Not planned: a webview renderer, or runtime WebAssembly plugin loading.
