# Product Config

`app/yard/product.toml` defines your application's compile-time identity, URL scheme, icon, and update feed address.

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
| `name` | yes | Non-empty single-line string; single path component for `script/bundle-macos` |
| `version` | yes | Non-empty single-line string; must be valid `semver` when `update_url` is set |
| `identifier` | yes | Reverse-DNS (`>= 2` dot-separated labels of ASCII letters, digits, `-`) |
| `url_scheme` | yes | Starts with lowercase ASCII letter; contains only `[a-z0-9+.-]` |
| `icon` | yes | Relative path to a valid square PNG, at least `512 × 512` pixels |
| `update_url` | no | `https://` URL, or `http://` to `127.0.0.1` or `localhost` |

Any other key stops the build: `product config <file>: unknown key `<key>``. A broken rule stops it too, naming the file and the key.

Set `PRODUCT_CONFIG=/abs/path/to/other.toml` at build time to compile against a different config file. The path must be absolute.

## Derived names

`yard_product::Product` uppercases `name` and replaces non-ASCII-alphanumeric characters with `_` to form the environment prefix (e.g., `My App` becomes `MY_APP`):

```text
product.toml (name = "My App")
 ├── Env vars:    MY_APP_HOME, MY_APP_LIFECYCLE, MY_APP_LOG
 ├── Directories: ~/.config/My App, ~/Library/Application Support/My App, ~/Library/Logs/My App
 ├── Log file:    My App.log
 └── Bundle:      My App.app/Contents/MacOS/My App  (and My App-<version>.zip)
```

`build.rs` exports `PRODUCT_NAME`, `PRODUCT_VERSION`, `PRODUCT_IDENTIFIER`, `PRODUCT_URL_SCHEME`, `PRODUCT_ICON`, and `PRODUCT_UPDATE_URL`. See [[Files and directories|Files-and-Directories]] and [[Bundle for macOS|Bundle-for-macOS]].
