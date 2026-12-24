# Window

<!-- tour-gif -->
<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/window_tour.gif" alt="Window tour: Open the modal layer, then dismiss it with Escape" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Window</b>: Open the modal layer, then dismiss it with Escape.</sub></p>
<!-- /tour-gif -->

The shell owns the window frame, overlays, OS prompts, menu bar, and multi-window lifecycle; extensions populate slots and trigger frame APIs through their handle.

## Window frame

Every window initializes four shell nodes that extensions cannot replace:

| Node | Component | Extension slots | Behavior |
|---|---|---|---|
| `window` | `yard.window` | none | Root container |
| `title_bar` | `yard.title_bar` | none: [[items\|Window-Regions]] only | Displays the window's title in the middle while `center` is empty. The left group ends with the left side bar's toggle; the right group starts with the right side bar's view icons and ends with its toggle ([[Window regions|Window-Regions]]). macOS: the system's transparent title bar with its traffic lights; YARD moves the window when blank space is dragged, never from a tab or an item. Linux: YARD draws minimize, maximize, and close in the desktop's button layout; drag moves, double-click maximizes, right-click opens the window menu. Windows: YARD draws minimize, maximize, and close at the right, 36 px wide, with Segoe Fluent Icons (Segoe MDL2 Assets before Windows 11); Windows itself acts on each button, on drag, double-click, and edge resize; right-click opens no menu, as in Zed, because GPUI does not open one |
| `body` | `yard.body` | `children` | Holds the extension root (or the currently zoomed node) |
| `status_bar` | `yard.status_bar` | none: [[items\|Window-Regions]] only | Shown while it has a visible item; `center` items sit in the middle of the bar when they fit |

![Items in the title bar](images/titlebar.png)

**The frame on Linux.** Every window draws its own frame, as Zed's do: a shadow, rounded corners when not tiled, and edges that resize. On X11 this needs a compositing window manager that supports `_GTK_FRAME_EXTENTS` (GNOME, KDE, Xfce); otherwise the window manager's own frame is used. Each window action logs `window-control{action}`.

**Closing a window.** A close request from the system (the red button on macOS, the close button on Windows, the window manager on Linux) logs `window-close-request{window}`, and YARD removes the window itself, after the current frame. The last window closing quits the app, and the session keeps it for the next launch.

## Modals, toasts, OS prompts, and notifications

- **Modals:** `ext.toggle_modal::<V>` opens one `yard_ui::ModalView` at a time in the modal layer, moves focus into it, restores focus on close, and dismisses on `escape` (`yard::Dismiss`), outside click, or `DismissEvent`.
- **Toasts:** `ext.show_toast` shows one `yard_ui::Toast` (`Info`, `Warning`, or `Error`, with an optional single action button) for 10 seconds, pausing on hover without stealing focus.
- **OS prompts:** `ext.prompt` displays a native GPUI alert (`PromptLevel`, message, detail, buttons) and returns `Option<usize>` asynchronously.
- **File dialogs:** `ext.choose_paths` shows the system's open dialog for files, folders, or both (GPUI's `PathPromptOptions`; Linux and Windows cannot mix the two and show a folder chooser), and `ext.choose_new_path` shows the save dialog in a directory with a suggested name. The callback runs once, later, with the paths or `None` (cancelled, dismissed, nothing asked for, or the system could not show the dialog). Each runs in a `file-dialog{extension, kind}` trace group; a chosen path never reaches the diagnostic log. File type filters and a starting folder for the open dialog wait for GPUI.
- **Notifications:** `ext.show_notification` posts a `gpui::SystemNotification` (tag, title, body, optional buttons) to the system's notification centre: `UNUserNotificationCenter` on macOS, the session's notification service on Linux, toasts on Windows. Tags are the extension's own (posted as `<extension>/<tag>`), so the same tag replaces only that extension's notification (not on Linux), and `ext.dismiss_notification` takes it back (not on Linux). `ext.on_notification_response` receives the user's click on the body or a button, only for that extension's notifications. Posting is the extension's decision: to notify only when the user is elsewhere, check `window.is_window_active()` on its windows first. On macOS notifications need an app bundle (under `cargo run` GPUI turns them off and logs it), the first one asks permission, and a bundle under `/tmp` is refused. Trace groups: `notification`, `notification-response`, `notification-handler-register`.

![Status bar items and an information toast](images/toast.png)

![Items in the status bar left and right slots](images/statusbar.png)

## Menus and sessions

Each application's `src/menus.rs` (`app/<name>/src/menus.rs`, or `app/yard/src/menus.rs` for the sample) defines the menu bar using GPUI actions, displaying active keybindings from `keymap.json`. New apps get the standard menus:

| Menu | Items |
|---|---|
| `<product.name>` | macOS: Hide (`cmd-h`), Hide Others (`alt-cmd-h`), Show All; then Quit (`cmd-q`) |
| File | New Window (`cmd-shift-n`), Close Window (`cmd-shift-w`, `ctrl-shift-w` elsewhere) |
| Edit | Undo, Redo, Cut, Copy, Paste, Select All, as macOS `os_action`s; they act on the focused text input |
| View | Zoom, Hide Node, tabs and focus moves |
| Window | Minimize (`cmd-m`), Zoom; named `"Window"` on macOS so it stays the system's Window menu |

Linux and Windows draw no menu bar; the actions work from their keys and the command palette.

## Closing the last window

`yard_shell::set_last_window_policy(cx, LastWindowPolicy::…)` decides what closing the last window does:

| Policy | macOS | Linux and Windows |
|---|---|---|
| `PlatformDefault` (default) | stays alive with no window | quits |
| `Quit` | quits | quits |
| `KeepAlive` | stays alive | stays alive |

- **Keep-alive:** an extension can keep the app alive whatever the policy with `ext.set_keep_alive(true, cx)`, for example after `set_tray` succeeds.
- **Reopening:** with no window open, a click on the Dock icon, or a second launch on Linux and Windows, reopens the last closed window with its layout, bounds, and state, or a fresh one.
- **A window that cannot open:** a New Window or reopen the system refuses logs an error and shows a toast in the active window; the app keeps running. Only the first window of a start ends the app.
- **No window open:** `yard::NewWindow`, `yard::Quit`, and menu and tray actions still work. An app dispatching its own action while it may have no window uses `yard_shell::dispatch_action`.

## Saved windows

The main window saves its bounds and display to `data/window.json`, and all open windows save their bounds, named layout, and user layers to `data/session.json` for restoration on launch. A resize of an inactive window (another app moving it, a display change) does not change its saved size. See [[Extension API|Extension-API]].


## The application menu bar

On Linux and Windows, YARD draws your application's menus (the same value you pass to `set_menus`) at the start of the title bar; on macOS they stay in the system menu bar. Nothing to call: the shell does it.

- **Access keys.** Mark one with `&` in a label (`&File`, `E&xit`; `&&` is a literal `&`). Unmarked labels get the first free letter. The marks are removed on macOS.
- **Keys.** `f10` or a lone `alt` tap enters the bar; `alt-<letter>` opens a menu; arrows move; `escape` leaves in two steps; running an item returns focus to where it was. Your own bindings for `f10` or `alt-<letter>` win.
- **Narrow windows.** The bar collapses into one "Application menu" button that still reaches every command.
- **Availability.** An action that is not available in the focused context is drawn disabled (Edit → Copy without a focused text input).

The contract is `docs/src/development/app-menu-bar.md`.
