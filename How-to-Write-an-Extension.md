# How to Write an Extension

This page builds an extension step by step, the way `extensions/command_palette` is built: a crate, a component, an action with a key, a modal, a settings section, a stored value, logging, and tests. Start with [[Getting Started|Getting-Started]] if you have not made the `hello` crate yet; this page continues from it.

## 1. The crate

```text
extensions/hello/
├── Cargo.toml
├── src/hello.rs          root file: declarations only
├── src/dev.rs            declares the parts under development
├── src/dev/card.rs       a part: the code
└── tests/card.rs         integration tests (start with #![cfg(feature = "dev")])
```

`Cargo.toml` needs a `dev` feature, on by default, that passes `dev` on to every workspace crate it uses; those are depended on with `default-features = false`. The stages test checks both. Never depend on Zed's `ui` or `theme`: use `yard_ui`.

```toml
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
log.workspace = true
tracing.workspace = true

[dev-dependencies]
gpui = { workspace = true, features = ["test-support"] }
```

## 2. A component with state, an action, and a key

```rust
use gpui::{App, AppContext, Context, InteractiveElement, IntoElement, ParentElement, Render, Styled, Window};
use yard_shell::{Extension, NodeState};
use yard_ui::{Button, Label, v_flex};

gpui::actions!(hello, [Increment, Greet]);

pub fn init(cx: &mut App, ext: &Extension) {
    let _group = tracing::info_span!("hello-init").entered();

    // A counter card: its count is saved between runs.
    ext.register(cx, "hello.counter", &[], |node, _, _, cx| {
        let node = node.to_string();
        cx.new(|_| Counter { node, count: 0 }).into()
    });
    ext.register_state::<Counter>(cx, "hello.counter");

    // Keys: Increment only while a counter has the focus, Greet anywhere.
    ext.bind_keys(cx, &[
        ("ctrl-alt-i", Box::new(Increment), "hello"),
        ("ctrl-alt-g", Box::new(Greet), "Shell"),
    ]);
    ext.on_action::<Greet>(cx, |_, _window, _cx| tracing::info!("greet"));

    ext.place_root(cx, "root", "yard.row");
    ext.place(cx, "left", "hello.counter", "root", "children");
    ext.place(cx, "right", "hello.counter", "root", "children");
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
        let mut card = v_flex().size_full().p_4().gap_2();
        if let Some(handle) = yard_shell::focus_handle(cx, &self.node) {
            card = card
                .track_focus(&handle)
                .key_context("hello")
                .on_action(cx.listener(|this, _: &Increment, _, cx| this.increment(cx)));
        }
        let this = cx.entity().downgrade();
        card.child(Label::new(format!("{}: {}", self.node, self.count)))
            .child(Button::new("increment", "+1").on_click(move |_, cx| {
                this.update(cx, |this, cx| this.increment(cx)).ok();
            }))
    }
}
```

What to notice:

- `register` gives the shell a factory; views are created when the window opens.
- `focus_handle(cx, node)` + `key_context` makes the card take part in focus: a click focuses it, and `ctrl-alt-i` reaches only the focused card. `yard::FocusLeft`/`Right` move between cards.
- `state_changed` asks the shell to save soon. Quit and start again with the same `YARD_HOME`: both counts are back.

## 3. A modal

Model it on `command_palette`, which opens a `ModalView` from a window-wide action:

```rust
gpui::actions!(hello, [About]);

// in init:
let modal_ext = ext.clone();
ext.on_action::<About>(cx, move |_, window, cx| {
    modal_ext.toggle_modal(window, cx, |_, cx| AboutModal { focus: cx.focus_handle() });
});
```

```rust
use gpui::{DismissEvent, EventEmitter, FocusHandle, Focusable};
use yard_ui::{Modal, ModalHeader, ModalView, Section};

struct AboutModal { focus: FocusHandle }
impl EventEmitter<DismissEvent> for AboutModal {}
impl Focusable for AboutModal {
    fn focus_handle(&self, _: &App) -> FocusHandle { self.focus.clone() }
}
impl ModalView for AboutModal {}
impl Render for AboutModal {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let this = cx.entity().downgrade();
        v_flex().track_focus(&self.focus).child(
            Modal::new("about")
                .header(ModalHeader::new().headline("About hello").on_dismiss(move |_, cx| {
                    this.update(cx, |_, cx| cx.emit(DismissEvent)).ok();
                }))
                .section(Section::new().child(Label::new("A YARD extension."))),
        )
    }
}
```

`escape` and a click outside close it too. Because `About` is a GPUI action, it shows in the command palette as `hello: about`.

## 4. A settings section

```rust
#[derive(serde::Deserialize, serde::Serialize, Default)]
#[serde(default)]
struct HelloSettings { greeting: String }

impl yard_settings::Settings for HelloSettings {
    const KEY: &'static str = "hello";
}

// in init:
ext.register_settings::<HelloSettings>(cx);
```

Read it while drawing with `yard_settings::get::<HelloSettings>(cx)`, and redraw on change with `yard_settings::observe::<HelloSettings>(cx, ...)`. Users write `{"hello": {"greeting": "hi"}}` in `settings.json`.

## 5. A stored value

```rust
let starts = ext.stored(cx, "starts").and_then(|v| v.as_u64()).unwrap_or(0) + 1;
ext.store(cx, "starts", serde_json::json!(starts));
```

## 6. Items in the title bar and status bar

```rust
ext.register(cx, "hello.status", &[], |_, _, _, cx| cx.new(|_| StatusItem).into());
ext.place(cx, "hello_status", "hello.status", "status_bar", "right");
```

Or a ready-made toggle that shows and hides a side panel:

```rust
ext.place_with_props(cx, "toggle_side", "yard.toggle", "status_bar", "left",
    serde_json::json!({ "node": "side", "icon": "info", "tooltip": "Side panel" }));
```

## 7. Logging

Every extension logs from the start: one `info_span!` group per main operation (`hello-init`), `debug!` for its steps, `trace!` for per-frame work, `WARN` for a handled problem, `info!` for an expected refusal, `ERROR` only for a bug. See [[Logging|Concepts-Logging]].

## 8. Tests

See [[Test|How-to-Test]]: a GPUI test that opens a window over your extension, simulates keys, and checks what happened, plus a logging test in its own file.

## 9. Wire it in

- While it is dev: list it in `app/yard/src/dev/review.rs` and name its part in `UNDER_REVIEW`, then `YARD_HOME=$(mktemp -d) cargo run dev`.
- Once approved: move the part out of `dev/`, stamp it (`YARD_PROMOTE=hello/card cargo test -p yard --test stages what_is_outside_dev_is_in_production`), and list `("hello", hello::init)` in `app/yard/src/main.rs`. See [[Stages|Concepts-Stages]].

## Read next

- `extensions/command_palette/src/palette.rs`: a complete bundled extension (actions, keys, a modal with a text input and a scrolling list, key hints, logging).
- `examples/layout_tour`: one case per layout feature, each a small working example of the API.
