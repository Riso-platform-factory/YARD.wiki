# Deep Links

This guide shows how an extension registers a URL handler for `<url_scheme>://<extension>/...` links on macOS and how to verify it using a bundled app.

## Prerequisites

- `url_scheme` set in `app/yard/product.toml` (for example `url_scheme = "myapp"`).
- macOS (URL handling runs through GPUI's `on_open_urls` and macOS LaunchServices from a `.app` bundle).

## Steps

1. Register one URL handler in your extension's `init`:

   ```rust
   pub fn init(cx: &mut gpui::App, ext: &yard_shell::Extension) {
       ext.on_open_url(cx, |url, cx| {
           // Avoid logging `url` directly because paths or queries may hold tokens.
           tracing::debug!("url received");
           let _ = cx.active_window();
       });
   }
   ```

   - The URL host selects the extension (`myapp://hello/open?id=42` routes to `hello`).
   - Calling `on_open_url` twice for the same extension logs an `ERROR` and keeps the first handler.
   - URLs that arrive at launch before extensions load are queued and delivered in order after `extensions_loaded`.
   - Wrong scheme, missing host, unknown extension, missing handler, or invalid URLs log `INFO refused {reason}`.
   - `yard_shell` logs only `scheme` and `host` in `url-open{scheme, host}`.

2. Build a macOS bundle (`cargo run` is not a `.app` bundle, so macOS does not route URLs to it):

   ```sh
   cargo xtask bundle macos
   ```

   Expect `dist/<name>.app` with `CFBundleURLTypes` in `Contents/Info.plist`.

3. Open the bundle once so LaunchServices registers its scheme, then send a test URL:

   ```sh
   open --env MYAPP_HOME=$(mktemp -d) dist/myapp.app
   open "myapp://hello/open?id=42"
   ```

   Expect macOS to route the URL to the running instance without launching a second copy.

4. To test a dev extension before promotion, build a `--dev` bundle with a distinct config name, identifier, and URL scheme:

   ```sh
   cp app/yard/icon.png /tmp/icon.png
   cat > /tmp/yard-check.toml <<'EOF'
   name = "yard-check"
   version = "0.1.0"
   identifier = "vn.risotech.yard-check"
   url_scheme = "yard-check"
   icon = "icon.png"
   EOF
   cargo xtask bundle macos --dev --env YARD_CHECK_HOME=/tmp/yard-urls --env YARD_CHECK_LIFECYCLE=info,yard_shell=debug --config /tmp/yard-check.toml
   open dist/yard-check.app
   open "yard-check://hello/open?token=secret"
   ```

   Check `/tmp/yard-urls/logs/lifecycle.jsonl` for `url-open{scheme=yard-check, host=hello}` and `handled`, with no `secret` logged.
