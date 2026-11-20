# Actions and Keys

This reference lists every built-in GPUI action, default keybinding, key context, and user keymap rule defined in `yard_shell`, `yard_ui`, and `command_palette`.

## Built-in actions

| Action | macOS default | Other OS default (in code) | Context | Effect |
|---|---|---|---|---|
| `yard::ToggleZoom` | `shift-escape` | `shift-escape` | `Shell` | Zooms or unzooms the focused node |
| `yard::Hide` | none | none | `Shell` | Hides the focused node |
| `yard::SelectNextTab` | `cmd-}`, `alt-cmd-right` | `ctrl-pagedown` | `Shell` | Selects next tab in the focused node's tab bar |
| `yard::SelectPreviousTab` | `cmd-{`, `alt-cmd-left` | `ctrl-pageup` | `Shell` | Selects previous tab |
| `yard::FocusLeft` | `cmd-k cmd-left` | `ctrl-k ctrl-left` | `Shell` | Focuses nearest shown node to the left |
| `yard::FocusRight` | `cmd-k cmd-right` | `ctrl-k ctrl-right` | `Shell` | Focuses nearest shown node to the right |
| `yard::FocusUp` | `cmd-k cmd-up` | `ctrl-k ctrl-up` | `Shell` | Focuses nearest shown node above |
| `yard::FocusDown` | `cmd-k cmd-down` | `ctrl-k ctrl-down` | `Shell` | Focuses nearest shown node below |
| `yard::NewWindow` | `cmd-shift-n` | `ctrl-shift-n` | `Shell` | Opens a new window with the default layout |
| `yard::Dismiss` | `escape` | `escape` | `ModalLayer` | Closes the active modal |
| `yard::Quit` | `cmd-q` | `ctrl-q` | global (`None`) | Quits the application |
| `command_palette::Toggle` | `cmd-shift-p` | `ctrl-shift-p` | `Shell` | Opens or closes the command palette |
| `command_palette::SelectNext` | `down` | `down` | `CommandPalette` | Moves selection down in the palette |
| `command_palette::SelectPrevious` | `up` | `up` | `CommandPalette` | Moves selection up in the palette |

`yard_ui::bind_text_input_keys` binds standard single-line editing, selection, clipboard, and undo/redo shortcuts in the `TextInput` context.

![The command palette listing shell actions and key hints](images/palette.png)

## Key contexts

| Context | Owner |
|---|---|
| `Shell` | Root view of each window |
| `ModalLayer` | Active modal overlay |
| `CommandPalette` | Open command palette modal |
| `TextInput` | Focused `yard_ui::TextInput` |
| `<extension>` | Set via `.key_context("<name>")` on a view element tracking `yard_shell::focus_handle(cx, &node)` |

## User keymap (`config/keymap.json`)

`yard_keymap` loads `config/keymap.json` (a JSON array in Zed's format) after defaults and reloads it every second when changed:

```json
[
  { "context": "Shell", "bindings": { "cmd-shift-z": "yard::ToggleZoom", "shift-escape": null } },
  { "bindings": { "cmd-alt-q": ["zed::Unbind", "yard::Quit"] } }
]
```

| Binding value | Effect |
|---|---|
| `"action::Name"` | Binds keys to an action with no input |
| `["action::Name", { ... }]` | Binds keys to an action with JSON input |
| `null` | Disables keys in that context (`NoAction`) |
| `["zed::Unbind", "action::Name"]` | Removes that action's binding for those keys |
