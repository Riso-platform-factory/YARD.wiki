# Contributing

This page explains how work on YARD itself is done, so that a contribution fits: who does what, the steps of one piece of work, stages, logging, and how a feature is proposed. The rules come from `AGENTS.md` in the repository, which is the reference.

## Who does what

YARD is built by a human owner with AI agents:

- **The owner** decides, reviews, and approves. Only the owner's word commits a change or promotes a part.
- **The lead agent** designs, writes prompts for the coding agent, reviews, runs the app, writes the documents (`.md` files), and commits. It does not write code.
- **The coding agent** writes the code from a prompt. It never commits, never pushes, and never edits a `.md` file.

A human contributor takes whichever role fits, but the steps stay the same.

## Before any work

1. Do what was asked, and only that. When the work needs something that was not asked for, say so and wait.
2. Do not ask again what was already decided: look in `AGENTS.md`, the roadmaps, and the feature contracts.
3. Change no file the task does not need.
4. Read how Zed solves the problem before designing a solution.

## The steps of one piece of work

1. **Contract.** A feature starts as a short contract in its roadmap's folder, `docs/<engine>/<slug>.md`: what it adds, the rules, the logging, the tests, what the test extension shows. It is approved before any code.
2. **Foundation.** The code goes in `src/dev/` of its crate, with tests and logging. Nothing is committed yet.
3. **In the application.** The real app uses the part where it belongs, not in a harness beside it.
4. **Test extension.** A crate in `examples/` exercises the part through the running app, with a `README.md` giving each case, its command, and what to look for. Without its parameter it does nothing. Nothing is staged to look like something else.
5. **Review.** Read the whole diff; run every check (tests with and without `dev`, the build without `dev`, clippy, fmt, new logging tests about 20 times); run every case of the test extension and read the trace; try to break what the change must guarantee.
6. **The owner's review**, with what changed, how to run each case, what was seen, what differs from the contract, and what was not verified.
7. **Commit**, only after approval. One concern per commit. Never push unless asked.
8. **Promotion**, only when the owner says so: move the part out of `dev/` and drop `#![cfg(feature = "dev")]` from its tests; leave nothing under review in `review.rs`; run the stages test once to see it refuse, then stamp with `YARD_PROMOTE`; check the moved files are byte for byte what was approved; run `cargo run` and `cargo run dev`; commit the promotion on its own.

Deferred work gets a comment where it belongs: `// TODO(<slug>): <what is missing>. <what unblocks it>.`

## Code rules

- Stages: [[Stages|Concepts-Stages]].
- Logging, mandatory for every crate and part: [[Logging|Concepts-Logging]].
- No engine hardcodes the product's name, version, file names, or variable names.
- Only `yard_ui` touches Zed's GPL crates. Copied Zed code keeps Zed's copyright and names the file it comes from.
- Views write no colors, font families, or pixel font sizes.
- Run the app during development with a throwaway home: `YARD_HOME=$(mktemp -d)`.

## Proposing a feature

Each engine has a roadmap in `docs/<engine>/roadmap.md`, a table of small features with their dependencies (`Needs`) and status (planned, dev, production). The missing platform pieces are in `docs/platform/roadmap.md` ([[Roadmap]]). Propose a feature by opening an issue that names the roadmap row (or proposes a new one) and what it would let an app do. A feature must be small and visible in the running app or in its log.

## Checks before a pull request

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo test --workspace --no-default-features
cargo check -p yard --no-default-features
```
