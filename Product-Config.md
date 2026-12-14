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
| `[permissions.macos]` | no | Privacy usage descriptions, their translations, and resource access on macOS; see below |

Optional `[release]` tables say how the app is signed and packaged:

```toml
[release.macos]
dmg = true                          # a disk image; default false
entitlements = "entitlements.plist" # relative to product.toml

[release.macos.signing]             # absent: signed ad hoc
identity = "Developer ID Application: Acme Co (AB12CD34EF)"
notarize = true                     # default

[release.windows.signing]           # Authenticode signing; its timestamp server also serves a sideload MSIX
timestamp_url = "http://timestamp.digicert.com"

[release.windows.msix]               # needed only for --format msix
identity_name = "Acme.MyApp"        # from Partner Center for the Store
publisher = "CN=Acme Co"            # exactly the signing certificate's subject
publisher_display_name = "Acme Co"
version = "1.2.3.0"                 # optional; default <version>.0
```

```toml
[release.linux]                      # all optional
comment = "Notes for the lab"        # the menu entry's Comment
categories = ["Utility", "Office"]   # registered categories, one of them a main category
metainfo = "metainfo.xml"            # AppStream template, relative to product.toml
network = false                      # Flatpak network access; default false
license = "GPL-3.0-or-later"         # .deb and .rpm
license_file = "LICENSE"             # .deb and .rpm, relative to product.toml
description = "One line for package managers"   # .deb and .rpm; else comment
maintainer = "Name <address>"        # .deb
```

Secrets never go here; see [[Bundle for macOS|Bundle-for-macOS]].

### macOS privacy permissions

An app that uses the camera, microphone, location, contacts, calendars, photos, or Apple Events must say why in its `Info.plist`, and a signed app must carry the matching entitlement:

```toml
[permissions.macos]
development_region = "en"
resource_access = ["camera", "audio_input"]   # Hardened Runtime entitlements

[permissions.macos.usage_descriptions]
NSCameraUsageDescription = "Capture photos to attach to your notes."
NSMicrophoneUsageDescription = "Record audio to attach voice notes to your notes."

[permissions.macos.localizations.vi]          # optional translations
NSCameraUsageDescription = "Chụp ảnh để đính kèm vào ghi chú của bạn."
```

- Usage description keys are Apple's `NS*UsageDescription` keys (camera, microphone, location, contacts, calendars, photos, Bluetooth, local network, screen and system audio capture, Apple Events, speech recognition, motion). Unknown keys and empty text stop the build, naming the field.
- Translations cover only declared keys and need `development_region`; the base text is the fallback.
- `resource_access` takes `camera`, `audio_input`, `location`, `contacts`, `calendars`, `photos_library`, `apple_events`, each with its description. It cannot be combined with `[release.macos].entitlements`.
- The section is checked on every system but only the macOS bundle uses it. `examples/os_permissions_fixture/` is a complete example.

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
