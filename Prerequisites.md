# Prerequisites

This page lists the tools required to build, run, test, and bundle a YARD application on macOS.

## Required tools

| Tool | Requirement | Purpose |
|---|---|---|
| macOS | macOS 12.0 or newer | Only supported host and target OS today |
| Rust toolchain | Rust 1.85 or newer (`stable`) | Workspace uses Rust `edition = "2024"` |
| Xcode | Full Xcode app with Metal toolchain | GPUI compiles Metal shaders during build |
| Python | Python 3.11 or newer | `script/bundle-macos` parses `product.toml` with `tomllib` |
| Git | Any recent version | Fetches GPUI and Zed crates from git and manages your repository |

## Setup steps

1. Install Rust via [rustup](https://rustup.rs/) and verify the compiler version:

   ```sh
   rustc --version
   ```

   Expect `rustc 1.85.0` or newer.

2. Install Xcode from the Mac App Store, select it, and install the Metal toolchain:

   ```sh
   sudo xcode-select -s /Applications/Xcode.app
   xcodebuild -downloadComponent MetalToolchain
   ```

   Expect `xcode-select -p` to print `/Applications/Xcode.app/Contents/Developer`.

3. Verify Python 3.11 or newer (only needed if you run `script/bundle-macos`):

   ```sh
   python3 --version
   ```

   Expect `Python 3.11` or higher.

4. If your machine cannot compile Metal shaders or selects the wrong toolchain, see [[Troubleshooting]].

## Next steps

- Create and run your first app in [[Create an app|Create-an-App]].
