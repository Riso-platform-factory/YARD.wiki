# Update from YARD

YARD keeps changing: engines, extensions, tools, fixes. `cargo xtask update` brings a later YARD into your repository on a branch of its own, merged by ownership, checked, and left for you to review. Nothing reaches your branch until you merge it yourself.

## Run it

From your branch, with a clean working tree:

```sh
cargo xtask update                  # YARD's main from GitHub
cargo xtask update --ref v0.3.0     # a branch or tag
cargo xtask update --remote <url>   # another YARD repository
```

The command:

1. Fetches `--ref` and keeps the repository as the git remote `yard-upstream`.
2. Finds where your application started from YARD:
   - **Cloned or forked** from YARD: the shared history gives it.
   - **Made with "Use this template"**: the first update finds the YARD commit whose tree equals your first commit's tree. Then it makes a *join commit* (your files unchanged, with that YARD commit as a second parent), so later updates are ordinary. If no commit matches, it asks for `--base <commit>`, the YARD commit you started from.
3. Creates `yard-update/<short YARD commit>` from your branch and merges YARD into it.
4. Checks with `cargo test -p yard --locked` and `cargo check --workspace --all-targets --locked`.
5. Prints a report:
   - the YARD commits taken;
   - the changes by area;
   - the YARD files you had changed and that were kept;
   - the lock changes;
   - how to review and integrate.

```sh
git diff main..yard-update/<sha>
git checkout main && git merge yard-update/<sha>
```

Integrate with a merge. A squash, rebase, or cherry-pick drops YARD's commit, and the next update would merge it again.

When your repository already has that YARD commit, the command says *Already up to date* and does nothing.

## What is yours and what is YARD's

| Path | Owner | In the update |
|---|---|---|
| `crates/`, `extensions/`, `examples/`, `tooling/`, `docs/`, `app/yard/`, `production.json`, `AGENTS.md`, `CLAUDE.md`, `README.md`, `LICENSE`, `.cargo/`, `.github/`, `.gitignore`, `.gitattributes` | YARD | Git's three-way merge. Your change to a file YARD did not touch is kept and listed. Both changing the same lines, or YARD deleting or renaming a file you changed, is a conflict |
| `app/<name>/` with its `extensions/` | You | Always yours, byte for byte. A YARD commit with anything in `app/` other than `app/yard/` is refused |
| Other top-level files you added | You | Kept; YARD adding the same name is a conflict |
| Root `Cargo.toml` | Shared | YARD's new file with your `default-members` and your `app/<name>/` members put back. Any other key you changed (a `[patch]`, a `[profile]`, a `[workspace.dependencies]` entry) is a conflict named by key |
| `Cargo.lock` | Shared | YARD's lock plus your application's crates. If your requirements move a package YARD pins, the update stops and names the package, the pin, and the requirement |

## Conflicts

The update stops on the update branch and lists every conflict: files and manifest keys. For a manifest conflict, the working-tree `Cargo.toml` holds your version, and `git show <yard commit>:Cargo.toml` shows YARD's. Resolve, `git add`, then:

```sh
cargo xtask update --continue
```

Do not run `git commit`: `--continue` checks the ownership rules again, makes the merge commit, applies the lock rule, and runs the checks.

## When it stops

Your branch is never touched, and every stop prints the exact commands to get back:

- **A moved lock pin, a failed `cargo metadata`, or an interruption before the merge commit:** the merge is undone. Then run `git checkout <your branch>` and `git branch -D yard-update/<sha>`, fix the cause, and run the update again.
- **The same during `--continue`:** your resolutions are kept. If running `--continue` again can finish, it says so. After a moved pin it prints the commands to abort and go back.
- **A failed check:** the update branch stays at the merge commit for you to inspect. `cargo check` shows where YARD changed an API your code uses.

## It refuses, changing nothing, when

- your working tree has changes;
- a merge, rebase, cherry-pick, or revert is in progress;
- `HEAD` is detached;
- the repository is shallow (run `git fetch --unshallow`);
- you are on an update branch;
- the update branch for that YARD commit exists;
- YARD's history was rewritten since your last update (it names both commits);
- `yard-upstream` points elsewhere (pass `--remote` with its URL);
- `--base` is given on a repository that already shares YARD's history, or with `--continue`.

URLs are never printed with credentials. Use a credential helper or SSH rather than a token in `--remote`, because Cargo echoes the command line.

## Logging

The run is a lifecycle group `yard-update{remote, ref}`. Debug lines name each step (`checked`, `fetched`, `base: …`, `branched`, `joined`, `merged`, `manifest`, `lock`, `verified`). A refusal is `INFO`, a conflict `WARN`, and a failed check `ERROR` in `xtask.log`. Set `XTASK_LIFECYCLE=debug` to see the steps. See [[Logging]].
