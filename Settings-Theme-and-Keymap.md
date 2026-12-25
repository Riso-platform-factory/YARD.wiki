# Settings, Theme, and Keymap

Users configure a YARD application through three JSON formats in the config directory, all loaded at startup and watched for live edits.

## Settings (`config/settings.json`)

Engines and extensions declare typed sections implementing `yard_settings::Settings` (with `Default` and `serde::Deserialize`) under their own key. Every second, `yard_settings` checks `settings.json` for byte changes:

- Missing file or missing keys keep struct defaults.
- Invalid JSON or a malformed section logs a `WARN` and keeps the last valid values.
- `yard_settings::write::<T>` updates one field atomically while preserving unknown keys.

**Changed in the app.** Users edit settings in Settings (Cmd+, / Ctrl+,), which opens as a tab in the title bar. Its side bar holds the search field and the pages in groups: Preferences (General, Appearance, Accessibility, Shortcuts), System (Network, Extensions), then the application's own sections under its name, each its own page. A page shows a breadcrumb, a headline, a description, and sub-groups as framed cards of rows; rare settings fold under "Advanced". Search shows matches from every page. A saved value that breaks the published schema, at any depth, is shown as invalid with a repair control ([settings-groups contract](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/settings-groups.md)).

## Theme (`theme` section and `config/themes/`)

`yard_ui` registers the `theme` section (`mode`, `dark`, `light`, `ui_font_family`, `ui_font_size`, `ui_density`, `product_icon_theme`). By default, `mode` is `"system"`, following macOS light/dark appearance changes across Zed's bundled **One Dark** and **One Light** themes with **IBM Plex Sans** at `16` px (`clamped` to `6..100`). Theme files in `config/themes/*.json` load at startup and reload live (within about a second) when they are added, edited, or removed. Both Zed theme families and VS Code color themes work:

- **VS Code themes:** JSON with comments, `type` (`dark`, `light`, `hc-black`, `hc-light`), and `include` chains inside the themes folder. About 34 workbench colors map onto YARD's built-in colors (`editor.background`, `foreground`, `focusBorder`, `titleBar.activeBackground`, …); others are ignored, as are `tokenColors`.
- **Bundled:** Dark+, Light+, Dark Modern, Light Modern, Dark High Contrast, and Light High Contrast come with YARD (MIT, notice in the app's resources). One Dark and One Light stay the defaults.
- **Colors extensions register:** a theme sets them under `"yard.colors": { "<extension>.<name>": "#rrggbb" }`.
- **A theme that disappears:** One Dark or One Light takes over, and `settings.json` keeps the name until the theme comes back.
- **Same names:** a user file wins over an extension's theme, which wins over a bundled one.
- **Missing colors:** a theme need not name every color. As in Zed, `pane_group_border` comes from `border`, the panel overlay colors from `panel_background` made opaque (its hover only when `element_hover` is named too), and every other missing color from the light or dark default. A Zed theme's `accents` array sets its accents; an invalid one is skipped with a warning.

### Changing single colors

`theme.color_customizations` overrides colors without writing a theme, live:

```json
{
  "theme": {
    "color_customizations": {
      "border_focused": "#f97316",
      "my_extension.badge": "#abcdef",
      "[One Dark]": { "background": "#1e1e2e" }
    }
  }
}
```

- **Keys** are Zed's `ThemeColors` names in snake_case (all 144 are listed in `docs/src/development/theme-color-registry.md`), or colors extensions registered as `<extension>.<name>`.
- **`"[Theme Name]"`** holds overrides for that theme only.
- **Values** are `#rgb`, `#rrggbb`, or `#rrggbbaa`. A bad entry or an unknown key is ignored with one warning, and the rest still apply.
- **The settings editor** shows this setting as "Edit in settings.json"; the schema suggests the keys.

## Accessibility (`accessibility` section)

YARD follows the system's accessibility preferences, and each can be overridden:

| Key | Values | What it does |
|---|---|---|
| `high_contrast` | `system` (default), `on`, `off` | Shows the bundled "Dark High Contrast" or "Light High Contrast" by the chosen theme's appearance (tuned to WCAG AA on YARD's surfaces), and the high-contrast defaults of registered colors. The chosen theme stays in settings and comes back when high contrast ends. |
| `reduce_motion` | `system` (default), `on`, `off` | Stops animations: toasts appear in place, the text caret does not blink. Extensions ask `yard_ui::reduced_motion(cx)`. |
| `text_scale` | `system` (default), `off` | On Windows, multiplies `ui_font_size` by the system's text size (100–225%); macOS and Linux have no such setting. |

**Windows contrast themes:** when a Windows contrast theme (Aquatic, Desert, Dusk, Night sky, or a custom one) is on and `high_contrast` is `system` or `on`, YARD draws with that theme's eight system colors instead of its bundled palette, and follows a switch live. Text sits on Window, buttons use ButtonFace and ButtonText, selection uses Highlight and HighlightText, disabled text uses GrayText, and links use Hotlight. Focus is drawn as two strokes, and states are shown with outlines rather than fills. The system colors win over color customizations while the theme is on; customizations come back when it ends. With `off`, YARD ignores the contrast theme. Logs carry `forced_colors` but no color value or theme name.

System preferences come from macOS's Accessibility › Display settings, Windows' high contrast, animation, and text size settings, and the XDG appearance portal on Linux. On macOS, an explicit theme `mode` also sets the native title bar's appearance.

## Keymap (`config/keymap.json`)

Every command is a GPUI action. Default bindings come from `yard_shell` (`Shell`, `ModalLayer`, global `yard::Quit`) and extension `ext.bind_keys` calls. `yard_keymap` loads `config/keymap.json` (in Zed's JSON array format) afterward and reloads it every second when modified. Users change shortcuts on the **Shortcuts** page of Settings (search, **Change** then the new key or chord, `enter` to save, `escape` to cancel, **Remove**, **Restore**), which writes this file through `yard_keymap::change_shortcut` ([[Actions and Keys|Actions-and-Keys]]). The file format:

```json
[
  { "context": "Shell", "bindings": { "cmd-shift-z": "yard::ToggleZoom", "shift-escape": null } },
  { "bindings": { "cmd-alt-q": ["zed::Unbind", "yard::Quit"] } }
]
```

Invalid bindings log a `WARN` and skip without breaking valid entries. A file that cannot be read, is not valid JSON, or is not an array keeps the last shortcuts loaded from it (at startup, only the defaults). One warning toast says what was wrong and closes when the file is right. See [[Settings]] and [[Actions and keys|Actions-and-Keys]].
