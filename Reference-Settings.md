# Settings

This page lists every setting YARD itself declares, where the settings file lives, and the API for declaring your own. How the file is read and reloaded is in [[Settings, theme, keymap|Concepts-Settings-Theme-Keymap]].

## The file

| | Path |
|---|---|
| With `YARD_HOME` set | `$YARD_HOME/config/settings.json` |
| macOS, no home set | `~/.config/<name>/settings.json` (or `$XDG_CONFIG_HOME/<name>/settings.json` when that is an absolute path) |

`<name>` is the product's name; `YARD_HOME` is `<NAME>_HOME` for your product. The file is one plain JSON object (no comments), one key per section.

Try it safely:

```sh
export YARD_HOME=$(mktemp -d)
mkdir -p "$YARD_HOME/config"
echo '{"theme": {"mode": "light", "ui_font_size": 18}}' > "$YARD_HOME/config/settings.json"
cargo run
```

Edit the file while the app runs: the change applies within a second.

## Section `theme` (declared by `yard_ui`)

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mode` | `"system"`, `"dark"`, `"light"` | `"system"` | Which of `dark` and `light` is used. `system` follows macOS's appearance, also when it changes |
| `dark` | string | `"One Dark"` | The theme used in dark mode |
| `light` | string | `"One Light"` | The theme used in light mode |
| `ui_font_family` | string | IBM Plex Sans (bundled) | The UI font. Not installed: the default, with a `WARN` |
| `ui_font_size` | number | `16` | The UI font size in pixels, clamped to 6..100 (`WARN` when clamped). Every rem-based size follows it |
| `ui_density` | `"compact"`, `"default"`, `"comfortable"` | `"default"` | Spacing of the components that come from Zed |

A value of the wrong type (for example `"mode": "dim"`) makes the whole section unreadable: it keeps its defaults, or its last good value while running, with a `WARN`.

Theme names come from the bundled One themes and from theme files in Zed's format placed in `config/themes/` (read at startup). A name that is not registered keeps the active theme, with a `WARN`.

## Sections of extensions

`command_palette` declares no section. Your extensions add theirs under their own name:

```json
{ "hello": { "greeting": "hi", "size": 20 } }
```

## API

| Item | Purpose |
|---|---|
| `trait yard_settings::Settings: DeserializeOwned + Default + 'static { const KEY: &'static str; }` | A section type |
| `ext.register_settings::<T>(cx)` | Registers an extension's section (`KEY` must be the extension's name) |
| `yard_settings::register::<T>(cx)` | Registers an engine's section (engines only) |
| `yard_settings::get::<T>(cx) -> &T` | The current value. Panics if the section is not registered |
| `yard_settings::observe::<T>(cx, f) -> Subscription` | Calls `f` whenever the section's content changes |
| `yard_settings::write::<T>(cx, field, value)` | Writes one field of the section to the file, in one step (`T: Serialize`) |

The startup calls `yard_settings::init`, `load`, and `watch`; an extension does not.

Use `#[serde(default)]` on the section type, so that a file giving only some keys keeps the defaults of the others.
