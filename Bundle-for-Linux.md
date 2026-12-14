# Bundle for Linux

This guide shows how to package a YARD application for Linux with `cargo xtask bundle linux`: a `.tar.gz` (the default), a Flatpak, or a `.deb` or `.rpm` package. Every format holds the app, a menu entry that registers its URL scheme and file types, icons, and, when the product gives one, its AppStream metadata.

`cargo xtask` is in `dev/`: it runs from the repository with the default `dev` feature.

## Prerequisites

- Linux, with the packages in [[Prerequisites]]. On any other system the command refuses at once.
- A valid `product.toml` with a square PNG `icon` of at least 512 × 512 ([[Product Config|Product-Config]]).
- `tar` and `sha256sum`, which every Linux base system has.
- Optional: a `[release.linux]` section for the menu entry's comment and categories and the AppStream template ([[Product Config|Product-Config]]).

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
     share/applications/<identifier>.desktop     menu entry: Comment, Categories, StartupWMClass=<identifier>,
                                                 MimeType with the URL scheme and the file types
     share/metainfo/<identifier>.metainfo.xml    with [release.linux] metainfo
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

## Flatpak

```sh
cargo xtask bundle linux --format flatpak --out dist/flatpak
flatpak-builder --user --install-deps-from=flathub --force-clean --install build-dir dist/flatpak/<identifier>.json
flatpak run <identifier>
```

The first command writes the manifest `<identifier>.json`, the metadata under `share/`, `vendor.tar` (the dependencies from `cargo vendor --locked`, Git ones included), and `cargo-config.toml`. It works on any system with Cargo; `flatpak-builder` builds on Linux, offline, with the Freedesktop 26.08 runtime and the Rust extension. Add `--manifest-only` to write the manifest and metadata without vendoring.

- The app is built from the checkout's current commit, so commit first: a working tree whose `Cargo.lock`, `Cargo.toml`, or application package differs from that commit is refused. Build the manifest on the machine that wrote it.
- Permissions: Wayland, fallback X11, IPC, and the GPU; the network only with `network = true`. No home, host, or bus access: files come through the portals. `flatpak info --show-permissions` also lists `x11`, which Flatpak writes beside `fallback-x11` for older versions; with Wayland the app gets no X11 socket.
- The updater does not run inside a Flatpak. Only the 512-pixel icon is included, because Flatpak refuses larger ones.
- The manifest is for local builds and testing. Flathub wants per-crate sources and a manifest written by the publisher.

## `.deb` and `.rpm`

```sh
cargo xtask bundle linux --format deb --out dist     # needs cargo-deb
cargo xtask bundle linux --format rpm --out dist     # needs cargo-generate-rpm
sudo apt install ./dist/<name>_<version>_<arch>.deb
sudo dnf install ./dist/<name>-<version>-1.<arch>.rpm
```

They need `license`, `license_file`, and `description` (or `comment`) in `[release.linux]`, and the `.deb` also `maintainer`. The app is in `/usr/bin`, the metadata in `/usr/share`, the licence in `/usr/share/licenses/<name>/` (and `/usr/share/doc/<name>/copyright` in the `.deb`), with no install script. The package manager installs, upgrades, and removes it. The dependencies are the libraries the binary links; `libwayland-client` and `libvulkan`, which GPUI loads at run time, are not declared. Packages are not signed.

`examples/linux_packaging_fixture/` in the repository is a complete example, with the commands for each format and what to check.

## Review bundles

`--dev --env KEY=VALUE` builds a review bundle with a product other than production. Its Linux `<name>` must differ from production's too. Its `bin/<name>` is a small `sh` script, which sets the `--env` values and runs `libexec/<name> dev`.

## Limits

- The app needs glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36, and later), because it is built on Ubuntu 22.04.
- When the install path holds a space or `%`, GIO and the generic `xdg-open` of xdg-utils 1.1.3 may not start the app from the menu entry or a URL. `install.sh` warns. The command `~/.local/bin/<name>` still works.
