# Stages

This page explains YARD's two stages of code, **dev** and **production**, how the build and the tests keep them apart, and how a part moves from one to the other. It also says how an app team can keep this workflow or loosen it, and what that costs.

## Dev and production

- **Production** code was reviewed and approved. **Dev** is everything else. New code is dev.
- Production code uses only production code.
- The unit is a **part**: one top-level module of a crate, `src/<name>.rs` plus the folder `src/<name>/`. Its name is `<crate>/<name>`, for example `yard_update/install`.
- Dev parts are in `src/dev/`, declared in `src/dev.rs`. Production parts are in `src/`.
- The crate's root file (`src/<crate>.rs`, `lib.rs`, or `main.rs`) and `src/dev.rs` hold no code of their own: only module declarations, re-exports, attributes, and `fn main` in a binary. `feature = "dev"` is written only in those files.
- Every crate (except `examples/`) has a feature `dev`, on by default. Workspace crates depend on each other with `default-features = false`, and a crate's `dev` turns on `<dep>/dev`.
- Test files have no stage: `tests.rs`, `*_tests.rs`, `testing.rs`, and everything under `tests/`. An integration test of a dev part starts with `#![cfg(feature = "dev")]`.

## What runs where

| Command | Runs |
|---|---|
| `cargo run` | Production code only (the `dev` feature is on, but `main.rs` lists only production extensions) |
| `cargo run dev` | Production code plus the one part named in `UNDER_REVIEW` in `app/yard/src/dev/review.rs`, and what that file adds for it |
| `cargo check -p yard --no-default-features` | Builds the app with no dev code at all. Must succeed |
| `cargo test --workspace --no-default-features` | The production parts' tests alone. Must pass |
| `script/bundle-macos` | Builds with `--no-default-features`: a bundle holds production code only |

With nothing under review, `cargo run dev` prints `dev build {under_review=nothing}` and opens the same window as `cargo run`.

## The fingerprint ledger

`production.json` at the repository root lists every file of every production part with an FNV-1a fingerprint and the date it was stamped:

```json
"yard_update/install": {
  "files": { "crates/yard_update/src/install.rs": "…" },
  "promoted": "2026-11-19"
}
```

`cargo test -p yard --test stages` fails when a part outside `dev/` is not listed, a listed file differs, or a listed part is gone. So a production file cannot change silently: either the change is approved and stamped again, or the test is red.

## The flow of a part

```mermaid
flowchart LR
  A["Write it in src/dev/<br/>with tests and logging"] --> B["Name it in UNDER_REVIEW,<br/>add what it does to review.rs"]
  B --> C["Check it with cargo run dev<br/>and a test extension in examples/"]
  C --> D{Approved?}
  D -- no --> A
  D -- yes --> E["Move it out of dev/,<br/>drop the dev cfg line from its tests"]
  E --> F["Stamp it:<br/>YARD_PROMOTE=crate/part"]
  F --> G["List it in main.rs<br/>(for an extension)"]
```

To stamp a part after moving it:

```sh
YARD_PROMOTE=hello/card cargo test -p yard --test stages what_is_outside_dev_is_in_production
```

Several parts at once: `YARD_PROMOTE=hello/card,hello/settings`. The variable's name is fixed in `app/yard/tests/stages.rs`; it does not change when you rename the product. Run the test once without the variable first and see it refuse the part, so you know the stamp is what made it pass.

When a production part must change (a fix, an upgrade), change it, show what changed, and stamp it again.

## Should your team keep this?

The workflow comes from how YARD itself is built: one part reviewed at a time by a human, with AI agents writing code. It is strict on purpose.

| Option | How | What you lose |
|---|---|---|
| Keep it | Nothing to do | Nothing; you pay with a stamp step per approved change |
| Keep the ledger, skip `src/dev/` for your own crates | Write code in `src/` and stamp it in the same change | `cargo run dev` no longer separates "approved" from "in progress" for those crates |
| Drop the ledger | Delete `app/yard/tests/stages.rs` and `production.json`, and the stages step in `script/bundle-macos` (`cargo test -p yard --test stages`) | The guarantee that shipped engine code is exactly what was reviewed, and an easy check when you merge later YARD fixes |

Keep the GPL boundary test in every case: it is what keeps your licence situation known.
