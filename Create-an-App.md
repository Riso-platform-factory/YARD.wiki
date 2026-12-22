# Create an App

This guide walks you through creating a repository from the YARD template, making your own application with `cargo xtask new-app`, and running it for the first time.

## Prerequisites

Complete the setup in [[Prerequisites]].

## Steps

1. Open [Riso-platform-factory/YARD](https://github.com/Riso-platform-factory/YARD), choose **Use this template**, and clone your new repository:

   ```sh
   git clone https://github.com/<you>/<your-app>.git
   cd <your-app>
   ```

   Cloning or forking YARD instead works too; [[Update from YARD|Update-from-YARD]] handles both.

2. Make your application. It goes in `app/<name>/`, beside the sample in `app/yard/`, which stays YARD's own:

   ```sh
   cargo xtask new-app --name "My App" --identifier com.example.myapp --icon path/to/icon.png
   ```

   | Flag | Required | Default |
   |---|---|---|
   | `--name` | yes | Display name; its Linux name (`My App` → `my-app`) names the folder, the package, and the binary |
   | `--identifier` | yes | Reverse-domain identifier |
   | `--scheme` | no | Linux name without `-` (`myapp`) |
   | `--version` | no | `0.1.0` |
   | `--icon` | no | A neutral grey placeholder; give a square PNG of at least 512 × 512 (1024 × 1024 recommended) |

   `new-app` checks every value against the build config and the packaging rules of macOS, Linux, and Windows before writing anything. It refuses a name, identifier, or scheme that matches the sample's. It creates:

   ```text
   app/my-app/
     Cargo.toml     package and binary my-app, depending on YARD's crates
     build.rs       yard_build_config::build_script::run()
     product.toml   name, version, identifier, url_scheme, icon
     icon.png
     src/main.rs    yard_app::run(...) with your extension list (command_palette to start)
     src/menus.rs   the menu bar under your product's name
     README.md
     extensions/    your application's own extensions
   ```

   It sets `default-members = ["app/my-app"]` in the root `Cargo.toml` and adds your package to `Cargo.lock`. See [[Product config|Product-Config]] for every name derived from `name`.

3. Commit the application, `Cargo.toml`, and `Cargo.lock` together:

   ```sh
   git add -A && git commit -m "Create My App"
   ```

4. Run it with a throwaway home directory so your personal config and logs stay untouched:

   ```sh
   MY_APP_HOME=$(mktemp -d) cargo run
   ```

   On Linux and macOS the app refuses to run as root (exit code 1) unless `MY_APP_ALLOW_ROOT=true`.

   `cargo run` runs your application, because it is now the default member. The first build fetches GPUI and Zed crates from git. A window opens with a custom title bar showing `My App`, an empty body, and a lifecycle trace in the terminal. `cargo run -p yard` still runs the sample.

5. Try the built-in shell actions in the running window:
   - Press `cmd-shift-p` to open the command palette (`command_palette::Toggle`).
   - Press `cmd-shift-n` (`File > New Window`) to open a second window.
   - Press `cmd-q` to quit, then re-run with the same `MY_APP_HOME` path to confirm windows restore.

   ![The command palette listing shell actions](images/palette.png)

6. Verify the workspace checks pass:

   ```sh
   cargo fmt --all --check
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   cargo check -p yard --no-default-features
   ```

   Expect all four commands to exit with status `0`.

7. Run your application's starter test:

   ```sh
   cargo test -p my-app
   ```

   `new-app` writes `tests/startup.rs`. It boots your application headless with `yard_test::TestApp`: its real product, every extension in `src/startup.rs` (`EXTENSIONS`), and its menus. It checks that one window opens and that nothing logged an error, captured with `yard_test::capture_logs`. It is your starting point: see [[Test]]. Register your own extensions in `src/startup.rs`; `src/main.rs` only calls `yard_app::run_with_catalogs`.

## How an application is shaped

Every feature of your application is an extension that contributes YARD's components to the window's regions ([[Window regions|Window-Regions]]). The shell draws the regions and their controls:

- **A view** in the left or right side bar (`ext.register_view`). The left side bar's views get their icons in the Activity Bar, and a side bar with a view gets its toggle in the title bar.
- **An item** in the title bar, the status bar, or the Activity Bar (`ext.register_item`): an icon, a short text, a tooltip, and a click that runs an action or opens a popup.
- **A page** in the body (`ext.register_page`, `ext.open_page`). Each open page is a tab with a close button in the middle of the title bar.
- **The root** (`ext.place_root`): your layout tree, shown while no page is open. It has no tab.

Your application never draws its own tab strip, side bar, Activity Bar, title bar, or status bar, and never opens another kind of window: Settings and every other screen is a page in the main window. Settings are edited on the Settings page (`ext.register_editable_settings`), every text comes from your catalogs (`title_key` for view and page titles), and the platform's services ([[Extension API|Extension-API]]) come before any code of your own. When YARD lacks something or has a bug, report it to YARD and take the fix with [[Update from YARD|Update-from-YARD]] instead of changing YARD's folders.

## Next steps

- Inspect the workspace layout in [[Project structure|Project-Structure]].
- Build a feature in [[Write an extension|Write-an-Extension]].
- Read a whole application: `examples/pocket_tasks` (Pocket Tasks, a small to-do app shaped like what `new-app` creates) stores tasks in the data store, reads a settings section, ships English and Vietnamese, asks before discarding a draft, and has a tray menu; its `README.md` maps each feature to its guide. Run it with `cargo run -p pocket_tasks`. Your own app still lives in `app/<name>/`, never under `examples/`.
- Package it with `cargo xtask bundle` ([[Bundle for macOS|Bundle-for-macOS]], [[Linux|Bundle-for-Linux]], [[Windows|Bundle-for-Windows]]).
- Take later YARD fixes with [[Update from YARD|Update-from-YARD]].
