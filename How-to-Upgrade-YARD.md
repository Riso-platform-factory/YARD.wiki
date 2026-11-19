# How to Take Later YARD Changes

This page explains how an app made from the template can take later fixes and features from YARD. There is no tooling for this yet ([platform roadmap](Roadmap) #8, `upstream-updates`, waits on a decision): this page gives the manual procedure and what to watch for.

## Why it is not automatic

- A repository made with **Use this template** starts with one commit and **no shared history** with YARD.
- The engines are not published crates (`publish = false`); they live in your repository as source.

So taking a change from YARD means merging source across two unrelated histories.

## The procedure

1. Add YARD as a remote and fetch it:

   ```sh
   git remote add yard https://github.com/Riso-platform-factory/YARD.git
   git fetch yard
   ```

2. Work on a branch:

   ```sh
   git switch -c take-yard-fixes
   ```

3. Take the changes, one of two ways.

   **Cherry-pick** the YARD commits you want (best for a few fixes):

   ```sh
   git log --oneline yard/main            # find the commits
   git cherry-pick <sha> [<sha>...]
   ```

   **Merge** everything (the first time needs `--allow-unrelated-histories`, and conflicts everywhere both sides touched):

   ```sh
   git merge --allow-unrelated-histories yard/main
   ```

   After the first merge, later merges of `yard/main` only bring new commits.

4. Resolve conflicts. Expect them in `product.toml`, `icon.png`, `README.md`, `app/yard/src/main.rs`, `menus.rs`, `review.rs`, and `production.json`. Keep your product config and your extension list.

5. Re-stamp `production.json` for every production part the change touched. The `stages` test lists them:

   ```sh
   cargo test -p yard --test stages
   # rule 8: yard_shell/shell: crates/yard_shell/src/shell.rs fingerprint differs
   YARD_PROMOTE=yard_shell/shell,yard_update/install cargo test -p yard --test stages what_is_outside_dev_is_in_production
   ```

   Review what changed in those files before stamping: the stamp says "I approve this code".

6. Run every check ([[CI|How-to-CI]]) and your app, then merge the branch.

## Make future merges easier

- **Do not edit `crates/`** unless you must. Put your features in `extensions/`, configure through `product.toml` and settings. Every engine edit is a future conflict.
- If you must change an engine, keep the change small and in its own commit, and consider proposing it upstream.
- Keep YARD's file layout: moving or renaming engine files turns every upstream change into a conflict.
