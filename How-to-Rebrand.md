# How to Rebrand

This page turns the template's `yard` into your own app: its name, identifier, version, URL scheme, and icon, plus a checklist of what still says `yard` afterwards. Most of the work is one file, because the engines derive every name from the product.

## 1. Edit `app/yard/product.toml`

```toml
name = "myapp"
version = "0.1.0"
identifier = "com.example.myapp"
url_scheme = "myapp"
icon = "icon.png"
```

- `identifier`: reverse-DNS of a domain you own. macOS keys a lot on it (preferences, permissions, URL handling); do not change it after you ship.
- `version`: use semantic versions (`0.1.0`) from the start; they are required once you add `update_url`.
- `url_scheme`: lowercase; `myapp://...` URLs will reach your app.

The rules for each key are in [[Product config|Concepts-Product-Config]].

## 2. Replace the icon

`app/yard/icon.png` is a placeholder (a letter on a grey square). Replace it with a **square PNG of at least 512 × 512** (1024 × 1024 is best). `script/bundle-macos` makes the `.icns` from it with `sips` and `iconutil` at every size macOS asks for.

![The placeholder icon](images/icon.png)

## 3. Build and look

```sh
YARD_HOME=$(mktemp -d) cargo run      # quick look: title bar and menu now say myapp
script/bundle-macos                   # dist/myapp.app
open --env MYAPP_HOME=$(mktemp -d) dist/myapp.app
```

What changed by itself:

| Before | After |
|---|---|
| Title bar and app menu `yard`, `Quit yard` | `myapp`, `Quit myapp` |
| `YARD_HOME`, `YARD_LIFECYCLE`, `YARD_LOG` | `MYAPP_HOME`, `MYAPP_LIFECYCLE`, `MYAPP_LOG` |
| `~/.config/yard`, `~/Library/Application Support/yard`, `~/Library/Logs/yard/yard.log` | the same with `myapp` |
| `dist/yard.app`, `vn.risotech.yard`, `yard://` | `dist/myapp.app`, `com.example.myapp`, `myapp://` |
| `yard-0.1.0.zip` | `myapp-0.1.0.zip` |

## 4. Checklist: what still says `yard`

| Where | Do you need to change it? |
|---|---|
| The crate `app/yard` (package `yard`, binary `yard`), `default-members = ["app/yard"]` | No. The bundle's executable is named after the product (`Contents/MacOS/myapp`), so users never see `yard`. Rename only if you want to; then also update `script/bundle-macos` and re-stamp (next row) |
| `script/bundle-macos` | Only if you rename the crate: it uses `app/yard/product.toml`, `cargo test -p yard --test stages`, and `cargo build -p yard --bin yard`, and looks for an artifact named `yard` |
| `production.json` part names `yard/menus`, `yard/startup` | Only if you rename the crate: the parts are renamed, so stamp them again with `YARD_PROMOTE=<newcrate>/menus,<newcrate>/startup` |
| `YARD_PROMOTE` (the stamping variable) | No: it is fixed in `app/yard/tests/stages.rs` |
| The shell's namespace: `yard::ToggleZoom`, `yard.row`, `yard.default` | No: that is the platform's namespace, like `gpui::` |
| `app/yard/src/menus.rs` | Already uses `product.name`. Add your own menus here |
| `README.md`, `AGENTS.md`, `docs/` | Yes: they describe YARD. Rewrite the README for your app; keep `AGENTS.md` if you keep the workflow |
| Licence | Stays GPL-3.0-or-later (see [[FAQ]]) |

## 5. Theme and font

- Users choose a theme in `settings.json`. To change the **default** theme or UI font for everyone, edit `ThemeSettings::default()` in `crates/yard_ui/src/theme_setting.rs`. That is a production part of an engine: change it, and stamp `yard_ui/theme_setting` again.
- To ship another theme, users can drop Zed-format theme files in `config/themes/`. Bundling one in the app means adding it to `yard_ui`'s assets.

## 6. Test the URL scheme

macOS registers a URL scheme from a bundle's `Info.plist`, so `cargo run` never receives URLs. Build the bundle, open it once, then:

```sh
open "myapp://hello/anything"
```

The URL reaches the extension named by the host (`hello`), if it registered `on_open_url`. See [[Deep links|How-to-Deep-Links]].

## 7. Commit

Commit `product.toml` and the icon. If you renamed the crate, commit the re-stamped `production.json` with it, and check that `cargo test -p yard --test stages` (or your crate's name) passes.
