# Bundle for macOS

This guide shows how to package a YARD application into a macOS `.app`, a release `.zip`, and a disk image, signed ad hoc or with your Developer ID, using `cargo xtask bundle macos`.

`cargo xtask` is in `dev/`: it runs from the repository with the default `dev` feature.

## Prerequisites

- macOS with Xcode and Rust 1.85+ ([[Prerequisites]]).
- A valid `product.toml` with a square PNG `icon` of at least 512 × 512 ([[Product Config|Product-Config]]).

## Steps

1. Build a production `.app` of the workspace's default member (your application after `cargo xtask new-app`, from `app/<name>/product.toml`) into `dist/`:

   ```sh
   cargo xtask bundle macos
   ```

   Pass `--package <name>` to bundle another application, for example `--package yard` for the sample.

   It prints one line per step (`stages`, `build`, `icon`, `bundle`, `sign`), then the path of `dist/<name>.app`. Without signing settings the app is signed ad hoc, with the entitlements of the config if it names some.

2. Add `--zip` to also make `dist/<name>-<version>.zip` and print `sha256 <hex>` for `yard_update`:

   ```sh
   cargo xtask bundle macos --zip
   ```

3. Use another config or output folder:

   ```sh
   cargo xtask bundle macos --config path/to/product.toml --out /tmp/out --zip
   ```

4. Build one app for Apple silicon and Intel (a universal binary): add `universal = true` under `[release.macos]`, or pass `--universal` for one run. Install the second Rust target first: `rustup target add x86_64-apple-darwin` (or `aarch64-apple-darwin` on an Intel Mac). The bundle builds both, joins them with `lipo`, and checks the result with `lipo -archs` before signing.

   ```sh
   cargo xtask bundle macos --universal
   lipo -archs dist/<Name>.app/Contents/MacOS/<binary>   # x86_64 arm64
   ```

5. Sign with your Developer ID, notarize, and make a disk image. Add to `product.toml`:

   ```toml
   [release.macos]
   dmg = true
   entitlements = "entitlements.plist"   # relative to product.toml

   [release.macos.signing]
   identity = "Developer ID Application: Acme Co (AB12CD34EF)"
   notarize = true                       # default
   ```

   Give the secrets through the environment, never in the config:

   | Variable | Holds | Needed when |
   |---|---|---|
   | `MACOS_CERTIFICATE`, `MACOS_CERTIFICATE_PASSWORD` | the identity's `.p12`, base64 | the machine does not have the identity in its keychains, such as CI |
   | `APPLE_NOTARIZATION_KEY`, `APPLE_NOTARIZATION_KEY_ID`, `APPLE_NOTARIZATION_ISSUER_ID` | an App Store Connect API key (`.p8`, base64) | `notarize = true` |

   Then run `cargo xtask bundle macos --zip`. The steps are `stages`, `build`, `keychain`, `icon`, `bundle`, `sign`, `notarize`, `staple`, `zip`, `dmg`, and the last lines are `sha256 <hex>`, `dmg-sha256 <hex>`, and the app's path. You get `<name>.app`, `<name>-<version>.zip`, and `<name>-<version>.dmg`:
   - The app is signed with `--options runtime`, `--timestamp`, and your entitlements, then notarized and stapled.
   - The zip is made after stapling.
   - The disk image holds the app and a link to `/Applications`. It is signed under `<identifier>.dmg`, notarized, and stapled.

6. Check the result:

   ```sh
   codesign -dv --verbose=4 "dist/<name>.app"     # Authority=Developer ID Application: …, flags=0x10000(runtime)
   spctl -a -vv -t exec "dist/<name>.app"         # accepted, once notarized
   open --env YARD_HOME=$(mktemp -d) "dist/<name>.app"
   ```

   For a dev-only test bundle (URL schemes or updates before promotion), pass `--dev --env KEY=VALUE` with `--package yard` and a config whose `name`, `identifier`, and `url_scheme` differ from `app/yard/product.toml`. In such a bundle `<name>-bin` is the process that runs, so it is signed under the config's `identifier`; macOS notifications need that. Keep the bundle out of `/tmp`: macOS refuses notifications to an app there.

## What xtask guarantees

- **Your keychains.** With `MACOS_CERTIFICATE`, the certificate goes into a temporary keychain, first in your search list during the run. Afterwards, even after a failure, a panic, or Ctrl-C, that keychain is deleted and leaves the search list; your other keychains, the login keychain included, are not touched.
- **`--out` is all or nothing.** The app, zip, and disk image are built in a staging folder and moved into `--out` together. After a failure or an interrupt, `--out` is exactly as it was.
- **Ctrl-C.** SIGINT, SIGTERM, and SIGHUP stop xtask before its next step. It cleans up and exits with code 130.
- **Secrets.** They are removed from the environment of the `cargo` commands xtask runs. `cargo xtask` itself compiles xtask with your environment, so in CI build xtask in an earlier step (`cargo build -p xtask`) and give the secrets only to the bundling step.
- **Privacy permissions.** With `[permissions.macos]` ([[Product Config|Product-Config]]), `Info.plist` gets the usage descriptions, each translation gets `Contents/Resources/<language>.lproj/InfoPlist.strings`, and the resource entitlements are generated outside the bundle and used by ad hoc and Developer ID signing. Each file passes `plutil -lint` before signing; descriptions never appear in the logs.
- **Logs.** Warnings and errors go to `xtask.log` in `CARGO_TARGET_DIR` (or `target/`), never in `--out`. `XTASK_LIFECYCLE=debug` shows every step in the trace.

## Current limitations

- **Host architecture only:** bundles are built for the current Mac's architecture (`arm64` or `x86_64`).
- **Gatekeeper needs notarization:** an ad hoc or un-notarized app downloaded from the internet is blocked unless the user clears quarantine (`xattr -dr com.apple.quarantine <name>.app`).
- **macOS only:** Linux and Windows packaging are planned in the `packaging` slice ([[Roadmap]]).
