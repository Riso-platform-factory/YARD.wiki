# Window regions

<!-- tour-gif -->
<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/window_bars_tour.gif" alt="Window bars: Reveal the left and right sidebars, then open Recent Files from the status bar." width="960" /></p>
<p><sub><code>WINDOW_BARS_TOUR=plain cargo run -p yard dev</code>: Reveal the left and right sidebars, then open Recent Files from the status bar.</sub></p>
<!-- /tour-gif -->

Every window has the same regions:
- a title bar;
- an Activity Bar;
- a left side bar;
- the body;
- a right side bar;
- a status bar.

The regions belong to the shell. Each one shows only when something is contributed to it. The title bar is the exception: it is always drawn, because it holds the window controls.

With no contribution, a window is a title bar over the body, and the body holds the application's root (`place_root`).

![Both side bars open, with Joined bars (examples/window_bars_tour)](images/window-regions.png)

*`WINDOW_BARS_TOUR=joined`: the Activity Bar and the left side bar on the left, the right side bar on the right. The bordered labels mark the left, middle, and right groups of the title bar and the status bar.*

```text
┌────────────────────────────────────────────────────────────────────┐
│ ●●● [left] ◧ │        [center] or the title        │ ▣ ▢ [right] ◨ │  title bar
├───┬───────────┼────────────────────────────────────┼──────────────┤
│ ▣ │ left      │ body                               │ right        │
│ ▢ │ side bar  │ (the application's root)           │ side bar     │
├───┴───────────┴────────────────────────────────────┴──────────────┤
│ [left]                    [center]                        [right] │  status bar
└────────────────────────────────────────────────────────────────────┘
  ▣ ▢ view icons    ◧ ◨ side bar toggles    the narrow column is the Activity Bar
```

## What an extension contributes

| Region | What goes in | How |
|---|---|---|
| Left or right side bar | a **view**: an icon, a title, and the extension's own view | `ext.register_view(cx, View::new("explorer").at(SideBar::Right).icon(..).title("Explorer"), factory)` |
| Title bar, status bar, Activity Bar | an **item**: an icon, a short text, a tooltip, and a click | `ext.register_item(cx, Item::new("sync").at(Bar::Status(Side::Right)).text("Synced"))`. Nodes cannot go in the bars. |
| Body | the application's **root** (the layout), and over it the **pages** extensions open; each open page is a tab in the title bar, and the root has none | `ext.place_root(..)`; `ext.register_page(..)` and `ext.open_page(window, cx, id)` |

```rust
pub fn init(cx: &mut App, ext: &Extension) {
    ext.register_view(
        cx,
        View::new("explorer")
            .at(SideBar::Right)
            .icon(IconId::parse("explorer.files").unwrap())
            .title("Explorer")
            .order(10),
        |window, cx| cx.new(|cx| Explorer::new(window, cx)).into(),
    );
    ext.set_view_badge(cx, "explorer", Some(3));
}
```

- **A view's id is unique in the window.** A second extension registering the same id is refused with an `ERROR`.
- **A badge** shows a number on the view's icon, up to `99+`. Screen readers get the exact number.

## Items

```rust
ext.register_item(cx, Item::new("sync")
    .at(Bar::Status(Side::Right))
    .icon(IconId::parse("sync.cloud").unwrap())
    .text("Synced")
    .tooltip("All changes are saved")
    .on_click(Click::popup(|window, cx| cx.new(|cx| SyncDetails::new(window, cx)).into())));

ext.register_item(cx, Item::new("new-file")
    .at(Bar::Activity(End::Top))
    .icon(IconId::parse("files.new").unwrap())
    .tooltip("New File")
    .on_click(Click::action(NewFile)));

ext.update_item(cx, "sync", |item| item.text("Syncing…"));
ext.set_item_hidden(cx, "sync", true);
```

**Placement:**
- `Bar::Title(Side)` and `Bar::Status(Side)` take `Left`, `Center`, or `Right`. `Bar::Activity(End)` takes `Top` or `Bottom`. A wrong pairing does not compile.
- `Bar::tabs("<node>")` puts the item at the end of the bar of the `yard.tabs` node with that id, in every window that shows it: after the item tabs' `+`, with its size, outside the scrolling tabs. Its popup opens under it, lined up with its right edge. Where the node is not shown, the item is not drawn and that is not an error; a blank node id is refused with an `ERROR`. A tab dropped on the items goes to the end of the bar.
- A lower `order` comes first.

**What an item needs:**
- An icon or a non-empty text. An Activity Bar item needs an icon.
- An item without it, or with an id another extension has taken, is refused with an `ERROR`.

**Drawing:** the shell draws every item the same way. Each item is a button named by its text, else its tooltip, else its id. `enter` and `space` activate it.

**Clicks:**
- `Click::action` dispatches an action from the item.
- `Click::popup` opens the item's popup.

**Popups:**
- **Placement:** a popup opens toward the inside of the window, and stays at least `0.5rem` from its edges. Content that does not fit scrolls.
- **One per window.**
- **Closing:**
  - `escape`;
  - a click outside or on its item;
  - the focus leaving it;
  - the view's `DismissEvent`;
  - a change to its item;
  - a modal opening.
- **The view:** a `Focusable` entity that emits `DismissEvent`, given with `.into()`.

**Nodes:**
- `ext.place` into `title_bar` or `status_bar` is refused. An extension cannot put a tree in the title bar.
- Old saved layouts that put nodes there skip those operations.

## Pages

```rust
ext.register_page(cx, Page::new("workspace").title("Workspace"),
    |window, cx| cx.new(|cx| Workspace::new(window, cx)).into());

ext.open_page(window, cx, "workspace");
ext.set_page_bars(window, cx, "workspace", PageBars::new()
    .status_bar([Item::new("branch").text("main")]));
ext.close_page(window, cx, "workspace");
```

**Every open page is a tab in the middle of the title bar** ([page-tabs contract](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/page-tabs.md)):
- The root (`place_root`, the layout tree) is not a page and has no tab. While no page is open, the body shows it and the title bar's middle shows the window's title, then the center items ([tours-sidebar contract](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/tours-sidebar.md)).
- `open_page` adds a tab after the selected one and selects it; opening an open page selects its tab.
- `close_page`, the tab's close button, a middle click, or `cmd-w` / `ctrl-w` closes a page; the page selected before it shows again, else a neighbour. Closing the last page shows the root and gives it back its focused control. With no page open, `cmd-w` / `ctrl-w` is refused.
- `ctrl-tab` / `ctrl-shift-tab` switch between pages. The page keys do nothing while a modal is open. Escape does not close a page.
- A page's view is kept while the window lives.
- The root's tree stays alive while a page is shown but counts as hidden; zoom and layout actions are refused there.
- The tabs, their order, and the selected one are remembered in the session.
- The strip has no background of its own: the title bar's color shows through. While a page is open, center items move to the end of the left group.

**The middle of the status bar:**
- The selected page can claim it with `Tabs` or items. It takes all the room between the two groups.
- The claim ends when the page closes or another tab is selected, and comes back when the page is selected again.
- Tabs are controls. Blank space still drags the window.

**Focus:**
- Selecting a tab moves the focus to the control that last had it in that page, or its first focusable control.
- Each page, the root included, remembers its last focused control.
- Focus in a bar, a side bar, or a modal is left alone.

## What the shell derives

The extension draws none of this:

- **A toggle** for each side bar that has a view, in the title bar on that side.
- **The left side bar's view icons** in the Activity Bar.
  - They stay while the side bar is closed.
  - Clicking an icon opens the side bar on that view, or switches to it.
  - Clicking the icon of the shown view closes the side bar.
- **The right side bar's view icons** in the title bar, only while it is open.
- **One view at a time** in each side bar.
  - A view is created the first time it shows.
  - It is kept while the window lives, so its state survives switching and closing.

## Sizes and state

- The Activity Bar is `3rem` wide.
- A side bar starts at `16rem` and can be `10rem` to `100rem`.
- Dragging a sash resizes a side bar, and double-clicking the sash resets its width.
- Dragging a sash below `10rem` closes the side bar. It reopens at its width from before the drag.
- **Remembered per window:** for each side bar, the selected view, whether it is open, and its width.
- **A new window** starts with each side bar closed, on its first view.

## Keys and focus

| Action | macOS | Windows and Linux |
|---|---|---|
| `yard::ToggleLeftSideBar` | `cmd-b` | `ctrl-b` |
| `yard::ToggleRightSideBar` | `cmd-alt-b` | `ctrl-alt-b` |
| `yard::FocusNextRegion` / `FocusPreviousRegion` | `f6` / `shift-f6` | `f6` / `shift-f6` |

- **The `f6` order:** `f6` goes through the regions that hold something focusable, in this order: title bar, Activity Bar, left side bar, body, right side bar, status bar.
- **Accessibility:**
  - each region is named, and the names are translated;
  - a toggle says which side bar it controls and whether that side bar is open;
  - a view icon says whether it is selected.
- **Blank space** in a bar does not take the focus.

## Arranging

The developer may change how the bars meet the side bars, where view icons go, and which regions exist. See [[Arrange the layout|Arrange-the-Layout]].

## Colors

`yard.activity-bar-background`, `yard.activity-bar-border`, `yard.side-bar-background`, and `yard.side-bar-border`. VS Code themes set them from `activityBar.*` and `sideBar.*`.

## Layouts saved with the old workbench

The workbench's anchors are gone: `yard-workbench`, `yard-workbench-center`, `yard-editor-area`, `yard-panel`, `yard-primary-side-bar`, `yard-secondary-side-bar`, and `yard-activity-bar`.

- Saved operations on them, and on nodes added under them, are skipped with an `INFO` and drop out at the next save.
- Their ids are reserved.

## Logging

| Group | When |
|---|---|
| `view-register{extension, id, side_bar}` | registering a view; a refused one is an `ERROR` |
| `side-bar-show{side_bar, view, open}` | opening, switching, or closing a side bar; not for a resize |
| `window-focus-region{region}` | `f6` moving the focus |
| `item-register{extension, id, bar, side}` | registering an item; a refused one is an `ERROR` |
| `item-update{extension, id}` | updating or hiding an item |
| `item-click{extension, id}` | an item's action dispatched |
| `item-popup{extension, id, open}` | a popup opening or closing |
| `page-register{extension, id}` | registering a page |
| `page-open{page}`, `page-close{page, via}` | opening or closing a page |
| `page-select{page, via}` | selecting a page tab (`click`, `key`, `open`, `close`, `restore`) |
| `page-bars{page, status_bar}` | a page claiming or releasing the middle of the status bar (`tabs`, `items`, `none`) |

See also: [[Layout]], [[Window]], [[Extension API|Extension-API]], [[Actions and keys|Actions-and-Keys]].
