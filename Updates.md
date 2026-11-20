# Updates

This guide explains how `yard_update` checks `update_url` for newer macOS releases, verifies and swaps the `.app` bundle atomically, and how to test updates locally.

## Prerequisites

- A semantic `version` (for example `0.1.0`) and an `update_url` in `product.toml` using `https://` (or `http://` to `127.0.0.1` or `localhost` for local testing).
- A static HTTPS host that serves `latest.json` and the `.zip` **without HTTP redirects** (`3xx` responses fail because `yard_update` uses `RedirectPolicy::NoFollow`). GitHub Releases download links redirect; static hosts such as GitHub Pages, S3, or a direct CDN work.

## How `yard_update` works

- **Check schedule:** Runs 5 seconds after startup, then every 24 hours (`30` s timeout, `64` KiB max response).
- **Release file format (`latest.json`):**

  ```json
  {
    "version": "0.2.0",
    "url": "https://example.com/myapp/myapp-0.2.0.zip",
    "sha256": "<hex digest printed by cargo xtask bundle macos --zip>"
  }
  ```

- **Install rules:** Only runs when executing from a writable `<something>.app/Contents/MacOS/` bundle and the disk `Info.plist` version is older than `version`. Downloads stream to a sibling temp folder (max `1` GiB, `10` minute timeout), verify SHA-256, reject zip paths with leading `/`, `..`, entries outside `<name>.app/`, or > `2` GiB unpacked (`zipinfo`), unpack via `ditto -x -k`, reject symlinks escaping `<name>.app`, verify `CFBundleIdentifier` and `CFBundleShortVersionString`, verify `codesign --verify --deep --strict`, atomically swap with `renamex_np(..., RENAME_SWAP)`, and show a toast with a **Restart** button (`cx.restart()`).
- **Fallback toast:** When running from `cargo run` or a read-only folder, `yard_update` logs `not installable` and shows `<name> <version> is available`.

## Test locally on one machine

1. Create a test config `/tmp/yard-check.toml` (with a copy of `app/yard/icon.png` at `/tmp/icon.png`) and build version `0.1.0`:

   ```sh
   mkdir -p /tmp/upd-srv /tmp/yard-apps
   cp app/yard/icon.png /tmp/icon.png
   cat > /tmp/yard-check.toml <<'EOF'
   name = "yard-check"
   version = "0.1.0"
   identifier = "vn.risotech.yard-check"
   url_scheme = "yard-check"
   icon = "icon.png"
   update_url = "http://127.0.0.1:8765/latest.json"
   EOF
   cargo xtask bundle macos --config /tmp/yard-check.toml --out /tmp/yard-apps
   ```

2. Build version `0.2.0` as a `.zip` and record the printed `sha256` hex string:

   ```sh
   sed 's/^version = .*/version = "0.2.0"/' /tmp/yard-check.toml > /tmp/yard-check-2.toml
   cargo xtask bundle macos --config /tmp/yard-check-2.toml --out /tmp/upd-srv --zip
   ```

3. Write `/tmp/upd-srv/latest.json` with the printed `sha256` and start a local HTTP server:

   ```sh
   cat > /tmp/upd-srv/latest.json <<'EOF'
   {"version": "0.2.0", "url": "http://127.0.0.1:8765/yard-check-0.2.0.zip", "sha256": "<hex>"}
   EOF
   (cd /tmp/upd-srv && python3 -m http.server 8765 --bind 127.0.0.1)
   ```

4. Launch the `0.1.0` bundle with a throwaway home:

   ```sh
   open --env YARD_CHECK_HOME=$(mktemp -d) --env YARD_CHECK_LIFECYCLE=info,yard_update=debug /tmp/yard-apps/yard-check.app
   ```

   After about 5 seconds, expect the toast `yard-check 0.2.0 is installed` with a **Restart** button. Clicking **Restart** opens version `0.2.0`.

## Security note

`yard_update` checks `sha256`, bundle identifier, version, and `codesign --verify` (ad hoc today), without a publisher signature. Protect write access to your `latest.json` host; Ed25519 manifest signatures and Developer ID verification are planned in [[Roadmap]].
