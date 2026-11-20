# Contributing

This page summarizes YARD's development workflow and code rules from `AGENTS.md` in the repository.

## Workflow and roles

YARD separates design/review from implementation:

1. **Contract:** Every feature starts as a short specification in `docs/<engine>/<slug>.md` approved before code is written.
2. **Dev implementation:** New code is written in `src/dev/` of its crate with unit/GPUI tests and logging tests, never committed directly to production.
3. **App wiring and test extension:** The running app exercises the part, backed by an example in `examples/` with a `README.md` documenting each case and command.
4. **Review and verification:** Read the full diff, run every workspace check, run logging tests 20 times, run every example case, and inspect the lifecycle trace.
5. **Commit and promotion:** After owner approval, commit the work, move the part out of `src/dev/`, drop `#![cfg(feature = "dev")]` from its tests, stamp `production.json` with `YARD_PROMOTE`, verify `cargo run` and `cargo run dev`, and commit the promotion separately.

Deferred work is marked inline with `// TODO(<slug>): <what is missing>. <what unblocks it>.`.

## Code rules

- **Stages:** Follow the `dev` / `production` split enforced by `app/yard/tests/stages.rs` ([[Stages]]).
- **Logging:** Every crate logs main operations in `tracing::info_span!` groups from the start ([[Logging]]).
- **Product independence:** Engines never hardcode app names, file names, or env variables.
- **GPL boundary:** Only `yard_ui` depends on Zed's GPL crates or contains adapted Zed GPL code (preserving Zed's copyright notice and source path).
- **Theme compliance:** Views use `yard_ui` widgets, `TextColor`, `palette(cx)`, and rem units rather than hardcoded colors or pixel font sizes.
- **Throwaway home:** Always pass `YARD_HOME=$(mktemp -d)` when running locally.

## Checks before opening a pull request

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo clippy --workspace --all-targets --no-default-features -- -D warnings
cargo test --workspace
cargo test --workspace --no-default-features
cargo check -p yard --no-default-features
```
