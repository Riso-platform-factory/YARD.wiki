# Create an App

This guide walks you through creating a repository from the YARD template, setting your app's identity, and running it for the first time.

## Prerequisites

Complete the setup in [[Prerequisites]].

## Steps

1. Open [Riso-platform-factory/YARD](https://github.com/Riso-platform-factory/YARD), choose **Use this template**, and clone your new repository:

   ```sh
   git clone https://github.com/<you>/<your-app>.git
   cd <your-app>
   ```

2. Edit `app/yard/product.toml` to give the app your name, version, reverse-domain identifier, and URL scheme:

   ```toml
   name = "myapp"
   version = "0.1.0"
   identifier = "com.example.myapp"
   url_scheme = "myapp"
   icon = "icon.png"
   ```

   See [[Product config|Product-Config]] for key validation rules and every name derived from `name`.

3. Replace `app/yard/icon.png` (currently a placeholder square) with your own square PNG of at least 512 × 512 pixels (1024 × 1024 recommended).

   ![The placeholder icon in app/yard/icon.png](images/icon.png)

4. Run the production app with a throwaway home directory so your personal config and logs stay untouched:

   ```sh
   MYAPP_HOME=$(mktemp -d) cargo run
   ```

   The first build fetches GPUI and Zed crates from git. Once compiled, a window opens with a custom title bar showing `myapp`, an empty body, and a lifecycle trace in the terminal.

5. Try the built-in shell actions in the running window:
   - Press `cmd-shift-p` to open the command palette (`command_palette::Toggle`).
   - Press `cmd-shift-n` (`File > New Window`) to open a second window.
   - Press `cmd-q` to quit, then re-run with the same `MYAPP_HOME` path to confirm windows restore.

   ![The command palette listing shell actions](images/palette.png)

6. Verify the workspace checks pass:

   ```sh
   cargo fmt --all --check
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   cargo check -p yard --no-default-features
   ```

   Expect all four commands to exit with status `0`.

## Next steps

- Inspect the workspace layout in [[Project structure|Project-Structure]].
- Build a feature in [[Write an extension|Write-an-Extension]].
