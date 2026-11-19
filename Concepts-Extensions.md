# Extensions

This page explains what an extension is, how the app loads it, and what it may and may not do. The method list is in [[Extension API|Reference-Extension-API]]; a step-by-step guide is in [[Write an extension|How-to-Write-an-Extension]].

## What an extension is

- A Rust crate with one function: `pub fn init(cx: &mut gpui::App, ext: &yard_shell::Extension)`.
- Listed by name in the app's **composition root**, `app/yard/src/main.rs`:

```rust
startup::run(
    yard_product::Product { /* from build.rs */ },
    &[("command_palette", command_palette::init)],
    menus::menus,
);
```

- Compiled into the app. **There is no runtime loading**, and no way yet to switch a compiled-in extension off without a rebuild (planned: `extension-toggle`, see [[Roadmap]]).
- An extension may depend on another extension's crate and use its types.

Bundled extensions live in `extensions/` (today: `command_palette`). They have stages, tests, and logging like the engines. Test extensions live in `examples/`; they are never shipped and have no stage.

## The name is a namespace

The name the composition root gives (`"command_palette"`) is the extension's namespace. The handle checks it everywhere:

| Thing | Rule |
|---|---|
| Extension name | A slug: lowercase ASCII letter first, then lowercase letters, digits, `-`, `_`. `yard` is reserved for the shell. A name used twice is refused |
| Component IDs | `<extension>.<component>`, two slugs. An extension registers only its own; it may place its own or the shell's (`yard.row`, `yard.column`, `yard.tabs`, `yard.toggle`) |
| Actions handled with `on_action` | Must be in the extension's namespace: `command_palette::Toggle` |
| Settings section | Its key must be the extension's name |
| Named layouts | Named `<extension>.<something>` |
| Store | Each extension sees only its own values |
| URLs | `<scheme>://<extension>/...` goes to that extension's handler only |

A refusal is logged (an `ERROR` for a programming mistake such as a wrong namespace, an `INFO` for a rule a user action broke) and nothing changes.

## What the handle can do

| Area | Methods | Page |
|---|---|---|
| Components | `register`, `register_with_props`, `register_title`, `register_state`, `register_empty`, `size_hints`, `require`, `slot_for_one` | [[Layout tree|Concepts-Layout-Tree]] |
| Placing nodes at startup | `place_root`, `place`, `place_at`, `place_with`, `place_with_props`, `place_root_with_props` | [[Layout tree|Concepts-Layout-Tree]] |
| Changing the layout while running | `add*`, `remove`, `move_node`, `move_to`, `set_hidden`, `set_props`, `set_zoomed`, `zoom_out`, `reset_layout`, `named_layout`, `show_layout` | [[Layout tree|Concepts-Layout-Tree]] |
| Models shared down the tree | `provide`, `provide_window`, `require_context`, `item_slot`, `item_tabs` | [[Layout tree|Concepts-Layout-Tree]] |
| Keys and actions | `bind_keys`, `on_action` | [[Actions and keys|Reference-Actions-and-Keys]] |
| Window frame | `show_toast`, `hide_toast`, `toggle_modal`, `hide_modal`, `prompt` | [[Window frame|Concepts-Window-Frame]] |
| Settings | `register_settings` | [[Settings|Reference-Settings]] |
| Stored values | `stored`, `store`, `unstore` | [[State|Concepts-State]] |
| URLs | `on_open_url` | [[Deep links|How-to-Deep-Links]] |

## Startup, and where an extension runs

```mermaid
sequenceDiagram
  participant Main as main.rs
  participant Startup as startup::run
  participant Engines
  participant Ext as each extension
  participant Win as window
  Main->>Startup: product, extensions, menus
  Startup->>Engines: yard_log::start (trace prints from here)
  Startup->>Engines: Paths::from_env, open log files
  Note over Startup,Engines: app-init: settings init + load + watch,<br/>theme, user themes, shell files,<br/>default keys, quit handling
  Startup->>Ext: extensions-load: init(cx, ext) in list order,<br/>each in extension-init{extension}
  Startup->>Engines: hand over URLs that arrived early
  Startup->>Engines: user keymap (load + watch), menus
  Startup->>Win: open the saved session's windows,<br/>or one window (window-open)
  Startup->>Engines: start the update check (if update_url)
```

So inside `init`, an extension declares things (components, placements, keys, settings, handlers). The views are created later, when the window opens. Extensions run in the order of the list; a placement before or after another extension's node uses `place_at` with a `Position`.

## What an extension never does

- Draw inside another extension's component. It only places its own nodes, possibly in another component's slots.
- Draw the window's frame. It puts items in the title bar's and status bar's slots; the shell draws the bars.
- Depend on Zed's GPL crates. It uses `yard_ui`.
- Write a color, font family, or pixel font size in a view. Colors come from `yard_ui::palette` and the UI kit's `TextColor`; sizes are rem-based.
- Build a path to the app's files. Settings, state, and the store are reached through the handle.
