# Getting Started

This page takes you from "Use this template" to a running app with an extension of your own. It assumes a Mac; YARD has not been run on Linux or Windows yet.

## 1. Prerequisites

| Tool | Why |
|---|---|
| Rust stable, recent enough for **edition 2024** (1.85 or newer) | The workspace uses `edition = "2024"` |
| Xcode, with its Metal toolchain | GPUI compiles Metal shaders when it builds |
| Python 3.11 or newer | `script/bundle-macos` reads `product.toml` with `tomllib` |
| Git | |

If the build stops on a Metal shader step, see [[Troubleshooting]].

## 2. Create your repository

1. On [Riso-platform-factory/YARD](https://github.com/Riso-platform-factory/YARD), press **Use this template**, then **Create a new repository**.
2. Clone it:

```sh
git clone https://github.com/<you>/<your-app>.git
cd <your-app>
```

A repository made from a template starts with **one commit and no shared history** with YARD. [[Upgrading from YARD|How-to-Upgrade-YARD]] explains what that means for later fixes.

## 3. First run

```sh
YARD_HOME=$(mktemp -d) cargo run
```

- `cargo run` builds `app/yard` (the workspace's default member) and runs **production code only**.
- `YARD_HOME` moves the app's three directories (`config/`, `data/`, `logs/`) under one folder. Use a throwaway one every time you try something, so your real settings, layout, and logs stay untouched. The variable's name comes from the product's name: an app named `myapp` reads `MYAPP_HOME` (see [[Product config|Concepts-Product-Config]]).
- The first build fetches GPUI and Zed's crates from git and takes a while.

You get one window: a title bar drawn by YARD showing `yard`, and an empty body. The terminal prints the lifecycle trace (debug builds print it by default).

Things to try:

- **Command palette:** `cmd-shift-p`. It lists every action available where the focus is, with its keys. Type to filter, `enter` to run.
- **Menus:** the `View` menu has Zoom, Hide Node, Select Next/Previous Tab, and Focus Left/Right/Up/Down. `File > New Window` (`cmd-shift-n`) opens a second window.
- **Quit** with `cmd-q`, start again with the same `YARD_HOME`: the windows come back where they were.

![The command palette listing the shell's actions](images/palette.png)

## 4. Run the dev build

```sh
YARD_HOME=$(mktemp -d) cargo run dev
```

`cargo run dev` runs production code **plus the one part under review**, named in `UNDER_REVIEW` in `app/yard/src/dev/review.rs`. With nothing under review it prints `dev build {under_review=nothing}` and shows the same empty window. See [[Stages|Concepts-Stages]].

## 5. Write a first extension

An extension is a crate with an `init(cx, ext)` function. YARD's rules put new code in a `dev/` folder until it is approved, so the first version lives there.

**`extensions/hello/Cargo.toml`**

```toml
[package]
name = "hello"
version = "0.1.0"
edition.workspace = true
publish.workspace = true
license.workspace = true

[lib]
path = "src/hello.rs"

[features]
default = ["dev"]
dev = ["yard_shell/dev", "yard_ui/dev"]

[dependencies]
gpui.workspace = true
yard_shell = { workspace = true, default-features = false }
yard_ui = { workspace = true, default-features = false }
tracing.workspace = true
```

**`extensions/hello/src/hello.rs`** (the root file holds only declarations):

```rust
#[cfg(feature = "dev")]
pub mod dev;
```

**`extensions/hello/src/dev.rs`**

```rust
mod card;
pub use card::*;
```

**`extensions/hello/src/dev/card.rs`**

```rust
use gpui::{App, AppContext, Context, IntoElement, ParentElement, Render, Styled, Window};
use yard_shell::Extension;
use yard_ui::{Headline, Label, TextColor, v_flex};

/// The extension's init, listed by the composition root.
pub fn init(cx: &mut App, ext: &Extension) {
    let _group = tracing::info_span!("hello-init").entered();
    ext.register(cx, "hello.card", &[], |_node, _slots, _window, cx| {
        cx.new(|_| Card).into()
    });
    ext.place_root(cx, "greeting", "hello.card");
    tracing::debug!("placed");
}

struct Card;

impl Render for Card {
    fn render(&mut self, _: &mut Window, _: &mut Context<Self>) -> impl IntoElement {
        v_flex()
            .size_full()
            .p_4()
            .gap_2()
            .child(Headline::new("Hello"))
            .child(Label::new("from the hello extension").color(TextColor::Muted))
    }
}
```

The workspace already includes every crate under `extensions/`. Now wire it into the **dev** build only:

**`app/yard/Cargo.toml`**: add the dependency, and pass `dev` on:

```toml
[features]
default = ["dev"]
dev = [ ..., "hello/dev"]

[dependencies]
hello = { path = "../../extensions/hello", default-features = false }
```

**`app/yard/src/dev/review.rs`**: name the part under review and add the extension to the list:

```rust
pub(crate) const UNDER_REVIEW: &[&str] = &["hello/card"];
// ...
crate::startup::run(
    product,
    &[
        ("review", announce),
        ("command_palette", command_palette::init),
        ("hello", hello::dev::init),
    ],
    crate::menus::menus,
);
```

Run it:

```sh
YARD_HOME=$(mktemp -d) cargo run dev
```

The card fills the window's body. In the trace you see `extension-init{extension=hello}` with `hello-init` inside it, at `debug`, because `cargo run dev` turns on `debug` for the crates named in `UNDER_REVIEW`.

When you are happy with it, move it to production: [[Stages|Concepts-Stages]] gives the steps (move `card.rs` out of `dev/`, stamp it with `YARD_PROMOTE`, then list `("hello", hello::init)` in `app/yard/src/main.rs`).

The full guide is [[Write an extension|How-to-Write-an-Extension]].

## 6. Run the checks

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo test --workspace --no-default-features
cargo check -p yard --no-default-features
```

[[CI|How-to-CI]] explains each one.

## Next

- Give the app your name, identifier, and icon: [[Rebrand|How-to-Rebrand]].
- Learn the layout model: [[Layout tree|Concepts-Layout-Tree]].
