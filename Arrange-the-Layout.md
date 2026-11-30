# Arrange the Layout

*Optional.* Do this first if the default way the bars meet the side bars does not suit your application. You can skip it and come back later.

Every window has the same [[regions|Window-Regions]]: a title bar, an Activity Bar, a left and a right side bar, the body, and a status bar. Extensions decide what goes in them. You, the developer, decide how they are arranged. Your users cannot change this: it is part of your application's design, not a setting.

## The default

```rust
// app/<name>/src/startup.rs
pub fn application() -> yard_app::Application {
    yard_app::application!()
}
```

```text
┌──────────────────────────────────────────────┐
│ Title bar                                    │
├───┬────────┬────────────────────────┬────────┤
│ A │ Left   │ Body                   │ Right  │
│ c │ side   │                        │ side   │
│ t │ bar    │                        │ bar    │
├───┴────────┴────────────────────────┴────────┤
│ Status bar                                   │
└──────────────────────────────────────────────┘
```

The title bar and the status bar each span the window as one surface (`Meet::Plain`). The left side bar's view icons are in the Activity Bar, and the right side bar's are in the title bar. Side bars start closed.

## Choices

```rust
use yard_app::{Bars, Meet, Region, SideBar, ViewIcons};

pub fn application() -> yard_app::Application {
    yard_app::application!().bars(
        Bars::default()
            .title_bar(Meet::Joined)
            .status_bar(Meet::Joined)
            .view_icons(SideBar::Left, ViewIcons::TitleBar)
            .without(Region::RightSideBar)
            .open_at_first(SideBar::Left),
    )
}
```

| Choice | What it does |
|---|---|
| `.title_bar(Meet::Joined)`, `.status_bar(Meet::Joined)` | Above (or below) an open side bar, the bar takes that side bar's width and color, and the side bar's border runs through it. The side bar and its part of the bar read as one column, as in Orca. On the left, this covers the Activity Bar too. A closed side bar has no such part. |
| `.view_icons(side, ViewIcons::ActivityBar / TitleBar)` | Where a side bar's view icons show. In the title bar, they show only while that side bar is open. |
| `.without(region)` | Leaves the Activity Bar, a side bar, or the status bar out of the application, whatever extensions contribute. Contributions to it are logged at `INFO` and not shown. The title bar and the body cannot be left out: asking logs a `WARN`. |
| `.open_at_first(side)` | A new window opens with that side bar open. |

![Joined bars with both side bars open](images/window-regions.png)

## What does not change

- **Your extensions are the same under any arrangement.** They register views and place nodes the same way.
- **Saved state is the same too:** per-window side bar state and saved layouts, so you can change the arrangement between versions of your application.
- **Keys and focus:**
  - `cmd-b` and `cmd-alt-b` toggle the side bars;
  - `f6` goes through the regions in the same order.
- **Window controls:**
  - The traffic lights on macOS, and the caption buttons on Windows and Linux, keep their room in the title bar.
  - Blank space in the title bar drags the window, and a double-click maximizes or restores it.

Next: [[Write an extension|Write-an-Extension]].
