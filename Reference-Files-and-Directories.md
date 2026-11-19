# Files and Directories

This page lists every directory and file a YARD app reads or writes, with and without `<NAME>_HOME`. Every path comes from `yard_paths`; no other crate builds one.

## The three directories

`yard_paths::Paths::from_env(&product)` works them out once at startup:

| Directory | With `<NAME>_HOME` set (not empty) | macOS, no home set | Linux (from the code, never run) |
|---|---|---|---|
| config | `$HOME_VAR/config` | `~/.config/<name>`, or `$XDG_CONFIG_HOME/<name>` when that is absolute | the same |
| data | `$HOME_VAR/data` | `~/Library/Application Support/<name>` | `~/.local/share/<name>` |
| logs | `$HOME_VAR/logs` | `~/Library/Logs/<name>` | `~/.local/share/<name>/logs` |

- `<name>` is the product name; `<NAME>_HOME` is `YARD_HOME` for the template (see [[Product config|Concepts-Product-Config]]).
- A relative home is made absolute from the folder the app starts in.
- The trace shows where they came from: `paths-resolve` with `resolved {origin=Home|Platform, variable=YARD_HOME}` and one line per directory.

During development, **always** set a throwaway home:

```sh
YARD_HOME=$(mktemp -d) cargo run
```

A bundle can be given one too: `open --env YARD_HOME=/tmp/yard-bundle dist/yard.app`.

## Every file

| File | Directory | Written by | What it holds |
|---|---|---|---|
| `settings.json` | config | the user; `yard_settings::write` | Settings sections. See [[Settings|Reference-Settings]] |
| `keymap.json` | config | the user | Key bindings in Zed's format. See [[Actions and keys|Reference-Actions-and-Keys]] |
| `themes/*.json` | config | the user | Theme files in Zed's format |
| `layout.json` | data | the shell | The main window's user layer (versioned JSON list of operations) |
| `layouts/<layout>.json` | data | the shell | The user layer of each named layout |
| `state.json` | data | the shell | Node states, selected tabs, zoom (versioned) |
| `store/<extension>.json` | data | the shell, for `ext.store` | Each extension's named values (versioned) |
| `window.json` | data | the shell | The main window's place, size, and screen |
| `session.json` | data | the shell | The open windows: bounds, screen, named layout, user layers |
| `<name>.log` | logs | `yard_log` | The diagnostic log |
| `<name>.log.old` | logs | `yard_log` | The previous diagnostic log, after rotation |
| `lifecycle.jsonl` | logs | `yard_log` | The current run's lifecycle trace, one JSON record per line (only when the trace is on; replaced each run) |

## Writing in one step

`yard_paths::write_atomic(path, bytes)` writes a temporary file beside the target, syncs it, and renames it over the target, creating parent folders. A reader sees the old content or the new content, never half a file. A failed write is a `WARN` in the diagnostic log; the caller decides what it means. Every file the shell and the settings engine write goes through it.

`yard_paths::FileCheck::new(path)` with `.check()` tells whether a file's bytes changed since the last check (`FileState::Missing` or `FileState::Bytes`). The settings and keymap reloaders use it once a second.

## Resetting

To start fresh, quit the app and delete the data directory (layout, state, windows, session). Delete `config/` to drop the user's settings, keys, and themes. With a throwaway `YARD_HOME`, delete the folder.
