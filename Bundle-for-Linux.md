# Bundle for Linux

This guide shows how to package a YARD application into a Linux `.tar.gz` with `cargo xtask bundle linux`. The package holds the app, a menu entry that registers its URL scheme, icons, and an install script, laid out as Zed's.

`cargo xtask` is in `dev/`: it runs from the repository with the default `dev` feature.

## Prerequisites

- Linux, with the packages in [[Prerequisites]]. On any other system the command refuses at once.
- A valid `product.toml` with a square PNG `icon` of at least 512 × 512 ([[Product Config|Product-Config]]).
- `tar` and `sha256sum`, which every Linux base system has.

## Steps

1. Build the package of the workspace's default member (your application after `cargo xtask new-app`):

   ```sh
   cargo xtask bundle linux --out dist
   ```

   Pass `--package <name>` to choose another application (`--package yard` for the sample), and `--config <file>` to use another `product.toml`.

   It runs the stages check, builds the release binary without debug data, makes the icons, lays out the package, and archives it. Then it prints `sha256 <hex>` and, last, the archive's path.

2. What comes out, with `<name>` the product name in lower case with dashes (`Lab Notes Pro` → `lab-notes-pro`):

   ```text
   dist/<name>-<version>-linux-<arch>.tar.gz     the package
   dist/<name>.app/                              the same, unpacked
     bin/<name>                                  the app
     share/applications/<identifier>.desktop     menu entry; MimeType=x-scheme-handler/<url_scheme>;
     share/icons/hicolor/512x512/apps/<identifier>.png
     share/icons/hicolor/1024x1024/apps/<identifier>.png   only when the icon is at least 1024 × 1024
     install.sh
   ```

   Icons are resized from the config's PNG and never scaled up. The package is not signed, as Zed's is not.

3. Install it:

   ```sh
   tar -xzf dist/<name>-<version>-linux-<arch>.tar.gz -C /tmp
   sh /tmp/<name>.app/install.sh
   ```

   The app goes to `~/.local/<name>.app`, the command to `~/.local/bin/<name>`, and the menu entry to `$XDG_DATA_HOME/applications` (else `~/.local/share/applications`), with absolute paths. The script then runs `update-desktop-database` when present, and warns of any library `ldd` does not find. Running it again replaces the install. The previous install is kept until every step has succeeded, and is put back after a failure or an interrupt.

4. Check that a URL reaches the app:

   ```sh
   <NAME>_LIFECYCLE=info,yard_shell=debug ~/.local/bin/<name> &
   xdg-mime query default x-scheme-handler/<url_scheme>     # <identifier>.desktop
   xdg-open '<url_scheme>://<extension>/path'
   ```

   The running instance logs `instance-request` with `received {urls=1}`, then `url-open{scheme=<url_scheme>}`, which ends in `handled` or `refused {reason=no such extension}`. When no instance runs, `xdg-open` starts the app with the URL, and the URL waits until the extensions are loaded. See [[Deep links|Deep-Links]].

## Review bundles

`--dev --env KEY=VALUE` builds a review bundle with a product other than production. Its Linux `<name>` must differ from production's too. Its `bin/<name>` is a small `sh` script, which sets the `--env` values and runs `libexec/<name> dev`.

## Limits

- The app needs glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36, and later), because it is built on Ubuntu 22.04.
- When the install path holds a space or `%`, GIO and the generic `xdg-open` of xdg-utils 1.1.3 may not start the app from the menu entry or a URL. `install.sh` warns. The command `~/.local/bin/<name>` still works.
