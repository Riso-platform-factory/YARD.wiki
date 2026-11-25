# Prerequisites

This page lists the tools required to build, run, test, and bundle a YARD application on macOS, to build, run, and bundle it on Linux, and to build and run it on Windows.

## Required tools

| Tool | Requirement | Purpose |
|---|---|---|
| macOS | macOS 12.0 or newer | Host and target; bundling is macOS-only today |
| Linux | Ubuntu 22.04 or newer, x86_64 (X11 or Wayland) | Builds, runs, and bundles (`.tar.gz`) |
| Windows | Windows 10 or newer, x86_64, with Visual Studio Build Tools ("Desktop development with C++": MSVC and the Windows SDK) | Builds, runs, and bundles (Inno Setup installer and `.zip`) |
| Rust toolchain | Rust 1.85 or newer (`stable`) | Workspace uses Rust `edition = "2024"` |
| Xcode | Full Xcode app with Metal toolchain | GPUI compiles Metal shaders during build |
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

3. On Linux (Ubuntu/Debian), install the system libraries GPUI builds and runs with, from Zed's `script/linux`:

   ```sh
   sudo apt-get install -y gcc g++ clang lld cmake pkg-config libasound2-dev libfontconfig-dev \
     libglib2.0-dev libssl-dev libvulkan1 mesa-vulkan-drivers libwayland-dev libx11-xcb-dev \
     libxkbcommon-x11-dev libzstd-dev
   ```

   Ubuntu 22.04 also needs `libstdc++-12-dev`. Steps 2 (Xcode) and 4 do not apply on Linux.

4. On Windows, install Rust with the MSVC toolchain (`rustup default stable-msvc`) and Visual Studio Build Tools with "Desktop development with C++". The Windows SDK's resource compiler puts the icon and version into the `.exe`. Steps 2 (Xcode) and 3 do not apply.

5. If your machine cannot compile Metal shaders or selects the wrong toolchain, see [[Troubleshooting]].

## Next steps

- Create and run your first app in [[Create an app|Create-an-App]].
