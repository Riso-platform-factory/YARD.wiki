# Roadmap

This page summarises what YARD has built and what it plans next. The full roadmaps live in the repository: [`docs/roadmap.md`](https://github.com/Riso-platform-factory/YARD/blob/main/docs/roadmap.md) (the engines), one `docs/<engine>/roadmap.md` per engine, and [`docs/platform/roadmap.md`](https://github.com/Riso-platform-factory/YARD/blob/main/docs/platform/roadmap.md) (what a desktop platform is still missing).

## The engines

| Engine | Crates | What it gives an application | State |
|---|---|---|---|
| Product build config | `app/yard/build.rs`, `yard_product` | Name, version, identifier, URL scheme, icon, update URL | built |
| Log | `yard_log` | The lifecycle trace and the diagnostic log | built |
| Files | `yard_paths` | Directories, file names, writing a file in one step | built |
| Startup | `app/yard` | The order of a start: log, files, extensions, window | built |
| Layout | `yard_layout`, `yard_shell` | A tree of components that extensions fill and the user rearranges, saved between runs (31 features) | built |
| Settings | `yard_settings` | Sections, the user's file, live reload, extension sections, writing a value | built |
| Theme | `yard_ui` | Theme from the settings, live switch, following the OS, UI font, density, user themes, theme list | built |
| UI kit | `yard_ui` | Text, icons, buttons, dividers, modal frame, lists, text input, scrolling, key hints, tooltips, tabs, split axis, and the gallery | built; more components by need |
| Keymap | `yard_keymap`, `yard_shell` | Focused node, shell actions, focus by direction, default keys, extension actions, user keymap with reload, command palette | built |
| Window | `yard_shell`, `yard_ui` | Title bar, status bar, modal layer, toasts, prompts, menu bar, several windows, remembered | built |
| State | `yard_state`, `yard_shell` | Node state, save on change, selected tabs and zoom, extension store | built |
| Packaging | `script/bundle-macos`, `yard_update` | Product identity, macOS bundle, opening URLs, update check and install | built (macOS) |
| Platform completeness | tooling, the engines | See below | planned |

The eight build steps of `docs/roadmap.md` are done: an app made from YARD is configurable, drawn with Zed's components, keyboard-driven, framed, laid out, remembered, bundled for macOS, opened by URL, and updated.

## Platform gaps: what is planned

Found by comparing YARD with Tauri, Electron, Flutter desktop, Wails, and Dioxus, and checked against the code. Built in this order, each with a contract first. Size: S (a day), M (a few days), L (weeks).

| # | Slug | What it adds | Size |
|---|---|---|---|
| 1 | `ci-template` | `.github/workflows/ci.yml` in the template: fmt, clippy, tests with and without `dev`, the build without `dev`, on a macOS runner | S |
| 2 | `new-app` | `script/new-app <name> <identifier>`: rename the sample app in one step | S |
| 3 | `release-publish` | `script/release`: bundle, write `latest.json`, upload both (redirect-free hosting) | S |
| 4 | `release-workflow` | `.github/workflows/release.yml` on a version tag | M |
| 5 | `developer-id-signing` | Developer ID signing, hardened runtime, notarization, stapling; the installer then requires the Team ID | M |
| 6 | `signed-updates` | An Ed25519 publisher signature on the release file, checked against a key in the product config | M |
| 7 | `dmg` | A signed, notarized disk image | S |
| 8 | `upstream-updates` | A way to take later YARD fixes into an app made from the template | M–L |
| 9 | `file-dialogs` | Open and save dialogs through the extension handle | S |
| 10 | `os-notifications` | Notification Center notifications through the handle | S–M |
| 11 | `crash-reports` | Native crash dumps and an opt-in "send report" | M |
| 12 | `api-docs` | Published rustdoc of the engine APIs | S |
| 13 | `extension-toggle` | Turn a compiled-in extension off in the settings | S |
| 14 | `secrets` | Secrets in the OS keychain through the handle | S |
| 15 | `telemetry-consent` | An opt-in setting and first-run question for any reporting | M |
| 16 | `tray` | A menu-bar item with a menu of actions | M |
| 17 | `autostart` | Start at login | S |
| 18 | `accessibility` | Roles and labels on `yard_ui` components via AccessKit, checked with VoiceOver | M |
| 19 | `settings-ui` | A settings editor and a JSON schema of the sections | M |
| 20 | `i18n` | A string catalog; UI kit and menus take keys | M–L |
| 21 | `universal-binary` | arm64 + x86_64 bundles | S |
| 22 | `linux-windows` | Run, bundle, and update on Linux and Windows | L |
| 23 | `mac-app-store` | A sandboxed build with entitlements and a `.pkg` | L |

Not planned: a webview, and loading extensions as WebAssembly at runtime.

## Later, per engine

- **Layout:** undo, replacing or wrapping a node's component, an edit mode, collapsible sections, per-extension change limits, per-project layouts, dragging non-tab nodes, animations.
- **Settings:** comments in `settings.json`, a schema, a per-project file, renamed keys.
- **Theme:** single color overrides, reloading theme files live, more bundled themes, syntax colors, file icons. A code font when something shows code.
- **Keymap:** other editors' keymaps and Vim modes, a keymap editor, a which-key popup, non-US keyboards, resizing splits from the keyboard.
- **Window:** drawn window buttons on Linux and Windows, asking before close, full screen and macOS window tabs, dragging nodes between windows, progress in the status bar.
- **State:** reading older state files, a database when an app needs queries.
- **Packaging:** Linux and Windows packages, signing and notarization, a command-line launcher, crash reports.
