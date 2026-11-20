# Project Structure

This page maps the YARD workspace folders, crate dependency graph, and enforced architectural rules.

## Directory layout

```text
.
├── Cargo.toml                 workspace members, shared dependencies, GPL-3.0-or-later license
├── Cargo.lock                 pinned dependency graph (including GPUI/Zed git revision)
├── production.json            FNV-1a fingerprints of approved production files
├── AGENTS.md                  development workflow and stage rules
├── app/
│   └── yard/                  composition root binary (`yard`)
│       ├── product.toml       product identity (name, version, identifier, url_scheme, icon)
│       ├── icon.png           square PNG icon (1024 × 1024)
│       ├── build.rs           reads product.toml (`yard_build_config` in dev, `build_support.rs` in prod)
│       ├── src/main.rs        production entry point and extension list
│       ├── src/startup.rs     startup sequence
│       ├── src/menus.rs       native menu bar definition
│       ├── src/dev/review.rs  dev entry point and `UNDER_REVIEW`
│       └── tests/             `stages`, `gpl_boundary`, `product_config`, `product_names`
├── crates/                    platform engine crates (`yard_*`)
├── extensions/                bundled platform extensions (`command_palette`)
├── examples/                  unshipped test extensions (`*_tour`, `ui_gallery`, `layout_inspector`)
├── script/bundle-macos        builds `<name>.app` and optional `.zip` on macOS
└── docs/                      engine roadmaps and feature contracts
```

## Workspace crates

| Crate | Uses GPUI | Responsibility |
|---|---|---|
| `yard_product` | no | `Product` identity struct, identifier validation, derived env variable names |
| `yard_build_config` | no | Typed `product.toml` reader and validator (currently in `dev/`) |
| `yard_paths` | no | Config, data, and logs directory resolution, file paths, `write_atomic`, `FileCheck` |
| `yard_layout` | no | Component/node/slot IDs, tree model, layout operations, user layer JSON format |
| `yard_state` | no | Versioned JSON formats for node state and extension stores |
| `yard_log` | yes | Rotating diagnostic log and stderr/`lifecycle.jsonl` trace |
| `yard_settings` | yes | Typed settings sections, `settings.json` load, 1 s live reload, atomic writes |
| `yard_ui` | yes | Theme engine, fonts, density, and UI kit; **the only crate allowed to use Zed GPL crates** |
| `yard_shell` | yes | `Extension` handle, window frame, layout execution, focus, actions, state, session, URLs |
| `yard_keymap` | yes | `keymap.json` loader and 1 s live reload |
| `yard_update` | yes | macOS update checker (`latest.json`) and atomic bundle installer |
| `command_palette` | yes | Bundled command palette extension (`extensions/command_palette`) |

```mermaid
flowchart BT
  product[yard_product] --> paths[yard_paths]
  product --> log[yard_log]
  paths --> settings[yard_settings]
  settings --> ui["yard_ui (GPL boundary)"]
  layout[yard_layout] --> shell[yard_shell]
  state[yard_state] --> shell
  paths --> shell
  settings --> shell
  ui --> shell
  paths --> keymap[yard_keymap]
  shell --> update[yard_update]
  product --> update
  shell --> ext["extensions/*"]
  ui --> ext
  ext --> app["app/yard (composition root)"]
  shell --> app
  keymap --> app
  log --> app
  update --> app
```

Arrows point from a dependency to the crate that uses it.

## What you edit vs leave alone

| Edit for your app | Leave alone unless changing the platform |
|---|---|
| `app/yard/product.toml` and `app/yard/icon.png` | `crates/` (platform engines) |
| `app/yard/src/main.rs` (extension list) and `menus.rs` | `production.json` (updated only by `YARD_PROMOTE`) |
| `app/yard/src/dev/review.rs` (part under review) | `script/bundle-macos` (unless renaming the `yard` package/binary) |
| `extensions/` (your app features) and `examples/` (test cases) | `app/yard/tests/gpl_boundary.rs` |

## Enforced architectural rules

- **GPL boundary (`gpl_boundary`):** Only `yard_ui` may depend on Zed's GPL crates.
- **Stage separation (`stages`):** Every non-example crate exposes a default `dev` feature; production code uses only production code and matches `production.json`. See [[Stages|Stages]].
- **Product independence:** Engines accept `Product` at runtime and derive paths, log names, and env variables from it.
