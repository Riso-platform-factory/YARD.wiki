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
| `yard::FocusNext` | `tab` | `tab` | `Shell` | Moves the focus to the next control, in screen order; inside a modal, wraps within it |
| `yard::FocusPrevious` | `shift-tab` | `shift-tab` | `Shell` | Moves the focus to the previous control |
| `yard::NewWindow` | `cmd-shift-n` | `ctrl-shift-n` | `Shell` | Opens a new window with the default layout |
| `yard::Dismiss` | `escape` | `escape` | `ModalLayer` | Closes the active modal |
| `yard::Quit` | `cmd-q` | `ctrl-q` | global (`None`) | Quits the application |
| `yard::CloseWindow` | `cmd-shift-w` | `ctrl-shift-w` | `Shell` | Closes the window, through its close guards |
| `yard::Minimize` | `cmd-m` | none | `Shell` | Minimizes the window |
| `yard::Zoom` | none | none | `Shell` | Zooms the window |
| `yard::HideApp`, `yard::HideOthers`, `yard::ShowAll` | `cmd-h`, `alt-cmd-h`, none | macOS only | global | Hide this app, hide the others, show all |
| `command_palette::Toggle` | `cmd-shift-p` | `ctrl-shift-p` | `Shell` | Opens or closes the command palette |
| `command_palette::SelectNext` | `down` | `down` | `CommandPalette` | Moves selection down in the palette |
| `command_palette::SelectPrevious` | `up` | `up` | `CommandPalette` | Moves selection up in the palette |

## Workbench actions

Only in an application that turns on the [[Workbench]] (being replaced by #54 `window-bars`):

| Action | macOS | Windows and Linux |
|---|---|---|
| `yard::TogglePrimarySideBar` | `cmd-b` | `ctrl-b` |
| `yard::ToggleSecondarySideBar` | `cmd-alt-b` | `ctrl-alt-b` |
| `yard::TogglePanel` | `cmd-j` | `ctrl-j` |
| `yard::FocusNextPart` / `FocusPreviousPart` | `f6` / `shift-f6` | `f6` / `shift-f6` |
| `yard::ToggleActivityBar`, `FocusActivityBar`, `FocusPrimarySideBar`, `FocusEditorArea`, `FocusPanel`, `FocusSecondarySideBar` | command palette | command palette |

## Keyboard navigation

- **Tab and Shift+Tab** reach every enabled control on every system: buttons, icon buttons, switches, dropdowns, and text inputs. Disabled controls are skipped, and the order is the order on screen.
- **A focus ring** in the theme's `border_focused` color shows after keyboard use only, and never changes a control's size.
- **Space and Enter** activate the focused control.
- **Modals** keep the focus inside them, and give it back to what had it when they close.
- **An open dropdown menu:** Space chooses, Home and End jump, and Tab, Shift+Tab, or Escape close it.
- **Tab bars and lists** (with an id) are one stop each. The arrows, Home, and End move inside them, and a tab bar selects as it moves.
- **In a `Toolbar`** (and the status bar), each control is a stop, and Left and Right also move between them.

See `docs/src/development/keyboard-navigation.md`.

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
