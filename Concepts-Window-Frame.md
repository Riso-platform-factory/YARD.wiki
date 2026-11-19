# Window Frame

This page explains the parts of a YARD window that belong to the shell: the title bar, the body, the status bar, the modal layer, toasts, OS prompts, the menu bar, and several windows that are remembered between runs. Extensions put items into the frame; they never draw it.

## The frame

Every window's tree starts with shell nodes:

| Node | Component | Slots | Notes |
|---|---|---|---|
| `window` | `yard.window` | `title_bar`, `body`, `status_bar` | The root of every window |
| `title_bar` | `yard.title_bar` | `left`, `center`, `right` | Drawn by YARD over a transparent system title bar. Shows the window title (the product name) while `left` is empty. Dragging it moves the window; the OS's window buttons stay |
| `body` | `yard.body` | `children` | Your extension's root goes here. A zoomed node fills it |
| `status_bar` | `yard.status_bar` | `left`, `right` | Takes no room while nothing in it is shown |

An extension contributes to a bar by placing a component of its own in one of the bar's slots:

```rust
ext.register(cx, "hello.title", &[], |_, _, _, cx| cx.new(|_| TitleLabel).into());
ext.place(cx, "title", "hello.title", "title_bar", "left");
ext.place(cx, "ping", "hello.ping", "status_bar", "right");
```

Placing a frame component itself is refused with an `INFO` (`the window's frame belongs to the shell`).

![window_tour: a label in the title bar's left slot, a ping button in its right slot](images/titlebar.png)

![window_tour: items in the status bar's left and right slots](images/statusbar.png)

## Modals

`ext.toggle_modal::<V>(window, cx, |window, cx| V::new(...))` opens a view in the modal layer, or closes it if a `V` is already open. One modal at a time, as in Zed:

- the modal takes the focus, and gives it back when it closes;
- it closes on `escape` (`yard::Dismiss` in the `ModalLayer` context), a click outside, or when the view emits `DismissEvent`;
- the window is dimmed behind it only if the view's `ModalView::dims_background` returns `true`.

A modal view implements `Render`, `Focusable`, `EventEmitter<DismissEvent>`, and `yard_ui::ModalView`. Draw it with `yard_ui::Modal` (header, sections, footer) or `ModalSurface`. `ext.hide_modal(window, cx)` closes whatever is open; `yard_shell::has_modal(window, cx)` tells whether one is.

## Toasts

```rust
use yard_ui::{Toast, ToastKind};
ext.show_toast(
    Toast::new(ToastKind::Warning, "Could not save").action("Retry", |window, cx| { /* ... */ }),
    window,
    cx,
);
```

- Kinds: `Info`, `Warning`, `Error`. At most one button (`action`).
- One toast at a time, near the bottom of the window; a new one replaces the old.
- It goes away after 10 seconds, waits while the pointer is over it, and never takes the focus. It has a close button; a middle click closes it too.

![An information toast](images/toast.png)

## OS prompts

A question drawn by the OS, which the window waits on:

```rust
use gpui::PromptLevel;
use yard_shell::Prompt;
ext.prompt(
    Prompt::new(PromptLevel::Warning, "Save changes?", &["Save", "Don't Save", "Cancel"])
        .detail("Your changes will be lost if you don't save them."),
    window,
    cx,
    |answer, cx| { /* Some(index) of the button, or None */ },
);
```

## Menu bar

The composition root gives the menus as lists of GPUI actions, in `app/yard/src/menus.rs`. Each item shows its action's current key, including the user's own keys. The template's menus:

| Menu | Items |
|---|---|
| `<product name>` | `Quit <product name>` (`yard::Quit`) |
| `File` | `New Window` (`yard::NewWindow`) |
| `View` | `Zoom`, `Hide Node`, `Select Next Tab`, `Select Previous Tab`, `Focus Left/Right/Up/Down` |

## Several windows

- `yard::NewWindow` (`cmd-shift-n`, `File > New Window`) opens another window with the default layout.
- Each window has its own tree, user layer, zoom, and views. The registered components are shared by the app.
- The app quits when the last window closes, or on `yard::Quit` (`cmd-q`).

## Remembered windows

- The main window's place and size are saved to `data/window.json` when they change, and used at the next start. A screen that is gone gives the default place.
- The open windows are saved to `data/session.json`: each with its bounds, its screen, the named layout it shows, and its user layers. At the next start they open again.

Delete those files (or use a fresh `YARD_HOME`) to start with one default window.

## Not yet

Window buttons drawn by the app on Linux and Windows; asking components before a window closes (unsaved work); full screen and macOS window tabs; dragging a node between windows; progress in the status bar.
