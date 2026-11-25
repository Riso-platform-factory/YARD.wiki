# Engines

YARD provides platform capabilities as independent engine crates under `crates/`, while application features live in extensions.

```text
Identity & Files:   yard_product, yard_build_config, yard_log, yard_paths
Look & Config:      yard_settings, yard_ui (theme + UI kit, GPL boundary)
Window & State:     yard_layout, yard_keymap, yard_state, yard_shell
Startup:            yard_app (`yard_app::run`)
Distribution:       yard_update, tooling/xtask (`cargo xtask new-app`, `bundle`, `update`)
```

## Platform engines

| Engine | Crate(s) | Responsibility | Details |
|---|---|---|---|
| Product | `yard_product` | `Product` identity and derived env variable names | [[Product config|Product-Config]] |
| Build config | `yard_build_config` | Reads and checks `product.toml` at build time; refuses unknown keys | [[Product config|Product-Config]] |
| Log | `yard_log` | Rotating `<name>.log` and stderr/`lifecycle.jsonl` trace | [[Logging]] |
| Paths | `yard_paths` | OS/home directories, file names, `write_atomic`, `FileCheck` | [[Files and directories|Files-and-Directories]] |
| Settings | `yard_settings` | Typed sections, `settings.json`, 1 s live reload, atomic writes | [[Settings]] |
| Theme & UI | `yard_ui` | Bundled fonts, One Dark/Light themes, user themes, wrapped Zed widgets | [[UI kit|UI-Kit]] |
| Layout | `yard_layout`, `yard_shell` | Component tree, slots, splits, tabs, user layer (`layout.json`) | [[Layout]] |
| Keymap | `yard_keymap`, `yard_shell` | Focus, GPUI actions, `keymap.json` 1 s reload | [[Actions and keys|Actions-and-Keys]] |
| Window | `yard_shell`, `yard_ui` | Title bar, status bar, modals, toasts, OS prompts, multi-window sessions | [[Window]] |
| State | `yard_state`, `yard_shell` | Node state (`state.json`), view state, extension store | [[State]] |
| Update | `yard_update` | `latest.json` check, `.zip` verify, atomic macOS bundle swap | [[Updates]] |
| Startup | `yard_app` | The startup every application runs: logs, single instance, engines, extensions, session restore, updates | [[Create an app|Create-an-App]] |

## Product independence and Zed reuse

Engines never hardcode application names, file paths, or environment prefixes. Startup passes `Product` into the engines, and each engine derives its names from `product.name`.

Only `yard_ui` depends on Zed's GPL crates (`ui`, `theme`) or contains adapted Zed GPL UI code; the `gpl_boundary` test fails if any other workspace crate imports them. Apache-2.0 Zed crates (`gpui`, `gpui_platform`, `http_client`, `reqwest_client`) are used directly.
