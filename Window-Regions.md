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
| Title bar, status bar | a node in the `left`, `center`, or `right` slot | `ext.place(cx, node, component, "status_bar", "left")`. Typed items come with #54 part B. |
| Body | the application's root | `ext.place_root(..)`. Pages come with #54 part C. |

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

See also: [[Layout]], [[Window]], [[Extension API|Extension-API]], [[Actions and keys|Actions-and-Keys]], [[Workbench]] (removed).
