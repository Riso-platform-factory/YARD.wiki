# Files and Directories

This reference lists every directory and file resolved by `yard_paths`, along with its atomic write and file-watching primitives.

## Base directories (`yard_paths::Paths::from_env`)

| Directory | With `<NAME>_HOME` set (non-empty) | macOS default | Non-macOS default (in code) |
|---|---|---|---|
| Config | `$<NAME>_HOME/config` | `$XDG_CONFIG_HOME/<name>` or `~/.config/<name>` | `$XDG_CONFIG_HOME/<name>` or `~/.config/<name>` |
| Data | `$<NAME>_HOME/data` | `~/Library/Application Support/<name>` | `dirs::data_dir()/<name>` |
| Logs | `$<NAME>_HOME/logs` | `~/Library/Logs/<name>` | `dirs::data_local_dir()/<name>/logs` |

- Relative `<NAME>_HOME` values resolve against the current working directory.
- Relative `XDG_CONFIG_HOME` values are ignored per the XDG specification.
- `<NAME>` is the uppercase environment prefix derived from `product.toml` (`YARD_HOME` for `name = "yard"`).

## Application files

| File | Base dir | Written by | Contents |
|---|---|---|---|
| `settings.json` | config | User / `yard_settings::write` | Settings sections (`theme`, extension sections) |
| `keymap.json` | config | User | Keybinding overrides in Zed JSON array format |
| `themes/*.json` | config | User | Extra theme families in Zed format (loaded at startup) |
| `layout.json` | data | `yard_shell` | Main window user-layer layout operations (versioned JSON) |
| `layouts/<layout>.json` | data | `yard_shell` | Per-named-layout user-layer operations |
| `state.json` | data | `yard_shell` | Saved `NodeState` payloads, selected tabs, and zoom (version `1`) |
| `store/<extension>.json` | data | `yard_shell` | Key-value JSON entries from `ext.store` (version `1`) |
| `window.json` | data | `yard_shell` | Main window bounds, state, and display ID (version `1`) |
| `session.json` | data | `yard_shell` | All open windows, bounds, active layout, and layers (version `1`) |
| `<name>.log` | logs | `yard_log` | Persistent diagnostic log (`log` crate) |
| `<name>.log.old` | logs | `yard_log` | Previous diagnostic log after rotation |
| `lifecycle.jsonl` | logs | `yard_log` | Current run's structured lifecycle trace (present when trace is active) |

## File helpers (`yard_paths`)

| Helper | Behavior |
|---|---|
| `write_atomic(path, bytes)` | Creates parent dirs, writes a sibling temp file, calls `sync_all`, and renames over `path` |
| `FileCheck::new(path)` / `.check()` | Returns `Some(FileState::Missing \| Bytes \| Unreadable)` on first read or byte change |
