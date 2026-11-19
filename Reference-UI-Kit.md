# UI Kit

This page lists the base components of `yard_ui`, with their variants and builder methods. They wrap Zed's `ui` components in YARD's own types, so your views look like Zed and never touch Zed's GPL code directly. A base component is not a layout component: it has no node ID and is drawn inside a component's view.

## The rule

A view never writes a color, a font family, or a pixel font size. It uses these components, `TextColor`, and `yard_ui::palette(cx)` for the few named colors (`background`, `text`, `border`, `drop_target`). Sizes are rem-based, so everything follows the UI font size and density in the settings. When the kit lacks a piece Zed has, it is wrapped in `yard_ui`, not imitated with plain `div`s.

## The gallery

`examples/ui_gallery` shows every component on its own tab, with every variant and state. Wire it into the dev build ([[Test|How-to-Test]]) and run:

```sh
YARD_HOME=$(mktemp -d) UI_GALLERY=all cargo run dev
```

## Layout helpers

| Item | Purpose |
|---|---|
| `h_flex()` | A row, children centered across it (a GPUI `Div`) |
| `v_flex()` | A column |

## Text

| Type | Builders | Variants |
|---|---|---|
| `Label::new(text)` | `.size(LabelSize)`, `.color(TextColor)` | `LabelSize`: `Large`, `Default`, `Small`, `XSmall` |
| `Headline::new(text)` | `.size(HeadlineSize)` | `HeadlineSize`: `XSmall`, `Small`, `Medium` (default), `Large`, `XLarge` |
| `TextColor` | `.hsla(cx)` | `Default`, `Muted`, `Accent`, `Disabled`, `Placeholder`, `Error`, `Warning`, `Success` |

![Gallery: headlines, label sizes, label colors](images/gallery.png)

## Icons

| Type | Builders | Variants |
|---|---|---|
| `Icon::new(IconName)` | `.size(IconSize)`, `.color(TextColor)` | `IconName`: `Check`, `ChevronDown`, `ChevronRight`, `Close`, `Info`, `Plus`, `Warning`, `XCircle` (the set grows by need). `IconSize`: `Indicator`, `XSmall`, `Small`, `Medium`, `XLarge` |

The icons are Zed's SVG files, bundled through `yard_ui::Assets`, which the startup gives to GPUI.

## Buttons

| Type | Builders |
|---|---|
| `Button::new(id, label)` | `.style(ButtonStyle)`, `.size(ButtonSize)`, `.layer(ElevationIndex)`, `.disabled(bool)`, `.toggle_state(bool)`, `.selected_style(ButtonStyle)`, `.start_icon(IconName)`, `.end_icon(IconName)`, `.tooltip(...)`, `.on_click(\|window, cx\| ...)` |
| `IconButton::new(id, IconName)` | The same, plus `.icon_size(IconSize)`, `.icon_color(TextColor)`, `.shape(IconButtonShape)` |

| Enum | Variants |
|---|---|
| `ButtonStyle` | `Filled`, `Tinted(TintColor)`, `Outlined`, `Subtle` (default), `Transparent` |
| `TintColor` | `Accent`, `Error`, `Warning`, `Success` |
| `ButtonSize` | `Large`, `Medium`, `Default`, `Compact`, `None` |
| `IconButtonShape` | `Square`, `Wide` |
| `ElevationIndex` | `Background`, `Surface`, `ElevatedSurface`, `ModalSurface` |

A click runs inside a `button-click{id}` group in the trace.

![Gallery: button styles, sizes, icons, states](images/gallery-button.png)

## Divider

`Divider::horizontal()`, `vertical()`, `horizontal_dashed()`, `vertical_dashed()`; `.inset()`, `.color(DividerColor)` with `Border`, `BorderFaded`, `BorderVariant`.

## Lists

| Type | Builders |
|---|---|
| `List::new()` | `.header(ListHeader)`, `.empty_message(text)`, children |
| `ListItem::new(id)` | `.toggle_state(selected)`, `.disabled(bool)`, `.selectable(bool)`, `.spacing(ListItemSpacing)`, `.inset(bool)`, `.indent_level(n)`, `.start_slot(el)`, `.end_slot(el)`, `.on_click(...)` |
| `ListHeader::new(label)` | `.start_slot`, `.end_slot`, `.inset` |
| `ListSeparator` | A line between groups |

`ListItemSpacing`: `Dense` (default), `ExtraDense`, `Sparse`.

![Gallery: list items, separator, sparse items, indent, empty list](images/gallery-list.png)

## Text input

`TextInput::new(window, cx)` is an entity (create it with `cx.new`): one line, with selection, the clipboard, input methods (IME), undo, and scrolling. Builders and methods: `.placeholder(text)`, `.text()`, `.set_text(text, cx)`. It emits `TextInputEvent::Changed` and `TextInputEvent::Confirmed`; subscribe with `cx.subscribe_in`. Its keys are bound at startup by `bind_text_input_keys`, in the key context `TextInput`.

## Scrolling

| Type | Purpose |
|---|---|
| `ScrollArea::new(id, &ScrollHandle)` | An area that scrolls, with Zed's scrollbar |
| `ScrollList::new(id, count, &UniformListScrollHandle, rows)` | A list too long to draw whole: `rows(range, window, cx)` draws only the visible rows |

## Key hints and tooltips

| Item | Purpose |
|---|---|
| `KeyHint::for_action(&action, cx)`, `for_action_in(&action, &focus, cx)` | The keys bound to an action, drawn as Zed draws them. `.style(KeyHintStyle::Default \| Label)`, `.disabled(bool)` |
| `key_hint_text(&action, window, cx)` | The same as text |
| `Tooltip::text(title)` | A tooltip builder for `.tooltip(...)` |
| `Tooltip::for_action(title, &action)`, `for_action_in(title, &action, &focus)` | A title with the action's keys |
| `Tooltip::with_meta(title, Option<&action>, meta)` | A title with a detail line |

## Modal frame and layers

| Type | Purpose |
|---|---|
| `Modal::new(id)` | `.width(rems)`, `.header(ModalHeader)`, `.section(Section)`, `.footer(ModalFooter)` |
| `ModalHeader::new()` | `.headline(text)`, `.description(text)`, `.on_dismiss(...)` (shows a close button) |
| `Section::new()`, `SectionHeader::new(label)` | A section, optionally with a header |
| `ModalFooter::new()` | `.start_slot(el)`, `.end_slot(el)` |
| `ModalSurface::new()` | An elevated frame with no padding (the command palette uses it) |
| `ModalView` (trait) | Implement it to open a view with `ext.toggle_modal`; `dims_background()` defaults to `false` |
| `Toast::new(ToastKind, text)` | `.action(label, on_click)`. `ToastKind`: `Info`, `Warning`, `Error` |

## Tabs, bars, and the split axis

These are what the shell draws its containers and frame with; extensions rarely need them directly.

| Item | Purpose |
|---|---|
| `Tab::new(id, label)`, `TabBar::new(id)`, `tab_bar_height(cx)` | Zed's tabs, with drag and drop |
| `TitleBar::new(id)`, `titlebar_options(title)` | The window's title bar with `left`, `center`, `right` |
| `StatusBar::new(id)` | The status bar with `left`, `right` |
| `axis(...)`, `Axis`, `AxisChild`, `AxisSize`, `Resized` | The split layout with draggable lines, adapted from Zed's `pane_group.rs` |

## Theme functions

| Function | Purpose |
|---|---|
| `palette(cx) -> Palette` | Named colors of the active theme |
| `ui_font(cx)`, `ui_font_size(cx)` | The UI font and its size (a window's rem size) |
| `active_theme(cx)` | The active theme's name |
| `theme_list(cx) -> Vec<ThemeEntry>` | Registered themes with their appearance (`ThemeAppearance`) |
| `choose_theme(cx, name)` | Writes the setting to switch to a theme |

## Not in the kit yet (wrapped when first needed)

Context menu, checkbox and switch, callout, tree item, code text, multi-line text area, markdown, data table, progress bar.
