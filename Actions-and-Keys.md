# Actions and Keys

<!-- tour-gif -->
<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/keys_tour.gif" alt="Keys tour: Press the window shortcut twice and watch both cards receive the ping" width="960" /></p>
<p><sub><code>KEYS_TOUR=all cargo run -p yard dev</code>: Press the window shortcut twice and watch both cards receive the ping.</sub></p>
<!-- /tour-gif -->

This reference lists every built-in GPUI action, default keybinding, key context, and user keymap rule defined in `yard_shell`, `yard_ui`, and `command_palette`.

## Built-in actions

| Action | macOS default | Other OS default (in code) | Context | Effect |
|---|---|---|---|---|
| `yard::ToggleZoom` | `shift-escape` | `shift-escape` | `Shell` | Zooms or unzooms the focused node; a zoomed node is a card with a **Zoom Out** button at the end of its tab bar, or in a strip with its title |
| `yard::Hide` | none | none | `Shell` | Hides the focused node; the focus moves to the node beside it, so pressing it again hides that one too |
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

A two-key shortcut waits for its second key until another key is pressed or the focus moves; a visible status bar shows the keys pressed so far.

## Window regions

| Action | macOS | Windows and Linux |
|---|---|---|
| `yard::ToggleLeftSideBar` | `cmd-b` | `ctrl-b` |
| `yard::ToggleRightSideBar` | `cmd-alt-b` | `ctrl-alt-b` |
| `yard::FocusNextRegion` / `FocusPreviousRegion` | `f6` / `shift-f6` | `f6` / `shift-f6` |

See [[Window regions|Window-Regions]].

## Keyboard navigation

- **Tab and Shift+Tab** reach every enabled control on every system: buttons, icon buttons, switches, dropdowns, and text inputs. Disabled controls are skipped, and the order is the order on screen.
- **A focus ring** in the theme's `border_focused` color shows after keyboard use only, and never changes a control's size.
  A `TextInput` or `TextArea` inside `TextField::frame(focused, cx)` shows its focus once, by the frame's border: pass `focused` for the field's own editor, and an input in popup content under the frame keeps its own ring.
- **Space and Enter** activate the focused control.
- **Modals** keep the focus inside them, and give it back to what had it when they close.
- **An open dropdown menu:** Space chooses, Home and End jump, and Tab, Shift+Tab, or Escape close it.
- **Tab bars and lists** (with an id) are one stop each. The arrows, Home, and End move inside them, and a tab bar selects as it moves.
- **In a `Toolbar`** (and the status bar), each control is a stop, and Left and Right also move between them.

See `docs/src/development/keyboard-navigation.md`.

`yard_ui::bind_text_input_keys` binds standard single-line editing, selection, clipboard, and undo/redo shortcuts in the `TextInput` context. `yard_ui::bind_text_area_keys`, called by `yard_app` at startup, binds the multi-line keys in the `TextArea` context: `enter` for a new line, `cmd-enter`/`ctrl-enter` to confirm, row, page, and text movement, word deletion, clipboard, and undo/redo (table in `docs/src/development/text-area.md`).

Undo and Redo are one pair of commands for the whole application, `yard::Undo` and `yard::Redo` (`cmd-z` and `cmd-shift-z` on macOS; `ctrl-z`, `ctrl-y`, and `ctrl-shift-z` elsewhere), used by the Edit menu, the keys, and the text controls' context menu. A focused text input or text area handles them with its own history. The old names `text_input::Undo`, `text_area::Undo`, and their Redo still work in a user's keymap.

![The command palette listing shell actions and key hints](images/palette.png)

## Key contexts

| Context | Owner |
|---|---|
| `Shell` | Root view of each window |
| `ModalLayer` | Active modal overlay |
| `CommandPalette` | Open command palette modal |
| `TextInput` | Focused `yard_ui::TextInput` |
| `TextArea` | Focused `yard_ui::TextArea` |
| `NumberField` | Focused `yard_ui::NumberField`: `up`/`down` step, `pageup`/`pagedown` take a large step (bound at startup) |
| `YardDateSegments`, `YardTimeSegments`, `YardDateTrigger`, `YardDateCalendar` | The date, time, and range pickers: segment `left`/`right`/`up`/`down`/`enter`/`escape`; the trigger opens on `enter`, `space`, `down`; the calendar moves with arrows, `home`/`end`, `pageup`/`pagedown` (with `shift`, by year), chooses with `enter`/`space`, closes with `escape`, and `tab` reaches Apply in a range (bound at startup) |
| `<extension>` | Set via `.key_context("<name>")` on a view element tracking `yard_shell::focus_handle(cx, &node)` |

## Keyboard layouts

Default shortcuts are written for the US layout and built with key equivalents, as Zed's are, so they follow the current layout:
- **macOS:** shortcuts follow Apple's key-equivalent table, and the menus show them as the layout labels them.
- **Windows:** digits and punctuation fire from their US position, and letters follow the layout.
- **Linux:** GPUI has no layout mapper yet, so shortcuts match the typed character.

When the layout changes, every binding is rebuilt in this order: shell, UI kit, extensions, bindings installed directly through GPUI, then the user's. The menus are set again if their shortcuts changed. In `keymap.json`, a section with `"use_key_equivalents": true` is mapped like the defaults; otherwise user bindings are taken as written.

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

Invalid entries log a `WARN` and are skipped. A file that cannot be read, is not valid JSON, or is not an array keeps the last shortcuts loaded from it (at startup, only the defaults). One warning toast says what was wrong and closes when the file is right.

**Changing shortcuts from the app.** `yard_keymap::shortcuts(cx)` lists every action with its keys in effect, their source (shell, UI kit, extension, or user), their conflicts, and the defaults a user `unbind` removed. `yard_keymap::change_shortcut(cx, path, change)` applies a `ShortcutChange` (`Set`, `Remove`, or `Restore`) to `keymap.json`: a changed default gets an `unbind` with its own keys (and its `use_key_equivalents`), a user binding is edited in place, and the file keeps its sections, order, contexts, and unknown keys. It returns `Written` or `Unchanged`, or refuses with `Unreadable` (the file is left untouched), `Changed` (edited again while being written), `NeedsInput` (the action needs an input), or `Write`. The change takes effect through the same reload as an edit by hand.
