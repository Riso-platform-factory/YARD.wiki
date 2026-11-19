# Troubleshooting

This page lists common problems, how to recognise them, and what to do. Start by finding the logs: [[Files and directories|Reference-Files-and-Directories]].

## Where are the logs?

| Run | Diagnostic log | Lifecycle trace |
|---|---|---|
| `YARD_HOME=/tmp/x cargo run` | `/tmp/x/logs/yard.log` | The terminal, and `/tmp/x/logs/lifecycle.jsonl` |
| `cargo run` without a home | `~/Library/Logs/yard/yard.log` | The terminal |
| A bundle (release build) | `~/Library/Logs/<name>/<name>.log` | Off, unless started with `open --env <NAME>_LIFECYCLE=info dist/<name>.app` |

## The build fails on Metal shaders

GPUI compiles Metal shaders with Xcode's tools while it builds. If the error mentions `metal`, `xcrun`, or a missing Metal toolchain:

- Install Xcode (not only the command-line tools) and select it: `sudo xcode-select -s /Applications/Xcode.app`.
- Recent Xcode versions ship the Metal toolchain as a separate component: `xcodebuild -downloadComponent MetalToolchain`.
- If several Metal toolchains are installed and the wrong one is picked, select one with the `TOOLCHAINS` environment variable (`export TOOLCHAINS=<toolchain identifier>`) before `cargo build`.

## `stages` fails: "fingerprint differs", "is new", "is gone"

```text
production code is not as the user approved it. ...
  rule 8: yard_ui/theme_setting: crates/yard_ui/src/theme_setting.rs fingerprint differs
```

A production file changed, was added outside `dev/`, or was removed. If the change is intended and approved, stamp the part:

```sh
YARD_PROMOTE=yard_ui/theme_setting cargo test -p yard --test stages what_is_outside_dev_is_in_production
```

and commit `production.json` with the change. If not, revert the file. See [[Stages|Concepts-Stages]]. `script/bundle-macos` runs this test first, so a red stages test also stops bundling.

## `stages` fails: "rule 4" or "rule 5", or root files hold code

- `rule 4`: `feature = "dev"` appears outside a root file (`src/<crate>.rs`, `lib.rs`, `main.rs`, `dev.rs`).
- `rule 5`: a crate lacks a `dev` feature on by default, depends on a workspace crate without `default-features = false`, or does not pass `<dep>/dev` on.
- A root file holds code: move the code into a part (a module of its own).

## `gpl_boundary` fails

A crate other than `yard_ui` depends, directly or through a dependency, on one of Zed's GPL crates (`ui`, `theme`, ...). Draw through `yard_ui` instead; if `yard_ui` lacks the piece, wrap it there.

## `cargo metadata --offline` fails inside a test

The `stages` and `gpl_boundary` tests run `cargo metadata --offline`. Fetch the dependencies first: `cargo fetch` (or any build).

## My `settings.json` (or `keymap.json`) is ignored

- Check you edit the file of the home in use: with `YARD_HOME=/tmp/x` it is `/tmp/x/config/settings.json`, not `~/.config/yard/...`.
- Read the trace or `yard.log` for a `WARN`: `the settings file cannot be read: ...` (not valid JSON; comments are not allowed) or `section theme cannot be read: ...` (a value of the wrong type keeps the whole section at its defaults).
- An unknown theme name: `theme <name> is not registered`.

## A URL does nothing

- `cargo run` never receives URLs: build a bundle and open it once ([[Deep links|How-to-Deep-Links]]).
- Read the trace for `refused {reason=...}`: wrong scheme, no host, no extension of that name, or no handler.
- Another app may own the scheme (for example a dev bundle with the same scheme). Use distinct schemes per channel.

## "App can't be opened" / "unidentified developer" after downloading

Gatekeeper blocks downloaded apps that are not signed with a Developer ID and notarized. YARD signs ad hoc only (planned: [platform roadmap](Roadmap) #5). For testing only: `xattr -dr com.apple.quarantine /path/to/<name>.app`.

## The update check never runs or never finds anything

| Symptom in the trace | Cause |
|---|---|
| `no update address` | No `update_url` in the product config used for the build |
| Build error about `update_url` | It is `http://` to a host other than `127.0.0.1`/`localhost`, or not a URL |
| Build error about `version` | `version` is not semver while `update_url` is set |
| `WARN update check of <host> failed: the server answered 302 ..., a redirect, which is not followed` | The URL redirects (GitHub Releases links do). Host `latest.json` where it is served directly |
| `up to date {version}` | The release file's version is not newer |
| `not installable ...` and an "available" toast | Not running from a writable `<name>.app` (for example `cargo run`) |
| `not downloaded: the bundle on disk is already version ...` | The bundle on disk was already replaced |
| `WARN update install of ... failed: ...` | A check failed: digest, identifier, version, zip contents, or `codesign --verify`. The running bundle is unchanged |

The first check runs 5 s after start, then every 24 hours. See [[Release server|How-to-Release-Server]].

## The window opens off-screen or in an odd layout

The place, size, session, and layout are remembered. Quit and delete `data/window.json`, `data/session.json`, `data/layout.json` (or start with a fresh `YARD_HOME`). `reset layout` from code (`ext.reset_layout`) drops the user layer.

## A panic

It is in the diagnostic log with a backtrace, and in the trace every open group ends failed (`✗`). Run with `YARD_LIFECYCLE=info,<your_crate>=debug` to see the steps before it.
