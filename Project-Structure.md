# Project Structure

This page maps the YARD workspace folders, crate dependency graph, and enforced architectural rules.

## Directory layout

```text
.
├── Cargo.toml                 workspace members, default-members, shared dependencies, GPL-3.0-or-later license
├── Cargo.lock                 pinned dependency graph (including GPUI/Zed git revision)
├── production.json            FNV-1a fingerprints of approved production files
├── AGENTS.md                  development workflow and stage rules
├── app/
│   ├── <name>/                your application, made by `cargo xtask new-app`
│   │   ├── product.toml       product identity (name, version, identifier, url_scheme, icon)
│   │   ├── icon.png
│   │   ├── build.rs           yard_build_config::build_script::run()
│   │   ├── src/main.rs        yard_app::run(...) and your extension list
│   │   ├── src/menus.rs       native menu bar definition
│   │   └── extensions/        your application's own extensions
│   └── yard/                  the sample application, YARD's fixture (`yard`)
│       ├── product.toml, icon.png, build.rs
│       ├── src/startup.rs     the sample's application value and extension list
│       ├── src/main.rs, src/menus.rs
│       ├── src/dev/review.rs  dev entry point and `UNDER_REVIEW`
│       └── tests/             `stages`, `gpl_boundary`, `product_names`
├── crates/                    platform engine crates (`yard_*`)
├── extensions/                bundled platform extensions (`command_palette`)
├── examples/                  unshipped test extensions (`*_tour`, `ui_gallery`, `layout_inspector`)
├── tooling/xtask              `cargo xtask new-app`, `bundle` (macOS, Linux, Windows, signing), `update`
├── tooling/runner-checks      packaging, new-app, and update checks on GitHub's runners
└── docs/                      the mdBook: guides, roadmaps, and feature contracts
```

## Workspace crates

| Crate | Uses GPUI | Responsibility |
|---|---|---|
| `yard_product` | no | `Product` identity struct, identifier validation, derived env variable names |
| `yard_build_config` | no | Reads and checks `product.toml` at build time |
| `yard_paths` | no | Config, data, and logs directory resolution, file paths, `write_atomic`, `FileCheck` |
| `yard_layout` | no | Component/node/slot IDs, tree model, layout operations, user layer JSON format |
| `yard_state` | no | Versioned JSON formats for node state and extension stores |
| `yard_log` | yes | Rotating diagnostic log and stderr/`lifecycle.jsonl` trace |
| `yard_settings` | yes | Typed settings sections, `settings.json` load, 1 s live reload, atomic writes |
| `yard_ui` | yes | Theme engine, fonts, density, and UI kit; **the only crate allowed to use Zed GPL crates** |
| `yard_shell` | yes | `Extension` handle, window frame, layout execution, focus, actions, state, session, URLs |
| `yard_keymap` | yes | `keymap.json` loader and 1 s live reload |
| `yard_update` | yes | macOS update checker (`latest.json`) and atomic bundle installer |
| `yard_app` | yes | The startup sequence every application runs (`yard_app::run`): logs, single instance, engines, extensions, session restore, updates |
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
  shell --> start[yard_app]
  keymap --> start
  log --> start
  update --> start
  ext --> app["app/name (your composition root)"]
  start --> app
```

Arrows point from a dependency to the crate that uses it.

## What you edit vs leave alone

| Edit for your app | Leave alone unless changing the platform |
|---|---|
| `app/<name>/` (product config, icon, `main.rs` extension list, `menus.rs`) | `crates/` and `extensions/` (platform engines and extensions) |
| `app/<name>/extensions/` (your application's features) | `app/yard/` (the sample, YARD's fixture) |
| `default-members` and your `app/<name>/` members in the root `Cargo.toml` | `production.json` (updated only by `YARD_PROMOTE`) |
| | `tooling/`, `docs/`, `examples/` |

[[Update from YARD|Update-from-YARD]] relies on this split: the files you own are never touched, YARD's are merged, and your changes to YARD's files are listed in its report.

## Enforced architectural rules

- **GPL boundary (`gpl_boundary`):** Only `yard_ui` may depend on Zed's GPL crates; the check covers every workspace member, your application included.
- **Stage separation (`stages`):** Every non-example crate of YARD exposes a default `dev` feature; production code uses only production code and matches `production.json`. Your application under `app/<name>/` is skipped. See [[Stages|Stages]].
- **Product independence:** Engines accept `Product` at runtime and derive paths, log names, and env variables from it.
