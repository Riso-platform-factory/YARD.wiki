# Product Config

This page explains `app/yard/product.toml`: every key, how the build checks it, and every name derived from it. The product config is the one place that says what your application is called; nothing in the engines repeats it.

## The file

```toml
name = "yard"
version = "0.1.0"
identifier = "vn.risotech.yard"
url_scheme = "yard"
icon = "icon.png"
# update_url = "https://example.com/myapp/latest.json"
```

| Key | Required | Rule (checked by `build.rs`; a bad value fails the build, naming the file and the key) |
|---|---|---|
| `name` | yes | Non-empty, one line. Becomes `<name>.app`, the window title, the menu, the directories, the log file. For the bundle it must also be a single path component (no `/`) |
| `version` | yes | Non-empty, one line. Must be a **semantic version** (`0.2.0`, not `1.0`) when `update_url` is set |
| `identifier` | yes | Reverse-DNS, as macOS asks of a bundle identifier: at least two labels separated by dots, each of ASCII letters, digits, and `-`, not starting or ending with `-`. Use a domain you own |
| `url_scheme` | yes | A lowercase ASCII letter, then lowercase letters, digits, `+`, `-`, or `.` |
| `icon` | yes | A path **relative to the config file** to a valid PNG, square, at least 512 × 512 |
| `update_url` | no | `https://`, or `http://` only to `127.0.0.1` or `localhost`. Without it the app never checks for updates |

`build.rs` gives the values to the code as `PRODUCT_NAME`, `PRODUCT_VERSION`, `PRODUCT_IDENTIFIER`, `PRODUCT_URL_SCHEME`, `PRODUCT_ICON` (absolute path), and `PRODUCT_UPDATE_URL` (empty when absent). It rebuilds when the file, the icon, or `PRODUCT_CONFIG` changes.

## Another config: `PRODUCT_CONFIG`

`PRODUCT_CONFIG=<path>` makes the build read another file instead of `app/yard/product.toml`:

```sh
PRODUCT_CONFIG=$PWD/preview.toml cargo run
script/bundle-macos --config preview.toml
```

That is how a second channel (a preview beside the stable app) is built: see [[Release channels|How-to-Release-Channels]].

## Names derived from the product

```mermaid
flowchart LR
  T["product.toml"] --> B["build.rs<br/>PRODUCT_* env"]
  B --> P["Product { name, version, identifier }"]
  P --> E["Env prefix: name upper-cased,<br/>non A-Z/0-9 → _<br/>(myapp → MYAPP)"]
  E --> H["MYAPP_HOME"]
  E --> L["MYAPP_LIFECYCLE, MYAPP_LOG"]
  P --> D["Directories:<br/>~/.config/myapp,<br/>~/Library/Application Support/myapp,<br/>~/Library/Logs/myapp"]
  P --> G["myapp.log, run-start line"]
  T --> S["script/bundle-macos"]
  S --> A["myapp.app, Info.plist:<br/>CFBundleIdentifier, versions,<br/>CFBundleURLTypes, myapp.icns"]
  S --> Z["myapp-0.2.0.zip + sha256"]
  B --> U["update check: PRODUCT_UPDATE_URL"]
```

| Derived | Example for `name = "My App"` |
|---|---|
| Environment prefix | `MY_APP` |
| Home variable | `MY_APP_HOME` |
| Trace filter | `MY_APP_LIFECYCLE` |
| Diagnostic log filter | `MY_APP_LOG` |
| Directories (no home set) | `~/.config/My App`, `~/Library/Application Support/My App`, `~/Library/Logs/My App` |
| Log file | `My App.log` |
| Bundle and executable | `My App.app/Contents/MacOS/My App` |
| Release zip | `My App-<version>.zip` |
| First log lines | `run-start My App 0.1.0 com.example.myapp (macos)` and `My App 0.1.0 (com.example.myapp) starting` |

A name without spaces avoids quoting everywhere; lowercase is the template's convention.

## What is not derived

These still say `yard` after you change the config, and you rename them yourself (checklist in [[Rebrand|How-to-Rebrand]]): the crate and binary `app/yard` (and `default-members`), the paths and `-p yard --bin yard` inside `script/bundle-macos`, the stamping variable `YARD_PROMOTE`, the shell's own namespace (`yard::ToggleZoom`, `yard.row`), and the README.
