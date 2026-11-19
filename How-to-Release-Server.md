# How to Set Up a Release Server

This page explains how a YARD app finds and installs updates on macOS, what the release file looks like, every rule the app enforces, where you can host the files, and how to test it all on one machine. Everything here is implemented in `crates/yard_update` (`check.rs`, `install.rs`).

## Turn it on

Add `update_url` to the product config and build:

```toml
# app/yard/product.toml
version = "0.1.0"                                   # must be semver with update_url
update_url = "https://example.github.io/myapp/latest.json"
```

Without `update_url` the app never checks (`no update address` in the trace). The build refuses a URL that is not `https://`, except `http://` to `127.0.0.1` or `localhost` for local tests.

## The release file

```json
{
  "version": "0.2.0",
  "url": "https://example.github.io/myapp/myapp-0.2.0.zip",
  "sha256": "9f2c...e1"
}
```

- `version`: a semantic version. Newer means greater by semver precedence than the running app's version.
- `url`: the `.zip` made by `script/bundle-macos --zip`.
- `sha256`: the hex digest printed by that same command.
- All three are required. Unknown fields are ignored.

## What the app does

```mermaid
sequenceDiagram
  participant App as App (running bundle)
  participant Host as Release host
  participant Disk as Folder of the .app
  Note over App: 5 s after start, then every 24 h
  App->>Host: GET latest.json (no redirects, ≤ 64 KiB, 30 s)
  Host-->>App: {version, url, sha256}
  alt not newer
    Note over App: debug up to date
  else newer, and running from a writable NAME.app
    App->>Host: GET url (no redirects, ≤ 1 GiB, within 10 min)
    Host-->>App: zip, streamed to a private temp folder beside the .app
    Note over App: sha256 matches?<br/>zip entries: no absolute path, no "..",<br/>only NAME.app/, ≤ 2 GiB unpacked<br/>ditto -x -k → exactly one NAME.app folder<br/>no symlink pointing outside it<br/>Info.plist: same identifier, the release's version<br/>codesign --verify --deep --strict
    App->>Disk: renamex_np(RENAME_SWAP): new and running bundle exchanged in one step
    Note over App: toast "NAME 0.2.0 is installed" [Restart]
  else newer, but not installable (cargo run, read-only folder)
    Note over App: toast "NAME 0.2.0 is available" (once per version per run)
  end
```

### The check

| Rule | Detail |
|---|---|
| When | 5 seconds after start, then every 24 hours while the app runs. One check at a time |
| Address | `https://`, or `http://` only to `127.0.0.1` or `localhost` |
| Redirects | **Not followed.** A `3xx` answer is a failure, so an `https` address can never lead to plain `http` |
| Answer | Read up to 64 KiB; longer is a failure. Must be JSON with `version`, `url`, `sha256` |
| Time | 30 seconds |
| Failure | A `WARN` with the reason (no network, error status, timeout, broken file, unreadable version); no toast; the next check runs at its time |
| Privacy | The logs name the address's **host** only, never its path or query |

### The download

| Rule | Detail |
|---|---|
| Only from a bundle | The executable must be inside `<something>.app/Contents/MacOS/`, in a folder the user can write. Otherwise (`cargo run`, a read-only `/Applications`) nothing is downloaded; the "available" toast tells the user instead |
| Only if needed | Skipped if the bundle on disk is already this version or newer (an `INFO` `not downloaded`). At most one install per version per run |
| Address | Same rule as `update_url`: `https://`, or `http://` to `127.0.0.1`/`localhost` |
| Redirects | **Not followed** here either |
| Size and time | At most 1 GiB, within 10 minutes. The time limit covers the download only, not the checks after it |
| Staging | A private temporary folder (owner-only) created beside the bundle, named `.<name>-update-...`; the zip is streamed there while its SHA-256 is computed |

### The checks before installing

Each failure leaves the running bundle exactly as it was, removes the temporary folder, and logs a `WARN`:

1. The digest equals `sha256`.
2. The zip's entry list (`zipinfo`) has no absolute path, no `..` component, nothing outside `<name>.app/`, and at most 2 GiB unpacked.
3. It unpacks (`ditto -x -k`) to exactly one folder named `<name>.app`, and nothing else.
4. No symbolic link inside it points outside it.
5. Its `Info.plist` has the running product's identifier and the release's version, both read as strings (`plutil -extract ... -expect string`).
6. `/usr/bin/codesign --verify --deep --strict` passes on it.

### The install

One atomic exchange on the same volume: `renamex_np` with `RENAME_SWAP` swaps the new bundle and the running one, so `<name>.app` is a complete bundle at every moment, even if the process is killed. The old bundle ends up in the temporary folder and is removed with it. The running process keeps its files until it exits.

Then a toast: `<name> <version> is installed`, with a **Restart** button. Without a click, the new version runs at the next start.

## Hosting

The app follows no redirects, for `latest.json` **and** for the zip. Pick hosts that answer `200` directly.

| Host | `latest.json` | The zip |
|---|---|---|
| **GitHub Pages** (`https://<owner>.github.io/<repo>/latest.json`) | Works: static, served directly | Works if the file fits in a repository (GitHub refuses files over 100 MB) |
| **GitHub Releases** download links (`.../releases/download/v0.2.0/...` or `.../releases/latest/download/...`) | **Does not work**: they answer with a redirect | **Does not work** for the same reason |
| S3, Cloudflare R2, a CDN, your own server | Works with a direct URL | Works |

If you use a custom domain, use the final URL (no `http`→`https` or `www` redirect in front of it).

## Test it on one machine

You need two configs that are **not** the real product's (the dev bundle refuses the real name, identifier, or scheme), and a local server.

Run these from the repository root. `icon` is relative to the config file, so a copy of the icon goes beside it.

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
```

1. Build version 0.1.0 into the "installed" folder:

   ```sh
   script/bundle-macos --config /tmp/yard-check.toml --out /tmp/yard-apps
   ```

2. Build version 0.2.0 as a release:

   ```sh
   sed 's/^version = .*/version = "0.2.0"/' /tmp/yard-check.toml > /tmp/yard-check-2.toml
   script/bundle-macos --config /tmp/yard-check-2.toml --out /tmp/upd-srv --zip
   # prints: sha256 <hex>
   ```

3. Write the release file and serve the folder:

   ```sh
   cat > /tmp/upd-srv/latest.json <<EOF
   {"version": "0.2.0", "url": "http://127.0.0.1:8765/yard-check-0.2.0.zip", "sha256": "<hex>"}
   EOF
   (cd /tmp/upd-srv && python3 -m http.server 8765 --bind 127.0.0.1)
   ```

4. Open the old version with a throwaway home:

   ```sh
   open --env YARD_CHECK_HOME=$(mktemp -d) --env YARD_CHECK_LIFECYCLE=info,yard_update=debug /tmp/yard-apps/yard-check.app
   ```

   After about 5 s: the toast `yard-check 0.2.0 is installed`. `plutil -p /tmp/yard-apps/yard-check.app/Contents/Info.plist` now shows `0.2.0`.

5. Click **Restart**: the new run's first log line says `yard-check 0.2.0`.

6. Put a wrong `sha256` in `latest.json` and repeat from step 1: no install, a `WARN`, the bundle unchanged.

These are production bundles (no `--dev`), so they behave exactly as a shipped app.

## Security notes

- **Integrity, not authenticity.** The SHA-256 sits in the same file as the URL. Anyone who can change `latest.json` can point it at their own zip with a matching digest. The zip must still carry your identifier and pass `codesign --verify`, but with ad hoc signing that proves only that the bundle is intact, not who made it.
- Protect the host of `latest.json` like a signing key: who can write it can run code on your users' Macs.
- Planned: a publisher signature (Ed25519) on the release file checked against a public key in the product config (#6 `signed-updates`, as Tauri and Sparkle do), and requiring the running bundle's Developer ID Team ID (#5). See [[Roadmap]].
