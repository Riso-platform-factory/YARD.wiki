# State

While the layout engine saves **where** nodes sit, the state engine persists **what** views were showing and extension-scoped key-value data across restarts.

## Persistence files

All state files live in the data directory as versioned (`version: 1`) JSON written atomically via `yard_paths::write_atomic`. Missing, unreadable, or mismatched-version files log a warning or debug message and start clean.

| Data | Source | File |
|---|---|---|
| Per-node view state | Views implementing `yard_shell::NodeState` | `data/state.json` |
| Active tabs and zoomed node | Shell view state | `data/state.json` |
| Extension key-value entries | `ext.store` / `ext.stored` / `ext.unstore` | `data/store/<extension>.json` |
| Window bounds & open session | Shell window tracking | `data/window.json`, `data/session.json` |

## Component state and extension store

Register `NodeState` on a component with `ext.register_state::<V>(cx, "hello.counter")` and notify the shell on mutations:

```rust
impl NodeState for Counter {
    fn save_state(&self, _: &App) -> serde_json::Value {
        serde_json::json!({ "count": self.count })
    }
    fn restore_state(&mut self, state: serde_json::Value, _: &mut Window, _: &mut Context<Self>) {
        self.count = state["count"].as_u64().unwrap_or(0);
    }
}
// Call yard_shell::state_changed(cx) after updates.
```

Changes debounce (300 ms after the last change, at most 2 s after the first in a burst) and flush again on quit. Use `ext.store` only for small, non-secret JSON values; `data/store/<extension>.json` is unencrypted. See [[Extension API|Extension-API]] and [[Files and directories|Files-and-Directories]].
