# Deep Links

This guide shows how an extension registers a URL handler for `<url_scheme>://<extension>/...` links, and how to check it on macOS with a bundled app and on Linux and Windows from the command line.

## Prerequisites

- `url_scheme` set in your application's `app/<name>/product.toml` (for example `url_scheme = "myapp"`; `cargo xtask new-app --scheme` sets it).
- macOS: URLs come through GPUI's `on_open_urls` and LaunchServices, from a `.app` bundle.
- Linux and Windows: URLs come as command-line arguments. The app runs as one instance, so a second start hands its URLs to the running one and exits. A start that finds the data folder locked by an instance still starting retries for up to 2 seconds; only the start that holds the lock listens for later starts.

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
   cargo xtask bundle macos --package yard --dev --env YARD_CHECK_HOME=/tmp/yard-urls --env YARD_CHECK_LIFECYCLE=info,yard_shell=debug --config /tmp/yard-check.toml
   open dist/yard-check.app
   open "yard-check://hello/open?token=secret"
   ```

   Check `/tmp/yard-urls/logs/lifecycle.jsonl` for `url-open{scheme=yard-check, host=hello}` and `handled`, with no `secret` logged.

## Linux

The same handler runs on Linux. A URL is an argument whose scheme is the product's `url_scheme`; other arguments are ignored and never logged.

1. Start the app, then start it again with a URL:

   ```sh
   export YARD_HOME=$(mktemp -d) YARD_LIFECYCLE=info,yard_shell=debug
   cargo run &
   cargo run -- "yard://hello/open?token=secret"
   ```

   The second start logs `instance-check{socket=…/instance/instance.sock}` and `sent to the running instance`, then exits with code 0 without opening a window.

2. The running instance logs `instance-request` with `received {urls=1}`, then `url-open{scheme=yard, host=hello}` and `handled`, or `refused {reason=no such extension}` when no extension of that name is registered. The token is never logged.

3. A start with no arguments asks the running instance to bring its window to the front (`activation requested`). The window manager or compositor may refuse: X11 window managers prevent focus stealing, and on Wayland GNOME and KDE mark the window as demanding attention instead.

URLs given to the first start wait until the extensions are loaded, as on macOS.

## Windows

Windows works the same way, over a named pipe instead of a socket. In PowerShell:

```powershell
$env:YARD_HOME = "$env:TEMP\yard-try"; $env:YARD_LIFECYCLE = "info,yard_shell=debug"
Start-Process target\debug\yard.exe
target\debug\yard.exe "yard://hello/open?token=secret"; $LASTEXITCODE
```

- The second start logs `instance-check{socket=\\.\pipe\<identifier>-instance-…}` and `sent to the running instance`, then exits with code 0.
- The running instance logs `instance-receive` with `read {bytes}`, then the same `instance-request` and `url-open` lines as on Linux.
- A start with no arguments restores the window if it is minimized and asks for the foreground; Windows may refuse the foreground.
- The pipe is open only to the same user, in the same logon session. With `YARD_HOME` set, the names carry a hash of the data folder, so a dev run never meets the installed app.
- Clicking a `yard://` link in a browser, or `Start-Process 'yard://…'`, needs the scheme in the registry, which the installer writes ([[Bundle for Windows|Bundle-for-Windows]]).
