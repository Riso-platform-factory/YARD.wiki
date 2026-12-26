# Layout

<!-- tour-gif -->
<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/layout_tour.gif" alt="Selecting the b, c and a cards in the layout's tabs" width="960" /></p>
<p><sub><code>LAYOUT_TOUR=tabs cargo run -p yard dev</code>: Select b, then c, then a, and read the selected card's node name.</sub></p>
<!-- /tour-gif -->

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
├── title_bar (yard.title_bar)   [items only, no nodes]
├── body (yard.body)             [slot: children]
│   └── root (yard.row)
│       ├── side (hello.panel)   [slot: body] ──► info (hello.card)
│       └── main (yard.tabs)     [slot: children] ──► doc_a, doc_b
└── status_bar (yard.status_bar) [items only, no nodes]
```

![Controls beside two tab groups in layout_tour](images/layout.png)

## Default layout, named layouts, and user layer

1. **Default layout:** Nodes placed during `init` before windows open.
2. **Named layouts:** Optional overlays registered with `ext.named_layout` (`<extension>.<name>`) and switched with `ext.show_layout` (`yard.default` is the base).
3. **User layer:** Runtime changes (`add`, `remove`, `move_to`, `set_hidden`, `set_props`, tab drags, split resizes) validated against tree rules (no cycles, required nodes stay shown) and saved atomically to `data/layout.json` (or `data/layouts/<name>.json`) in the background after a short pause (100 ms, at most 2 s of continuous edits); a burst of changes writes the file once, and pending changes are written when the application quits.

At startup, the user layer replays over the default layout; operations targeting missing nodes skip with `INFO` and drop out on the next save. While an extension is turned off in [[Settings]] (`extensions`), skipped operations are kept in their place instead and written back, so turning it on again restores the layout; the restore line counts them as `kept`. View selection and zoom live in [[State]]; tree methods are in [[Extension API|Extension-API]].

## The window's regions

Every window has a title bar, an Activity Bar, a left and a right side bar, the body, and a status bar. Each shows only when something is contributed to it. Side bars take views that extensions register. The layout tree lives in the body, under the application's root. See [[Window regions|Window-Regions]].
