# Bundle for macOS

This guide shows how to package a YARD application into a macOS `.app` bundle and release `.zip` using `script/bundle-macos`.

## Prerequisites

- macOS with Xcode, Rust 1.85+, and Python 3.11+ ([[Prerequisites]]).
- Clean stage checks (`cargo test -p yard --test stages`) and a valid `app/yard/product.toml` with a relative square PNG `icon` (>= 512 × 512).

## Steps

1. Build a production `.app` bundle from `app/yard/product.toml`:

   ```sh
   script/bundle-macos
   ```

   The script runs six steps (`config`, `stages`, `build`, `icon`, `bundle`, `sign`), builds `cargo build --release -p yard --bin yard --no-default-features`, generates `Contents/Resources/<name>.icns` via `sips` and `iconutil`, writes `Contents/Info.plist` (`LSMinimumSystemVersion` `12.0`), runs `plutil -lint`, signs ad hoc (`codesign --force --deep --sign -`), and prints `dist/<name>.app`.

2. To also create a `.zip` archive and print its SHA-256 digest for `yard_update`, pass `--zip`:

   ```sh
   script/bundle-macos --zip
   ```

   Expect `dist/<name>.app`, `dist/<name>-<version>.zip`, and a `sha256 <hex>` line on stdout.

3. To bundle with an alternate product config or output folder:

   ```sh
   script/bundle-macos --config path/to/other.toml --out /tmp/out --zip
   ```

4. Launch and inspect the bundle with a throwaway home:

   ```sh
   open --env YARD_HOME=$(mktemp -d) dist/<name>.app
   ```

   Expect the app window to open with your app name and Dock icon. For a dev-only test bundle (URL schemes or updates before promotion), pass `--dev --env KEY=VALUE` with a config whose `name`, `identifier`, and `url_scheme` differ from `app/yard/product.toml`.

## Current limitations

- **Host architecture only:** Bundles compile for the current Mac architecture (`arm64` or `x86_64`).
- **Ad hoc signing only:** `script/bundle-macos` uses `codesign --sign -`. macOS Gatekeeper blocks downloaded ad-hoc-signed zips unless the user clears quarantine (`xattr -dr com.apple.quarantine <name>.app`) or Developer ID signing and notarization are added (see [[Roadmap]]).
- **macOS only:** Linux and Windows packaging do not exist yet.
