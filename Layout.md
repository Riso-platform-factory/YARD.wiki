# Layout

YARD organizes every window's UI as a tree of component nodes placed into named slots, separating the extension-defined default layout from user edits.

## Components, nodes, and slots

An extension registers **components** (an ID like `hello.card`, slot names, and a view factory) and places **nodes** (unique slug IDs) into a parent's slot under one root in `body.children`. The shell provides four built-in containers:

| Component | Slots | Purpose |
|---|---|---|
| `yard.row`, `yard.column` | `children` | Draggable split panes (`sizes` prop sets fixed pixel widths/heights; `shares` stores flex ratios) |
| `yard.tabs` | `children` | Tabbed container with tab dragging, closing, and scrolling |
| `yard.toggle` | none | Button that hides/shows a target node via props (`node`, `icon`, `tooltip`, `alone`) |

```text
window (yard.window)
├── title_bar (yard.title_bar)   [slots: left, center, right]
├── body (yard.body)             [slot: children]
│   └── root (yard.row)
│       ├── side (hello.panel)   [slot: body] ──► info (hello.card)
│       └── main (yard.tabs)     [slot: children] ──► doc_a, doc_b
└── status_bar (yard.status_bar) [slots: left, right]
```

![Controls beside two tab groups in layout_tour](images/layout.png)

## Default layout, named layouts, and user layer

1. **Default layout:** Nodes placed during `init` before windows open.
2. **Named layouts:** Optional overlays registered with `ext.named_layout` (`<extension>.<name>`) and switched with `ext.show_layout` (`yard.default` is the base).
3. **User layer:** Runtime changes (`add`, `remove`, `move_to`, `set_hidden`, `set_props`, tab drags, split resizes) validated against tree rules (no cycles, required nodes stay shown) and saved atomically to `data/layout.json` (or `data/layouts/<name>.json`).

At startup, the user layer replays over the default layout; operations targeting missing nodes skip with `INFO` and drop out on the next save. While an extension is turned off in [[Settings]] (`extensions`), skipped operations are kept in their place instead and written back, so turning it on again restores the layout; the restore line counts them as `kept`. View selection and zoom live in [[State]]; tree methods are in [[Extension API|Extension-API]].

## The workbench

An application can turn on the workbench: anchors in every window's body that extensions put their content in. It is the mechanism VS Code uses, not its look.

```rust
// app/<name>/src/startup.rs
pub fn application() -> yard_app::Application {
    yard_app::application!().workbench()
}
```

Applications made with `cargo xtask new-app` turn it on. Without it, the body is the root the application places, as before.

| Anchor | Node | Holds |
|---|---|---|
| Activity Bar | `yard-activity-bar` | nothing yet |
| Primary Side Bar | `yard-primary-side-bar` | what extensions place in it |
| Editor area | `yard-editor-area` | the application's root (`place_root`) |
| Panel | `yard-panel` | what extensions place in it, under the editor area |
| Secondary Side Bar | `yard-secondary-side-bar` | what extensions place in it |

- **Contributing:** `ext.place(cx, "my-node", "my_ext.files", "yard-primary-side-bar", "children")`.
- **An empty anchor draws nothing:** no rail, no tab bar, no text, and no sash until something is placed in it.
- **Keys:** `cmd-b` / `ctrl-b` toggles the Primary Side Bar, `cmd-alt-b` / `ctrl-alt-b` the Secondary Side Bar, and `cmd-j` / `ctrl-j` the Panel. Sizes and visibility are remembered per window.
- **The anchors are reserved:** an extension cannot use their ids, remove them, or move them.
- **Colors:** `yard.activity-bar-*`, `yard.side-bar-*`, and `yard.panel-*` ([[Settings, theme, and keymap|Settings-Theme-and-Keymap]]).

- **Focus:** `f6` and `shift-f6` move between the anchors with content; `tab` stays inside one anchor and wraps around. Focusing an anchor from the command palette shows it and returns to the node that last had the focus. Hiding the focused anchor moves the focus to the editor area.
- **Accessibility:** each anchor with content is a named region (groups for the side bars and the panel, the main region "Editor").

Which bars span the window is the developer's choice: see [[Arrange the layout|Arrange-the-Layout]].
