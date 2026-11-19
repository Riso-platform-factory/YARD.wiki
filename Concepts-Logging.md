# Logging

This page explains YARD's two logs, how to read the lifecycle trace, and the rules every crate follows when it logs. In YARD, logging is part of the behaviour and is tested; no crate is exempt.

## Two logs

| | Diagnostic log | Lifecycle trace |
|---|---|---|
| Written with | `log::error!`, `log::warn!`, `log::info!`, ... | `tracing::info_span!`, `tracing::debug!`, ... |
| For | Diagnosing a problem later | Seeing what the code does now, to check it against the design |
| Where | `logs/<name>.log` (the previous run's moves to `<name>.log.old` when it grows) | The terminal (stderr), and `logs/lifecycle.jsonl` for the current run only |
| When on | Always | Debug builds by default (at `info`), or whenever `<NAME>_LIFECYCLE` is set. A release build (such as a bundle) prints no trace unless the variable is set |
| Filter | `<NAME>_LOG` | `<NAME>_LIFECYCLE`, in `tracing`'s `EnvFilter` syntax |

`log` lines also appear in the trace, inside the group that was open when they were logged. For the template, `<NAME>` is `YARD`: `YARD_LIFECYCLE`, `YARD_LOG`, `yard.log`.

`yard_log::start` runs first of all, before the logs directory is known. What is logged before `yard_log::open_files` is kept and written once the files open, so even the earliest work is in the files.

A panic is written to the diagnostic log with its backtrace. On the main thread it also fails every open group in the trace and ends the run.

## Reading the trace

```text
   0.000s run-start yard 0.1.0 vn.risotech.yard (macos)
   0.000s ▶ [app-startup]
   0.001s ▶ [app-startup > product{name=yard, version=0.1.0, identifier=vn.risotech.yard}]
   0.001s DEBUG [app-startup > product{...}] checked
   0.001s ✓ [app-startup > product{...}] (<1ms)
   ...
   0.210s ▶ [app-startup > extensions-load{count=2}]
   0.210s ▶ [app-startup > extensions-load{count=2} > extension-init{extension=command_palette}]
   ...
```

| Mark | Meaning |
|---|---|
| `▶ [path]` | A group started. `path` is its nesting, with fields in `{}` |
| `✓ [path] (12ms)` | It ended well |
| `✗` | It failed: an `ERROR` was logged inside it (or inside a group within it) |
| `⚠` | It failed only with a **known** error (an upstream GPUI error listed in `yard_log`), marked `[known: <slug>]` |
| `⊘` | It was still open when the run ended (interrupted) |

The run has three phases: `app-startup`, `app-running`, `app-shutdown`, then `run-end`.

Useful filters:

```sh
YARD_LIFECYCLE=info,yard_shell=debug cargo run       # one crate's steps
YARD_LIFECYCLE=info,yard_shell=trace cargo run       # including per-frame work
YARD_LIFECYCLE=trace cargo run                       # everything
```

An invalid filter gives a `WARN` and falls back to `info`. `cargo run dev` sets `debug` for the crates named in `UNDER_REVIEW` unless you set the variable yourself.

## Rules for code

- Wrap each main operation in a **lifecycle group**: `tracing::info_span!("<slug>", fields…)`, entered for the duration of the work. The name is a slug describing the work (`layout-resolve`, `settings-write`); instance data goes in fields, not in the name.
- Log steps inside a group with `tracing::debug!`; per-frame or per-keystroke work only with `tracing::trace!`.
- `ERROR` only for real failures (a bug, something that should not happen). A handled problem is a `WARN`. An expected refusal, such as a user action that breaks a rule, is `tracing::info!`. Every `ERROR` marks its group, and all groups around it, as failed.
- Async work that belongs to a group is spawned with `.instrument(span)` so its lines stay in the group.
- A group surrounds the work while it runs. Never write a group afterwards to describe work that already ran.
- Quieter is not silent: high-frequency work still logs at `trace`; a problem logged once in the diagnostic log still appears in the trace each time it happens.
- Do not log secrets. YARD's own code logs only the host of an update address and only the scheme and host of an opened URL, never paths or queries that can hold a token.

Testing logs is covered in [[Test|How-to-Test]].
