# How to Set Up CI

This page lists the checks every change of a YARD app should pass, and gives a **suggested** GitHub Actions workflow to run them. **The template does not ship any workflow file yet** (`.github/workflows/` does not exist; it is [platform roadmap](Roadmap) #1, `ci-template`). Copy the workflow below into your repository and adjust it; it has not been run by the YARD project.

## The checks

Run them locally before you push:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo clippy --workspace --all-targets --no-default-features -- -D warnings
cargo test --workspace
cargo test --workspace --no-default-features
cargo check -p yard --no-default-features
```

| Command | What it guards |
|---|---|
| `cargo fmt --all --check` | Formatting |
| `cargo clippy ... -D warnings` | Lints, with dev code and without it |
| `cargo test --workspace` | All tests, dev code included. This runs `app/yard/tests/`: `stages` (production files match `production.json`), `gpl_boundary` (only `yard_ui` uses Zed's GPL crates), `product_config`, `product_names` |
| `cargo test --workspace --no-default-features` | The production parts' tests alone |
| `cargo check -p yard --no-default-features` | The app builds with no dev code: production uses only production |

## Why the runner must be macOS

GPUI's macOS backend compiles Metal shaders at build time, and YARD has only been run on macOS. Use a macOS runner (`macos-latest` or a pinned `macos-15`/`macos-26` image). A Linux job could at most run `cargo check` of the crates without GPUI; it is not part of the suggestion below.

## Suggested workflow (not shipped in the template)

`.github/workflows/ci.yml`:

```yaml
# Suggested CI for an app made from the YARD template.
# Not shipped by the template yet (platform roadmap #1); adjust before relying on it.
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: macos-latest
    timeout-minutes: 90
    steps:
      - uses: actions/checkout@v4

      - uses: dtolnay/rust-toolchain@stable
        with:
          components: rustfmt, clippy

      # GPUI compiles Metal shaders. Recent Xcode versions download the
      # Metal toolchain separately; this step is harmless if it is present.
      - name: Metal toolchain
        run: xcodebuild -downloadComponent MetalToolchain || true

      - uses: Swatinem/rust-cache@v2

      - name: Format
        run: cargo fmt --all --check

      - name: Clippy (dev)
        run: cargo clippy --workspace --all-targets -- -D warnings

      - name: Clippy (production only)
        run: cargo clippy --workspace --all-targets --no-default-features -- -D warnings

      - name: Tests (dev)
        run: cargo test --workspace

      - name: Tests (production only)
        run: cargo test --workspace --no-default-features

      - name: Build without dev code
        run: cargo check -p yard --no-default-features
```

Notes:

- The first build fetches GPUI and Zed's crates from git at a pinned revision; `rust-cache` keeps them between runs.
- The `stages` and `gpl_boundary` tests call `cargo metadata --offline`, which works once the dependencies are fetched by the build.
- GPUI tests run headless with GPUI's test platform; they do not open real windows.

## When CI fails on `production.json`

`stages` fails with lines such as:

```text
rule 8: yard_shell/shell: crates/yard_shell/src/shell.rs fingerprint differs
```

A production file changed. Either the change was not meant (revert it), or it was approved: stamp the part again and commit `production.json` with the change:

```sh
YARD_PROMOTE=yard_shell/shell cargo test -p yard --test stages what_is_outside_dev_is_in_production
```

See [[Stages|Concepts-Stages]] and [[Troubleshooting]].

## Next

Releases: [[CD|How-to-CD]].
