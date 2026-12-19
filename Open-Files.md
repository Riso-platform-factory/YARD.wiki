# Open Files

<!-- tour-gif -->
<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/file_open_tour.gif" alt="The startup file handler reports the delivered note" width="960" /></p>
<p><sub><code>FILE_OPEN_TOUR=on cargo run -p yard dev</code>: Deliver a sample note through the startup file event and read the Opened 1 file toast. Native runs receive these paths when the system opens an associated file.</sub></p>
<!-- /tour-gif -->

This guide shows how an application declares the file types it opens, how an extension receives those files, and how to check it on macOS. The full reference is `docs/src/building/opening-files.md` in the repository.

## Prerequisites

- A YARD application made with `cargo xtask new-app` (see [[Create an App|Create-an-App]]).
- macOS: files opened from Finder come through GPUI's `on_open_urls` as `file://` URLs, from a `.app` bundle.
- Linux and Windows: files come as command-line arguments. A second start hands them to the running instance and exits, as it does for [[deep links|Deep-Links]].

## Steps

1. **Declare the type** in `app/<name>/product.toml`:

   ```toml
   [[file_types]]
   name = "Lab Note"
   extensions = ["labnote"]            # lowercase, without the dot
   mime_type = "application/x-labnote"
   rank = "owner"                      # "owner", "default" (the default), or "alternate"
   ```

   Use `rank = "owner"` for your own format: on macOS it declares the type `<identifier>.labnote`. Use `default` or `alternate` for formats other applications define, such as `md`.

2. **Claim the extension** in your extension's `init`:

   ```rust
   ext.on_open_files(cx, &["labnote"], |paths, cx| {
       // every path is absolute; it may not exist yet
   });
   ```

   One extension owns each file extension, and claims are case-insensitive. Files arrive after the first window opens, in one batch per owner.

3. **Try it from the command line:**

   ```sh
   cargo run -- notes.labnote
   ```

   With `<NAME>_LIFECYCLE=info,yard_shell=debug`, the trace shows `files-ready`, `file-open{extension=labnote}` with `routed`, and `files-deliver{handler=<your extension>, count=1}` around your handler. A file nobody claims is refused with `no handler`, a folder with `no extension`. No line holds a path.

4. **Try it from Finder (macOS):** bundle with `cargo xtask bundle macos`, then:

   ```sh
   plutil -p <App>.app/Contents/Info.plist | grep -A8 CFBundleDocumentTypes
   open -a <App>.app notes.labnote
   ```

   Opening a file while the app runs reaches the same window; no second copy starts.

5. **Test it** with `yard_test`: after `TestApp` boots, call `yard_shell::open_files(cx, vec![path])` and check what your extension did.

## What bundling registers

| System | Registration |
|---|---|
| macOS | `CFBundleDocumentTypes`, and for `owner` types `UTExportedTypeDeclarations` |
| Linux | `MimeType=` in the `.desktop` file, a shared-mime-info package, `update-mime-database` in `install.sh` |
| Windows | A ProgID per extension and `OpenWithProgids` under `HKCU\Software\Classes`; another application's default is never overwritten |

Folders are not registered.
