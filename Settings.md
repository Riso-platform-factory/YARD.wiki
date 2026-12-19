# Settings

<!-- tour-gif -->
<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/settings_tour.gif" alt="Settings: Increase the registered size setting twice and watch the displayed value update." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Settings</b>: Increase the registered size setting twice and watch the displayed value update.</sub></p>
<!-- /tour-gif -->

This reference lists the built-in `theme` and `extensions` settings sections, JSON file location, and `yard_settings` API.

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

## Section `extensions` (`yard_app`)

Turns off an extension the application was built with, without a rebuild:

```json
{ "extensions": { "command_palette": false } }
```

| Value | Behavior |
|---|---|
| `false` | The extension's `init` does not run at the **next start**: none of its views, actions, key bindings, or URL handling exist. The trace logs `turned off` (`INFO`) in its `extension-init` group, and `extensions-load` counts it in `off` |
| `true`, or no entry | The extension loads |
| Anything else, or an unknown name | Ignored with a `WARN`; the other entries still apply. A section that is not an object leaves every extension on |

- Changing the section while the application runs changes nothing until the next start; the trace logs `extensions-setting-changed` with `applies at the next start`.
- The user's layout around a turned-off extension is kept and comes back when it is turned on again (see [[Layout]]). Its settings section, store, and key bindings are left untouched; a URL that names it is refused with `no such extension`.
- An extension that places nodes in another one's slots, needs its context, or reads its settings section is not protected when that one is off; such an application documents which extensions cannot be turned off alone.

![The toggle tour with toggle_tour turned off: its card is gone, and the host's note is back at its startup place](images/extension-toggle-off.jpg)

## The settings editor and the schema

- **Settings are changed in the app.** cmd-, (ctrl-, on Linux and Windows), or **Settings…**, the first item of the application menu, opens the settings editor: each described section, with a switch, a choice, a number, or a text field per setting, a Modified mark, and Reset. Labels and help come from each extension's catalog, so they follow the app's language. New apps made with `cargo xtask new-app` include it.
- **A value is checked before it is written.** A section can refuse a value (for example a proxy URL with a username or password); the editor shows why and writes nothing.
- **`settings.schema.json`** is written beside `settings.json` at startup, for developers and administrators. YARD never adds a `$schema` key to `settings.json`.
- **`settings.json` stays plain JSON** (no comments). A file that is not valid JSON is never overwritten by the editor; a change made on disk while YARD writes is kept.

## Settings your organization manages

An organization can lock settings for everyone. YARD reads its policies once at start, before any extension runs: macOS managed preferences (MDM), Windows `HKLM\SOFTWARE\Policies\<vendor>\<product>`, and Linux `/etc/<name>/policies.json` (owned by root). The policies YARD knows are `ThemeMode`, `ProxyUrl`, and `AutomaticUpdates`.

- A locked setting keeps the organization's value whatever `settings.json` says; the user's saved choice stays in the file.
- The settings editor shows a locked row with its value in the editor's own words (On/Off, Dark) and "Managed by your organization", with no control and no Reset. A screen reader reads it the same way.
- A write or reset of a locked field is refused with `WriteRefusal::Managed`; check `yard_settings::is_managed(cx, section, field)` before offering one.
- An invalid value or an unknown policy name is refused and logged once as a `WARN` with counts only; policy values never reach the logs.
- In a `dev` build, `<NAME>_POLICY_FILE` points the start at a JSON file of the Linux shape instead, for trying a policy without touching the system. A production build ignores it.

## `yard_settings` API

| Item | Purpose |
|---|---|
| `trait Settings: DeserializeOwned + Default + 'static { const KEY: &'static str; }` | Defines a settings section (`#[serde(default)]` preserves partial overrides) |
| `ext.register_settings::<T>(cx)` | Registers an extension section (`KEY` must equal extension name) |
| `yard_settings::register::<T>(cx)` | Registers an engine section |
| `yard_settings::get::<T>(cx) -> &T` | Reads current published section values (panics if unregistered) |
| `yard_settings::observe::<T>(cx, f) -> Subscription` | Runs `f(&mut App)` whenever `T` changes |
| `yard_settings::write::<T>(cx, field, value)` | Atomically updates one field of `T` in `settings.json` and applies it |
| `ext.register_editable_settings::<T>(cx)` | `register_settings` plus a description, so the section is in the settings editor (cmd-,) and in `settings.schema.json`. `T` also derives `serde::Serialize` and `schemars::JsonSchema`; doc comments become titles and help |
| `yard_settings::reset::<T>(cx, field)` | Removes one field from `settings.json` so its default applies (and an empty section) |
| `yard_settings::json_schema(cx)`, `write_schema_file(cx, path)` | The Draft 07 schema of every described section; the application writes it beside `settings.json` at startup |
