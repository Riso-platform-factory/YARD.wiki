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

The first nine rows are the slices of the release system, designed as a whole in `docs/platform/release-system.md`; macOS, Linux, and Windows are equal targets in each.

Found by comparing YARD with Tauri, Electron, Flutter desktop, Wails, and Dioxus, and checked against the code. Built in this order, each with a contract first. Size: S (a day), M (a few days), L (weeks).

| # | Slug | What it adds | Size |
|---|---|---|---|
| 1 | `packaging` | An installable app on macOS, Linux, and Windows from `product.toml` alone: `.app` and `.zip`, `.tar.gz`, an Inno Setup installer; window controls, URL scheme, and one instance on the three | L |
| 2 | `ci` | Generated `ci.yml`, checked against the code, on macOS, Linux, and Windows runners | M |
| 3 | `release-local` | `[release]` in `product.toml`; plan and build a release locally, with a dry run | M |
| 4 | `release-workflow` | On a version tag: plan, CI, a build per system, a GitHub draft, announce | M |
| 5 | `release-updates` | A signed `latest.json` on GitHub Pages, written last; installed copies update themselves on the three systems | L |
| 6 | `channels` | A preview app derived from pre-release versions | M |
| 7 | `code-signing` | Developer ID signing and notarization on macOS, Authenticode on Windows: the mechanism | M |
| 8 | `dmg` | A signed, notarized disk image | S |
| 9 | `release-hosts` | S3 and R2, SSH, and a custom command as release destinations | M |
| 10 | `new-app` | `script/new-app <name> <identifier>`: rename the sample app in one step | S |
| 11 | `upstream-updates` | A way to take later YARD fixes into an app made from the template | M–L |
| 12 | `file-dialogs` | Open and save dialogs through the extension handle | S |
| 13 | `os-notifications` | Notification Center notifications through the handle | S–M |
| 14 | `crash-reports` | Native crash dumps and an opt-in "send report" | M |
| 15 | `api-docs` | Published rustdoc of the engine APIs | S |
| 16 | `extension-toggle` | Turn a compiled-in extension off in the settings | S |
| 17 | `secrets` | Secrets in the OS keychain through the handle | S |
| 18 | `telemetry-consent` | An opt-in setting and first-run question for any reporting | M |
| 19 | `tray` | A menu-bar item with a menu of actions | M |
| 20 | `autostart` | Start at login | S |
| 21 | `accessibility` | Roles and labels on `yard_ui` components via AccessKit, checked with VoiceOver | M |
| 22 | `settings-ui` | A settings editor and a JSON schema of the sections | M |
| 23 | `i18n` | A string catalog; UI kit and menus take keys | M–L |
| 24 | `universal-binary` | arm64 + x86_64 bundles | S |
| 25 | `mac-app-store` | A sandboxed build with entitlements and a `.pkg` | L |

Not planned: a webview, and loading extensions as WebAssembly at runtime.

## Later, per engine

- **Layout:** undo, replacing or wrapping a node's component, an edit mode, collapsible sections, per-extension change limits, per-project layouts, dragging non-tab nodes, animations.
- **Settings:** comments in `settings.json`, a schema, a per-project file, renamed keys.
- **Theme:** single color overrides, reloading theme files live, more bundled themes, syntax colors, file icons. A code font when something shows code.
- **Keymap:** other editors' keymaps and Vim modes, a keymap editor, a which-key popup, non-US keyboards, resizing splits from the keyboard.
- **Window:** drawn window buttons on Linux and Windows, asking before close, full screen and macOS window tabs, dragging nodes between windows, progress in the status bar.
- **State:** reading older state files, a database when an app needs queries.
- **Packaging:** Linux and Windows packages, signing and notarization, a command-line launcher, crash reports.
