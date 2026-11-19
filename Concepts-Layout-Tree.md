# Layout Tree

This page explains how a YARD window is put together: components, nodes, and slots; the shell's containers; the default layout and the user's changes on top of it; and everything that changes the tree while the app runs. GPUI still draws and sizes elements; the layout engine is the model above it.

## Components, nodes, slots

- A **component** is a type of view, registered by an extension: an ID (`hello.card`), a list of named **slots**, and a function that creates its view.
- A **node** is one placed instance of a component, with a node ID (a slug such as `editor` or `left`).
- A node sits in a named slot of its parent node. There is exactly **one root**.
- Rules: IDs are unique, the component and the slot exist, there is no cycle. A placement that breaks a rule is refused and logged.

```rust
ext.register(cx, "hello.panel", &["body"], |_node, slots, _window, cx| {
    cx.new(|_| Panel { slots }).into()  // the view shows slots.views("body")
});
ext.place_root(cx, "root", "yard.row");
ext.place(cx, "side", "hello.panel", "root", "children");
ext.place(cx, "info", "hello.card", "side", "body");
```

A view gets its slots as `Slots`: `slots.views("body")` gives the child views to draw, `slots.nodes("body")` their IDs.

## The shell's own components

| Component | Slots | What it does |
|---|---|---|
| `yard.row`, `yard.column` | `children` | A split. Children side by side with a draggable line between them; double-click the line for equal shares |
| `yard.tabs` | `children` | One child at a time under a tab bar. Tabs can be dragged, closed, and scrolled |
| `yard.toggle` | none | A button that shows or hides the node named in its props (`node`, `icon`, `tooltip`, `alone`). With `alone`, showing that node hides the others in its slot |

Any extension may place these. The window frame (`window`, `title_bar`, `body`, `status_bar`) also consists of shell nodes, but those belong to the shell: see [[Window frame|Concepts-Window-Frame]].

## An example tree

The `user-layer` case of `examples/layout_tour`: a row with controls and two tab groups.

```mermaid
flowchart TB
  window["window (yard.window)"] --> title_bar["title_bar"]
  window --> body["body"]
  window --> status_bar["status_bar"]
  body -- children --> root["root (yard.row)"]
  root -- children --> controls["controls (layout_tour.controls)"]
  root -- children --> left["left (yard.tabs)"]
  root -- children --> right["right (yard.tabs)"]
  left -- children --> a[a]
  left -- children --> b[b]
  right -- children --> c[c]
  right -- children --> d[d]
```

![layout_tour user-layer: controls and two tab groups](images/layout.png)

Tabs inside a split (`LAYOUT_TOUR=tabs-in-split`):

![A card on the left, tabs b and c on the right](images/tabs.png)

## Default layout, user layer, saved file

```mermaid
flowchart LR
  A["Default layout<br/>what extensions place in init"] --> B["+ named layout<br/>(if one is shown)"] --> C["+ user layer<br/>operations since then"] --> D[What the window shows]
  C <--> F[("data/layout.json<br/>(or data/layouts/NAME.json)")]
```

- What extensions place during `init` is the **default layout**.
- Every change after startup is an **operation**: add, remove, move, hide/show, set props. The engine checks each against the rules; a refused one is logged at `INFO`, not applied.
- Accepted operations form the **user layer**. It is saved to `data/layout.json` after every recorded operation and every reset, written in one step.
- At the next start the user layer is applied again over the default. An operation whose node is gone is skipped with an `INFO`. A file that cannot be read gives a `WARN` and the default layout; the file is left as it is.
- `reset_layout` drops the user layer and goes back to the default. A hidden or moved node keeps its view and its state.

The user drags a tab onto another tab bar to move it, or onto an edge of a container to split around it (a new row or column with a new tabs container). Resizing a split is recorded too: its shares are a prop of the split (`shares`), so a resize survives a restart and a reset drops it.

## What changes the tree, and what does not

| Change | Recorded in the user layer? |
|---|---|
| Add, remove, move a node; drag a tab; split on drop; close a tab | yes |
| Hide or show a node; snap a split child shut by dragging | yes |
| Resize a split (`shares`, `sizes` props), set props | yes |
| Select a tab, zoom a node | no: that is view state, see [[State|Concepts-State]] |
| Items appearing in an item slot | no: they follow a model |

## Hide, zoom, required

- **Hide** (`set_hidden`): the node gives its space to the others and keeps its view and state.
- **Zoom** (`set_zoomed`, `zoom_out`, or the `yard::ToggleZoom` action): one node fills the window's body for a while. The tree does not change.
- **Required** (`require(component)`): its nodes, and the nodes above them, cannot be hidden or removed. Their tabs have no close button.
- **Slot for one** (`slot_for_one(component, slot)`): a second node in that slot is refused.

## Sizes

- A split child is **flexible** (a share) or **fixed**: the split's `sizes` prop gives it a width or height in pixels, for example `place_with_props(cx, "row", "yard.row", "root", "children", json!({"sizes": {"side": 240}}))`. When the split grows, only flexible children grow.
- A component declares a minimum and a preferred size in **rems** with `size_hints`, so they follow the UI font size. Without hints the minimum is 5 rems.
- Dragging a child below half its minimum hides it (a `hide` operation); dragging the line back shows it.
- A component registered with `register_empty` can say it is empty right now; a container gives an empty child no room.

## Props and titles

- `register_with_props::<P, V>` registers a component whose view is created from typed props `P` (with `Default` for every value) and told new props through `PropsView::set_props`. Props that cannot be read are logged and the defaults are used.
- `set_props(node, json)` is an operation, recorded and saved like the others.
- `register_title::<V>` makes a tab show the title (and optional icon) that the view gives through the `Titled` trait, instead of the node ID.

## Placement order

`place_at`, `add_at`, `move_to`, and `Placement` take a `yard_layout::Position`: `First`, `Last`, `Index(n)`, `Before(node)`, `After(node)`. So an extension can put its item before another extension's without knowing how many there are.

## Contexts and item slots

- `provide::<M>(component, create)` gives a model from each node of that component to everything under it; a view asks with `yard_shell::context::<M>(cx, node)`. `provide_window` gives one to the whole window. `require_context::<M>(component)` refuses a placement or move where no such model is above.
- `item_slot::<M: Items>(node, slot)` repeats the slot's nodes once per item of a model, for example once per open document. Each copy gets its item as context (`yard_shell::item(cx, node)`). Items come and go without layout operations.
- `item_tabs::<M: ItemTabs>(node)` makes a `yard.tabs` node show one tab per item, with close buttons and a `+` button that ask the model.

## Named layouts

`named_layout(name, |layout| ...)` registers a list of operations over the default layout, named `<extension>.<something>`. `show_layout(window, name)` switches the window to it; nodes with the same ID keep their views, and each named layout has its own user layer and file (`data/layouts/<name>.json`). The default is `yard.default`.

## Seeing the tree

`examples/layout_inspector` shows the live tree beside any `layout_tour` case: each node with its component, extension, props, whether it is hidden, and whether the default, a named layout, the user layer, or an item copy put it there. It uses `yard_shell::inspect` and `yard_shell::observe_layout`. To run it, wire it into the dev build (see [[Test|How-to-Test]]) and use:

```sh
YARD_HOME=$(mktemp -d) LAYOUT_INSPECTOR=1 LAYOUT_TOUR=user-layer cargo run dev
```
