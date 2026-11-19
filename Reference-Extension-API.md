# Extension API

This page lists the public API an extension uses: the methods of `yard_shell::Extension`, grouped by area, and the free functions and traits of `yard_shell` that views call. Each line gives the purpose; read the doc comments in `crates/yard_shell/src/shell.rs` (and `prompt.rs`) for details. There is no published rustdoc yet ([platform roadmap](Roadmap) #12); `cargo doc -p yard_shell --open` builds it locally.

All methods take `&self`. Most take `cx: &mut gpui::App`; the ones that act on a window also take `window: &mut gpui::Window`. IDs are `&str` slugs; a component ID is `<extension>.<component>`.

## The handle

| Method | Purpose |
|---|---|
| `Extension::new(cx, name) -> Option<Extension>` | Creates a handle. **Called only by the startup**; refuses `yard`, an invalid slug, or a name already used |
| `Clone` | Handles are cheap to clone; keep one in a view to call the handle later |

## Components

| Method | Purpose |
|---|---|
| `register(cx, component, slots, create)` | Registers a component with its slot names. `create(&NodeId, Slots, &mut Window, &mut App) -> AnyView` |
| `register_with_props::<P, V>(cx, component, slots, create)` | Registers a component whose view is created from typed props `P` and told new props (`V: PropsView<P>`) |
| `register_title::<V: Titled>(cx, component)` | Tabs show the title and icon the view gives |
| `register_state::<V: NodeState>(cx, component)` | The view's state is saved and restored |
| `register_empty::<V: Emptiable>(cx, component)` | The view can say it is empty; containers then give it no room |
| `size_hints(cx, component, SizeHints { min, preferred })` | Minimum and preferred size in rems |
| `require(cx, component)` | Its nodes, and the nodes above them, cannot be hidden or removed |
| `slot_for_one(cx, component, slot)` | That slot holds at most one node |

## Placing nodes (in `init`, the default layout)

| Method | Purpose |
|---|---|
| `place_root(cx, node, component)` | Places the root of the body |
| `place_root_with_props(cx, node, component, props)` | The same, with props |
| `place(cx, node, component, parent, slot)` | Places a node at the end of a parent's slot |
| `place_at(cx, node, component, parent, slot, at: Position)` | At a position: `First`, `Last`, `Index(n)`, `Before(id)`, `After(id)` |
| `place_with_props(cx, node, component, parent, slot, props)` | With props (any `Serialize`) |
| `place_with(cx, node, component, parent, slot, Placement { props, at })` | With both |

## Changing the layout while running

| Method | Purpose |
|---|---|
| `add(window, cx, node, component, parent, slot)` | Adds a node at the end of a slot and creates its view |
| `add_at`, `add_with_props`, `add_with` | The same with a position, props, or both |
| `remove(cx, node)` | Removes a non-root node and its subtree, dropping their views |
| `move_node(cx, node, parent, slot, index)` | Moves a node with its subtree to an index |
| `move_to(cx, node, parent, slot, at: Position)` | Moves it to a position |
| `set_hidden(cx, node, hidden)` | Hides or shows a node; its view is kept |
| `set_props(cx, node, props)` | Sets or clears keys of a node's props and tells its view |
| `set_zoomed(cx, node)` | Zooms a shown node to fill the body |
| `zoom_out(cx)` | Restores the tree with its views, shares, and tab selection |
| `reset_layout(window, cx)` | Drops the user layer and goes back to the default |
| `named_layout(cx, name, \|layout: &mut NamedLayout\| ...)` | Registers a named layout (`<extension>.<name>`): operations over the default. `NamedLayout` has `add`, `add_with_props`, `remove`, `move_node`, `set_hidden`, `set_props` |
| `show_layout(window, cx, name)` | Shows a named layout with its own saved user layer |

Every change is an operation: checked, logged in `layout-op{op, node, extension}`, recorded in the user layer, and saved.

## Models down the tree

| Method | Purpose |
|---|---|
| `provide::<M>(cx, component, create)` | Each node of that component gives a model `Entity<M>` to its descendants |
| `provide_window::<M>(cx, model)` | Gives a model to the whole window |
| `require_context::<M>(cx, component)` | Requires a model `M` above each node of that component |
| `item_slot::<M: Items>(cx, node, slot)` | The slot repeats its nodes once per item of `M` |
| `item_tabs::<M: ItemTabs>(cx, node)` | A `yard.tabs` node shows one tab per item, with close and add buttons |

## Keys and actions

| Method | Purpose |
|---|---|
| `bind_keys(cx, &[(keys, Box<dyn Action>, context)])` | Binds default keys in key contexts. A bad binding is an `ERROR` and is skipped |
| `on_action::<A>(cx, \|&A, &mut Window, &mut App\| ...)` | Handles an action for the whole window. `A` must be in the extension's namespace |

## Window frame

| Method | Purpose |
|---|---|
| `show_toast(toast: yard_ui::Toast, window, cx)` | Shows a toast in this window |
| `hide_toast(window, cx)` | Closes the toast, if any |
| `toggle_modal::<V: yard_ui::ModalView>(window, cx, build)` | Opens a modal of type `V`, or closes it if one is open |
| `hide_modal(window, cx)` | Closes the open modal, if any |
| `prompt(Prompt, window, cx, on_answer)` | Asks a question drawn by the OS; `on_answer(Option<usize>, &mut App)` |

`Prompt::new(level: gpui::PromptLevel, message, &[buttons])` and `.detail(text)` build the question.

## Settings, store, URLs

| Method | Purpose |
|---|---|
| `register_settings::<T: yard_settings::Settings>(cx)` | Registers a section whose `KEY` is the extension's name |
| `stored(cx, key) -> Option<serde_json::Value>` | Reads one of this extension's stored values |
| `store(cx, key, value)` | Sets a value and schedules a save |
| `unstore(cx, key)` | Removes a value |
| `on_open_url(cx, \|url: &str, &mut App\| ...)` | Handles `<scheme>://<extension>/...` URLs. Once per extension |

## Free functions views call

| Function | Purpose |
|---|---|
| `focused_node(window, cx) -> Option<NodeId>` | The innermost shown node holding the keyboard focus |
| `focus_handle(cx, node) -> Option<FocusHandle>` | A shown node's focus handle (track it to receive its actions) |
| `node_bounds(cx, node)` | A node's last drawn bounds |
| `context::<M>(cx, node) -> Option<Entity<M>>` | The nearest model `M` above the node, or the window's |
| `item(cx, node) -> Option<SharedString>` | The item key of an item-slot copy |
| `state_changed(cx)` | The calling view's state changed: save soon |
| `is_hidden(cx, node)`, `is_empty(cx, node)` | A node's flags |
| `zoomed(cx)`, `selected_tab(cx, tabs)`, `shown_layout(cx, window)` | Current zoom, tab, and named layout |
| `user_layer_len(cx)`, `window_user_layer_len(window, cx)` | How many operations the user layer holds |
| `has_toast(window, cx)`, `has_modal(window, cx)` | Whether the window shows one |
| `inspect(cx) -> Vec<NodeInfo>`, `observe_layout(cx, f)` | Read the tree and follow its changes (tools such as the inspector) |

The startup uses the rest (`new_shell`, `set_layout_file`, `bind_default_keys`, `set_menus`, `saved_session`, `track_window_bounds`, ...); an extension does not call them.

## Traits a view implements

| Trait | Methods | Used with |
|---|---|---|
| `PropsView<P>` | `set_props(&mut self, props: P, cx)` | `register_with_props` |
| `Titled` | `title(&self, cx) -> SharedString`, `icon(&self, cx) -> Option<yard_ui::IconName>` | `register_title` |
| `NodeState` | `save_state(&self, cx) -> Value`, `restore_state(&mut self, Value, window, cx)` | `register_state` |
| `Emptiable` | `is_empty(&self, cx) -> bool` | `register_empty` |
| `Items` | `items(&self) -> Vec<SharedString>` | `item_slot` |
| `ItemTabs: Items` | `close_item(&mut self, key, window, cx)`, `new_item(&mut self, window, cx)` | `item_tabs` |

## Shell actions

`yard_shell` exports the actions `ToggleZoom`, `Hide`, `SelectNextTab`, `SelectPreviousTab`, `FocusLeft`, `FocusRight`, `FocusUp`, `FocusDown`, `NewWindow`, `Dismiss`, and `Quit` (namespace `yard::`). See [[Actions and keys|Reference-Actions-and-Keys]].

## Types from other crates

`Position` (for `place_at`, `move_to`, `Placement`) and `NodeId` come from `yard_layout`; add `yard_layout = { workspace = true, default-features = false }` to use them. Settings types implement `yard_settings::Settings`. Toasts, modals, and every visual piece come from `yard_ui` ([[UI kit|Reference-UI-Kit]]).
