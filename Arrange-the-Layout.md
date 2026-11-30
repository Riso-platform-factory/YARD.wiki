# Arrange the Layout

*Optional.* Do this first if the default arrangement of the bars does not suit your application. You can skip it and come back later.

> **Changing with #54 `window-bars`** ([[Roadmap]]): the per-side spans below are replaced by one choice per bar, `Plain` (the default) or `Joined` (the bar's part above an open side bar takes the side bar's width and color, so the side bar reads as one column, as in Orca). This page describes what is in production until then.

An application that turns on the [[Workbench]] gets anchors that extensions fill: an Activity Bar and a Primary Side Bar on the left, a Secondary Side Bar on the right, an editor area, a panel under it, a title bar at the top, and a status bar at the bottom. You, the developer, decide which bars span the window. Your users cannot change this: it is part of your application's design, not a setting.

## The default: no bar runs over another

```rust
// app/<name>/src/startup.rs
pub fn application() -> yard_app::Application {
    yard_app::application!().workbench()
}
```

```text
┌──────────────────────────────────────────────┐
│ Title bar                                    │
├────────┬───────────────────────────┬─────────┤
│ Side   │ Editor area               │ Side    │
│ bar    ├───────────────────────────┤ bar     │
│        │ Panel                     │         │
├────────┴───────────────────────────┴─────────┤
│ Status bar                                   │
└──────────────────────────────────────────────┘
```

The title bar and the status bar span the window. The side bars sit between them, and the panel sits between the side bars.

## Letting a bar take more room

Use `workbench_with` and say, for each horizontal bar and each side, whether it spans the window (`Span::Full`) or sits between the side bars (`Span::Inset`):

```rust
use yard_app::{Arrangement, BarSpan, Span};

pub fn application() -> yard_app::Application {
    yard_app::application!().workbench_with(
        Arrangement::default()
            .title_bar(BarSpan::both(Span::Inset)),
    )
}
```

- **`.title_bar(...)`**, **`.status_bar(...)`**, and **`.panel(...)`** each take a `BarSpan`.
- **`BarSpan::both(span)`** sets both sides; **`BarSpan::new(left, right)`** sets each side.
- **`Full` on a side:** the bar spans the window there, and the side bar on that side stops at it.
- **`Inset` on a side:** the bar sits between the side bars, and the side bar on that side runs past it.
- **The left side bar** is the Activity Bar with the Primary Side Bar; **the right** is the Secondary Side Bar.

### Examples

**Side bars to the top, beside the title bar** (as many macOS apps do):

```rust
Arrangement::default().title_bar(BarSpan::both(Span::Inset))
```

A side bar that runs to the top has its tab bar at the top of the window, in line with the title bar. The window controls have their room in it: the traffic lights at the start on macOS, the caption buttons at the end on Windows. Its blank space drags the window, and a double-click maximizes or restores it; its tabs still select, drag, and take drops. When that side bar is hidden or empty, the title bar reaches the edge again, controls included. In a window too narrow for the controls, the title bar spans that side until the window is wide enough.

**A panel under both side bars:**

```rust
Arrangement::default().panel(BarSpan::both(Span::Full))
```

**Side bars down to the bottom, beside the status bar:**

```rust
Arrangement::default().status_bar(BarSpan::both(Span::Inset))
```

**The panel under the left side bar only:**

```rust
Arrangement::default().panel(BarSpan::new(Span::Full, Span::Inset))
```

## Arrangements that are refused

The window is laid out by cutting it into bands and side bars, one at a time, each across all the space left. An arrangement that cannot be cut that way is refused at startup: YARD logs an `ERROR` naming the bars and sides, and uses the default.

There are two cases:
- **A panel spanning a side the status bar does not span.** The panel would cut that side bar in two.
- **Crossed corners.** For example, the title bar spans only the left side while the panel spans only the right: no bar or side bar spans the whole window to cut first.

30 of the 64 combinations are accepted.

## What does not change

- **Saved layouts, sizes, and what extensions place** stay the same under any arrangement, so you can change it between versions of your application.
- **Keys** (`cmd-b`, `cmd-alt-b`, `cmd-j`), **zoom**, and **focus** work the same. `f6` goes through the title bar, the side bars, the editor area, the panel, and the status bar, in that order, whatever the arrangement.

Next: [[Write an extension|Write-an-Extension]].
