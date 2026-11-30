# Workbench

The workbench is a frame of named places, called **anchors**, in every window. Extensions put their content into the anchors, and the shell lays the anchors out, shows and hides them, sizes them, and moves the focus between them.

It is the mechanism VS Code uses to let extensions contribute to its window. It is not VS Code's look:
- YARD draws nothing in an anchor by itself;
- an anchor nobody contributes to takes no space;
- each application decides what goes where.

![The workbench with content in every anchor (examples/arrangement_tour)](images/workbench.png)

*Orange: title bar. Blue: side bars. Purple: panel. Green: status bar. The editor area is the white space in the middle.*

## Turning it on

```rust
// app/<name>/src/startup.rs
pub fn application() -> yard_app::Application {
    yard_app::application!().workbench()
}
```

Applications made with `cargo xtask new-app` turn it on. An application that does not, by setting `workbench: None`, keeps a plain body: the root node it places with `place_root` fills the window between the title bar and the status bar.

## The anchors

```text
window (yard.window)
├── title_bar (yard.title_bar)                 slots: left, center, right
├── body (yard.body)
│   └── yard-workbench (yard.row)
│       ├── yard-activity-bar                  Activity Bar
│       ├── yard-primary-side-bar (yard.tabs)  Primary Side Bar
│       ├── yard-workbench-center (yard.column)
│       │   ├── yard-editor-area               Editor area: the application's root
│       │   └── yard-panel (yard.tabs)         Panel
│       └── yard-secondary-side-bar (yard.tabs) Secondary Side Bar
└── status_bar (yard.status_bar)               slots: left, center, right
```

| Anchor | Node | What goes in it today | Shown at first |
|---|---|---|---|
| Title bar | `title_bar`, slots `left`, `center`, `right` | any node; with nothing in `left`, the window's title | always |
| Activity Bar | `yard-activity-bar` | nothing yet ([[Roadmap]] #45) | yes, but empty, so it takes no space |
| Primary Side Bar | `yard-primary-side-bar` | any node, as a tab | yes |
| Editor area | `yard-editor-area` | the application's root (`place_root`) | always |
| Panel | `yard-panel` | any node, as a tab, under the editor area | no |
| Secondary Side Bar | `yard-secondary-side-bar` | any node, as a tab | no |
| Status bar | `status_bar`, slots `left`, `center`, `right` | any node | when something is in it |

## Contributing to an anchor

An extension registers a component and places a node of it in an anchor, as in any part of the [[Layout]]:

```rust
pub fn init(cx: &mut App, ext: &Extension) {
    ext.register(cx, "files.tree", &[], |_, _, _, cx| cx.new(|_| FileTree::default()).into());
    ext.place(cx, "files", "files.tree", "yard-primary-side-bar", "children");

    ext.register(cx, "files.count", &[], |_, _, _, cx| cx.new(|_| FileCount).into());
    ext.place(cx, "files-count", "files.count", "status_bar", "left");
}
```

- **Side bars and the Panel** are `yard.tabs`: each node placed in them is a tab. Users can drag tabs between them, close them, and split them, and the shell remembers it.
- **The title bar and the status bar** have three slots each.
  - The `center` items sit in the middle of the bar when they fit there.
  - When the bar runs short of room, the left side and the center shrink and clip; the right side never shrinks.
- **The editor area** holds the node `place_root` places.
- **An empty anchor draws nothing:** no rail, no empty tab bar, no placeholder text, and no sash. It appears when something is placed in it, and keeps its shown state and size while empty.
- **The anchors belong to the shell:** an extension cannot use their ids, remove them, move them, or wrap them in a split. A saved layout that tries is refused with a `WARN`, and the rest of it applies.

## Showing, hiding, and sizes

| Action | macOS | Windows and Linux |
|---|---|---|
| `yard::TogglePrimarySideBar` | `cmd-b` | `ctrl-b` |
| `yard::ToggleSecondarySideBar` | `cmd-alt-b` | `ctrl-alt-b` |
| `yard::TogglePanel` | `cmd-j` | `ctrl-j` |
| `yard::ToggleActivityBar` | none | none |

- **The editor area** is always shown and takes what the others leave.
- **Sizes:**
  - side bars start at `16rem` wide (at least `10rem`), and the Panel at `12rem` tall (at least `6rem`);
  - dragging a sash resizes, and double-clicking it resets that part;
  - dragging a part shut hides it, and its toggle brings it back at its last size;
  - sizes are kept in rems, so they follow the UI font size.
- **Remembered** per window and per named layout, like any other layout change.

## Focus

- **`f6` and `shift-f6`** move the focus through the parts that hold something focusable, in this order, wrapping around: title bar, Activity Bar, Primary Side Bar, editor area, Panel, Secondary Side Bar, status bar. Hidden and empty parts are skipped. Nothing happens while a modal or the command palette is open.
- **`tab` and `shift-tab`** move within a part and wrap inside it.
- **Focusing a part** (`yard::FocusPrimarySideBar`, `yard::FocusEditorArea`, `yard::FocusPanel`, `yard::FocusSecondarySideBar`, `yard::FocusActivityBar`) shows it if it is hidden, and returns to the node that last had the focus there.
- **Hiding the part that has the focus** moves the focus to the editor area.
- **Blank space** in the title bar or the status bar does not take the focus.

## Accessibility

Each part with content is a named region that screen readers announce. Names are translated.

| Part | Role | Name |
|---|---|---|
| Title bar | group | "Title Bar" (it also holds the window controls) |
| Primary Side Bar, Secondary Side Bar, Panel | group | "Primary Side Bar", "Secondary Side Bar", "Panel" |
| Editor area | main | "Editor" |
| Status bar | toolbar | "Status Bar" |

## Colors

Themes color the parts with registered colors: `yard.activity-bar-background`, `yard.activity-bar-border`, `yard.side-bar-background`, `yard.side-bar-border`, `yard.panel-background`, and `yard.panel-border`, beside the title bar's and the status bar's own. VS Code themes set them from `activityBar.*`, `sideBar.*`, and `panel.*`. See [[Settings, theme, and keymap|Settings-Theme-and-Keymap]].

## Arranging the bars

By default no bar runs over another:
- the title bar and the status bar span the window;
- the side bars sit between them;
- the Panel sits between the side bars.

The developer can let a bar take more room. For example, the side bars can run to the top beside the title bar, as many macOS applications do, or the Panel can run under the side bars. Users cannot change this. See [[Arrange the layout|Arrange-the-Layout]].

## Logging

| Group | When |
|---|---|
| `workbench-place{arrangement}` | once at startup, placing the anchors; a refused arrangement is an `ERROR` here |
| `workbench-toggle{part, shown}` | showing or hiding a part |
| `workbench-focus{part}` | moving the focus to a part |
| `workbench-reset-size` | double-clicking a sash |

Drawing logs only at `trace`. See [[Logging]].

## What comes next

These rows of the [[Roadmap]] add contributions on top of the anchors:

| Row | Adds |
|---|---|
| #45 | view containers in the Activity Bar (icon, title, badge), and views inside them, shown as tabs in the side bar |
| #46 | the editor area's tabs: one tab per input id, preview tabs, a dirty mark, tabs restored |
| #47 | the settings editor as the tab `yard://settings` |
| #48 | status bar items from extensions, by priority, with icon, text, tooltip, and action |
| #49 | a drawn menu bar in the title bar on Windows and Linux, a Command Center, and layout toggles |
| #50 | a Quick Pick and Input Box overlay for extensions |
| #51 | the keyboard shortcuts editor as the tab `yard://keybindings` |

See also: [[Layout]], [[Window]], [[Extension API|Extension-API]], [[Actions and keys|Actions-and-Keys]].
