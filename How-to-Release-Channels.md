# How to Ship Release Channels

This page shows how to ship a second channel, such as a preview beside the stable app. In YARD a channel is simply a second product config: its own name gives it its own directories, logs, environment variables, bundle, and update address, so both can be installed and run side by side.

## 1. A second config

Keep `app/yard/product.toml` for stable, and add `app/yard/preview.toml` beside it (so `icon` can stay relative):

```toml
# app/yard/preview.toml
name = "myapp-preview"
version = "0.3.0-beta.1"
identifier = "com.example.myapp-preview"
url_scheme = "myapp-preview"
icon = "icon-preview.png"
update_url = "https://example.github.io/myapp/preview/latest.json"
```

| Key | Why it must differ from stable |
|---|---|
| `name` | Different bundle (`myapp-preview.app`), directories, log file, and `MYAPP_PREVIEW_HOME` |
| `identifier` | macOS treats them as two apps (preferences, permissions, URL routing). The update installer also refuses a release whose identifier is not the running app's, so a preview zip can never replace the stable app |
| `url_scheme` | Otherwise macOS picks one of the two apps for `myapp://` links |
| `update_url` | Each channel reads its own `latest.json` |
| `icon` | Optional (the key is required, the file may be the same), but users can tell them apart in the Dock. The file must exist beside the config |

## 2. Build each channel

```sh
script/bundle-macos --zip                                  # dist/myapp.app, myapp-<v>.zip
script/bundle-macos --config app/yard/preview.toml --zip   # dist/myapp-preview.app, ...
```

To run the preview from source:

```sh
PRODUCT_CONFIG=$PWD/app/yard/preview.toml MYAPP_PREVIEW_HOME=$(mktemp -d) cargo run
```

`PRODUCT_CONFIG` must be a path the build can read; an absolute path is safest. The build script re-runs when it changes.

## 3. Publish each channel

Two release files, two folders on the host:

```text
https://example.github.io/myapp/latest.json          → {"version": "0.2.0", ...}
https://example.github.io/myapp/preview/latest.json  → {"version": "0.3.0-beta.1", ...}
```

Pre-release versions compare as semver says: `0.3.0-beta.1` < `0.3.0-beta.2` < `0.3.0`. See [[Release server|How-to-Release-Server]] for the rules (no redirects, https).

## What you cannot do (yet)

- Switch a running app between channels: the channel is fixed at build time.
- Migrate a preview user's settings to stable automatically: they live in different directories. Users can copy `~/.config/myapp-preview/settings.json` by hand.
