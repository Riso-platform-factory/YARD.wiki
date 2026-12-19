# Write an Extension

This guide shows how to create a new extension crate under `extensions/`, register components, actions, settings, state, and title/status bar items, and wire it into `app/yard` through YARD's dev and production stages.

> **Your own application's extensions** use the same API with no stages. Put the crate in `app/<name>/extensions/hello/`, add that path (or `"app/<name>/extensions/*"`) to `workspace.members` in the root `Cargo.toml`, depend on it from `app/<name>/Cargo.toml`, and list `("hello", hello::init)` in `EXTENSIONS` in `app/<name>/src/startup.rs`. What it shows goes in the window's regions: views, items, and pages ([[Window regions|Window-Regions]]). [[Update from YARD|Update-from-YARD]] keeps those files and members as yours.

## Prerequisites

- A working YARD workspace from [[Create an app|Create-an-App]].
- Familiarity with [[Extensions]] and [[Stages]].

## Steps

1. Create the crate skeleton under `extensions/hello/` (the workspace already matches `extensions/*`):

   ```text
   extensions/hello/
   ├── Cargo.toml
   ├── src/hello.rs
   ├── src/dev.rs
   └── src/dev/card.rs
   ```

   Create `extensions/hello/Cargo.toml` with the required `dev` feature and `default-features = false` on workspace dependencies:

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
   dev = ["yard_shell/dev", "yard_ui/dev", "yard_settings/dev"]

   [dependencies]
   gpui.workspace = true
   yard_shell = { workspace = true, default-features = false }
   yard_ui = { workspace = true, default-features = false }
   yard_settings = { workspace = true, default-features = false }
   serde.workspace = true
   serde_json.workspace = true
   tracing.workspace = true

   [dev-dependencies]
   gpui = { workspace = true, features = ["test-support"] }
   ```

   Add `extensions/hello/src/hello.rs` and `extensions/hello/src/dev.rs` containing only module declarations:

   ```rust
   // extensions/hello/src/hello.rs
   #[cfg(feature = "dev")]
   pub mod dev;
   ```

   ```rust
   // extensions/hello/src/dev.rs
   mod card;
   pub use card::*;
   ```

   Expect `cargo check -p hello` to succeed with zero errors.

2. Implement the extension in `extensions/hello/src/dev/card.rs` with a stateful component, a focused action, a window-wide action, a settings section, and a bar item:

   ```rust
   use gpui::{App, AppContext, Context, InteractiveElement, IntoElement, ParentElement, Render, Styled, Window};
   use yard_shell::{Extension, NodeState};
   use yard_ui::{Button, Headline, Label, TextColor, v_flex};

   gpui::actions!(hello, [Increment, Greet]);

   #[derive(serde::Deserialize, serde::Serialize, Default)]
   #[serde(default)]
   struct HelloSettings {
       greeting: String,
   }

   impl yard_settings::Settings for HelloSettings {
       const KEY: &'static str = "hello";
   }

   pub fn init(cx: &mut App, ext: &Extension) {
       let _group = tracing::info_span!("hello-init").entered();
       ext.register_settings::<HelloSettings>(cx);

       ext.register(cx, "hello.counter", &[], |node, _, _, cx| {
           let node = node.to_string();
           cx.new(|_| Counter { node, count: 0 }).into()
       });
       ext.register_state::<Counter>(cx, "hello.counter");

       ext.bind_keys(cx, &[
           ("ctrl-alt-i", Box::new(Increment), "hello"),
           ("ctrl-alt-g", Box::new(Greet), "Shell"),
       ]);
       ext.on_action::<Greet>(cx, |_, _, _| tracing::info!("greet"));

       ext.place_root(cx, "root", "yard.row");
       ext.place(cx, "left", "hello.counter", "root", "children");
       ext.place(cx, "right", "hello.counter", "root", "children");
       ext.place_with_props(
           cx,
           "toggle_right",
           "yard.toggle",
           "status_bar",
           "left",
           serde_json::json!({ "node": "right", "icon": "info", "tooltip": "Toggle right" }),
       );
       tracing::debug!("initialized");
   }

   struct Counter {
       node: String,
       count: u64,
   }

   impl Counter {
       fn increment(&mut self, cx: &mut Context<Self>) {
           self.count += 1;
           tracing::debug!(node = %self.node, count = self.count, "incremented");
           yard_shell::state_changed(cx);
           cx.notify();
       }
   }

   impl NodeState for Counter {
       fn save_state(&self, _: &App) -> serde_json::Value {
           serde_json::json!({ "count": self.count })
       }
       fn restore_state(&mut self, state: serde_json::Value, _: &mut Window, _: &mut Context<Self>) {
           self.count = state["count"].as_u64().unwrap_or(0);
       }
   }

   impl Render for Counter {
       fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
           let greeting = &yard_settings::get::<HelloSettings>(cx).greeting;
           let mut card = v_flex().size_full().p_4().gap_2();
           if let Some(handle) = yard_shell::focus_handle(cx, &self.node) {
               card = card
                   .track_focus(&handle)
                   .key_context("hello")
                   .on_action(cx.listener(|this, _: &Increment, _, cx| this.increment(cx)));
           }
           let this = cx.entity().downgrade();
           card.child(Headline::new(format!("{}: {}", self.node, self.count)))
               .child(Label::new(greeting.clone()).color(TextColor::Muted))
               .child(Button::new("increment", "+1").on_click(move |_, cx| {
                   this.update(cx, |this, cx| this.increment(cx)).ok();
               }))
       }
   }
   ```

3. Wire `hello` into the dev build in `app/yard/Cargo.toml` and `app/yard/src/dev/review.rs`:

   ```toml
   # app/yard/Cargo.toml
   [features]
   dev = [..., "hello/dev"]

   [dependencies]
   hello = { path = "../../extensions/hello", default-features = false }
   ```

   ```rust
   // app/yard/src/dev/review.rs
   pub(crate) const UNDER_REVIEW: &[&str] = &["hello/card"];
   // In run(), after the sample's own extensions:
   let mut extensions: Vec<(&'static str, yard_app::Init)> = vec![("review", announce)];
   extensions.extend_from_slice(crate::startup::EXTENSIONS);
   extensions.push(("hello", hello::dev::init));
   yard_app::run(app, &extensions, crate::menus::menus);
   ```

4. Run the dev build with a throwaway home:

   ```sh
   YARD_HOME=$(mktemp -d) cargo run -p yard dev
   ```

   You should see two counter cards side by side, a toggle icon in the status bar, and `hello-init` debug lines in the terminal. Clicking a card and pressing `ctrl-alt-i` increments only that card, and `cmd-shift-p` lists `hello: greet`.

5. To promote `hello/card` to production: move `src/dev/card.rs` to `src/card.rs`, export it from `src/hello.rs`, move `("hello", hello::init)` into `EXTENSIONS` in `app/yard/src/startup.rs`, clear `UNDER_REVIEW`, and stamp with `YARD_PROMOTE=hello/card cargo test -p yard --test stages what_is_outside_dev_is_in_production`.

## Reference

- Complete method list: [[Extension API|Extension-API]]
- Built-in widgets: [[UI kit|UI-Kit]]
- Real bundled example: `extensions/command_palette/src/palette.rs`
