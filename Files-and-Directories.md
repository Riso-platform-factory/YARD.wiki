# Files and Directories

This reference lists every directory and file resolved by `yard_paths`, along with its atomic write and file-watching primitives.

## Base directories (`yard_paths::Paths::from_env`)

| Directory | With `<NAME>_HOME` set (non-empty) | macOS default | Linux default | Windows default |
|---|---|---|---|---|
| Config | `$<NAME>_HOME/config` | `$XDG_CONFIG_HOME/<Name>` or `~/.config/<Name>` | `$XDG_CONFIG_HOME/<name>` or `~/.config/<name>` | `%APPDATA%\<Name>` |
| Data | `$<NAME>_HOME/data` | `~/Library/Application Support/<Name>` | `$XDG_DATA_HOME/<name>` or `~/.local/share/<name>` | `%LOCALAPPDATA%\<Name>` |
| Logs | `$<NAME>_HOME/logs` | `~/Library/Logs/<Name>` | `<data>/logs` | `<data>\logs` |
| Cache | `$<NAME>_HOME/cache` | `~/Library/Caches/<Name>` | `$XDG_CACHE_HOME/<name>` or `~/.cache/<name>` | `%LOCALAPPDATA%\<Name>\Cache` |

- Relative `<NAME>_HOME` values resolve against the current working directory.
- The cache folder holds files that can be rebuilt; backups skip it and the OS may clear it. It is created only when an extension asks for its subfolder (`ext.cache_dir(cx)`).
- Relative `XDG_CONFIG_HOME` and `XDG_CACHE_HOME` values are ignored per the XDG specification. On Windows, `XDG_*` variables are ignored.
- `<Name>` is the product name as written (`Lab Notes Pro`). `<name>` is the Linux file name: lower case, each run of other characters turned into one `-` (`lab-notes-pro`), as Zed's folders are named `zed`. Two names that give the same `<name>`, such as `Lab Notes` and `Lab-Notes`, share their Linux folders.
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

## Saved files across versions

Every data file above with a `version` loads through `yard_migrate`:

| What is found | What YARD does |
|---|---|
| An older version | Upgrades it in memory, keeps the original as `<file>.v<n>.bak`, then writes the upgraded file |
| A corrupt file (not JSON, or no valid `version`) | Moves it to `<file>.corrupt.bak` and saves fresh state |
| A newer version (an older build was installed), or a file that cannot be read or upgraded | Never writes it during that run; logs one `save skipped` per file; shows one warning toast with **Show folder** |
| `data.sqlite` that is not a database, is corrupt, or cannot be opened for writing | Never touches it; every request of that run returns `DataError::Unavailable`; the same warning toast, once a run, even if the failure comes after the window is shown |

`settings.json` and `keymap.json` are written by the user and are not versioned.

## File helpers (`yard_paths`)

| Helper | Behavior |
|---|---|
| `write_atomic(path, bytes)` | Creates parent dirs, writes a sibling temp file, calls `sync_all`, and renames over `path` |
| `FileCheck::new(path)` / `.check()` | Returns `Some(FileState::Missing \| Bytes \| Unreadable)` on first read or byte change |
