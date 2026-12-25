# UI Kit

Every screen follows the [UI design rules](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/ui-design-rules.md): spacing from `yard_ui::Space` (Zed's `DynamicSpacing`), text from the type scale, colors from theme tokens, one raised frame for menus and popovers, and the built-in icons (Zed's and Lucide's) through `yard_ui::Icon`, never text glyphs such as `›`, `✓`, or `☰`. A section heading is a small muted label with a quiet divider under it, as in Zed's settings; the page or card title is a small `Headline`.

**Checks and the baseline.** `cargo test -p yard --test ui_rules` refuses raw pixels, literal colors, and ad hoc text sizes in drawing code; an allowed case is marked `// ui-rules: <reason>`. `examples/ui_gallery` shows every component with its states, and `cargo xtask gallery-baseline` captures the pages in One Light and One Dark into `examples/ui_gallery/baseline/`. A kit change is reviewed against those images and captures them again.

**Tour cards.** `Card`, `CardScroll`, `SectionHeader`, `FormRow`, `ActionRow`, and `StatusLine` build a screen that follows the rules: a small `Headline` title, a section heading per group, the group's status line inside it, framed text entry, and a long card that scrolls and reveals the focused control's group, or the caret of a focused text area that grows past it. A screen reader reads the card as it is seen: the title is a heading, a status line announces its changes politely, and the window's main landmark takes the card's title (register it with `register_title`). Headlines and status lines built in a loop take `.id(...)` from their data, since two accessibility nodes cannot share an id.


This reference lists the public components, variants, builders, and theme helpers exported by `yard_ui`, which wraps Zed's GPL `ui` and `theme` crates behind YARD types.

Views use `yard_ui` widgets, `TextColor`, and `palette(cx)` instead of hardcoded colors, font families, or pixel font sizes. Run `UI_GALLERY=all cargo run -p yard dev` (after wiring `examples/ui_gallery`) to preview every widget.

## Layout and text

| Item | Builders / Variants | Notes |
|---|---|---|
| `h_flex()`, `v_flex()` | Returns `gpui::Div` | `h_flex` centers children vertically in a row; `v_flex` stacks vertically |
| `Label::new(text)` | `.size(LabelSize)`, `.color(TextColor)`, `.truncate()` (cut at its end), `.truncate_start()` (at its start, for a path: `…/src/main.rs`), `.truncate_middle()` (in its middle, for a file name: `report-fi…l.pdf`); the last one set wins, the cut keeps whole graphemes, and the full text stays the accessible name | `LabelSize`: `Large`, `Default`, `Small`, `XSmall` |
| `Headline::new(text)` | `.size(HeadlineSize)` | `HeadlineSize`: `XSmall`, `Small`, `Medium` (default), `Large`, `XLarge` |
| `TextColor` | `.hsla(cx)` | `Default`, `Muted`, `Accent`, `Disabled`, `Placeholder`, `Error`, `Warning`, `Success` |

![UI gallery text tab showing headlines and labels](images/gallery.png)

## Icons and buttons

| Item | Builders / Variants |
|---|---|
| `Icon::new(icon)` | `.size(IconSize)`, `.color(TextColor)`; `icon` is an `IconName` or an `IconId` |
| `IconName` | 2,159 built-in icons: Zed's chrome icons (`Check`, `ChevronDown`, `Close`, `Plus`, `Warning`, `Ellipsis`, the window and side bar icons, …), each Zed's file byte for byte, and Lucide 1.89.0 (ISC) for everything else (`Calendar`, `Search`, `Folder`, `Settings`, `Database`, `Bell`, `Clock4`, …), converted to Zed's 16 px grid. Ids are `yard.<snake_case>` (`yard.clock_4`); where both sets have a meaning, Zed's icon is the one. Bundles ship `Lucide-NOTICE` |
| `IconId` | Names any icon: built-in `yard.<name>` (`yard.close`), registered `<extension>.<name>`; `yard_ui::icon_id(cx, "<id>")`, `.as_str()` |
| `IconSize` | `Indicator`, `XSmall`, `Small`, `Medium` (default), `XLarge` |
| `Button::new(id, label)` | `.style(ButtonStyle)`, `.size(ButtonSize)`, `.layer(ElevationIndex)`, `.disabled(bool)`, `.toggle_state(bool)`, `.selected_style(ButtonStyle)`, `.start_icon(icon)`, `.end_icon(icon)`, `.tooltip(...)`, `.on_click(...)`, `.on_click_event(...)` (the callback gets the `ClickEvent`: modifier keys and click count; the last of the two set is called), `.key_hint(action)` (the action's keys from the live keymap after the label, also the accessible keyboard shortcut; nothing when unbound), `.truncate(bool)` (a label from data, cut at its end), `.full_width(bool)` (fills a bounded column), `.loading(bool)` (keeps its width, focus, and tab stop, shows a spinner, refuses clicks; say what it waits for in the label) |
| `IconButton::new(id, icon)` | Same as `Button`, plus `.icon_size(IconSize)`, `.icon_color(TextColor)`, `.shape(IconButtonShape)` |
| `ButtonStyle` | `Filled`, `Tinted(TintColor)`, `Outlined`, `Subtle` (default), `Transparent` |
| `TintColor` | `Accent` (default), `Error`, `Warning`, `Success` |
| `ButtonSize` | `Large`, `Medium`, `Default` (default), `Compact`, `None` |
| `IconButtonShape` | `Square`, `Wide` (default) |
| `ElevationIndex` | `Background`, `Surface`, `ElevatedSurface`, `ModalSurface` |

**Your own icons.** An extension registers SVGs compiled into it during `init` with `ext.register_icon(cx, "files", include_bytes!("../icons/files.svg"))`, which returns the `IconId` to draw. Icons are drawn in one color, their `TextColor` from the theme; draw them as self-contained shapes on a 16 × 16 `viewBox`, with no scripts, images, or text. Zed's icons are GPL-3.0 and stay inside `yard_ui`.

**Product icon themes.** `ext.register_product_icon_theme(cx, ProductIconTheme::new("Outline").icon("yard.close", bytes))` replaces icons by id; the user picks one with `"theme": {"product_icon_theme": "Outline"}` (default `"Default"`), and it applies at once to every icon `yard_ui` draws, the tab close button, dropdown chevron, modal and toast buttons, and YARD-drawn window buttons included. An icon a theme does not replace keeps its shape.

![UI gallery button tab showing styles, sizes, icons, and states](images/gallery-button.png)

## Dividers, lists, inputs, and scrolling

| Item | Builders / Methods |
|---|---|
| `Divider` | `Divider::horizontal()`, `vertical()`, `horizontal_dashed()`, `vertical_dashed()`, `.inset()`, `.color(DividerColor)` (`Border`, `BorderFaded`, `BorderVariant`) |
| `List::new()` | `.header(ListHeader)`, `.empty_message(text)`, `.child(...)` |
| `ListItem::new(id)` | `.toggle_state(bool)`, `.disabled(bool)`, `.selectable(bool)`, `.spacing(ListItemSpacing)` (`Dense`, `ExtraDense`, `Sparse`), `.inset(bool)`, `.indent_level(usize)`, `.start_slot(el)`, `.end_slot(el)`, `.on_click(...)` |
| `ListHeader::new(label)` | `.start_slot(el)`, `.end_slot(el)`, `.inset(bool)` |
| `ListSeparator` | Visual divider between list sections |
| `TextInput::new(window, cx)` | Entity with `.placeholder(text)`, `.text()`, `.set_text(text, cx)`, `.disabled(bool)`, `.read_only(bool)`, `.masked(bool)` (bullets, no copy or cut, no IME composition, a `PasswordInput` to screen readers), `.max_length(n)` (graphemes; typing, paste, IME commits, and accessibility writes are cut, `set_text` is not); emits `TextInputEvent::Changed` and `Confirmed` |
| `TextField::new(window, cx)` | A bordered `TextInput` with `.label(..)` (click focuses), `.help(..)`, `set_error(Option<..>, cx)` (error color, replaces the help, read as the description), `set_label` and `set_help` later, and the input's modes; re-emits `TextInputEvent`; `input()` gives the inner entity |
| `TextArea::new(window, cx)` | Multi-line input that wraps and scrolls vertically: `.label(..)`, `.placeholder(..)`, `.rows(n)` (default 3) or `.auto_height(min_rows, max_rows)` (grows with its wrapped text up to `max_rows`, then scrolls inside; `None` grows without a limit and its scrolling parent shows the caret; `set_rows`, `set_auto_height`, `visual_row_count()`; the last call wins), `.read_only(bool)`, `.text()`, `.set_text(text, cx)` (caret at the end, view at the top); same `TextInputEvent`s, `Confirmed` from `cmd-enter`/`ctrl-enter`. Keys are bound at startup (`yard_ui::bind_text_area_keys`). Screen readers get its value, its lines as text runs, and its selection, both ways. See `docs/src/development/text-area.md` |
| `Checkbox::new(id, label, CheckState)` | `CheckState::{Unchecked, Checked, Indeterminate}`; `.description(..)`, `.disabled(bool)`, `.on_change(..)`; the label is drawn and clickable; `Indeterminate` goes to `Checked`. See `docs/src/development/form-controls.md` |
| `RadioGroup::new(id, label)` | `.option(id, label)`, `.option_disabled(..)`, `.selected(Option<usize>)`, `.horizontal()`, `.show_label(bool)`, `.disabled(bool)`, `.on_change(..)`; one tab stop, arrows move, check, and wrap |
| `ToggleButtonGroup::new(id, label)` | `.option(id, label)`, `.icon_option(id, IconName, label)`, `.option_disabled(..)`, `.selected(usize)`, `.disabled(bool)`, `.arrows(bool)`, `.on_change(..)`; a few adjacent modes as joined buttons, behaving as a `RadioGroup` (one tab stop, arrows move, select, and wrap); `.arrows(false)` leaves the keys to a parent control |
| `Switch::new(id, label, on)` | `.on_toggle(..)`, `.disabled(bool)`, `.description(..)`, `.show_label(bool)` (draws the label beside the track; off by default) |
| `NumberField::new(window, cx)` | `.label`, `.help`, `.range(min, max)` (ends rounded inward to the precision), `.step`, `.large_step`, `.precision(u8)`, `.value(f64)`; later `set_label`, `set_help`, `set_range` (clamps the value with one `Changed`), `set_step`, `set_large_step`, and `set_value` (keeps text being typed); free typing, commit on enter or blur (invalid text reverts), `.commit(cx)` commits the typed text from a form's button and returns `Some(value)` or `None` (invalid text kept), `up`/`down`/`pageup`/`pagedown` and the −/+ buttons step from the typed number, mouse-only −/+ buttons, the wheel ignored; emits `NumberFieldEvent::{Changed, Confirmed}`; a spin button to screen readers. See `docs/src/development/form-controls.md` |
| `Slider::new(id, label, value)` | `.range` (default 0–100), `.step` (1), `.large_step`, `.disabled`, `.on_change(..)`, `.on_change_end(..)`; arrows, Page Up/Down, Home/End; every path snaps to the grid; a drag whose release was lost ends at the next move, with `on_change_end` |
| `DatePicker::new(id, label, value, DateConstraints::new())` | A civil `chrono::NaiveDate` (or `None`), controlled: the application owns the value. Segments in the language's order and a button that opens a month calendar; arrows by day and week, `home`/`end`, `pageup`/`pagedown` by month (with `shift`, by year); leaving the segments commits a valid draft as `enter` does, `escape` cancels; `.today(date)`, `.disabled(bool)`, `.help(..)`, `.on_change(..)`. `DateConstraints` has `.min`, `.max`, `.disabled_dates(..)`, `.no_weekends(bool)` (the language's weekend, from CLDR); a refused day explains itself and is never silently changed. The week start, names, and formats follow the language |
| `TimePicker::new(id, label, value, TimeConstraints::new())` | A `NaiveTime` to the minute: hour, minute, and AM/PM where the language uses a 12-hour clock; `up`/`down` step (past an end is refused, never wrapped), digits type, `enter` or leaving the field commits a valid draft, `escape` cancels. `TimeConstraints` has `.min`, `.max`, and `.no_weekends(bool)` with `.on_date(date)` |
| `DateRangePicker::new(id, label, value, DateConstraints::new())` | A `DateRange::new(start, end)` (inclusive; a reversed pair is shown invalid, never swapped). The first choice is the start, the second the end, with a distinct preview while moving; a range across a disabled day or weekend is refused with a reason that names the range; **Apply** commits once, `escape`, clicking away, or `tab` past Apply discard the draft. See `docs/src/development/date-pickers.md` |
| `ScrollArea::new(id, &ScrollHandle).axes(ScrollAxes::Both)` | Scroll container with Zed scrollbars: `Vertical` (the default), `Horizontal`, or `Both`; one axis per wheel event, and a nested area hands the wheel to its parent at its edge |
| `ScrollList::new(id, count, &UniformListScrollHandle, rows)` | Virtualized uniform-height list rendering visible ranges |

![UI gallery list tab showing headers, items, and separators](images/gallery-list.png)

## Key hints, tooltips, modals, and toasts

| Item | Builders / Methods |
|---|---|
| `KeyHint` | `KeyHint::for_action(&action, cx)`, `for_action_in(&action, &focus, cx)`, `.style(KeyHintStyle::Default \| Label)`, `.disabled(bool)` |
| `key_hint_text(&action, window, cx)` | Returns `Option<String>` formatted for the platform |
| `Tooltip` | `Tooltip::text(title)`, `for_action(title, &action)`, `for_action_in(title, &action, &focus)`, `with_meta(title, Option<&action>, meta)` |
| `Modal::new(id)` | `.width(rems)`, `.header(ModalHeader)`, `.section(Section)`, `.footer(ModalFooter)` |
| `ModalHeader::new()` | `.headline(text)`, `.description(text)`, `.on_dismiss(...)` |
| `Section::new()`, `SectionHeader::new(label)` | Content group inside `Modal` |
| `ModalFooter::new()` | `.start_slot(el)`, `.end_slot(el)` |
| `ModalSurface::new()` | Padding-free elevated modal surface |
| `ModalView` (trait) | Implement on views opened via `ext.toggle_modal`; `dims_background(&self) -> bool` defaults to `false` |
| `Toast::new(ToastKind, text)` | `.action(label, on_click)`; `ToastKind`: `Info`, `Warning`, `Error`. Toasts queue per window: each gets ten seconds from when it appears, paused while hovered or focused or while the window is inactive; the Focus Toast palette command reaches its buttons. `.key(id)` makes a toast replace a visible or waiting one with the same key, and `ToastLayer::hide_key(id)` removes only that one |

## Menus and popovers

| Item | Builders / Methods |
|---|---|
| `Menu::new(id)` | `.action(label, Box<dyn Action>, Option<FocusHandle>)`, `.action_disabled(..)`, `.entry(label, \|window, cx\| ..)`, `.check(label, checked, ..)`, `.header(label)`, `.separator()`, `.submenu(label, \|menu\| ..)` (one level); `.open(window, cx, position)`. Keys: arrows wrap and skip headers, separators, and disabled rows; `home`/`end`; type-ahead; `right`/`left` for the submenu; `enter`/`space` run; `escape`, `tab`, `shift-tab` close. A menu, a menu row with its checked and disabled state, and the selected row as the active descendant for screen readers |
| `.context_menu(\|menu, window, cx\| ..)` | On any element with an id and a role (`ContextMenuExt`): right-click, Control-click on macOS, `shift-f10`, and the Menu key on Windows and Linux open it at the pointer, or at the caret in a text input |
| `MenuButton::new(id, label)` | `.menu(\|window, cx\| Menu)`; opens on click, `enter`, `space`, `down`; a second click closes it |
| `Popover::new(id, trigger, \|window, cx\| view)` | Anchors any `ManagedView` to its trigger; focus moves in and back; closes on `escape`, a click outside, focus leaving it, or the view's `DismissEvent`; at least 200 px wide |
| Text inputs | `TextInput`, `TextArea`, `TextField`, and `NumberField` have Undo, Redo, Cut, Copy, Paste, and Select All on right-click, enabled per mode (read-only, masked, disabled, composing); `.context_menu(false)` turns it off, `.extend_context_menu(\|menu, window, cx\| ..)` adds items after the defaults |
| Spelling | `TextInput`, `TextArea`, and `TextField` take `.spellcheck(Spellcheck::AppLanguage \| Language(tag) \| Off)` (off by default) and `set_spellcheck(option, cx)`; the system's checker (macOS `NSSpellChecker`, Windows `ISpellChecker`; on Linux the Hunspell dictionaries the distribution installed, read with Spellbook, such as `hunspell-en-us` and `hunspell-vi`; no dictionary is bundled) underlines misspelled visible words in the warning colour, and the right-click or keyboard menu offers up to five suggestions, **Ignore** (this field), and **Learn in this app** (the app's own word list, never the system's). Password, number, disabled, and read-only fields are never checked; a Vietnamese field never falls back to English. `spellcheck_status(cx)` reports `Off`, `Checking`, `Available { language }`, or `Unavailable { reason }` |
| Completion | `TextInput` and `TextArea` take `.completions(provider)` (`set_completions(Option, cx)`): a `CompletionProvider` gives `triggers()` and `complete(query, cx)` → `CompletionResult::Ready(items)` or `Pending(task)`, with optional `accepted(item, cx)` and `shown(count, cx)`; `StaticCompletions::new(trigger, items)` is a ready one for a fixed list. Typing a trigger at the start of a word opens a list under (or above) it that filters as you type; `up`/`down`, `enter` (`text_completion::Accept`), `tab` (`Complete`), and `escape` (`Close`) are keymap bindings in the `TextCompletion` context, so a user keymap can rebind them. The insert is plain text plus a space, one undo step. Undo, paste, and `set_text` never open it; nothing opens while composing. See `docs/src/development/text-completion.md` |

One overlay per window: opening a menu, a popover, or a bar-item popup closes the others, and a modal closes them. A context menu opened inside a popover stays above it. Placement keeps an 8 px margin, flips at the window's edges, and never covers the pointer. See `docs/src/development/context-menu.md`.

AccessKit at YARD's pin does not pass the `ShowContextMenu` action to the system, so VoiceOver's VO-Shift-M does nothing: screen reader users open menus with `shift-f10`.

## Frame, container primitives, and theme helpers

| Item | Purpose |
|---|---|
| `Tab::new(id, label)`, `TabBar::new(id)`, `tab_bar_height(cx)` | Tab strip primitives used by `yard.tabs` |
| `TitleBar::new(id)`, `titlebar_options(title)`, `StatusBar::new(id)` | Window frame bars used by `yard.title_bar` and `yard.status_bar` |
| `Toolbar::new(id).label(..)` | A group of controls with the accessibility role `Toolbar`: each control is a tab stop, and Left and Right move between them; `StatusBar` is built on it ([[Actions and keys|Actions-and-Keys]]) |
| `CustomControl::new(id, focus, label)` | `.disabled(bool)`, `.on_click(..)`, plus `child`/`children` and any style; a control the application draws itself that joins a `Toolbar` (its own tab stop, Left and Right reach it) and a list row's controls, with the focus ring after keyboard input, `Role::Button` named by the label, and `on_click` once per `enter`, `space`, click, or accessibility Click; disabled, it refuses all of them |
| `WindowButtons::new(id, buttons)`, `parse_button_layout(..)`, `WindowControlAction` | Window buttons drawn on Linux, and the window actions they perform |
| `client_decorations(element, window, cx)`, `window_background(cx)` | The drawn frame around a window's root on Linux: shadow, corners, resize edges |
| `axis(...)`, `Axis`, `AxisChild`, `AxisSize`, `Resized` | Split pane axis layout used by `yard.row` and `yard.column` |
| `palette(cx) -> Palette` | Theme colors: `background`, `text`, `border`, `drop_target` |
| `ui_font(cx)`, `ui_font_size(cx)` | Active UI font and pixel size |
| `active_theme(cx) -> String`, `theme_list(cx) -> Vec<ThemeEntry>`, `choose_theme(cx, name)` | Inspect registered themes (`ThemeAppearance::Dark \| Light`) and persist a theme selection |

![Split pane beside a yard.tabs container](images/tabs.png)



## Data table

`DataTable::new(id, name, rows, |row| row.id, columns, SelectionMode::Multiple, cx)` shows a snapshot of your records. Each `Column::new(id, title, |row| &row.value)` is typed by its value and can add `.comparator(..)` (sortable), `.formatter(..)` (the text used for copy and screen readers), `.renderer(..)` (display only), `.width(step, initial, minimum)`, and `.resizable(bool)`; `.erase()` lets columns of different types share a table.

- Only the visible rows are built, so 100,000 rows are fine; wide tables scroll sideways with the header.
- One tab stop; arrows, pages, row ends, and corner keys move the active cell; click, `shift`-click, and `cmd`/`ctrl`-click select rows; a header click sorts (stable, ascending → descending → original).
- `cmd-c`/`ctrl-c` and the context menu copy the selected rows as tab-separated values from the formatters.
- Observe `TableSelectionChanged` and `TableSortChanged`; read `selected_rows()`, `active_cell()`, `sort()`, and `column_width(id)`; replace rows with `set_rows(..)` (selection kept by id).
- Screen readers get a grid with headers, rows, cells, and the sorted direction; some properties are dropped by the platform adapters at YARD's pin (see the contract).

The contract is `docs/src/development/data-table.md`; `examples/data_table_tour` shows every case.

## Rich text

`RichText` is built from spans, never parsed from markup or HTML:

```rust
RichText::new()
    .text("Run ")
    .code("cargo xtask update")
    .text(" and read the ")
    .span(Span::new("upgrade guide").bold().link("https://example.com/guide"))
    .text(".")
```

- Span styles: `.bold()`, `.italic()`, `.bold_italic()`, `.strikethrough()`, `.code()` (the bundled Lilex code font on a quiet chip), `.color(TextColor::..)`, and `.link(url)`; they combine. `plain_text()` gives the text without styles.
- `.truncate()` keeps one line with an ellipsis; `.max_lines(n)` wraps and ends line `n` with one. A link cut away is no longer clickable, a tab stop, or in the accessibility tree.
- Links open through YARD's checked `open_url` (allowed schemes only; refusals are logged, never the URL), by click, `tab` then `enter`, or assistive technology; `.on_link(..)` handles them yourself. Hovering shows the hand cursor and the URL. Give a rich text built in a loop an `.id(..)`.
- `SelectableRichText` is an entity (`cx.new(|cx| SelectableRichText::new(text, window, cx).label("Release notes"))`) the user can select and copy but not edit: drag, double and triple click, `shift`-click, `cmd-a`/`ctrl-a`, `cmd-c`/`ctrl-c`, `escape`, and the keyboard selection keys of `TextArea`. Its context menu has Copy, Copy Link, and Select All; turn it off with `.context_menu(false)` or add items with `.extend_context_menu(..)`; `.on_copy(..)` sees what was copied.
- Screen readers get a label (or a group with a `Link` per visible link), and for selectable text a read-only document with its text, selection, and links.

The contract is `docs/src/development/rich-text.md`; `examples/rich_text_tour` shows every case.

## Markdown

`Markdown` is an entity that draws Markdown source read-only, for a chat reply, a report, or a review packet:

```rust
let reply = cx.new(|cx| yard_ui::Markdown::new("", window, cx).label("Reply"));
reply.update(cx, |reply, cx| reply.append(chunk, cx)); // while a bot writes
reply.update(cx, |reply, cx| reply.set_text(report, cx)); // all at once
```

- CommonMark with tables, strikethrough, and task lists (`pulldown-cmark`); bare `http`, `https`, and `mailto` URLs become links. Raw HTML is shown as literal text, never rendered; an image shows its alt text.
- Headings, nested lists with •◦▪ markers, read-only task checkboxes, quotes, code blocks (code font, unwrapped, language label, a copy button on hover or focus, their own horizontal scroll), and tables (header row, aligned columns, their own horizontal scroll), all from YARD parts and the theme.
- `text()` is the source and `plain_text()` what copy gives. Selection and the context menu work as in `SelectableRichText`, across blocks; copy is plain text with a blank line between blocks, tabs between cells, and no list markers. `.on_link(..)`, `.context_menu(bool)`, and `.extend_context_menu(..)` work as there too.
- `append` adds the text at once and parses the whole source again in the background, one parse at a time; appends made meanwhile cause one more parse. Blocks the new text did not change keep their layout, selection, and accessibility ids. `set_text` and `new` parse at once.
- It is as tall as its content and does not scroll vertically: put it in a `CardScroll`, a `ScrollArea`, or a `VirtualList` row.
- Screen readers get a read-only document with headings and their levels, lists, the quote, code with a "Copy code" button, the table with rows, headers, and cells, task checkboxes, and links.

The contract is `docs/src/development/markdown.md`; `examples/markdown_tour` shows every case.

## Virtual list

`cx.new(|cx| VirtualList::new(id, name, count, |index, cx| item_id(index), |index, item, window, cx| VirtualListRow::new(row(index)).aria_label(label(index)), cx))` shows a list of rows of any height (a chat, a log, search results) without copying them: you give a count, a unique stable id per index, and a builder.

- Only the visible rows are built, so 100,000 rows are fine. Rows are at least one spacing step tall; keep lasting row state in your model.
- Change it with `push(n)`, `splice(range, n)`, `prepend_keeping_position(n)` (older messages above, without moving the view), and `reset(count)`; tell it a row's height changed with `remeasure_item(i)`. `set_estimated_item_height(Some((Space::S24, 1.0)))` makes the scrollbar proportional before rows are measured.
- `set_keep_at_bottom(true)` follows the end as rows arrive; scrolling up stops it, and scrolling back to the end, `end`, or `scroll_to_end()` resumes it. Observe `VirtualListEvent::FollowChanged` to show a "Jump to bottom" button.
- One tab stop with an active row: arrows, page keys, `home`/`end`; `enter`, `space`, or a click emit `VirtualListEvent::Activated { index }`. Read `active_index()`; `scroll_to_item(i)` shows a row even when it was never measured.
- Screen readers get a list with its count, items with their position and your `aria_label` (or "Item N of M"), and the active item.
- A row may hold `Button`, `IconButton`, `Checkbox`, `Switch`, and `RadioGroup` (no text inputs). Give each an id unique in the list, derived from the row's id (`(row_id, "approve")`). From the active row, `tab` goes into its controls and on through them; `escape`, `shift-tab` before the first, and `up`/`down` come back to the list. A control never activates its row. Screen readers read each control inside its row (`docs/src/development/list-row-controls.md`).

The contract is `docs/src/development/virtual-list.md`; `examples/virtual_list_tour` shows every case.

## Tree view

`cx.new(|cx| TreeView::new(id, roots, cx).expect("unique ids").with_aria_label(name).with_selection_mode(TreeSelectionMode::Multiple).with_loader(loader))` (`new` refuses duplicate ids with a `TreeViewError`) shows a tree of `TreeNode { id, label, data, children }`, where `children` is `TreeChildren::Leaf`, `Loaded(nodes)`, or `Lazy` (loaded by your loader on first open). Ids are unique and stable; the label is plain text for screen readers and type-to-find.

- Open branches are flattened into rows of one height; only visible rows are built, so 100,000 nodes are fine. Chevrons and indent guides follow Zed's panels; deep rows in a narrow sidebar keep their chevron.
- Lazy children: a muted "Loading…" row, an error row that retries, closing or `reload_children(id)` cancels; a few loads run at a time.
- Selection by id in `None`, `Single`, or `Multiple`, as a table's rows; closing a branch drops its hidden selected nodes. Read `selected_ids()` and `active_id()`; observe `TreeViewEvent` (`ActiveChanged`, `SelectionChanged`, `ExpandedChanged`, `Activated`, `ChildrenLoaded`, `LoadFailed`).
- Keys: arrows, `left`/`right` close/parent and open/first child, `home`/`end`, page keys, `enter`, `space`, `*` (open siblings), and typing the start of a label to jump. Change it with `set_roots`, `set_children`, `expand`, `collapse`, `expand_all`, `collapse_all`.
- Screen readers get a tree of items with level, position, open or closed, and selected; the active item's description fills what the platform adapters drop.

The contract is `docs/src/development/tree-view.md`; `examples/tree_view_tour` shows every case.

## Images and avatars

`Image::new(ImageSource::Asset("myapp/logo.png".into())).alt("Company logo").size(Space::S48, Space::S48)` draws an image; `ImageSource` is `Bytes`, `File`, `Asset` (a name in your application's assets), or `Url` (HTTPS only). You must call `.alt(text)` or `.decorative()` before it can be drawn.

- `.fit(ObjectFit::Cover)` (default `Contain`); a quiet placeholder while it loads and a fallback icon if it fails, at the same size (`.with_loading(..)` and `.with_fallback(..)` to supply your own).
- Formats: PNG, JPEG, GIF and WebP (first frame); SVG only from your own assets. Limits: 32 MiB of input, 4096 px a side, 32 MiB of pixels.
- URLs are loaded by YARD through the shared HTTP client (redirects checked, 8 MiB at most, content type checked) and cached in the cache folder (`images/v1`, 24 h, stale copies used offline, 128 MiB); no URL appears in the image logs.
- `Avatar::new("Ada Lovelace").image(source).size(AvatarSize::Medium)` shows a round photo, or up to two initials, or a person icon.
- Your own images: start with `yard_app::run_with_assets(app, extensions, menus, catalogs, ApplicationAssets::new("myapp/", Arc::new(MyAssets)))`; names under `myapp/` come from your source, `icons/` stays YARD's.

The contract is `docs/src/development/images.md`; `examples/images_tour` shows every case.

## Progress, spinners, callouts, badges, and empty states

- `ProgressBar::new(id, "Uploading", Progress::Determinate { value, max })` (or `Progress::Indeterminate`) and `Spinner::new(id, "Loading")`: still when reduced motion is on, with their label carrying the meaning; screen readers get a progress indicator with its value.
- `Callout::new(id, Severity::Warning, "Storage is nearly full")` with an optional body, one action, and dismiss; it stays until you remove it; `.announce_politely()` or `.announce_urgently()` to have it read out.
- `Badge::count(id, 120, "unread messages")` shows `99+` and is read as the full count.
- `EmptyState::new(id, "No results")` with an optional icon, body, and one button.

The contract is `docs/src/development/feedback.md`; `examples/feedback_tour` shows every case.

## Dropped files and drags between components

- `FileDropTarget::new(id, "Attachments").with_suffixes(["png", "jpg"]).with_folders(true)` accepts files dragged in from the system's file manager, and has a "Choose files" button (and "Choose folder" when it takes folders) that goes through the same checks. While dragging, only the innermost target lights up (`drop_target_background`, `drop_target_border`) and says whether it will accept, from the suffixes alone. A drop of at most 256 paths is checked off the UI thread with a time limit; an accepted batch arrives once as `FilesDropped { paths }`, a batch with anything refused is refused whole. Paths are kept as the system gives them.
- Drags inside a window: `ComponentDragSource::new(DragPayload::new(id, kind), preview).with_move_targets(targets)` and `ComponentDropTarget::new(id, label).accepts::<T>()` (with optional hover and drop checks). The payload carries an id, never the content. The innermost target that takes the type gets both the hover and the drop; `escape`, a release outside, or an unmount cancels. Every source has a "Move to…" button that runs the same move from the keyboard.
- Results are announced politely every time; logs carry counts and results, never paths, names, or payloads.

The contract is `docs/src/development/clipboard-dnd.md`; `examples/clipboard_dnd_tour` shows every case.
