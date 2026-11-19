# Actions and Keys

This page lists every action YARD itself defines, its default keys on macOS (and elsewhere, from the code), its key context, and how to declare, bind, and rebind actions. Concepts are in [[Settings, theme, keymap|Concepts-Settings-Theme-Keymap]].

## The shell's actions

| Action | macOS keys | Other OS keys (not run yet) | Context | What it does |
|---|---|---|---|---|
| `yard::ToggleZoom` | `shift-escape` | `shift-escape` | `Shell` | Zoom the focused node to fill the body, or zoom out |
| `yard::Hide` | none | none | | Hide the focused node |
| `yard::SelectNextTab` | `cmd-}`, `alt-cmd-right` | `ctrl-pagedown` | `Shell` | Next tab of the focused node's tabs container (wraps) |
| `yard::SelectPreviousTab` | `cmd-{`, `alt-cmd-left` | `ctrl-pageup` | `Shell` | Previous tab (wraps) |
| `yard::FocusLeft` | `cmd-k cmd-left` | `ctrl-k ctrl-left` | `Shell` | Move the focus to the shown node on the left, by place on screen |
| `yard::FocusRight` | `cmd-k cmd-right` | `ctrl-k ctrl-right` | `Shell` | ... on the right |
| `yard::FocusUp` | `cmd-k cmd-up` | `ctrl-k ctrl-up` | `Shell` | ... above |
| `yard::FocusDown` | `cmd-k cmd-down` | `ctrl-k ctrl-down` | `Shell` | ... below |
| `yard::NewWindow` | `cmd-shift-n` | `ctrl-shift-n` | `Shell` | Open another window with the default layout |
| `yard::Quit` | `cmd-q` | `ctrl-q` | any | Quit the app |
| `yard::Dismiss` | `escape` | `escape` | `ModalLayer` | Close the open modal |

These are Zed's keys for the same commands. An action that cannot apply (nothing focused, no tabs container) is refused and logged at `INFO`.

## Bundled extensions' actions

| Action | macOS keys | Context | What it does |
|---|---|---|---|
| `command_palette::Toggle` | `cmd-shift-p` (`ctrl-shift-p` elsewhere) | `Shell` | Open or close the command palette |
| `command_palette::SelectNext`, `SelectPrevious` | `down`, `up` | `CommandPalette` | Move in the palette's list |

The text input binds its editing keys in the context `TextInput`.

## Key contexts

| Context | Set by |
|---|---|
| `Shell` | The shell's root view of every window |
| `ModalLayer` | The modal layer while a modal is open |
| `CommandPalette` | The palette |
| `TextInput` | A focused text input |
| your own | Set with `.key_context("hello")` on your view's element |

## The command palette

`cmd-shift-p` lists every action available where the focus is, by a readable name (`yard::ToggleZoom` shows as `yard: toggle zoom`) and with its keys. Typing narrows the list; `up`/`down` move; `enter` runs the action on what had the focus before the palette opened.

![The palette with the shell's actions](images/palette.png)

## Declaring and binding your own

```rust
gpui::actions!(hello, [Greet, Refresh]);

pub fn init(cx: &mut gpui::App, ext: &yard_shell::Extension) {
    ext.bind_keys(cx, &[
        ("ctrl-alt-g", Box::new(Greet), "Shell"),      // anywhere in the window
        ("ctrl-alt-r", Box::new(Refresh), "hello"),    // only while a hello view has the focus
    ]);
    // Window-wide handler (the action must be in the namespace "hello"):
    ext.on_action::<Greet>(cx, |_, window, cx| { /* ... */ });
}
```

- The action's namespace is the first argument of `actions!`; for `on_action` it must equal the extension's name.
- To handle an action only while one of your views has the focus, track the node's focus handle on the view's element and add the handler there:

```rust
if let Some(handle) = yard_shell::focus_handle(cx, &self.node) {
    element = element
        .track_focus(&handle)
        .key_context("hello")
        .on_action(cx.listener(|this, _: &Refresh, _, cx| { this.refresh(cx); }));
}
```

- An invalid key string or context is an `ERROR` in `keys-bind{extension, count}` and that binding is skipped.

## The user's keymap file

`config/keymap.json`, in Zed's format, loaded after every default and reloaded when it changes:

```json
[
  { "context": "Shell", "bindings": { "cmd-shift-z": "yard::ToggleZoom" } },
  { "context": "Shell", "bindings": { "shift-escape": null } },
  { "bindings": { "cmd-alt-q": ["zed::Unbind", "yard::Quit"] } }
]
```

| Entry | Effect |
|---|---|
| `"keys": "action::Name"` | Adds a binding; for the same keys and context it replaces the default |
| `"keys": ["action::Name", { ... }]` | An action with input |
| `"keys": null` | Disables those keys in that context |
| `"keys": ["zed::Unbind", "action::Name"]` | Removes that action's default binding for those keys |

A section without `context` applies everywhere. An entry that cannot be read is a `WARN` naming it; the rest loads.
