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
| Settings | `yard_settings`, `settings_editor` | Built, with the in-app Settings editor |
| Data | `yard_data`, `yard_migrate` | Built: the application's SQLite database and versioned migrations of the saved files |
| Network | `yard_http` | Built: the shared HTTP client, WebSocket, and server-sent events |
| Translations | `yard_i18n` | Built: catalogs per extension, live language switch, locale formats |
| Testing | `yard_test` | Built: the headless test kit for extensions |
| Theme and UI kit | `yard_ui` | Built (additional widgets added by need) |
| Keymap and palette | `yard_keymap`, `yard_shell`, `command_palette` | Built |
| Window frame and sessions | `yard_shell`, `yard_ui` | Built |
| State and extension store | `yard_state`, `yard_shell` | Built (`item-state` waits by need) |
| Packaging, scaffolding, and updates | `tooling/xtask`, `yard_update`, `yard_shell` | `yard_update` and URLs built; `cargo xtask new-app`, `bundle` (macOS, Linux, Windows, signing), and `update` are dev tooling in `xtask`'s `dev/` |

## Platform features (`docs/src/development/platform-roadmap.md`)

Status is done, in progress, planned (with a contract ready when one is written), blocked, or deferred (skipped until taken up again).

| # | Slug | Summary | Status |
|---|---|---|---|
| 1 | `packaging` | `cargo xtask bundle macos`, `linux`, and `windows` make the `.app` (Developer ID signing, notarization, disk image), the `.tar.gz`, and the Inno Setup installer and `.zip` (Authenticode signing); the app runs on all three with drawn window controls, one instance, and URLs | Done: bundles for macOS, Linux, and Windows from `product.toml` |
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
| 12 | `crash-reports` | Native crash dumps and opt-in crash reporting | Deferred: nothing is released |
| 13 | `api-docs` | Published `cargo doc` pages for engine APIs | Deferred: nothing is released |
| 14 | `extension-toggle` | `"extensions": {"<name>": false}` in [[Settings]] turns a compiled-in extension off at the next start, keeping the user's layout around it | Done |
| 15 | `secrets` | `ext.set_secret`, `get_secret`, `delete_secret` keep a password or token in the system's credential store ([[Extension API|Extension-API]]) | Done |
| 16 | `telemetry-consent` | Opt-in telemetry consent setting and prompt | Deferred: nothing is released |
| 17 | `tray` | `ext.set_tray`, `remove_tray`, `on_tray_activate`: one icon in the menu bar or notification area, with a menu of actions; a menu action reaches the active or most recently active window ([[Extension API|Extension-API]]) | Done |
| 18 | `autostart` | `ext.launch_at_login`, `set_launch_at_login`: start the application at login, through Login Items on macOS, the `Run` key on Windows, and XDG autostart on Linux ([[Extension API|Extension-API]]) | Done |
| 19 | `accessibility` | Roles and names for screen readers on the UI kit, the shell, and the command palette, through GPUI's AccessKit; extensions label their own elements ([[Extension API|Extension-API]]) | Done |
| 20 | `settings-ui` | A settings editor (cmd-,) with switches, choices, numbers, and text, and a JSON schema of `settings.json` for completion in an editor; a section opts in with `ext.register_editable_settings` ([[Settings]]) | Done |
| 21 | `i18n` | The platform's text in the user's language (English and Vietnamese), from a setting or the system, switching live; extensions add their own strings ([[Extension API|Extension-API]]) | Done |
| 22 | `universal-binary` | `[release.macos] universal = true` (or `cargo xtask bundle macos --universal`) builds one app for Apple silicon and Intel, joined with `lipo` before signing | Done |
| 23 | `mac-app-store` | Sandboxed `.pkg` build with entitlements (without self-updater) | Deferred: no Apple Developer account will be bought |
| 24 | `data-store` | An SQLite database per application through `Extension`: each extension's own tables and migrations, off the UI thread, the user's data never discarded ([[Extension API|Extension-API]]) | Done |
| 25 | `close-guard` | `ext.on_close_request` and `set_window_edited`: ask before a window closes or the application quits ([[Extension API|Extension-API]]) | Done |
| 26 | `http-client` | `ext.http_client`: one shared, logged HTTP client with the system certificates and the proxy settings ([[Extension API|Extension-API]]) | Done |
| 27 | `external-open` | `ext.open_url`, `reveal_path`, `open_path`, checked before the system sees them ([[Extension API|Extension-API]]) | Done |
| 28 | `extension-test-kit` | `yard_test`: `TestApp`, `capture_trace`, `capture_logs`, and a starter test from `cargo xtask new-app` ([[Test]]) | Done |
| 29 | `file-associations` | File types in `product.toml`; files opened from the OS or the command line reach the extensions ([[Open files|Open-Files]]) | Done |
| 30 | `app-lifecycle` | Dock click reopens a window on macOS; an application may stay running with no window; standard Edit and Window menus ([[Window]]) | Done: Undo and Redo in native panels wait on GPUI |
| 31 | `data-migrations` | Saved layout, session, window, state, and store files are upgraded with a backup, and a file from a newer version is never overwritten ([[Files and directories|Files-and-Directories]]) | Done |
| 32 | `cache-dir` | `Paths::cache_dir()` in the OS cache folder | Done |
| 33 | `keyboard-navigation` | Tab and Shift+Tab through controls, focus rings, Space and Enter, focus kept in modals, arrows in tab bars, lists, and toolbars ([[Actions and keys|Actions-and-Keys]]) | Done: a toolbar is not yet one tab stop (waits on GPUI) |
| 34 | `a11y-preferences` | High contrast, reduced motion, and text scaling from the OS ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | Done: Windows forced colors are #52 |
| 35 | `keyboard-layouts` | Key bindings that work on non-US keyboard layouts | Done |
| 36 | `managed-config` | A read-only policy layer set by IT (MDM, Group Policy, `/etc`) | Done: the policy layer, the readers for macOS, Windows, and Linux, and the settings editor's locked rows ([[Settings]]) |
| 37 | `os-permissions` | Privacy usage descriptions and capabilities declared in `product.toml` | Done: macOS bundles carry the usage descriptions, their translations, and the resource entitlements ([[Product Config|Product-Config]]) |
| 38 | `windows-msix` | MSIX packaging for the Microsoft Store and enterprise installs | Done: an x64 MSIX for the Store (unsigned) or sideloading (signed); a packaged app runs without the updater ([[Bundle for Windows|Bundle-for-Windows]]) |
| 39 | `linux-flatpak` | Desktop metadata, AppStream, a Flatpak build, `.deb` and `.rpm` | Done: an offline Flatpak build and `.deb` and `.rpm` packages, installed and run on the Linux runner ([[Bundle for Linux|Bundle-for-Linux]]) |
| 40 | `bidi-rtl` | Bidirectional text editing and right-to-left layout | Blocked: waits for GPUI's BiDi caret and selection geometry, then a pin upgrade |
| 41 | `theme-color-registry` | Extensions register their own colors with light, dark, and high-contrast defaults; users override single colors in settings ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | Done |
| 42 | `vscode-themes` | VS Code color themes load beside Zed's; extensions ship themes; VS Code's MIT default themes are bundled; themes reload live ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | Done |
| 43 | `icon-registry` | Extensions register their own SVG icons; product icon themes replace icons by id, chosen with `theme.product_icon_theme` ([[UI kit|UI-Kit]]) | Done |
| 52 | `windows-forced-colors` | In a Windows high-contrast theme, YARD draws with the user's own system colors ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) | Done: a custom contrast theme and Narrator are hand tests |
| 54 | `window-bars` | No workbench: the title bar, Activity Bar, left and right side bars, body, and status bar are always part of the window and show only when an extension contributes. Extensions contribute YARD's components: items (icon, short text, tooltip, a click that runs an action or opens a popup) in the bars, views in the side bars, pages in the body. A side bar with a view gets its toggle in the title bar. Open pages show as tabs in the middle of the title bar; the selected page may take the middle of the status bar with tabs and items | Done |

**Next:** fixing YARD's core against Zed: the open issues from comparing YARD's core with Zed's, in waves, starting with data migrations. The rest of wave 2c (#87 `child-processes`, #88 `code-view`, #89 `canvas`) and the first application wait for it. #40 `bidi-rtl` waits for GPUI.

Not planned: a webview renderer, or runtime WebAssembly plugin loading.

## Platform features for applications (rows 55–81)

| # | Slug | What it adds | Size | Status |
|---|---|---|---|---|
| 55 | `text-area` | A multi-line text input in `yard_ui`: wrapping, vertical scroll, selection, clipboard, undo, IME, an AccessKit value, and the same events as `TextInput` | L | Done |
| 56 | `form-controls` | `Checkbox`, `RadioGroup`, a bordered `TextField` (label, help, error, disabled, read-only, password mask, length limit) around `TextInput`, `NumberField`, and `Slider`, each with roles, focus, and Space/Enter | M | Done |
| 57 | `context-menu` | Right-click menus and popover menus built from actions (`Extension`-level and per element), a general `Popover` anchored to any element, and a default cut/copy/paste menu on text inputs | M | Done |
| 58 | `app-menu-bar` | On Linux and Windows, draws the application's menus (the same `set_menus` value) in the title bar, with Alt access keys and keyboard traversal | M | Done |
| 59 | `data-table` | A virtualized table: typed columns, resize, sort indicator, single and multiple row selection, keyboard movement, cell renderers, copy | L | Done |
| 60 | `rich-text` | Styled text in `yard_ui`: weight, italic, code spans, links that open through `open_url`, truncation, and selectable text with copy; then Markdown rendered with it, and the code font | L | Done |
| 61 | `virtual-list` | A virtualized list of variable-height rows (GPUI `list`), with scroll-to-end, keep-at-bottom, and a two-axis `ScrollArea` | S–M | Done |
| 62 | `tree-view` | A tree in `yard_ui`: disclosure, indent guides, lazy children, selection, arrow keys, type-to-find | M | Done |
| 63 | `images` | `yard_ui::Image` and `Avatar` over GPUI's `img` (bytes, file, URL through `yard_http`, cached in the cache folder), an asset source the application adds to beside `yard_ui::Assets`, and images in tests | M | Done |
| 64 | `icon-set` | Bundles Lucide (ISC) as built-in `yard.*` icons beside Zed's | S | Done: Lucide (ISC) |
| 65 | `feedback` | `ProgressBar` (determinate and indeterminate), `Spinner`, `Callout`, `Badge`, an empty-state block, and a toast queue so a second toast does not erase the first | S–M | Done |
| 66 | `clipboard-dnd` | A clipboard API on the handle (text, image, files), a drop target for files dragged from the OS into a component, and drag between components; logged, with no content in the logs | M | Done: what GPUI cannot do is reported as unavailable (YARD#52, YARD#53, YARD#54) |
| 67 | `background-jobs` | Named jobs on the handle: run off the UI thread inside a lifecycle group, report progress, cancel, show in the status bar, and hold quit until they finish or are cancelled | M | Done |
| 68 | `window-options` | Application and per-window options: minimum and initial size, a fullscreen action with its menu item, always on top, and the window title per window | S | Done |
| 69 | `websocket` | A WebSocket and server-sent-events client that uses the shared TLS and proxy settings, logged as `yard_http` is, with a fake for tests | M | Done |
| 70 | `documents` | Recent documents (the system list, an Open Recent menu, the Dock menu and jump list), a per-document dirty state tied to the close guard, file watching, file type filters in dialogs when GPUI has them, and a data folder per extension | M | Done |
| 71 | `system-events` | Sleep and wake, power mode, keep-awake, display changes, and online or offline, through the handle with logging | S | Done |
| 72 | `dock-taskbar` | Unread badge on the Dock and taskbar, taskbar progress, and an attention request | S–M | Done |
| 73 | `undo-stack` | An undo and redo stack per window or document, wired to the Edit menu and its enabled state | S–M | Done: named items in the native macOS menu wait on GPUI |
| 74 | `locale-formats` | Numbers, dates, times, relative times, and lists formatted for the locale with ICU4X, and a language list in the settings editor | M | Done |
| 75 | `date-pickers` | Date, time, and range pickers in `yard_ui` | M | Done |
| 76 | `builder-guides` | A guide page under "Building an Application" for each handle API that has only a contract today (data, secrets, tray, notifications, autostart, i18n, close guard, lifecycle, colors, themes, cache, the test kit), UI kit pages for `Switch`, `Dropdown`, and `Toolbar`, and one worked example application in `examples/` | M | Done |
| 77 | `global-shortcuts` | System-wide shortcuts registered through the handle | M | Done: unavailable on Wayland |
| 78 | `spellcheck` | The system's spell checker in text inputs, with suggestions in the context menu | M–L | Done: the system's checker on macOS and Windows, the installed Hunspell dictionaries (Spellbook) on Linux |
| 79 | `printing` | Print and export to PDF for a view | L | Done: printing on Windows unavailable |
| 80 | `ui-design-rules` | Zed's visual rules for YARD: named spacing and type roles, one raised frame, one menu row specification, controls drawn from the scale, Zed's icons only, a tour card template, and a source check | M | Done |
| 81 | `prompt-and-close-guard` | The prompt's default answer (`return` keeps a draft on every system), close guards that ask again a window whose work changed while quitting, and PDF exports that quitting waits for or cancels ([[Extension API|Extension-API]]) | M | Done: a cancel-role default answer on macOS waits for GPUI |
| 82 | `tabs-trailing-actions` | Items at the end of a tabs container's bar (`Bar::tabs(node)`), after the item tabs' `+` and with its size, with the bars' clicks, popups, keys, and logging; a tab dropped on them goes to the end ([[Window regions\|Window-Regions]]) | S | Done |
| 83 | `list-row-controls` | Buttons, checkboxes, switches, and radio groups inside virtual list rows: `tab` goes from the active row into its controls, `escape` and the arrows come back, and screen readers read each control in its row ([[UI Kit\|UI-Kit]]) | M | Done: no text inputs in rows |
| 84 | `text-area-grow` | A `TextArea` whose height follows its wrapped text from `min_rows` up to `max_rows` (or without a limit), in the same frame as the edit, scrolling inside above the limit; an unlimited one lets its scrolling parent show the caret ([[UI Kit\|UI-Kit]]) | S | Done: no height in pixels or from the window |
| 85 | `text-completion` | Suggestions while typing in a `TextInput` or `TextArea`: a list that opens after a trigger character (`@`, `#`, …) at the start of a word, filters as you type, takes keymap keys, inserts in one undo step, drops stale pending lookups, and is read by screen readers as the field's active option ([[UI Kit\|UI-Kit]]) | M | Done: no atomic mention tokens, no trigger-less shortcut, no queries with spaces |
| 86 | `markdown` | A read-only Markdown view: CommonMark with tables, strikethrough, and task lists; headings, lists, quotes, code blocks with a copy button, and tables drawn from YARD parts; one selection across blocks with plain-text copy; appended text parsed again in the background, one parse at a time, without laying out unchanged blocks; the document's structure for screen readers ([[UI Kit\|UI-Kit]]) | L | Done: no syntax colour (#88), no images or raw HTML, no virtualized blocks |

## Phase 3: stability for applications built on YARD (`docs/src/development/stability-roadmap.md`)

What makes YARD a safe base for an application: the user's work survives quitting and a second launch, Settings work inside the app, private data stays out of files and logs, then a stable surface and a shell split into parts.

Nothing is released and no developer account is bought. The first application is built locally and used to find and fix YARD's bugs. YARD-testing runs Linux and Windows; macOS is checked on the lead's machine.

Rows run in waves. Waves 0 to 2b are done, so the first local application can start; the later waves run beside it. Wave 3 is next.

| Wave | Rows |
|---|---|
| 0–1 (done) | The first batch of fixable YARD issues, S24 `starter-tests`, S25 `starter-settings`, S26 `proxy-credentials`, S27 `log-privacy`, S10 `data-folder-lock`, S19 `docs-drift` |
| 2 (done) | The other batches of fixable issues, S33 `settings-sources`, S34 `settings-screen-reader` |
| 2b (done) | S43 `page-tabs`, S44 `settings-groups`, S45 `tour-tabs`, S46 `tour-gifs`, S47 `tours-sidebar` |
| 3 (next) | S9 `save-queue`, S28 `window-identity`, S3 `explicit-window`, S4 `api-results`, S6 `per-window-contributions`, S29 `schema-handle`, S30 `save-failure-visible`, S31 `required-extensions`, S32 `name-preflight`, S11 `settings-lenient` |
| 4 | S17 `three-system-checks` (in progress), S20 `runner-all-features`, S21 `runner-visual-checks`, S22 `hand-tests-to-runner`, S23 `wayland-runner`, S18 `logging-tests-merge` |
| 5 | S2 `shell-split`, S5 `extension-crate`, S8 `layout-compaction`, S12 `ledger-coverage`, S13 `tooling-stage`, S14 `zed-pin-procedure`, S35 `app-locales`, S36 `extension-colors-forced`, S37 `profile-identity` |
| Deferred | S15 `release-tags`, S16 `standalone-app`, S38 `update-publisher-check`, S39 `update-restart-guard`, S40 `update-setting-truth`, S41 `release-features`, S42 `required-policy`: nothing is released |

S1 `gpl-notice` is done.

Not in scope for now: a non-GPL UI kit, and window kinds other than the main window (Settings is a page in it).
