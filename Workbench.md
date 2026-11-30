# Workbench (removed)

YARD had a workbench layer: #44 `workbench-frame` and #53 `workbench-arrangement`. It was a frame of anchors in the window's body that extensions placed nodes into:
- an Activity Bar;
- Primary and Secondary Side Bars;
- an editor area;
- a Panel.

On 2026-11-30 the user dropped the workbench. #54 `window-bars` part A removed it.

**Why:** a platform should not fix one application's shape. The window's regions now belong to the window itself. Each region shows only when something is contributed to it, and extensions contribute YARD's typed components instead of free nodes.

| Workbench | Now |
|---|---|
| `application!().workbench()` | nothing to turn on: the regions are always part of the window |
| `workbench_with(Arrangement..)` | `application!().bars(Bars..)` ([[Arrange the layout\|Arrange-the-Layout]]) |
| a node placed in `yard-primary-side-bar` or `yard-secondary-side-bar` | `ext.register_view(..)` with `SideBar::Left` or `SideBar::Right` |
| editor area holding the root | the body holds the root |
| Panel | none yet |
| `yard::TogglePrimarySideBar`, `ToggleSecondarySideBar` | `yard::ToggleLeftSideBar`, `ToggleRightSideBar` |
| `yard::TogglePanel`, `ToggleActivityBar`, `Focus…` actions | removed |
| `yard.panel-background`, `yard.panel-border` | removed |

Saved layouts that mention the old anchors still load. Those operations are skipped and drop out at the next save.

See [[Window regions|Window-Regions]].
