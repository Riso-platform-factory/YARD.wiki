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
| 23 | `mac-app-store` | Sandboxed `.pkg` build with entitlements (without self-updater) | Deferred (no Apple Developer account yet) |
| 24 | `data-store` | An SQLite database per application through `Extension`: each extension's own tables and migrations, off the UI thread, the user's data never discarded ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 25 | `close-guard` | `ext.on_close_request` and `set_window_edited`: ask before a window closes or the application quits ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 26 | `http-client` | `ext.http_client`: one shared, logged HTTP client with the system certificates and the proxy settings ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 27 | `external-open` | `ext.open_url`, `reveal_path`, `open_path`, checked before the system sees them ([[Extension API|Extension-API]]) | In production; passes on the Linux and Windows runners |
| 28 | `extension-test-kit` | `yard_test`: `TestApp`, `capture_trace`, `capture_logs`, and a starter test from `cargo xtask new-app` ([[Test]]) | Done: in production; passes on the Linux and Windows runners |
| 29 | `file-associations` | File types in `product.toml`; files opened from the OS or the command line reach the extensions ([[Open files|Open-Files]]) | In production; checked on macOS (Finder, command line, Launch Services). Linux and Windows not run: YARD-testing paused |
| 30 | `app-lifecycle` | Dock click reopens a window on macOS; an application may stay running with no window; standard Edit and Window menus ([[Window]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 31 | `data-migrations` | Saved layout, session, window, state, and store files are upgraded with a backup, and a file from a newer version is never overwritten ([[Files and directories|Files-and-Directories]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused. `settings.json` and `keymap.json` wait for the first real rename |
| 32 | `cache-dir` | `Paths::cache_dir()` in the OS cache folder | Done (a2d18cb): `Paths::cache_dir()` and `ext.cache_dir(cx)`; checked on macOS |
| 33 | `keyboard-navigation` | Tab and Shift+Tab through controls, focus rings, Space and Enter, focus kept in modals, arrows in tab bars, lists, and toolbars ([[Actions and keys|Actions-and-Keys]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 34 | `a11y-preferences` | High contrast, reduced motion, and text scaling from the OS ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 35 | `keyboard-layouts` | Key bindings that work on non-US keyboard layouts | Done (7746d82): default shortcuts follow the keyboard layout; rebuilt on a layout change. Checked on macOS (US) |
| 36 | `managed-config` | A read-only policy layer set by IT (MDM, Group Policy, `/etc`) | In progress: part A, the policy layer and refusals (`70cb485`); readers, startup, and the editor to come |
| 37 | `os-permissions` | Privacy usage descriptions and capabilities declared in `product.toml` | Planned, contract ready |
| 38 | `windows-msix` | MSIX packaging for the Microsoft Store and enterprise installs | Planned, contract ready |
| 39 | `linux-flatpak` | Flatpak for Flathub, AppStream metadata, `.deb` and `.rpm` | Planned, contract ready |
| 40 | `bidi-rtl` | Bidirectional text editing and right-to-left layout | Blocked (waits for GPUI BiDi geometry) |
| 41 | `theme-color-registry` | Extensions register their own colors with light, dark, and high-contrast defaults; users override single colors in settings ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 42 | `vscode-themes` | VS Code color themes load beside Zed's; extensions ship themes; VS Code's MIT default themes are bundled; themes reload live ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 43 | `icon-registry` | Extensions register their own SVG icons; product icon themes replace icons by id, chosen with `theme.product_icon_theme` ([[UI kit|UI-Kit]]) | In production; checked on macOS. Linux and Windows not run: YARD-testing paused |
| 44 | `workbench-frame` | Opt-in anchors in the window body that extensions contribute to: Activity Bar, side bars, editor area, and bottom panel; an empty anchor draws nothing ([[Layout]]) | Removed by #54 part A (e503105) |
| 45 | `sidebar-views` | Merged into #54 `window-bars` | Merged |
| 48 | `status-bar-items` | Merged into #54 `window-bars` | Merged |
| 52 | `windows-forced-colors` | In a Windows high-contrast theme, YARD draws with the user's own system colors | Planned, contract ready |
| 53 | `workbench-arrangement` | The developer arranges the bars in the application's code: whether the title bar, status bar, and panel span the window or sit between the side bars, on each side | Removed by #54 part A (e503105); [[Arrange the layout|Arrange-the-Layout]] now uses `Plain`/`Joined` |
| 54 | `window-bars` | No workbench: the title bar, Activity Bar, left and right side bars, body, and status bar are always part of the window and show only when an extension contributes. Extensions contribute YARD's components: items (icon, short text, tooltip, a click that runs an action or opens a popup) in the bars, views in the side bars, pages in the body. A side bar with a view gets its toggle in the title bar. The open page may take the middle of the title bar and status bar with tabs and items | Done: part A (e503105) regions and side bar views, part B (3426a12) typed items and popups, part C (bbc2e7c) pages; review closed (67c57df). Checked on macOS; Linux and Windows not run (YARD-testing paused) |

Order: `data-store`, `close-guard`, `http-client`, `external-open`, `extension-test-kit`, `secrets`, `tray`, `autostart`, `accessibility`, `settings-ui`, `i18n`, and `universal-binary` are done; `mac-app-store` is skipped for now; `file-associations`, `data-migrations`, `keyboard-navigation`, `app-lifecycle`, `theme-color-registry`, `vscode-themes`, `a11y-preferences`, `icon-registry`, `workbench-frame`, and `workbench-arrangement` are done; `window-bars` is next; then `cache-dir`, `keyboard-layouts`, rows 36–40, and `windows-forced-colors` (skipping `telemetry-consent` and `crash-reports` for now).

Rows 41–44, 53, and 54 are the window's regions. On 2026-11-30 YARD dropped the VS Code-style workbench layer of #44 and #53: the regions belong to the window, show only when an extension contributes, and take only YARD's components, so the predefined bars help a developer go faster without limiting what an application can be. Rows 46 (`editor-tabs`), 47 (`settings-tab`), 49 (`title-bar-workbench`), 50 (`quick-pick`), and 51 (`keymap-editor-tab`) were removed with it.

Not planned: a webview renderer, or runtime WebAssembly plugin loading.

## Phase 2, added 2026-12-01: what an application cannot build yet (rows 55–79)

From an independent functional review: the platform services are good on macOS, but the UI kit cannot yet build a note app, a database client, or a chat client, and Linux and Windows are partial. Rows in priority order, after #32 `cache-dir` and #35 `keyboard-layouts`.

| # | Slug | What it adds | Size | Status |
|---|---|---|---|---|
| 55 | `text-area` | A multi-line text input in `yard_ui`: wrapping, vertical scroll, selection, clipboard, undo, IME, an AccessKit value, and the same events as `TextInput` | L | Done (`8781c7c`) |
| 56 | `form-controls` | `Checkbox`, `RadioGroup`, a bordered `TextField` (label, help, error, disabled, read-only, password mask, length limit) around `TextInput`, `NumberField`, and `Slider`, each with roles, focus, and Space/Enter | M | Done (`539e017`) |
| 57 | `context-menu` | Right-click menus and popover menus built from actions (`Extension`-level and per element), a general `Popover` anchored to any element, and a default cut/copy/paste menu on text inputs | M | Done (`4f88e02`) |
| 58 | `app-menu-bar` | On Linux and Windows, draws the application's menus (the same `set_menus` value) in the title bar, with Alt access keys and keyboard traversal | M | Done (`19994bf`, `7a4f08d`, promoted `5081c94`) |
| 59 | `data-table` | A virtualized table: typed columns, resize, sort indicator, single and multiple row selection, keyboard movement, cell renderers, copy | L | Done (`5f3858c`, `98b90f6`, `174c335`, promoted `9a20c13`) |
| 60 | `rich-text` | Styled text in `yard_ui`: weight, italic, code spans, links that open through `open_url`, truncation, and selectable text with copy; then Markdown rendered with it, and the code font | L | Done (`ea9bbe7`, `aff9b74`, `4c5f5dd`, promoted `9dbd13b`); Markdown blocks are left for later |
| 61 | `virtual-list` | A virtualized list of variable-height rows (GPUI `list`), with scroll-to-end, keep-at-bottom, and a two-axis `ScrollArea` | S–M | Done (`cf52c89`, `f53fe41`, `583f71f`, promoted `6f729c0`) |
| 62 | `tree-view` | A tree in `yard_ui`: disclosure, indent guides, lazy children, selection, arrow keys, type-to-find | M | Done (`5b21257`, `ed47a2b`, `a8010b2`, promoted `34fedff`) |
| 63 | `images` | `yard_ui::Image` and `Avatar` over GPUI's `img` (bytes, file, URL through `yard_http`, cached in the cache folder), an asset source the application adds to beside `yard_ui::Assets`, and images in tests | M | Done (`5682ca2`, `f8a1d7f`, `91fa09f`, promoted `9292d2c`) |
| 64 | `icon-set` | Bundles Lucide (ISC) as built-in `yard.*` icons beside Zed's | S | Done (`45364c8`, `82c2dad`, `c4eb654`) |
| 65 | `feedback` | `ProgressBar` (determinate and indeterminate), `Spinner`, `Callout`, `Badge`, an empty-state block, and a toast queue so a second toast does not erase the first | S–M | Done (`3004d8e`, `0aa5623`, `c88fcae`, promoted `3c5638c`) |
| 66 | `clipboard-dnd` | A clipboard API on the handle (text, image, files), a drop target for files dragged from the OS into a component, and drag between components; logged, with no content in the logs | M | Done (`e69324e`, `e9e9513`, `c6f836b`, `d701fcb`, promoted `ed92bdb`) |
| 67 | `background-jobs` | Named jobs on the handle: run off the UI thread inside a lifecycle group, report progress, cancel, show in the status bar, and hold quit until they finish or are cancelled | M | Done (`26e7acc`, `7e3ccd0`, `fe0ea02`, `6a52a8a`, promoted `6852158`) |
| 68 | `window-options` | Application and per-window options: minimum and initial size, a fullscreen action with its menu item, always on top, and the window title per window | S | Done (`bf2ad71`, `942005d`, `e827789`, `a4adf8e`, `a3c15e5`, promoted `47810e4`) |
| 69 | `websocket` | A WebSocket and server-sent-events client that uses the shared TLS and proxy settings, logged as `yard_http` is, with a fake for tests | M | Done (`799ba93`, `9ffe076`, `5c2de4b`, `dc53f49`, promoted `37f2b54`) |
| 70 | `documents` | Recent documents (the system list, an Open Recent menu, the Dock menu and jump list), a per-document dirty state tied to the close guard, file watching, file type filters in dialogs when GPUI has them, and a data folder per extension | M | Done (`8c8d337`, `160dfa4`, `4f81532`, `06e4674`, `468cd2b`, promoted `00a7623`); the system recent lists and dialog filters wait for GPUI |
| 71 | `system-events` | Sleep and wake, power mode, keep-awake, display changes, and online or offline, through the handle with logging | S | Done (`9343d28`, `c84e8df`, `102ee3f`, promoted `1ca6a1d`) |
| 72 | `dock-taskbar` | Unread badge on the Dock and taskbar, taskbar progress, and an attention request | S–M | Done (`efeb038`, `3f1cd9d`, `113564d`, promoted `8d6f590`) |
| 73 | `undo-stack` | An undo and redo stack per window or document, wired to the Edit menu and its enabled state | S–M | Done (`5828fa0`, `783b797`, `ebb7af5`, `a7750e3`, promoted `6330d20`) |
| 74 | `locale-formats` | Numbers, dates, times, relative times, and lists formatted for the locale with ICU4X, and a language list in the settings editor | M | Done (`041c617`, `8618201`, `d205e03`, promoted `ac923d8`) |
| 75 | `date-pickers` | Date, time, and range pickers in `yard_ui` | M | Done (`0d4af73`, `e392807`, `602096a`, `7fc41a5`, fixes `941bf74`, `978a501`, promoted `5efdfd9`) |
| 76 | `builder-guides` | A guide page under "Building an Application" for each handle API that has only a contract today (data, secrets, tray, notifications, autostart, i18n, close guard, lifecycle, colors, themes, cache, the test kit), UI kit pages for `Switch`, `Dropdown`, and `Toolbar`, and one worked example application in `examples/` | M | Done (guides `f108ee6`, Pocket Tasks `8580255`) |
| 77 | `global-shortcuts` | System-wide shortcuts registered through the handle | M | Done (`a85fe0e`, `fb6b1fc`, `11ca088`, promoted `dc2e862`) |
| 78 | `spellcheck` | The system's spell checker in text inputs, with suggestions in the context menu | M–L | Done on macOS and Windows (`ab6bb92`, `84d6840`, `36546a8`, `ebccfe5`, promoted `a26aee7`); Linux: Spellbook, a slice of its own to come |
| 79 | `printing` | Print and export to PDF for a view | L | Done (`35b628e`, `bf00180`, `6a0b079`, `0d82308`, `dba3fad`, promoted `16b1202`); printing on Windows is unavailable for now |
| 80 | `ui-design-rules` | Zed's visual rules for YARD: named spacing and type roles, one raised frame, one menu row specification, controls drawn from the scale, Zed's icons only, a tour card template, and a source check | M | Done (`2f97e9c`, `5cca6dc`, `3460eed`, `d7f8cb6`) |
| 81 | `prompt-and-close-guard` | The native prompt chooses which button has focus first, and the close guard asks again a window whose draft changed while quitting | S | Planned |

## Phase 3: stability for applications built on YARD (`docs/src/development/stability-roadmap.md`)

From an independent architecture review on 2026-12-01: the engines are well made, but YARD is not yet a safe base for someone else's application. It has no stable API or versions, its centre is one large module with an implicit current window, and its checks are narrower than they look. The rows run after the current platform features.

| # | Slug | What it does | Status |
|---|---|---|---|
| S1 | `gpl-notice` | Say that applications built on YARD are GPL-3.0-or-later while `yard_ui` links Zed's GPL crates | Decision |
| S2 | `shell-split` | Split `yard_shell/shell` (about 13,000 lines) along its seams | Planned |
| S3 | `explicit-window` | Every per-window call takes the window | Planned |
| S4 | `api-results` | `Result` from layout and registration calls, typed ids, one reserved-name list | Planned |
| S5 | `extension-crate` | The extension handle in its own crate, OS services in `yard_os` | Planned |
| S6 | `per-window-contributions` | Per-window item state; texts that follow a language switch | Planned |
| S7 | `window-kinds` | Whether windows of different kinds are in scope | Decision |
| S8 | `layout-compaction` | Compact the saved layout log, write it off the UI thread | Planned |
| S9 | `save-queue` | One save queue; writes joined after the run, not in GPUI's 200 ms | Planned |
| S10 | `data-folder-lock` | A lock on the data folder on every system | Planned |
| S11 | `settings-lenient` | JSON with comments, a toast on an unreadable file, file watching | Planned |
| S12 | `ledger-coverage` | The stage ledger covers manifests, assets, locales, templates | Planned |
| S13 | `tooling-stage` | Whether `tooling/` has a stage | Decision |
| S14 | `zed-pin-procedure` | Write and run once the GPUI/Zed pin upgrade | Planned |
| S15 | `release-tags` | Tagged releases, `update` by tag, a changelog, stable or unstable API | Planned |
| S16 | `standalone-app` | An application in its own repository, depending on YARD by tag | Planned |
| S17 | `three-system-checks` | Runner checks on macOS, Linux, and Windows again | Decision (Actions quota) |
| S18 | `logging-tests-merge` | Logging tests in one binary per crate, asserting groups not wording | Planned |
| S19 | `docs-drift` | Docs back in line with the code | Planned |
