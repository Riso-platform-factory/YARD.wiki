# Roadmap

This page summarizes what YARD ships today and what is planned next. The detailed roadmaps and feature contracts live in the repository's book: `docs/src/development/roadmap.md`, `docs/src/development/platform-roadmap.md`, and one contract per feature in `docs/src/development/`.

## Built engines

| Engine | Crates | Status |
|---|---|---|
| Product build config | `yard_build_config`, `yard_product` | Built |
| Logging | `yard_log` | Built |
| Paths and atomic writes | `yard_paths` | Built |
| Startup | `yard_app` | Built; each application keeps only its composition (application value, extensions, menus) |
| Layout | `yard_layout`, `yard_shell` | Built |
| Settings | `yard_settings` | Built |
| Theme and UI kit | `yard_ui` | Built (additional widgets added by need) |
| Keymap and palette | `yard_keymap`, `yard_shell`, `command_palette` | Built |
| Window frame and sessions | `yard_shell`, `yard_ui` | Built |
| State and extension store | `yard_state`, `yard_shell` | Built |
| Packaging, scaffolding, and updates | `tooling/xtask`, `yard_update`, `yard_shell` | `yard_update` and URLs built; `cargo xtask new-app`, `bundle` (macOS, Linux, Windows, signing), and `update` are dev tooling in `xtask`'s `dev/` |

## Platform features (`docs/src/development/platform-roadmap.md`)

Status is done, planned, or deferred (its turn is skipped until taken up again). The release slices after `packaging` are deferred while the release direction is redone.

| # | Slug | Summary | Status |
|---|---|---|---|
| 1 | `packaging` | `cargo xtask bundle macos`, `linux`, and `windows` make the `.app` (Developer ID signing, notarization, disk image), the `.tar.gz`, and the Inno Setup installer and `.zip` (Authenticode signing); the app runs on all three with drawn window controls, one instance, and URLs | Done |
| 2 | `ci` | Generated `ci.yml` via `cargo xtask workflows` across macOS, Linux, and Windows runners | Deferred |
| 3 | `release-local` | `[release]` targets and local `cargo xtask release plan` / `build` (`--dry-run`, `manifest.json`) | Deferred |
| 4 | `release-workflow` | Generated `release.yml` building per OS and creating draft GitHub releases | Deferred |
| 5 | `release-updates` | Signed `latest.json`, pruning, and self-updates on the three systems | Deferred |
| 6 | `channels` | Preview identity and feeds derived from pre-release versions | Deferred |
| 7 | `release-hosts` | S3, SSH, and custom command publishers | Deferred |
| 8 | `new-app` | `cargo xtask new-app` makes your application in `app/<name>/` beside the sample ([[Create an app|Create-an-App]]) | Done |
| 9 | `upstream-updates` | `cargo xtask update` brings a later YARD into a review branch, by ownership, also for repositories made from the template ([[Update from YARD|Update-from-YARD]]) | Done |
| 10 | `file-dialogs` | `ext.choose_paths` and `ext.choose_new_path` show the system's open and save dialogs ([[Window]]) | Done |
| 11 | `os-notifications` | `ext.show_notification`, `dismiss_notification`, and `on_notification_response` post to the system's notification centre ([[Window]]) | Done |
| 12 | `crash-reports` | Native crash dumps and opt-in crash reporting | Planned; needs `telemetry-consent` |
| 13 | `api-docs` | Published `cargo doc` pages for engine APIs | Planned; waits for `ci` |
| 14 | `extension-toggle` | `"extensions": {"<name>": false}` in [[Settings]] turns a compiled-in extension off at the next start, keeping the user's layout around it | In production; passes on the Linux and Windows runners; hand runs on Linux and Windows pending |
| 15 | `secrets` | OS keychain credential storage via `Extension` | Planned |
| 16 | `telemetry-consent` | Opt-in telemetry consent setting and prompt | Planned |
| 17 | `tray` | Menu-bar item with action menus | Planned |
| 18 | `autostart` | Launch at login via `Extension` | Planned |
| 19 | `accessibility` | AccessKit roles and labels on `yard_ui` widgets | Planned |
| 20 | `settings-ui` | Graphical settings editor and JSON schema for sections | Planned |
| 21 | `i18n` | String catalog for the UI kit and menus | Planned |
| 22 | `universal-binary` | `arm64` + `x86_64` macOS universal bundle via `lipo` | Planned |
| 23 | `mac-app-store` | Sandboxed `.pkg` build with entitlements (without self-updater) | Planned |
| 24 | `data-store` | An SQLite database per application through `Extension`: each extension's own tables and migrations, off the UI thread, the user's data never discarded | Contract approved; in development |
| 25 | `close-guard` | An extension marks a window as having unsaved work and can ask before it closes or the application quits | Planned, next after data-store |
| 26 | `http-client` | A shared, logged HTTP client using the OS root certificates and the proxy settings | Planned |
| 27 | `external-open` | `ext.open_url`, reveal a file in the file manager, open it with its application | Planned |
| 28 | `extension-test-kit` | A documented headless test helper for an application's extensions | Planned |
| 29 | `file-associations` | File types in `product.toml`; files opened from the OS or the command line reach the extensions | Planned |
| 30 | `app-lifecycle` | Dock click reopens a window on macOS; an application may stay running with no window | Planned |
| 31 | `data-migrations` | Versioned migration with a backup for the settings, layout, state, and store files | Planned |
| 32 | `cache-dir` | `Paths::cache_dir()` in the OS cache folder | Planned |
| 33 | `keyboard-navigation` | Tab and Shift+Tab through controls, focus rings, Space and Enter, focus kept in modals | Planned |
| 34 | `a11y-preferences` | High contrast, reduced motion, and text scaling from the OS | Planned |
| 35 | `keyboard-layouts` | Key bindings that work on non-US keyboard layouts | Planned |
| 36 | `managed-config` | A read-only policy layer set by IT (MDM, Group Policy, `/etc`) | Planned |
| 37 | `os-permissions` | Privacy usage descriptions and capabilities declared in `product.toml` | Planned |
| 38 | `windows-msix` | MSIX packaging for the Microsoft Store and enterprise installs | Planned |
| 39 | `linux-flatpak` | Flatpak for Flathub, AppStream metadata, `.deb` and `.rpm` | Planned |
| 40 | `bidi-rtl` | Bidirectional text editing and right-to-left layout | Planned |

Order: `data-store`, then `close-guard`, `http-client`, `external-open`, and `extension-test-kit`, then the rest in table order.

Not planned: a webview renderer, or runtime WebAssembly plugin loading.
