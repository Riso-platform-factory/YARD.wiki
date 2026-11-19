# How to Build and Ship Releases (CD)

This page explains how to turn the app into a macOS release: what `script/bundle-macos` does, how to version, how to sign today, and a **suggested** tag-driven GitHub Actions workflow. **No release workflow or publishing script ships in the template yet** ([platform roadmap](Roadmap) #3 `release-publish` and #4 `release-workflow`), and signing is **ad hoc only** (#5).

## Build a bundle

Run from the repository root:

```sh
script/bundle-macos                       # dist/<name>.app
script/bundle-macos --zip                 # also dist/<name>-<version>.zip and its sha256
script/bundle-macos --config preview.toml --out /tmp/out --zip
script/bundle-macos -h
```

| Option | Effect |
|---|---|
| `--config <product.toml>` | Another product config (default `app/yard/product.toml`) |
| `--out <folder>` | Output folder (default `dist/`, ignored by git) |
| `--zip` | Also write `<out>/<name>-<version>.zip` and print `sha256 <hex>` |
| `--dev [--env KEY=VALUE]...` | A review bundle with dev code (see below) |

Needs `python3` 3.11 or newer.

### Steps

```mermaid
flowchart LR
  A["config<br/>read and check product.toml"] --> B["stages<br/>cargo test -p yard --test stages"]
  B --> C["build<br/>cargo build --release -p yard<br/>--no-default-features"]
  C --> D["icon<br/>sips + iconutil → .icns"]
  D --> E["bundle<br/>Contents/MacOS, Resources,<br/>Info.plist + plutil -lint"]
  E --> F["sign<br/>codesign --sign -<br/>codesign --verify"]
  F --> G["zip (with --zip)<br/>ditto -c -k --keepParent<br/>shasum -a 256"]
```

- **Production only.** The stages test must pass first, and the build has no `dev` feature.
- `PRODUCT_CONFIG` is set to the config for the build, so `build.rs` checks it.
- `Info.plist` gets `CFBundleName`, `CFBundleDisplayName`, `CFBundleIdentifier`, `CFBundleShortVersionString` and `CFBundleVersion` (both the version), `CFBundleExecutable`, `CFBundleIconFile`, `CFBundleURLTypes` (the URL scheme), `LSMinimumSystemVersion` `12.0`, `NSHighResolutionCapable`.
- The executable is `Contents/MacOS/<name>`.
- Each step prints its name; the last line is the bundle's path. On a failure it names the step, and the previous bundle stays in place.
- The digest is computed from the zip before it is moved into place, so a published zip always has its sha256.
- The binary is built for the host's architecture only (a universal binary is #21).

### Dev bundles

`--dev` builds the binary with the dev features, and makes the bundle's executable a small script that runs it with `dev`. Each `--env KEY=VALUE` goes into `Info.plist`'s `LSEnvironment`, so macOS sets it however the bundle starts. It refuses a config whose name, identifier, or URL scheme equals `app/yard/product.toml`'s, so a review bundle never takes the real app's directories or scheme. It is for checking things only bundles do (URLs, updates).

## Versioning

- Bump `version` in `app/yard/product.toml` for each release. It must be a semantic version once `update_url` is set; the update check compares versions by semver precedence (`0.2.0-beta` is newer than `0.1.0`, older than `0.2.0`; `+build` metadata does not count).
- Tag the commit, for example `v0.2.0`.

## Signing today: ad hoc only

The bundle is signed **ad hoc** (`codesign --force --deep --sign -`). That is enough to run it on the machine that built it, and for the update installer's `codesign --verify`. It is **not** enough for other people:

- A zip downloaded through a browser gets the quarantine attribute, and **Gatekeeper blocks** the app ("cannot be opened", or "unidentified developer") until it is signed with a Developer ID and notarized by Apple.
- Developer ID signing, the hardened runtime, notarization, and stapling are planned (#5, `developer-id-signing`), then a `.dmg` (#7).
- Until then, testers can remove the quarantine attribute themselves (`xattr -dr com.apple.quarantine /Applications/<name>.app`) at their own risk, or build from source. Do not ship to the public like this.

## Suggested release workflow (not shipped in the template)

```mermaid
flowchart LR
  T["git tag v0.2.0"] --> B["macOS runner:<br/>script/bundle-macos --zip"]
  B --> Z["dist/myapp-0.2.0.zip<br/>+ sha256"]
  Z --> H["Upload the zip to a host<br/>that serves it without redirects"]
  Z --> J["Write latest.json<br/>{version, url, sha256}"]
  J --> P["Publish latest.json<br/>(GitHub Pages, S3, ...)"]
```

`.github/workflows/release.yml`:

```yaml
# Suggested release workflow for an app made from the YARD template.
# Not shipped by the template (platform roadmap #3, #4). Signing is ad hoc:
# downloaded builds are blocked by Gatekeeper until Developer ID signing exists.
name: Release

on:
  push:
    tags: ["v*"]

permissions:
  contents: write

jobs:
  bundle:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - name: Metal toolchain
        run: xcodebuild -downloadComponent MetalToolchain || true
      - uses: Swatinem/rust-cache@v2
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Check the tag matches product.toml
        run: |
          version=$(python3 -c 'import tomllib; print(tomllib.load(open("app/yard/product.toml","rb"))["version"])')
          test "v$version" = "$GITHUB_REF_NAME"

      - name: Bundle and zip
        id: bundle
        run: |
          script/bundle-macos --zip --out dist | tee bundle.log
          echo "sha256=$(sed -n 's/^sha256 //p' bundle.log)" >> "$GITHUB_OUTPUT"

      - name: Attach the zip to a GitHub release
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "$GITHUB_REF_NAME" dist/*.zip --notes "sha256 ${{ steps.bundle.outputs.sha256 }}"

      # Publishing latest.json and a redirect-free copy of the zip is up to you:
      # see How-to-Release-Server. GitHub release asset URLs redirect, and the
      # update installer does not follow redirects.
```

Read [[Release server|How-to-Release-Server]] before you point `update_url` anywhere: the update check and the download both **refuse redirects**, which rules out GitHub Releases download links for both `latest.json` and the zip.
