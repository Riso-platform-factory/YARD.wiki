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
| 15 | `secrets` | `ext.set_secret`, `get_secret`, `delete_secret` keep a password or token in the system's credential store ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 16 | `telemetry-consent` | Opt-in telemetry consent setting and prompt | Planned |
| 17 | `tray` | `ext.set_tray`, `remove_tray`, `on_tray_activate`: one icon in the menu bar or notification area, with a menu of actions; a menu action reaches the active or most recently active window ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 18 | `autostart` | `ext.launch_at_login`, `set_launch_at_login`: start the application at login, through Login Items on macOS, the `Run` key on Windows, and XDG autostart on Linux ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 19 | `accessibility` | Roles and names for screen readers on the UI kit, the shell, and the command palette, through GPUI's AccessKit; extensions label their own elements ([[Extension API|Extension-API]]) | In production; passes on the Windows runner, and on Linux except setting a text input's value ([YARD#25](https://github.com/Riso-platform-factory/YARD/issues/25)) |
| 20 | `settings-ui` | A settings editor (cmd-,) with switches, choices, numbers, and text, and a JSON schema of `settings.json` for completion in an editor; a section opts in with `ext.register_editable_settings` ([[Settings]]) | In production; run on macOS; Linux and Windows wait for YARD-testing (paused) |
| 21 | `i18n` | The platform's text in the user's language (English and Vietnamese), from a setting or the system, switching live; extensions add their own strings ([[Extension API|Extension-API]]) | In production; run on macOS; Linux and Windows wait for YARD-testing (paused) |
| 22 | `universal-binary` | `[release.macos] universal = true` (or `cargo xtask bundle macos --universal`) builds one app for Apple silicon and Intel, joined with `lipo` before signing | Done |
| 23 | `mac-app-store` | Sandboxed `.pkg` build with entitlements (without self-updater) | Planned |
| 24 | `data-store` | An SQLite database per application through `Extension`: each extension's own tables and migrations, off the UI thread, the user's data never discarded ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 25 | `close-guard` | `ext.on_close_request` and `set_window_edited`: ask before a window closes or the application quits ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 26 | `http-client` | `ext.http_client`: one shared, logged HTTP client with the system certificates and the proxy settings ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 27 | `external-open` | `ext.open_url`, `reveal_path`, `open_path`, checked before the system sees them ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 28 | `extension-test-kit` | `yard_test`: `TestApp`, `capture_trace`, `capture_logs`, and a starter test from `cargo xtask new-app` ([[Test]]) | Done: in production; passes on the Linux and Windows runners |
| 29 | `file-associations` | File types in `product.toml`; files opened from the OS or the command line reach the extensions ([[Open files|Open-Files]]) | In production; checked on macOS (Finder, command line, Launch Services). Linux and Windows not run: YARD-testing paused |
| 30 | `app-lifecycle` | Dock click reopens a window on macOS; an application may stay running with no window; standard Edit and Window menus ([[Window]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 31 | `data-migrations` | Saved layout, session, window, state, and store files are upgraded with a backup, and a file from a newer version is never overwritten ([[Files and directories|Files-and-Directories]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused. `settings.json` and `keymap.json` wait for the first real rename |
| 32 | `cache-dir` | `Paths::cache_dir()` in the OS cache folder | Planned |
| 33 | `keyboard-navigation` | Tab and Shift+Tab through controls, focus rings, Space and Enter, focus kept in modals, arrows in tab bars, lists, and toolbars ([[Actions and keys|Actions-and-Keys]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 34 | `a11y-preferences` | High contrast, reduced motion, and text scaling from the OS ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 35 | `keyboard-layouts` | Key bindings that work on non-US keyboard layouts | Planned |
| 36 | `managed-config` | A read-only policy layer set by IT (MDM, Group Policy, `/etc`) | Planned |
| 37 | `os-permissions` | Privacy usage descriptions and capabilities declared in `product.toml` | Planned |
| 38 | `windows-msix` | MSIX packaging for the Microsoft Store and enterprise installs | Planned |
| 39 | `linux-flatpak` | Flatpak for Flathub, AppStream metadata, `.deb` and `.rpm` | Planned |
| 40 | `bidi-rtl` | Bidirectional text editing and right-to-left layout | Planned |
| 41 | `theme-color-registry` | Extensions register their own colors with light, dark, and high-contrast defaults; users override single colors in settings ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 42 | `vscode-themes` | VS Code color themes load beside Zed's; extensions ship themes; VS Code's MIT default themes are bundled; themes reload live ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 43 | `icon-registry` | Extensions register their own SVG icons; product icon themes replace icons by id, chosen with `theme.product_icon_theme` ([[UI kit|UI-Kit]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 44 | `workbench-frame` | Opt-in anchors in the window body that extensions contribute to: Activity Bar, side bars, editor area, and bottom panel; an empty anchor draws nothing ([[Layout]]) | In production; checked on macOS, accessibility from the running app. Linux and Windows not run: YARD-testing paused |
| 45 | `sidebar-views` | Extensions add containers to the Activity Bar and views shown as tabs in a side bar or the panel | Planned |
| 46 | `editor-tabs` | Tabs opened by id, one per input, preview tabs, unsaved marks, and tabs restored after a restart | Planned |
| 47 | `settings-tab` | The settings editor opens as a tab instead of a modal, with search across sections | Planned |
| 48 | `status-bar-items` | Extensions add status bar items, left or right, by priority | Planned |
| 49 | `title-bar-workbench` | A drawn menu bar on Windows and Linux, a Command Center, and layout toggles | Planned |
| 50 | `quick-pick` | A Quick Pick and Input Box overlay for extensions | Planned |
| 51 | `keymap-editor-tab` | A Keyboard Shortcuts editor as a tab | Planned |
| 52 | `windows-forced-colors` | In a Windows high-contrast theme, YARD draws with the user's own system colors | Planned |
| 53 | `workbench-arrangement` | The developer arranges the bars in the application's code: whether the title bar, status bar, and panel span the window or sit between the side bars, on each side | In production ([[Arrange the layout|Arrange-the-Layout]]); checked on macOS. Linux and Windows not run: YARD-testing paused |

Order: `data-store`, `close-guard`, `http-client`, `external-open`, `extension-test-kit`, `secrets`, `tray`, `autostart`, `accessibility`, `settings-ui`, `i18n`, and `universal-binary` are done; `mac-app-store` is skipped for now; `file-associations`, `data-migrations`, `keyboard-navigation`, `app-lifecycle`, `theme-color-registry`, `vscode-themes`, `a11y-preferences`, `icon-registry`, `workbench-frame`, and `workbench-arrangement` are done; `sidebar-views` is next; then the rest in table order (skipping `telemetry-consent` and `crash-reports` for now).

Rows 41–51 and 53 give YARD's workbench VS Code's mechanisms, not its look: a theme engine where extensions add colors and themes, anchors that extensions contribute to (an Activity Bar whose side bar holds tabs they register), and almost everything as a tab, the settings editor first. An anchor nothing contributes to draws nothing, and the developer, not the user, decides which bars span the window. They build on `yard_layout`'s splits and tabs rather than replace them. The frame is opt-in, so an application with its own layout keeps working. They come first: after `file-associations`, the order is `data-migrations`, `keyboard-navigation`, `app-lifecycle`; then rows 41–42, `a11y-preferences`, 43; then 44 and 53 (the frame and its arrangement), 45–47 (side bar views, editor tabs, settings as a tab); then 48–50; then `cache-dir`, `keyboard-layouts`, 51, and rows 36–40.

Not planned: a webview renderer, or runtime WebAssembly plugin loading.
