# Window

The shell owns the window frame, overlays, OS prompts, menu bar, and multi-window lifecycle; extensions populate slots and trigger frame APIs through their handle.

## Window frame

Every window initializes four shell nodes that extensions cannot replace:

| Node | Component | Extension slots | Behavior |
|---|---|---|---|
| `window` | `yard.window` | none | Root container |
| `title_bar` | `yard.title_bar` | `left`, `center`, `right` | Transparent system title bar; displays product name while `left` is empty |
| `body` | `yard.body` | `children` | Holds the extension root (or the currently zoomed node) |
| `status_bar` | `yard.status_bar` | `left`, `right` | Collapses to zero height when empty |

![Items placed in the title bar left and right slots](images/titlebar.png)

## Modals, toasts, and OS prompts

- **Modals:** `ext.toggle_modal::<V>` opens one `yard_ui::ModalView` at a time in the modal layer, moves focus into it, restores focus on close, and dismisses on `escape` (`yard::Dismiss`), outside click, or `DismissEvent`.
- **Toasts:** `ext.show_toast` shows one `yard_ui::Toast` (`Info`, `Warning`, or `Error`, with an optional single action button) for 10 seconds, pausing on hover without stealing focus.
- **OS prompts:** `ext.prompt` displays a native GPUI alert (`PromptLevel`, message, detail, buttons) and returns `Option<usize>` asynchronously.

![Status bar items and an information toast](images/toast.png)

![Items in the status bar left and right slots](images/statusbar.png)

## Menus and sessions

`app/yard/src/menus.rs` defines the menu bar (`<product.name>`, `File`, `View`) using GPUI actions, displaying active keybindings from `keymap.json`. Pressing `cmd-shift-n` (`yard::NewWindow`) opens a new window with the default layout; closing the last window or triggering `yard::Quit` (`cmd-q`) exits.

The main window saves its bounds and display to `data/window.json`, and all open windows save their bounds, named layout, and user layers to `data/session.json` for restoration on launch. See [[Extension API|Extension-API]].
