# Engines

This page lists YARD's engines: what each one gives an application, where it lives, and how far it is built. An engine is platform code that every app gets; a feature of your app is an extension instead (see [[Extensions|Concepts-Extensions]]).

## The rule every engine keeps

An engine never hardcodes what belongs to the application: its name, version, file names, or environment variable names. The app passes its `Product` at startup, and each engine derives its own names from it: `<name>.log`, `<NAME>_HOME`, `<NAME>_LIFECYCLE`, the OS directories named after the product. That is why renaming the app in `product.toml` renames everything at once.

## Layers

```mermaid
flowchart TB
  subgraph L1[Identity and files]
    product[Product config<br/>yard_product, build.rs]
    log[Log<br/>yard_log]
    paths[Files<br/>yard_paths]
  end
  subgraph L2[Look and configuration]
    settings[Settings<br/>yard_settings]
    theme[Theme<br/>yard_ui]
    kit[UI kit<br/>yard_ui]
  end
  subgraph L3[The window]
    layout[Layout<br/>yard_layout, yard_shell]
    keymap[Keymap<br/>yard_keymap, yard_shell]
    window[Window frame<br/>yard_shell, yard_ui]
    state[State<br/>yard_state, yard_shell]
  end
  subgraph L4[Shipping]
    pkg[Packaging<br/>script/bundle-macos, yard_update]
  end
  L1 --> L2 --> L3 --> L4
```

## The engines

| Engine | Crates | What it gives an app | State | Read more |
|---|---|---|---|---|
| Product build config | `app/yard/build.rs`, `yard_product` | Name, version, identifier, URL scheme, icon, update URL, read when the app is built | built | [[Product config|Concepts-Product-Config]] |
| Log | `yard_log` | The lifecycle trace and the diagnostic log | built | [[Logging|Concepts-Logging]] |
| Files | `yard_paths` | The config, data, and logs directories, every file name, and writing a file in one step | built | [[Files and directories|Reference-Files-and-Directories]] |
| Startup | `app/yard` | The order of a start: the log, the files, the extensions, the window | built | [[Extensions|Concepts-Extensions]] |
| Layout | `yard_layout`, `yard_shell` | A tree of components that extensions fill and the user rearranges, saved between runs | built | [[Layout tree|Concepts-Layout-Tree]] |
| Settings | `yard_settings` | Sections declared in code, read from `settings.json`, reloaded while the app runs, written back | built | [[Settings, theme, keymap|Concepts-Settings-Theme-Keymap]] |
| Theme | `yard_ui` | Colors, fonts, and density, chosen in the settings; follows the OS's light or dark mode; user theme files | built | [[Settings, theme, keymap|Concepts-Settings-Theme-Keymap]] |
| UI kit | `yard_ui` | Zed's base components wrapped as YARD types: text, icons, buttons, dividers, modal frame, lists, text input, scrolling, key hints, tooltips, tabs, split axis | built (context menus, toggles, callouts, tree items, code text, text areas, markdown: by need) | [[UI kit|Reference-UI-Kit]] |
| Keymap | `yard_keymap`, `yard_shell` | Focus, actions, default keys, the user's `keymap.json` (reloaded live), and the command palette | built | [[Actions and keys|Reference-Actions-and-Keys]] |
| Window | `yard_shell`, `yard_ui` | Title bar and status bar with slots, modal layer, toasts, OS prompts, menu bar, several windows, each remembered | built | [[Window frame|Concepts-Window-Frame]] |
| State | `yard_state`, `yard_shell` | What each component showed, the selected tabs and zoom, and each extension's own stored values | built | [[State|Concepts-State]] |
| Packaging | `script/bundle-macos`, `yard_update` | A macOS `.app` and release `.zip` from production code, URL scheme, update check and install | built (macOS, ad hoc signing) | [[CD|How-to-CD]] |
| Platform completeness | tooling, the engines | CI, signing, signed updates, file dialogs, notifications, crash reports, Linux and Windows | planned | [[Roadmap]] |

## What an app does not get from the platform

A project (the folder a window is opened on), a file tree, an editor, a terminal, git, and search are features of an application, not engines. An app adds them as extensions. Zed's crates for these are GPL and pull in most of Zed (its `editor` crate alone needs about 96 of Zed's crates), so they are built on GPUI and permissively licensed crates instead.

## Reusing Zed

| Zed code | Licence | How YARD uses it |
|---|---|---|
| `gpui`, `gpui_platform`, `http_client`, `reqwest_client` | Apache-2.0 | Directly, anywhere |
| `ui`, `theme` (and `icons`, `menu`, which come with `ui`) | GPL-3.0-or-later | Dependencies of `yard_ui` only, wrapped in YARD's own types |
| UI code inside heavy crates (`workspace`, `platform_title_bar`, `picker`, `command_palette`) | GPL-3.0-or-later | Pieces copied into `yard_ui` and adapted, each file keeping Zed's copyright and naming its source |
| Non-UI code (`settings`, `fs`, `db`, `session`, `auto_update`, ...) | GPL-3.0-or-later | Read as reference only; YARD's own code is written instead |
