# Stages

YARD separates code into **dev** (in progress) and **production** (reviewed and fingerprinted in `production.json`) so unapproved code cannot ship in release bundles.

## How dev and production work

- **Dev code** lives in `src/dev/` of a crate, declared in `src/dev.rs`. Integration tests for dev parts start with `#![cfg(feature = "dev")]`.
- **Production code** lives directly in `src/`. Production code may only depend on production code.
- Crate roots (`src/lib.rs`, `src/<crate>.rs`, `src/main.rs`) and `src/dev.rs` contain only declarations, re-exports, attributes, and `fn main`. `feature = "dev"` may appear only in those files.
- Every staged crate (all workspace crates except `examples/*`) defines `default = ["dev"]` and depends on workspace crates with `default-features = false`, forwarding `<dep>/dev` in `dev`.

```text
Write in src/dev/ ─► List in UNDER_REVIEW (review.rs) ─► Verify with `cargo run -p yard dev`
        │                                                         │
        └────────── revise ◄── rejected ─── Review ─── approved ──┘
                                                          │
        List in main.rs ◄─ Stamp (YARD_PROMOTE) ◄─ Move to src/
```

## Stamping production parts

`app/yard/tests/stages.rs` computes 64-bit FNV-1a hashes of every file outside `dev/` and fails if any file differs from, is missing from, or is unlisted in `production.json`.

1. Move the module from `src/dev/<part>.rs` to `src/<part>.rs` and remove `#![cfg(feature = "dev")]` from its tests.
2. Run `cargo test -p yard --test stages` to verify the test rejects the unstamped part.
3. Stamp the part into `production.json`:

   ```sh
   YARD_PROMOTE=<crate>/<part> cargo test -p yard --test stages what_is_outside_dev_is_in_production
   ```

Stages apply to YARD's own crates. Your application under `app/<name>/` has no `dev` feature, uses YARD's production code only, and is skipped by the stage checks (the GPL check still covers it).

`cargo check -p yard --no-default-features` and `cargo xtask bundle` build production code only. See [[Test]] and [[Troubleshooting]].
