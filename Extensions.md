# Extensions

Extensions are Rust crates compiled into the application that contribute views, actions, settings, and URL handlers through a `yard_shell::Extension` handle.

## How extensions load

Each application's composition root (`app/<name>/src/main.rs`, made by `cargo xtask new-app`) passes a slice of `(name, init)` pairs to `yard_app::run`. Your own extensions live in `app/<name>/extensions/`; YARD's bundled ones in `extensions/`. Each extension exposes `pub fn init(cx: &mut gpui::App, ext: &yard_shell::Extension)` and runs during startup before any window opens. There is no runtime plugin loading.

```text
main.rs ─► yard_log::start ─► Paths::from_env ─► app-init (settings, theme, keys)
        ─► extensions-load: init(cx, ext) in list order
        ─► early URL handover ─► user keymap & menus ─► open session/main window ─► update check
```

## Namespaces and isolation

The name assigned in `main.rs` (for example `"command_palette"`) acts as the extension's namespace. The shell validates every registration against it:

| Contribution | Rule |
|---|---|
| Extension name | Lowercase ASCII slug (`yard` is reserved for the shell, `extensions` for the settings section that turns extensions off); duplicates are refused |
| Component IDs | `<extension>.<component>`; extensions only register their own, and may place shell containers (`yard.*`) |
| Window-wide actions | `ext.on_action` only accepts actions in `<extension>::*` |
| Settings & store | `Settings::KEY` must equal `<extension>`; `ext.store` writes only to `store/<extension>.json` |
| Named layouts & URLs | Named layouts use `<extension>.<name>`; deep links route `<scheme>://<extension>/...` |

## Boundaries

Extensions never draw the window frame, depend on Zed's GPL crates, hardcode colors or pixel font sizes, or construct file paths manually. Views use `yard_ui` components, `TextColor`, `palette(cx)`, and `Extension` methods. See [[Extension API|Extension-API]] and [[Write an extension|Write-an-Extension]].
