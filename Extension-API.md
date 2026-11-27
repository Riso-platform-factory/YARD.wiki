# Extension API

This reference lists the public `yard_shell` handle methods, free functions, traits, and supporting types available to extensions. Run `cargo doc -p yard_shell --open` for full Rustdoc signatures.

All `Extension` methods take `&self` and `cx: &mut gpui::App` (and `window: &mut gpui::Window` when acting on a window). IDs are lowercase ASCII slugs; component IDs have the form `<extension>.<component>`.

## `yard_shell::Extension`

| Group | Method | Purpose |
|---|---|---|
| Lifecycle | `Extension::new(cx, name) -> Option<Extension>` | Creates a handle (startup only); rejects `yard`, `extensions`, invalid slugs, or duplicates |
| Components | `register(cx, component, slots, create)` | Registers a component with slot names and a view factory |
| | `register_with_props::<P, V>(cx, component, slots, create)` | Registers a component whose view receives typed `P: Default + DeserializeOwned + Serialize` |
| | `register_title::<V: Titled>(cx, component)` | Uses view `title` and `icon` on `yard.tabs` tabs |
| | `register_state::<V: NodeState>(cx, component)` | Enables `state.json` persistence for the component |
| | `register_empty::<V: Emptiable>(cx, component)` | Lets containers collapse the node when `is_empty` is `true` |
| | `size_hints(cx, component, SizeHints)` | Sets `min` and optional `preferred` size in rems |
| | `require(cx, component)` | Prevents hiding or removing nodes of this component and its ancestors |
| | `slot_for_one(cx, component, slot)` | Restricts `slot` to at most one child node |
| Startup placement | `place_root(cx, node, component)` | Places the single root inside `body.children` |
| | `place_root_with_props(cx, node, component, props)` | Places the root with initial serialized props |
| | `place(cx, node, component, parent, slot)` | Places a node at the end of `parent.slot` |
| | `place_at(cx, node, component, parent, slot, at: Position)` | Places a node at `First`, `Last`, `Index(n)`, `Before(id)`, or `After(id)` |
| | `place_with_props(cx, node, component, parent, slot, props)` | Places a node with props |
| | `place_with(cx, node, component, parent, slot, Placement)` | Places a node with both `Placement { props, at }` |
| Runtime layout | `add(window, cx, node, component, parent, slot)` | Adds a node at runtime and creates its view |
| | `add_at`, `add_with_props`, `add_with` | Runtime variants taking `Position`, props, or `Placement` |
| | `remove(cx, node)` | Removes a non-root node and its subtree |
| | `move_node(cx, node, parent, slot, index)` | Moves a node and subtree to `index` |
| | `move_to(cx, node, parent, slot, at: Position)` | Moves a node and subtree to `Position` |
| | `set_hidden(cx, node, hidden)` | Hides or shows a non-root node while keeping its view |
| | `set_props(cx, node, props)` | Merges or clears keys on a node's props and notifies `PropsView` |
| | `set_zoomed(cx, node)` | Zooms a shown non-root node to fill `body` |
| | `zoom_out(cx)` | Restores the unzoomed layout |
| | `reset_layout(window, cx)` | Drops the user layer and reverts to the default tree |
| | `named_layout(cx, name, \|&mut NamedLayout\| ...)` | Registers a named overlay (`<extension>.<name>`) over the default tree |
| | `show_layout(window, cx, name)` | Switches the window to a registered named layout (or `yard.default`) |
| Context & items | `provide::<M>(cx, component, create)` | Provides `Entity<M>` from each node of `component` to descendants |
| | `provide_window::<M>(cx, model)` | Provides `Entity<M>` to the whole window |
| | `require_context::<M>(cx, component)` | Rejects placing or moving `component` without an ancestor `M` |
| | `item_slot::<M: Items>(cx, node, slot)` | Repeats `slot` children once per key returned by `M::items` |
| | `item_tabs::<M: ItemTabs>(cx, node)` | Binds a `yard.tabs` node to `M` with close and `+` tab actions |
| Keys & actions | `bind_keys(cx, &[(keys, Box<dyn Action>, context)])` | Registers default keybindings; invalid entries log `ERROR` and skip |
| | `on_action::<A>(cx, \|&A, &mut Window, &mut App\| ...)` | Registers a window-wide handler for an action in `<extension>::*` |
| Window frame | `show_toast(toast: yard_ui::Toast, window, cx)` | Shows a toast on `window` |
| | `hide_toast(window, cx)` | Dismisses the active toast on `window` |
| | `toggle_modal::<V: yard_ui::ModalView>(window, cx, build)` | Opens or closes modal `V` on `window` |
| | `hide_modal(window, cx)` | Closes any open modal on `window` |
| | `prompt(Prompt, window, cx, on_answer)` | Shows a native OS prompt and passes `Option<usize>` to `on_answer` |
| File dialogs | `choose_paths(gpui::PathPromptOptions, cx, on_paths)` | Shows the system's open dialog and passes `Option<Vec<PathBuf>>` to `on_paths` |
| | `choose_new_path(&directory, suggested_name, cx, on_path)` | Shows the system's save dialog in `directory` and passes `Option<PathBuf>` to `on_path`; nothing is written |
| Notifications | `show_notification(gpui::SystemNotification, cx)` | Posts to the system's notification centre, or replaces this extension's notification with the same tag |
| | `dismiss_notification(tag, cx)` | Takes back this extension's notification with that tag |
| | `on_notification_response(cx, \|gpui::SystemNotificationResponse, &mut App\| ...)` | Registers the single handler for clicks on this extension's notifications (body: `action_id` is `None`; a button: its id) |
| Settings, store, URLs | `register_settings::<T: yard_settings::Settings>(cx)` | Registers a settings section whose `KEY` equals the extension name |
| | `stored(cx, key) -> Option<serde_json::Value>` | Reads a value from `store/<extension>.json` |
| | `store(cx, key, value)` | Saves a value to `store/<extension>.json` |
| | `unstore(cx, key)` | Deletes a key from `store/<extension>.json` |
| | `on_open_url(cx, \|url: &str, &mut App\| ...)` | Registers the single deep-link handler for `<scheme>://<extension>/...` |

## Free functions in `yard_shell`

| Function | Purpose |
|---|---|
| `focused_node(window, cx) -> Option<NodeId>` | Innermost shown node currently holding keyboard focus |
| `focus_handle(cx, node) -> Option<FocusHandle>` | Focus handle for a shown node |
| `node_bounds(cx, node) -> Option<Bounds<Pixels>>` | Last painted bounds of `node` |
| `context::<M>(cx, node) -> Option<Entity<M>>` | Nearest ancestor `Entity<M>`, or the window-level context |
| `item(cx, node) -> Option<SharedString>` | Item key for an `item_slot` copy node |
| `state_changed(cx)` | Marks node/view state dirty so `state.json` saves after debounce |
| `is_hidden(cx, node)`, `is_empty(cx, node)` | Node visibility and emptiness flags |
| `zoomed(cx) -> Option<String>` | Currently zoomed node ID |
| `selected_tab(cx, tabs) -> Option<NodeId>` | Selected child ID in a `yard.tabs` node |
| `shown_layout(cx, window) -> SharedString` | Active layout name (`yard.default` or `<extension>.<name>`) |
| `user_layer_len(cx)`, `window_user_layer_len(window, cx)` | Number of recorded user-layer operations |
| `has_toast(window, cx)`, `has_modal(window, cx)` | Whether `window` displays a toast or modal |
| `inspect(cx) -> Vec<NodeInfo>`, `observe_layout(cx, f)` | Inspects the body layout tree and subscribes to layout changes |

## Traits and helper types

| Item | Methods / Fields | Used with |
|---|---|---|
| `Slots` | `nodes(&self, slot) -> Vec<NodeId>`, `views(&self, slot) -> Vec<AnyView>` | Component `create` callbacks |
| `PropsView<P>` | `set_props(&mut self, props: P, cx)` | `register_with_props` |
| `Titled` | `title(&self, cx) -> SharedString`, `icon(&self, cx) -> Option<IconName>` | `register_title` |
| `NodeState` | `save_state(&self, cx) -> Value`, `restore_state(&mut self, Value, window, cx)` | `register_state` |
| `Emptiable` | `is_empty(&self, cx) -> bool` | `register_empty` |
| `Items` | `items(&self) -> Vec<SharedString>` | `item_slot` |
| `ItemTabs: Items` | `close_item(&mut self, key, window, cx)`, `new_item(&mut self, window, cx)` | `item_tabs` |
| `Prompt` | `Prompt::new(level, message, &[buttons])`, `.detail(text)` | `ext.prompt` |
| `SizeHints` | `min: Size<Rems>`, `preferred: Size<Option<Rems>>` | `ext.size_hints` |
| `yard_layout::Position` | `Last`, `First`, `Index(usize)`, `Before(NodeId)`, `After(NodeId)` | `place_at`, `add_at`, `move_to`, `Placement` |
