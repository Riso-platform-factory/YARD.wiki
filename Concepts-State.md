# State

This page explains how what the user was looking at survives a restart. The layout engine saves **where** things are (the user layer, see [[Layout tree|Concepts-Layout-Tree]]); the state engine saves **what is in them**: each component's own state, the selected tabs, the zoom, and small values an extension wants to keep.

## What is kept, and where

| What | Who gives it | File |
|---|---|---|
| A node's state | Its view, through the `NodeState` trait | `data/state.json` |
| The selected tab of each `yard.tabs`, and the zoomed node | The shell | `data/state.json` |
| An extension's named values | The extension, through its handle | `data/store/<extension>.json` |
| Window places, sizes, named layouts, user layers | The shell | `data/window.json`, `data/session.json` |

All are JSON files with a `version`, written in one step (a crash never leaves half a file). There is no database: the data is small and written whole. A file that is missing, cannot be read, or has another `version` means a start without state: it is logged, not an error.

## A component's state

```rust
use yard_shell::NodeState;

impl NodeState for Counter {
    fn save_state(&self, _cx: &gpui::App) -> serde_json::Value {
        serde_json::json!({ "count": self.count })
    }
    fn restore_state(&mut self, state: serde_json::Value, _w: &mut gpui::Window, _cx: &mut gpui::Context<Self>) {
        self.count = state["count"].as_u64().unwrap_or(0);
    }
}

// in init:
ext.register_state::<Counter>(cx, "hello.counter");
```

- Give only what is needed to build the view again. Larger data, such as a document, is stored by the extension, and the state keeps a reference to it.
- The state is saved under the node's ID together with its component's ID, and given back the first time the node's view is created, if the node still has the same component.
- When the state changes, call `yard_shell::state_changed(cx)` from the view. The states are saved 300 ms after the last change, and at most 2 s after the first of a burst, so ten fast clicks write once and a crash loses little. They are saved once more when the app quits.

## An extension's own values

```rust
let starts = ext.stored(cx, "starts").and_then(|v| v.as_u64()).unwrap_or(0);
ext.store(cx, "starts", serde_json::json!(starts + 1));   // schedules a save
ext.unstore(cx, "old-key");
```

Another extension cannot read them. Do not store secrets here: the file is plain JSON. A store in the OS keychain is planned (`secrets`, see [[Roadmap]]).

## Seeing it work

With `layout_tour` wired into the dev build (see [[Test|How-to-Test]]):

```sh
export YARD_HOME=$(mktemp -d)
LAYOUT_TOUR=user-layer cargo run dev
# click "count" on card a three times, select tab d, click "zoom" on d, quit with cmd-q
LAYOUT_TOUR=user-layer cargo run dev
# a shows count: 3, d is selected and zoomed
```

The trace shows `state-save{windows, nodes}` at quit and `state-save{..., reason=change}` after a burst of clicks.
