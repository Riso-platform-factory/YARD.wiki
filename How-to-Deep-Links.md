# How to Handle Deep Links

This page shows how an extension handles URLs such as `myapp://hello/open?id=42`: from a browser link, from `open` in a terminal, or from another app. macOS only, and only for a bundled app.

## How a URL is routed

- The product config's `url_scheme` (`yard` in the template) is written into the bundle's `Info.plist` (`CFBundleURLTypes`) by `script/bundle-macos`.
- macOS starts the app for such a URL, or hands it to the copy that is already running. No second copy starts.
- **The URL's host names the extension**: `myapp://hello/open?id=42` goes to the extension `hello`, which receives the whole URL as a string. An extension handles only the URLs that name it.
- URLs that arrive before the extensions are loaded (the URL that started the app) are kept and handed over, in order, once they are.

## Handle it

```rust
pub fn init(cx: &mut gpui::App, ext: &yard_shell::Extension) {
    ext.on_open_url(cx, |url, cx| {
        // url is the whole string, e.g. "myapp://hello/open?id=42"
        tracing::debug!("url received");   // do not log the URL itself: it may hold a token
        // parse it and act...
    });
}
```

- One handler per extension. A second `on_open_url` is refused with an `ERROR`.
- The handler runs on the main thread. To act on a window, find one with `cx.active_window()` or `cx.windows()`.

## What is refused

Each with an `INFO` `refused {reason}` inside `url-open{scheme, host}` and nothing else:

- another scheme;
- no host (`myapp:hello`);
- a host that is not a loaded extension;
- an extension without a handler;
- a URL that does not parse.

## Privacy

A URL can carry a token. The shell logs only the scheme and the host (`url-open{scheme=myapp, host=hello}`), never the path or the query. Do the same in your handler.

## Test it

`cargo run` is not a bundle, so macOS never sends it URLs. Build a bundle and open it once so LaunchServices registers the scheme:

```sh
script/bundle-macos
open --env YARD_HOME=$(mktemp -d) dist/yard.app
open "yard://hello/open?id=42"
```

To try an extension that is still dev, build a **dev bundle** under another name, identifier, and scheme (the script refuses the real ones):

```sh
cp app/yard/icon.png /tmp/icon.png
cat > /tmp/yard-check.toml <<'EOF'
name = "yard-check"
version = "0.1.0"
identifier = "vn.risotech.yard-check"
url_scheme = "yard-check"
icon = "icon.png"
EOF
script/bundle-macos --dev --env YARD_CHECK_HOME=/tmp/yard-urls --config /tmp/yard-check.toml
open dist/yard-check.app
open "yard-check://hello/open?token=secret"
```

The trace (run with `YARD_CHECK_LIFECYCLE=info,yard_shell=debug` in another `--env`) shows `url-open{scheme=yard-check, host=hello}` and `handled`, and never `secret`.

## Not yet

Opening files and folders (dropping a file on the Dock icon), a command-line launcher (`myapp <path>`), and URL handling on Linux and Windows.
