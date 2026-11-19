# Settings, Theme, and Keymap

This page explains the three things a user configures by editing files: the settings (`settings.json`), the theme (a section of the settings plus theme files), and the keys (`keymap.json`). All three are read at startup and again when the files change, without a restart. Exact keys are in [[Settings|Reference-Settings]] and [[Actions and keys|Reference-Actions-and-Keys]].

## Settings

### Sections

A **section** is a key and a Rust type whose `Default` gives every value. Engines and extensions declare their own; the settings engine does not know what a setting means.

```rust
#[derive(serde::Deserialize, serde::Serialize, Default)]
#[serde(default)]
struct HelloSettings {
    greeting: String,
    size: u32,
}

impl yard_settings::Settings for HelloSettings {
    const KEY: &'static str = "hello";   // must equal the extension's name
}

pub fn init(cx: &mut gpui::App, ext: &yard_shell::Extension) {
    ext.register_settings::<HelloSettings>(cx);
    let greeting = &yard_settings::get::<HelloSettings>(cx).greeting;
    // ...
}
```

- `ext.register_settings::<T>(cx)` registers it; its key must be the extension's name, or it is refused with an `ERROR`. A key registered twice is refused with an `ERROR`.
- Any code reads the value with `yard_settings::get::<T>(cx)`.
- `yard_settings::observe::<T>(cx, |cx| ...)` calls back when that section's content changes. Keep the `Subscription` (or `.detach()` it).

### The file

`settings.json` is in the config directory (`$YARD_HOME/config/settings.json` with a home set). It is one JSON object with one key per section:

```json
{
  "theme": { "mode": "dark", "ui_font_size": 15 },
  "hello": { "greeting": "hi" }
}
```

| Situation | Result |
|---|---|
| No file | Every section has its defaults |
| A value missing | That value keeps its default |
| A section of the wrong shape | That section keeps its defaults (or its last good value), with a `WARN`; the others are not affected |
| The file is not valid JSON | Nothing changes, with a `WARN` |
| A key nothing declared | Left alone |

The file is plain JSON: no comments, no trailing commas (yet).

### Live reload

The file is checked once a second. A section whose content changed gets its new value and tells its observers; a broken edit keeps the last good values. Deleting the file gives every section its defaults.

### Writing a value

```rust
yard_settings::write::<HelloSettings>(cx, "size", serde_json::json!(15));
```

The engine writes the file in one step, keeps the other sections and keys it does not know, and the change then arrives like any edit. A value of the wrong type is refused with an `ERROR`. A broken file is left as it is, with a `WARN`.

## Theme

The section `theme`, declared by `yard_ui`, chooses the theme, the UI font, and the density:

```json
{ "theme": { "mode": "system", "dark": "One Dark", "light": "One Light",
             "ui_font_family": "IBM Plex Sans", "ui_font_size": 16, "ui_density": "default" } }
```

- `mode` is `system` (the default: follow macOS's light or dark appearance, also when it changes), `dark`, or `light`.
- `dark` and `light` name the theme for each appearance. Bundled: Zed's **One Dark** and **One Light**. A name that is not registered keeps the active theme, with a `WARN`.
- **User themes:** theme files in Zed's format in `config/themes/` are registered at startup. A file that cannot be read is a `WARN` that names it; the others still load. They are not reloaded while the app runs.
- **UI font:** bundled IBM Plex Sans at 16 px by default. The size is clamped to 6..100 (`WARN`). A family that is not installed keeps the default (`WARN`). Every rem-based size follows the font size.
- **Density:** `compact`, `default`, or `comfortable`: the spacing of the components that come from Zed.
- A change applies at once, in every window.
- Code can list the themes with `yard_ui::theme_list(cx)` and choose one with `yard_ui::choose_theme(cx, name)`, which writes the setting as Zed's theme selector does.

![theme_tour: the palette's colors and the UI font, in One Dark](images/theme.png)

A component never writes a color, a font family, or a pixel font size. It uses the UI kit (`Label`, `TextColor`, ...) and `yard_ui::palette(cx)`, which gives named colors: `background`, `text`, `border`, `drop_target`.

## Keymap

- A command is a GPUI action. There is no second command system.
- **Default keys** are bound in code: the shell binds its own at startup (in the key context `Shell`), and each extension binds its own in `init` with `ext.bind_keys`.
- **The user's keys** are in `config/keymap.json`, in **Zed's format**, loaded after the defaults so they win. It is checked once a second and reloaded when it changes.

```json
[
  { "context": "Shell", "bindings": { "cmd-shift-z": "yard::ToggleZoom", "shift-escape": null } },
  { "bindings": { "cmd-alt-q": ["zed::Unbind", "yard::Quit"] } }
]
```

- `null` disables those keys in that context. `["zed::Unbind", "<action>"]` removes the default binding of that action for those keys.
- An entry that cannot be read (bad JSON, a bad context, unknown keys or action) is a `WARN` that names it; the rest still loads.
- The menus and the command palette show the keys as they are after the user's file.

The full list of actions and default keys is in [[Actions and keys|Reference-Actions-and-Keys]].

## Not yet

A settings editor, a JSON schema for completion, comments in `settings.json`, overriding single theme colors, reloading theme files while running, and keymaps of other editors or Vim modes.
