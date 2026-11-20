# Logging

YARD treats logging as tested behavior and separates persistent user diagnostics from developer lifecycle traces.

## Two log streams

| Stream | Macros | Destination | Activation & Filter |
|---|---|---|---|
| Diagnostic log | `log::error!`, `log::warn!`, `log::info!` | `logs/<name>.log` (rotates to `<name>.log.old`) | Always on; filtered by `<NAME>_LOG` |
| Lifecycle trace | `tracing::info_span!`, `debug!`, `trace!` | `stderr` and `logs/lifecycle.jsonl` | Debug builds (`info`) or `<NAME>_LIFECYCLE` |

`yard_log::start` initializes before paths are resolved, buffering early records until `yard_log::open_files` opens the files. Panics write a backtrace to `<name>.log` and mark open main-thread trace groups as failed.

## Reading the lifecycle trace

```text
   0.000s run-start yard 0.1.0 vn.risotech.yard (macos)
   0.000s ▶ [app-startup]
   0.001s ▶ [app-startup > product{name=yard, version=0.1.0, identifier=vn.risotech.yard}]
   0.001s DEBUG [app-startup > product{...}] checked
   0.001s ✓ [app-startup > product{...}] (<1ms)
```

- `▶` group start, `✓` success, `✗` error inside group, `⚠` known upstream GPUI error (`[known: <slug>]`), `⊘` interrupted at exit.
- Runs transition through `app-startup`, `app-running`, `app-shutdown`, and `run-end`.

## Rules for code

- Wrap each main operation in a `tracing::info_span!("<slug>", fields...)` entered for its duration; pass `.instrument(span)` to spawned async tasks.
- Use `tracing::debug!` for steps, `tracing::trace!` for per-frame/keystroke work, `tracing::info!` for expected refusals, `log::warn!` for handled problems, and `log::error!` only for bugs.
- Never log URL paths or query strings that may carry tokens. See [[Run and debug|Run-and-Debug]] and [[Test]].
