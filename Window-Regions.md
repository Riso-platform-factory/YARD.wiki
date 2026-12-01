# Window regions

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
| Body | a **page**: the application's root first, then pages extensions open over it | `ext.place_root(..)`; `ext.register_page(..)` and `ext.open_page(window, cx, id)` |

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
    .title_bar(Tabs::new([Tab::new("a.rs", "a.rs"), Tab::new("b.rs", "b.rs").closable()])
        .selected("a.rs")
        .on_select(|id, window, cx| ..)
        .on_close(|id, window, cx| ..))
    .status_bar([Item::new("branch").text("main")]));
ext.close_page(window, cx, "workspace");
```

![The Workspace page claims the middle of both bars (examples/window_bars_tour)](images/window-pages.png)

**One page at a time per window:**
- The root is the first page and cannot be closed.
- `open_page` puts a page on top, and `close_page` shows the one below.
- A page's view is kept while the window lives.
- The root's tree stays alive under a page but counts as hidden; zoom and layout actions are refused there.
- Open pages are remembered in the session.

**The middle of the bars:**
- The open page can claim the middle of the title bar and of the status bar, with `Tabs` or items, as Orca puts its tabs in the title bar.
- While claimed:
  - the middle takes all the room between the two groups;
  - center items move to the end of the left group, before the left toggle;
  - the window title hides.
- The claim ends when the page closes, and comes back when the page shows again.
- Tabs are controls. Blank middle space still drags the window.

**Focus:**
- Opening a page from the root moves the focus into the page.
- Closing the last page returns it to the exact control that had it.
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
| `page-open{page}`, `page-close{page}` | opening or closing a page |
| `page-bars{page, title_bar, status_bar}` | a page claiming or releasing the middle of a bar (`tabs`, `items`, `none`) |

See also: [[Layout]], [[Window]], [[Extension API|Extension-API]], [[Actions and keys|Actions-and-Keys]], [[Workbench]] (removed).
