# Extension API

This reference lists the public `yard_shell` handle methods, free functions, traits, and supporting types available to extensions. Run `cargo doc -p yard_shell --open` for full Rustdoc signatures.

All `Extension` methods take `&self` and `cx: &mut gpui::App` (and `window: &mut gpui::Window` when acting on a window). IDs are lowercase ASCII slugs; component IDs have the form `<extension>.<component>`.

## `yard_shell::Extension`

| Group | Method | Purpose |
|---|---|---|
| Lifecycle | `Extension::new(cx, name) -> Option<Extension>` | Creates a handle (startup only); rejects `yard`, `extensions`, invalid slugs, or duplicates |
| Components | `register(cx, component, slots, create)` | Registers a component with slot names and a view factory |
| | `register_with_props::<P, V>(cx, component, slots, create)` | Registers a component whose view receives typed `P: Default + DeserializeOwned + Serialize` |
| | `register_title::<V: Titled>(cx, component)` | Uses view `title` and `icon` on `yard.tabs` tabs |
| | `register_state::<V: NodeState>(cx, component)` | Enables `state.json` persistence for the component |
| | `register_empty::<V: Emptiable>(cx, component)` | Lets containers collapse the node when `is_empty` is `true` |
| | `size_hints(cx, component, SizeHints)` | Sets `min` and optional `preferred` size in rems |
| | `require(cx, component)` | Prevents hiding or removing nodes of this component and its ancestors |
| | `slot_for_one(cx, component, slot)` | Restricts `slot` to at most one child node |
| Startup placement | `place_root(cx, node, component)` | Places the single root inside `body.children` |
| | `place_root_with_props(cx, node, component, props)` | Places the root with initial serialized props |
| | `place(cx, node, component, parent, slot)` | Places a node at the end of `parent.slot` |
| Side bars | `register_view(cx, View::new(id).at(SideBar::Left / Right).icon(..).title(..).order(..), factory)` | Adds a view to a side bar; the shell adds its toggle and icon ([[Window regions\|Window-Regions]]). `.title_key(key)` instead of `.title(..)` makes its names follow a live language switch. `show_view_at_first(cx, id)` opens the side bar on the extension's own view in windows opened afterwards |
| | `set_view_badge(cx, id, Option<u32>)` | Shows a number on the view's icon |
| Bar items | `register_item(cx, Item::new(id).at(Bar::Status(Side::Right)).icon(..).text(..).tooltip(..).on_click(..))` | Adds an item to the title bar, status bar, Activity Bar, or the end of a tabs container's bar (`Bar::tabs("<node>")`); `Click::action(..)` or `Click::popup(..)` ([[Window regions\|Window-Regions]]) |
| | `update_item(cx, id, f)`, `set_item_hidden(cx, id, bool)` | Changes or hides the extension's item in every window |
| Pages | `register_page(cx, Page::new(id).title(..), factory)` | Registers a page for the body |
| | `open_page(window, cx, id)`, `close_page(window, cx, id)` | Opens a page as a tab in the title bar and selects it, or closes its tab |
| | `set_page_bars(window, cx, id, PageBars::new().status_bar([Item..]))` | The selected page claims the middle of the status bar ([[Window regions\|Window-Regions]]) |
| | `place_at(cx, node, component, parent, slot, at: Position)` | Places a node at `First`, `Last`, `Index(n)`, `Before(id)`, or `After(id)` |
| | `place_with_props(cx, node, component, parent, slot, props)` | Places a node with props |
| | `place_with(cx, node, component, parent, slot, Placement)` | Places a node with both `Placement { props, at }` |
| Runtime layout | `add(window, cx, node, component, parent, slot)` | Adds a node at runtime and creates its view |
| | `add_at`, `add_with_props`, `add_with` | Runtime variants taking `Position`, props, or `Placement` |
| | `remove(cx, node)` | Removes a non-root node and its subtree |
| | `move_node(cx, node, parent, slot, index)` | Moves a node and subtree to `index` |
| | `move_to(cx, node, parent, slot, at: Position)` | Moves a node and subtree to `Position` |
| | `set_hidden(cx, node, hidden)` | Hides or shows a non-root node while keeping its view |
| | `set_props(cx, node, props)` | Merges or clears keys on a node's props; `PropsView` is told after the current update, with the latest props, so a component may call it on its own node from its own listener |
| | `set_zoomed(cx, node)` | Zooms a shown non-root node to fill `body` |
| | `zoom_out(cx)` | Restores the unzoomed layout |
| | `reset_layout(window, cx)` | Drops the user layer and reverts to the default tree |
| | `named_layout(cx, name, \|&mut NamedLayout\| ...)` | Registers a named overlay (`<extension>.<name>`) over the default tree |
| | `show_layout(window, cx, name)` | Switches the window to a registered named layout (or `yard.default`) |
| Context & items | `provide::<M>(cx, component, create)` | Provides `Entity<M>` from each node of `component` to descendants |
| | `provide_window::<M>(cx, model)` | Provides `Entity<M>` to the whole window |
| | `require_context::<M>(cx, component)` | Rejects placing or moving `component` without an ancestor `M` |
| | `item_slot::<M: Items>(cx, node, slot)` | Repeats `slot` children once per key returned by `M::items` |
| | `item_tabs::<M: ItemTabs>(cx, node)` | Binds a `yard.tabs` node to `M` with close and `+` tab actions |
| Keys & actions | `bind_keys(cx, &[(keys, Box<dyn Action>, context)])` | Registers default keybindings; invalid entries log `ERROR` and skip |
| | `on_action::<A>(cx, \|&A, &mut Window, &mut App\| ...)` | Registers a window-wide handler for an action in `<extension>::*` |
| Window frame | `show_toast(toast: yard_ui::Toast, window, cx)` | Queues a toast on `window`: one shows at a time, the others wait in order (at most 20) |
| | `hide_toast(window, cx)` | Dismisses the visible toast on `window`; the next one waiting appears |
| | `toggle_modal::<V: yard_ui::ModalView>(window, cx, build)` | Opens or closes modal `V` on `window` |
| | `hide_modal(window, cx)` | Closes any open modal on `window` |
| | `show_context_menu(window, cx, position, menu: yard_ui::Menu)` | Opens a menu at `position` in the window's overlay, for a view that draws its own targets; closes any other menu, popover, or bar-item popup |
| | `prompt(Prompt, window, cx, on_answer)` | Shows a native OS prompt and passes `Option<usize>` to `on_answer` |
| File dialogs | `choose_paths(gpui::PathPromptOptions, cx, on_paths)` | Shows the system's open dialog and passes `Option<Vec<PathBuf>>` to `on_paths` |
| | `choose_new_path(&directory, suggested_name, cx, on_path)` | Shows the system's save dialog in `directory` and passes `Option<PathBuf>` to `on_path`; nothing is written |
| Notifications | `show_notification(gpui::SystemNotification, cx)` | Posts to the system's notification centre, or replaces this extension's notification with the same tag |
| | `dismiss_notification(tag, cx)` | Takes back this extension's notification with that tag |
| | `on_notification_response(cx, \|gpui::SystemNotificationResponse, &mut App\| ...)` | Registers the single handler for clicks on this extension's notifications (body: `action_id` is `None`; a button: its id) |
| Data store | `migrate_data(cx, &'static [&'static str])` | Runs this extension's schema steps on the application's SQLite file, once each, in order. A step runs with foreign keys off and is rolled back if it leaves a row without its parent (no row is ever deleted). Changing a released step's spacing, line endings or comments is not an edit; any other change refuses the extension's data |
| | `read_data(cx, \|&Db\| -> rusqlite::Result<T>) -> Task<Result<T, DataError>>` | Reads on the database thread; only this extension's tables (`<extension>__*`) |
| | `write_data(cx, \|&Db\| -> rusqlite::Result<T>) -> Task<Result<T, DataError>>` | Writes in one transaction on the database thread |
| Background jobs | `start_job(cx, JobSpec::new("rebuild-index", title), \|job\| async move { … }) -> Result<Job<T>, JobError>` | Runs a named job off the UI thread (4 at a time, 2 per extension, 32 waiting); `job.progress(..)`, `job.cancellation_token()`; `Job::cancel`, `handle()`, `result(self)` → `Ok`, `Cancelled`, `Failed`, `Panicked`. Shown in the status bar's Background jobs list; quitting with jobs running asks Keep Open, Cancel Jobs and Quit, or Wait and Quit (10 s) |
| Open a window | `open_window(cx, WindowOptions { initial_size, min_size, title, always_on_top }) -> Result<WindowOpenTask, WindowOpenError>` | Opens a window through the shell's normal path (session, layout, close guards). All options are optional and override the application's `Application::window_defaults(WindowDefaults { initial_size, min_size })`. An invalid size or a title with NUL is refused at once; the task resolves with the window's handle or the platform's refusal. Sizes are fitted to the display's visible area; a minimum larger than it is reduced, with a `WARN` |
| Window title | `set_window_title(window, title, cx)`, `reset_window_title(window, cx)` | Gives one window its own title (native, drawn, and accessible name); a blank title or a reset returns to the application's title. Titles are never logged |
| Always on top | `always_on_top(window, cx) -> AlwaysOnTopState`, `set_always_on_top(window, on, cx) -> AlwaysOnTopResult` | `On`, `Off`, `Unavailable` (Wayland, X11 without `_NET_WM_STATE_ABOVE`), or `Failed` (the state read back differs). Not saved. The Window menu's **Always on Top** (`yard::ToggleAlwaysOnTop`) is checked from the active window |
| Full screen | dispatch `yard_shell::ToggleFullScreen` to a window | The system's own full screen (`ctrl-cmd-f` on macOS, `f11` elsewhere; View → Enter/Exit Full Screen on Windows and Linux). Saved with the last normal size and restored that way |
| Clipboard | `read_clipboard(cx, ClipboardKind::Text / Image / Files) -> Result<Option<ClipboardValue>, ClipboardRefusal>` | Reads the clipboard, only in answer to a Paste the user asked for; `None` when it holds nothing of that kind |
| | `write_clipboard(cx, ClipboardValue::Text(..) / Image(png) / Files(paths)) -> Result<(), ClipboardRefusal>` | Copies after checking limits (text 4 MiB, PNG 16 MiB and 8192 px a side, 256 paths); a refused write leaves the clipboard unchanged. File lists, and images on Linux, are `Unavailable` with the pinned GPUI |
| Close guard | `on_close_request(cx, \|CloseIntent, &mut Window, &mut App\| -> CloseDecision)` | One guard per extension, asked before a window closes or the application quits: `Allow`, `Cancel`, `Wait(Task<bool>)`, or a `Prompt` |
| | `on_close_request_with_revision(cx, \|&mut Window, &mut App\| -> u64, guard)` | The same guard with a revision: a value that changes whenever the work it guards changes. An allowance stands for the revision it saw; after every prompt or wait, and before quitting, a window whose revision changed is asked again (at most 8 rounds, then the quit or close is cancelled) |
| | `set_window_edited(window, edited, cx)` | Marks a window as having this extension's unsaved work (the macOS close-button dot) |
| HTTP | `http_client(cx) -> yard_http::HttpClient` | The shared client: system certificates, the `network.proxy` setting, logged per request with this extension as the caller |
| WebSocket | `http.connect_websocket(WebSocketOptions::new("wss://…")) -> Result<WebSocketConnection, WebSocketError>` | Through the same client, TLS, and proxies (HTTP/HTTPS `CONNECT`, SOCKS; no direct fallback). `send_text`, `send_binary`, `close(code, reason)`, and `take_receiver()` → `WebSocketMessage::{Text, Binary, Closed}`. 1 MiB per message, 16 queued or 2 MiB each way (`QueueFull`), ping after 30 s, pong within 10 s; no reconnect. `wss:`/`https:` only |
| Server-sent events | `http.open_event_stream(EventStreamOptions::new("https://…"))` | A stream of events (`event`, `data`, `id`) and `close()`; optional last event id; 90 s idle (configurable); reconnect when asked, with the server's `retry` or 3 s, backoff to 60 s, resuming from the last id |
| Streams per window | `http_client_for_window(window, cx)` | Streams opened through it end with the window; every stream ends on quit. Nothing in a stream (path, query, headers, ids, data, message text) is logged |
| External open | `open_url(url, cx) -> Result<(), ExternalOpenError>` | Opens an `https`, `http`, or `mailto` URL in its system handler, after strict checks |
| | `reveal_path(path, cx) -> Result<(), ExternalOpenError>` | Shows an existing file or folder in the file manager. Inside a Flatpak behind an older `xdg-dbus-proxy` it opens the folder instead ([YARD#219](https://github.com/Riso-platform-factory/YARD/issues/219)) |
| | `open_path(path, cx) -> Result<(), ExternalOpenError>` | Opens a regular, non-executable file with its application |
| Secrets | `set_secret(key, &[u8], cx) -> Task<Result<(), SecretError>>` | Keeps a value (≤ 2560 bytes) in the system's credential store: Keychain, Secret Service, Credential Manager |
| | `get_secret(key, cx) -> Task<Result<Option<Secret>, SecretError>>` | Reads it back; `Secret` wipes its bytes when dropped |
| | `delete_secret(key, cx) -> Task<Result<(), SecretError>>` | Deletes it; a missing entry is `Ok` |
| Tray | `set_tray(Tray, cx) -> Result<(), TrayError>` | Puts up the application's one menu-bar or notification-area icon, with a tooltip and a menu of `gpui::MenuItem` actions |
| | `remove_tray(cx)` | Takes this extension's icon down |
| | `on_tray_activate(cx, \|&mut App\| ...)` | Runs when the user activates the icon |
| Autostart | `launch_at_login(cx) -> Result<AutostartStatus, AutostartError>` | Whether the application starts at login: Login Items on macOS 13+ (from its `.app`), the `Run` key on Windows, XDG autostart on Linux |
| | `set_launch_at_login(enabled, cx) -> Result<AutostartStatus, AutostartError>` | Turns it on or off and returns the state after; one setting per application, named after the product |
| Settings, store, URLs | `register_settings::<T: yard_settings::Settings>(cx)` | Registers a settings section whose `KEY` equals the extension name |
| | `register_editable_settings::<T>(cx)` | The same, plus the settings editor and the schema; `T` also derives `Serialize` and `JsonSchema` ([[Settings]]) |
| | `stored(cx, key) -> Option<serde_json::Value>` | Reads a value from `store/<extension>.json` |
| | `store(cx, key, value)` | Saves a value to `store/<extension>.json` |
| | `cache_dir(cx) -> Result<PathBuf, CacheDirError>` | The extension's own cache folder, `<cache>/<extension>/`, created on each call; `Create` when it cannot be made, `NotSet` without `yard_app` |
| | `data_dir(cx) -> Task<Result<PathBuf, DataDirError>>` | The extension's own data folder, `<data>/extensions/ext-<name>/`, resolved off the UI thread and created on first use; a link at `extensions` or `ext-<name>`, or a file in the way, is refused; never deleted by YARD |
| Recent documents | `record_recent_document(cx, path)` | Adds a document the extension really opened or first saved to the application's list (20, newest first, kept in `data.sqlite`). File → Open Recent… (and the macOS Dock item) opens a picker that reopens through the extension's file handler; missing files are removed, unavailable ones kept. YARD never writes the system's recent lists |
| Unsaved documents | `track_document(window, cx, title, save) -> TrackedDocument` | `set_dirty` (returns a revision), `set_clean(revision)`, `set_title`, `remove`. The window's edited marker follows. On close and quit one prompt per window lists the unsaved titles: Save All, Discard All, Cancel; the window closes only if every save succeeded. `set_clean` cleans only the exact revision `set_dirty` returned; `revision(cx)` reads it |
| Undo and redo | `UndoStack::new(scope, state)`, `edit(label, \|draft\| ..)`, `edit_keyed(label, key, ..)`, `undo`, `redo`, `begin_save`/`saved(token)`, `track(document)`, `sync(cx)`; `ext.bind_undo_target(window, cx, focus, stack) -> Subscription` | A history for an extension's model: each successful edit is one entry (errors and no-change edits leave it alone), quick edits with the same label and key group, 100 entries and 4 MiB. The Edit menu, the keys, and the drawn menu reach the stack bound to the focused part (a focused text control keeps its own undo); names come from `<label>.undo`/`<label>.redo` in the extension's catalog. Linked to a tracked document, the stack owns its unsaved state, so the edited marker and the close prompt follow undo and redo |
| File watching | `watch_file(cx, path, callback)`, `watch_file_polling(cx, path, callback)` | A subscription (drop it to stop); batches on the UI thread 100 ms after the first change: Changed, Removed, Renamed, Rescan, FolderRemoved. 64 per extension, 256 folders. YARD never reloads a document itself |
| System state | `system_state(cx) -> SystemState`, `observe_system_events(cx, handler) -> Subscription` | Power source, power saver, and network, each `Pending`, `Available(value)`, or `Unavailable`; events `WillSleep` (delivered inside the system's sleep callback: keep it short), `DidWake` (every field read again), display added, removed, or changed, and field changes. The network is a hint: never refuse to try a request because of it |
| Global shortcuts | `register_global_shortcut(cx, id, chord, callback) -> request`, awaited for a `GlobalShortcutRegistration`; `close()` reports a failed release, dropping releases | A system-wide chord (`ctrl-alt-shift-f9`: a non-Shift modifier and a letter, digit, or F1–F11, by US key position) that fires while another application has focus, once per press, on the UI thread. macOS (`global-hotkey`, no permission prompt), Windows (`RegisterHotKey`; the Windows key refused), X11 (checked grabs); Wayland is `Unavailable`. Errors: `InvalidChord`, `DuplicateId`, `AlreadyRegistered`, `Conflict` (another application), `Unavailable(reason)`, `Failed`. YARD registers nothing by itself: keep the user's chord in your settings section and re-register when it changes. Without a window it works only while the app keeps running |
| PDF and print | `export_pdf(document, options, destination, window, cx, done)` | Lays out a `yard_ui::print_layout::PrintDocument` (made from `RichText` spans) on A4 or Letter pages and writes a PDF with selectable text. `destination` is `PdfDestination::Choose` (the save dialog, suggesting `Document.pdf`) or `PdfDestination::Path(path)` you own (created new, never replaced). One result: `Saved { pages }`, `Cancelled`, `Unavailable`, `Refused(reason)` (CJK, emoji, right-to-left), or `Failed(reason)`. An existing file is replaced only after YARD's own confirmation naming it. From the moment its destination is known the export is a background job ("Export PDF"): quitting asks Keep Open, Cancel Jobs and Quit (no file, no staging left), or Wait and Quit; a new export while quitting is `Unavailable` |
| | `print(document, options, window, cx, done)` | The system's print dialog over the window: macOS (PDFKit, a sheet), Linux (the Print portal); Windows and systems without a portal are `Unavailable`. One result: `HandedOff`, `Cancelled`, `Incomplete`, `Unavailable`, or `Failed(reason)`; one print per window at a time (`Failed(Busy)`) |
| Keep awake | `prevent_idle_sleep(reason, cx) -> KeepAwakeRequest` | Resolves to a `KeepAwake` token (drop it to release), `InvalidReason`, or `Unavailable`. Keeps the computer from idle sleep only, not the display; released on quit. The reason (one short sentence in the user's language) may be shown by the system and is never logged |
| Dock and taskbar | `set_dock_badge(count, cx)`, `set_taskbar_progress(progress, cx)` | One badge and one progress for the whole application, owned by the first extension that sets it until it clears (0, `TaskbarProgress::None`); each returns `Submitted`, `Unavailable`, `Failed`, `AlreadyOwned`, or `InvalidProgress`. macOS shows `99+` above 99 on the Dock tile, Windows an overlay and taskbar progress, Linux the launcher's own `LauncherEntry` look (indeterminate, error, and paused unavailable there). Cleared on quit; never stored |
| | `request_dock_attention(window, cx)`, `cancel_dock_attention(request, cx)` | Asks once, gently: one Dock bounce, a few taskbar flashes, or the window list's urgent mark; never raises or focuses a window. `AlreadyActive` when a request is active or the user is already there; ends on activation, close, a time limit, or quit |
| | `unstore(cx, key)` | Deletes a key from `store/<extension>.json` |
| | `on_open_url(cx, \|url: &str, &mut App\| ...)` | Registers the single deep-link handler for `<scheme>://<extension>/...` |
| | `on_open_files(cx, &["labnote"], \|paths: &[PathBuf], &mut App\| ...)` | Claims file extensions; receives the files opened from the system or the command line, after the first window opens ([[Open files|Open-Files]]) |
| | `register_theme(cx, ThemeAsset::vscode(name, bytes) / ThemeAsset::zed(bytes))` | Adds a theme compiled into the extension (`include_bytes!`), with `.include(name, bytes)` for VS Code includes and an optional `.appearance(..)`; it can be the configured theme |
| | `register_colors(cx, &[ColorDefinition])` | Registers `<extension>.<name>` colors with light, dark, and optional high-contrast defaults, each a color or a reference to another color; read them with `yard_ui::color("<extension>.<name>", cx) -> Option<Hsla>` ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]) |
| | `register_icon(cx, name, include_bytes!(..)) -> Result<IconId, IconError>` | During `init`: registers an embedded one-color SVG as `<extension>.<name>`; refused with a `WARN` when the name is bad, the file is empty, over 16 KiB, does not parse, has an `<image>`, `<feImage>`, or an `href` outside the file, or the id is taken ([[UI kit|UI-Kit]]) |
| | `register_product_icon_theme(cx, ProductIconTheme::new(name).icon(id, bytes)..)` | During `init`: a set of shapes replacing icons by id (`yard.close`, `<extension>.<name>`), chosen with `theme.product_icon_theme` |

## Free functions in `yard_shell`

| Function | Purpose |
|---|---|
| `focused_node(window, cx) -> Option<NodeId>` | Innermost shown node currently holding keyboard focus |
| `focus_handle(cx, node) -> Option<FocusHandle>` | Focus handle for a shown node |
| `node_bounds(cx, node) -> Option<Bounds<Pixels>>` | Last painted bounds of `node` |
| `context::<M>(cx, node) -> Option<Entity<M>>` | Nearest ancestor `Entity<M>`, or the window-level context |
| `item(cx, node) -> Option<SharedString>` | Item key for an `item_slot` copy node |
| `state_changed(cx)` | Marks node/view state dirty so `state.json` saves after debounce |
| `is_hidden(cx, node)`, `is_empty(cx, node)` | Node visibility and emptiness flags |
| `zoomed(cx) -> Option<String>` | Currently zoomed node ID |
| `selected_tab(cx, tabs) -> Option<NodeId>` | Selected child ID in a `yard.tabs` node |
| `shown_layout(cx, window) -> SharedString` | Active layout name (`yard.default` or `<extension>.<name>`) |
| `user_layer_len(cx)`, `window_user_layer_len(window, cx)` | Number of recorded user-layer operations |
| `has_toast(window, cx)`, `has_modal(window, cx)` | Whether `window` displays a toast or modal; `toast_waiting_count(window, cx)` counts the toasts waiting |
| `inspect(cx) -> Vec<NodeInfo>`, `observe_layout(cx, f)` | Inspects the body layout tree and subscribes to layout changes |
| `is_window_edited(window, cx) -> bool` | Whether any extension marked `window` as edited |
| `set_data_file(cx, path)`, `set_http_client(cx, client)`, `set_secret_store(cx, store)` | Called once by the startup (`yard_app`); tests use `yard_test::TestApp` instead |
| `set_tray_backend(cx, backend)`, `set_autostart_backend(cx, backend)` | Called once by the startup (`yard_app`); tests use `yard_test::TestApp`, which installs memory backends |

## Accessibility

Screen readers read YARD through GPUI's AccessKit tree, built only while an assistive technology is running. YARD's UI kit, shell, and command palette already carry roles and names; label what your extension draws:

- **UI kit components:** `IconButton::new("close", IconName::Close).aria_label("Close")` (an icon button has no visible text, so always name it); `Button` and `IconButton` also take `aria_description` and `aria_expanded`. `TextInput::new(window, cx).label("Search")`. `ListItem::new(id).aria_role(Role::ListBoxOption).aria_label(name).aria_selected(selected)`. `List::new().id("results")` and `ModalSurface::id(..)` take a role only with an id. `Modal::aria_label(..)` names a modal without a headline.
- **Your own elements:** GPUI's API, `div().id("meter").role(gpui::Role::Meter).aria_label("Upload")`. An element enters the tree only with an id and a role, and ids must be unique among siblings: in a loop, take the id from the item.
- **Focus:** an element that takes focus needs an id and a role (`Group` will do). A modal view puts its focus on the dialog with `Modal::track_focus(&handle)`. A component that handles its own actions takes its node's handle with `yard_shell::focus_handle(cx, node)` when it is created or in its render, and tracks it on an element with an id and a role; `yard_shell::node_focus_handle(cx, node)` reads it without taking it.
- **Not yet:** the disabled state, plain `Label` text, the palette's highlighted command while typing, and on Linux a text input's text ([YARD#25](https://github.com/Riso-platform-factory/YARD/issues/25)). See the contract, `docs/src/development/accessibility.md`.

## Strings in the user's language

YARD shows its own text in the user's language, from the `language` setting (`"language": {"locale": "vi"}` in `settings.json`), or else the system's language, or else English. Changing the setting applies at once: windows redraw and the menus are rebuilt.

- **Your strings:** put `locales/en.json` and `locales/vi.json` (one JSON object per language) in your crate, and register them in `init`:
  ```rust
  ext.register_strings(cx, "en", include_str!("../locales/en.json"))?;
  ext.register_strings(cx, "vi", include_str!("../locales/vi.json"))?;
  ```
  They live under your extension's name, so the key `greeting` is `"<extension>.greeting"`. `app` and `yard_*` are reserved.
- **Looking up:** call these in `render`, so a language change redraws them. Each returns a `SharedString`, which every `yard_ui` component takes:
  - `yard_i18n::t(cx, "notes.greeting")`;
  - `t_with(cx, "notes.welcome", &[("name", name)])` for `{name}`;
  - `t_count(cx, "notes.items", n)` for a plural: `{"one": "{count} note", "other": "{count} notes"}`, chosen with CLDR rules.
- **A missing key** shows the English string, then the key itself, and logs a warning.
- **Your language's name:** a catalog may give its language's own name under the reserved key `"@language"` (`"@language": "Tiếng Việt"`); Settings → Language lists Follow system and every language with a catalog by that name. The application's catalog wins over YARD's and extensions'.
- **Numbers, dates, times, and lists** in the user's language (ICU4X): `yard_i18n::format_number(cx, value)`, `format_date(cx, date, DateLength::Short|Medium|Long)`, `format_time(cx, time, TimeLength::Short|Medium)` (12 or 24 hour by language), `format_date_time`, `format_relative(cx, target, reference)` ("3 minutes ago", "in 2 hours", "now"), `format_relative_amount(cx, amount, RelativeUnit::Month|Year)`, and `format_list(cx, items)` ("A, B, and C"). Values are civil `chrono` types; convert an instant at the edge with `to_local_date_time`. Each also has a `_for(locale, …)` form. Formatters are cached per kind and length and rebuilt when the language changes.
- **Not yet:** right-to-left layout, currency, percent, units, parsing, and translating doc comments in the settings schema.

## Traits and helper types

| Item | Methods / Fields | Used with |
|---|---|---|
| `Slots` | `nodes(&self, slot) -> Vec<NodeId>`, `views(&self, slot) -> Vec<AnyView>` | Component `create` callbacks |
| `PropsView<P>` | `set_props(&mut self, props: P, cx)` | `register_with_props` |
| `Titled` | `title(&self, cx) -> SharedString`, `icon(&self, cx) -> Option<IconName>` | `register_title` |
| `NodeState` | `save_state(&self, cx) -> Value`, `restore_state(&mut self, Value, window, cx)` | `register_state` |
| `Emptiable` | `is_empty(&self, cx) -> bool` | `register_empty` |
| `Items` | `items(&self) -> Vec<SharedString>` | `item_slot` |
| `ItemTabs: Items` | `close_item(&mut self, key, window, cx)`, `new_item(&mut self, window, cx)` | `item_tabs` |
| `Prompt` | `Prompt::new(level, message, &[buttons])`, `.detail(text)`, `.default_answer(index)` (the answer `return` takes, shown where each system puts its default; the callback gets the index you wrote; a cancel-role or out-of-range default is refused with an `ERROR` and no prompt) | `ext.prompt` |
| `SizeHints` | `min: Size<Rems>`, `preferred: Size<Option<Rems>>` | `ext.size_hints` |
| `yard_layout::Position` | `Last`, `First`, `Index(usize)`, `Before(NodeId)`, `After(NodeId)` | `place_at`, `add_at`, `move_to`, `Placement` |
| `CloseIntent`, `CloseDecision`, `CloseOutcome` | `CloseWindow` / `Quit`; `Allow`, `Cancel`, `Wait(Task<bool>)`, `CloseDecision::prompt(Prompt, on_answer)` | `on_close_request` |
| `Db`, `DataError` | the allowed SQL on this extension's tables; fixed-text errors | `read_data`, `write_data` |
| `ExternalOpenError` | `InvalidUrl`, `UrlTooLong`, `SchemeNotAllowed`, `InvalidPath`, `NotFound`, `NotAFile`, `Executable` | `open_url`, `reveal_path`, `open_path` |
| `Secret`, `SecretError`, `SecretStore` | `expose()`, `expose_str()`; `InvalidKey`, `TooLarge`, `Unavailable`, `Denied`, `Failed`; `system(identifier, name)`, `memory()` | the secrets methods |
| `Tray`, `TrayIcon`, `TrayError`, `TrayBackend` | `Tray::new(TrayIcon::png(bytes).template(true)).tooltip(..).menu(..)`; `AlreadyOwned`, `InvalidIcon`, `Unavailable`, `Failed`; `system(name)`, `memory()` | the tray methods |
| `AutostartStatus`, `AutostartError`, `AutostartBackend` | `Enabled`, `Disabled`, `NeedsApproval` (the user must allow it in System Settings or Task Manager), `NotSupported` (an unbundled macOS build); errors `NotSupported`, `NeedsApproval`, `Failed`; `system(identifier, name)`, `memory()` | the autostart methods |
| `yard_ui::print_layout::{PrintDocument, PrintOptions, Paper}` | `PrintDocument::from_rich_text(&rich_text)`; `PrintOptions { paper: Paper::A4 \| Paper::Letter, page_numbers }` (36 pt margins, white page, 11 pt body, independent of the theme) | `export_pdf`, `print` |
