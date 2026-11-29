# Product Config

`app/<name>/product.toml` (written by `cargo xtask new-app`) defines your application's compile-time identity, URL scheme, icon, and update feed address. The sample's is `app/yard/product.toml`.

## Config keys

```toml
name = "yard"
version = "0.1.0"
identifier = "vn.risotech.yard"
url_scheme = "yard"
icon = "icon.png"
# update_url = "https://example.com/myapp/latest.json"
```

| Key | Required | Rule (checked at build time by `yard_build_config`) |
|---|---|---|
| `name` | yes | Non-empty single-line string; single path component, since it names the bundle; must hold at least one ASCII letter or digit, which gives its Linux file name (`Lab Notes Pro` → `lab-notes-pro`) |
| `version` | yes | Non-empty single-line string; must be valid `semver` when `update_url` is set |
| `identifier` | yes | Reverse-DNS (`>= 2` dot-separated labels of ASCII letters, digits, `-`) |
| `url_scheme` | yes | Starts with lowercase ASCII letter; contains only `[a-z0-9+.-]` |
| `icon` | yes | Relative path to a valid square PNG, at least `512 × 512` pixels |
| `update_url` | no | `https://` URL, or `http://` to `127.0.0.1` or `localhost` |
| `[[file_types]]` | no | File types the app opens: `name`, `extensions` (lowercase, no dot, unique), `mime_type` (`type/subtype`, unique), optional `role` (`editor`, `viewer`) and `rank` (`owner`, `default`, `alternate`); see [[Open files|Open-Files]] |

Optional `[release]` tables say how the app is signed and packaged:

```toml
[release.macos]
dmg = true                          # a disk image; default false
entitlements = "entitlements.plist" # relative to product.toml

[release.macos.signing]             # absent: signed ad hoc
identity = "Developer ID Application: Acme Co (AB12CD34EF)"
notarize = true                     # default

[release.windows.signing]           # read today; used when Windows packaging lands
timestamp_url = "http://timestamp.digicert.com"
```

Secrets never go here; see [[Bundle for macOS|Bundle-for-macOS]].

Any other key, in the top level or in these tables, stops the build: `product config <file>: unknown key `<key>``. A broken rule stops it too, naming the file and the key.

Set `PRODUCT_CONFIG=/abs/path/to/other.toml` at build time to compile against a different config file. The path must be absolute.

## Derived names

`yard_product::Product` uppercases `name` and replaces non-ASCII-alphanumeric characters with `_` to form the environment prefix (e.g., `My App` becomes `MY_APP`):

```text
product.toml (name = "My App")
 ├── Env vars:    MY_APP_HOME, MY_APP_LIFECYCLE, MY_APP_LOG
 ├── Directories: ~/.config/My App, ~/Library/Application Support/My App, ~/Library/Logs/My App  (macOS)
 │                ~/.config/my-app, ~/.local/share/my-app, ~/.local/share/my-app/logs        (Linux)
 ├── Log file:    My App.log
 └── Bundle:      My App.app/Contents/MacOS/My App  (and My App-<version>.zip, My App-<version>.dmg)
```

`build.rs` exports `PRODUCT_NAME`, `PRODUCT_VERSION`, `PRODUCT_IDENTIFIER`, `PRODUCT_URL_SCHEME`, `PRODUCT_ICON`, and `PRODUCT_UPDATE_URL`. See [[Files and directories|Files-and-Directories]] and [[Bundle for macOS|Bundle-for-macOS]].
