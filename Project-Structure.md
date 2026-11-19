# Project Structure

This page walks through the repository you get from the template: what each folder holds, what you usually edit, and the rules that keep the crates apart.

## The tree

```text
.
├── Cargo.toml            workspace: members, shared dependencies, licence
├── Cargo.lock            kept in git, for reproducible app builds
├── production.json       fingerprints of every approved (production) file
├── AGENTS.md             the project's working rules (stages, logging, workflow)
├── README.md
├── app/
│   └── yard/             the composition root: the application binary
│       ├── product.toml  name, version, identifier, URL scheme, icon, update URL
│       ├── icon.png      placeholder icon, 1024 × 1024
│       ├── build.rs      reads and checks product.toml (with build_support.rs)
│       ├── src/main.rs   lists the production extensions and calls startup::run
│       ├── src/startup.rs the order of a start
│       ├── src/menus.rs  the menu bar
│       ├── src/dev/review.rs  what `cargo run dev` adds
│       └── tests/        stages, gpl_boundary, product_config, product_names
├── crates/               the engines (yard_*)
├── extensions/           extensions that ship with the platform: command_palette
├── examples/             test extensions, never shipped
├── script/bundle-macos   builds <name>.app and the release .zip
└── docs/                 roadmaps and one contract per feature
```

`dist/` (bundles) and `target/` are ignored by git.

## The crates

| Crate | GPUI | What it gives |
|---|---|---|
| `yard_product` | no | `Product { name, version, identifier }` and the names derived from the name |
| `yard_paths` | no | The config, data, and logs directories; every file name; `write_atomic`; `FileCheck` |
| `yard_layout` | no | The layout model: IDs, the tree of nodes in named slots, operations, the user layer and its JSON file |
| `yard_state` | no | The JSON formats of saved node state and extension stores |
| `yard_log` | yes | The diagnostic log and the lifecycle trace |
| `yard_settings` | yes | Settings sections, `settings.json`, live reload, writing a value |
| `yard_ui` | yes | Theme, fonts, density, and the UI kit. **The only crate allowed to use Zed's GPL crates** |
| `yard_shell` | yes | The shell: extension handle, layout on screen, focus and actions, window frame, toasts, modals, URLs, state, session |
| `yard_keymap` | yes | The user's `keymap.json`, loaded and reloaded |
| `yard_update` | yes | Checking for and installing updates (macOS) |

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
  shell --> ext["extensions/* (command_palette, yours)"]
  ui --> ext
  ext --> app["app/yard (composition root)"]
  shell --> app
  keymap --> app
  log --> app
  update --> app
```

Arrows point from a crate to the crates that use it.

## What you edit, and what you leave alone

| You edit | Why |
|---|---|
| `app/yard/product.toml`, `icon.png` | Your app's identity. See [[Rebrand|How-to-Rebrand]] |
| `app/yard/src/main.rs` | The list of extensions your production app runs |
| `app/yard/src/menus.rs` | Your menu bar |
| `app/yard/src/dev/review.rs` | What `cargo run dev` adds while a part is under review |
| `extensions/` | Your features, one crate each |
| `examples/` | Test extensions that exercise a part through the running app |

| You usually leave alone | Why |
|---|---|
| `crates/` | The engines. Changing them makes later YARD fixes harder to take (see [[Upgrade YARD|How-to-Upgrade-YARD]]) |
| `production.json` | Written by the stamping command, never by hand |
| `script/bundle-macos` | Unless you rename the `app/yard` crate (it builds `-p yard --bin yard`) |

## Rules the tests enforce

- **GPL boundary.** Only `yard_ui` depends on Zed's GPL crates (`ui`, `theme`). `cargo test -p yard --test gpl_boundary` fails otherwise. Extensions draw through `yard_ui`'s own types; `yard_ui` re-exports nothing of Zed.
- **Stages.** Every crate except those in `examples/` has a `dev` feature, on by default; workspace crates depend on each other with `default-features = false` and pass `dev` on. Production files must match `production.json`. See [[Stages|Concepts-Stages]].
- **No hardcoded product names in engines.** Engines take the name, version, and identifier from the app at runtime and derive file and variable names from them.
- **Paths come from `yard_paths`.** No crate builds a path to the app's files itself.
- **Everything logs.** See [[Logging|Concepts-Logging]].
