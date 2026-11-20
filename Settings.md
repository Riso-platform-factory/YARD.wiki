# Settings

This reference lists the built-in `theme` settings section, JSON file location, and `yard_settings` API.

## File location

`settings.json` lives in the config directory (`$YARD_HOME/config/settings.json` when `<NAME>_HOME` is set, or `~/.config/<name>/settings.json` / `$XDG_CONFIG_HOME/<name>/settings.json` otherwise). It is plain JSON (no comments or trailing commas) and reloads every second when modified.

## Section `theme` (`yard_ui`)

| Key | Type | Default | Behavior |
|---|---|---|---|
| `mode` | `"system"` \| `"dark"` \| `"light"` | `"system"` | Selects `dark` or `light`; `"system"` follows macOS appearance |
| `dark` | string | `"One Dark"` | Theme name used in dark mode |
| `light` | string | `"One Light"` | Theme name used in light mode |
| `ui_font_family` | string \| null | `"IBM Plex Sans"` (bundled) | Font family; logs `WARN` and keeps default if not installed |
| `ui_font_size` | number \| null | `16` | Pixel size clamped to `6..100` (`WARN` when clamped); scales rem units |
| `ui_density` | `"compact"` \| `"default"` \| `"comfortable"` \| null | `"default"` | Spacing density for Zed-derived components |

Invalid field types cause that section to fall back to defaults (or its last valid state while running) with a `WARN`. Extra Zed theme files in `config/themes/*.json` load at startup. `command_palette` defines no settings section.

![theme_tour showing One Dark palette colors and UI font](images/theme.png)

## `yard_settings` API

| Item | Purpose |
|---|---|
| `trait Settings: DeserializeOwned + Default + 'static { const KEY: &'static str; }` | Defines a settings section (`#[serde(default)]` preserves partial overrides) |
| `ext.register_settings::<T>(cx)` | Registers an extension section (`KEY` must equal extension name) |
| `yard_settings::register::<T>(cx)` | Registers an engine section |
| `yard_settings::get::<T>(cx) -> &T` | Reads current published section values (panics if unregistered) |
| `yard_settings::observe::<T>(cx, f) -> Subscription` | Runs `f(&mut App)` whenever `T` changes |
| `yard_settings::write::<T>(cx, field, value)` | Atomically updates one field of `T` in `settings.json` and applies it |
