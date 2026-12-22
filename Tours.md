# Every Tour, Recorded

Each tour of `cargo run -p yard dev`, recorded off screen by `examples/screenshot` from its `storyboard.toml`. The groups are those of the tour list. Each GIF also opens its feature's page.

To record them all again: `cargo run -p screenshot --features record -- record --all` (see [Tour GIFs](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/tour-gifs.md)).

## Window and layout

### Application menu bar

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/app_menu_bar_tour.gif" alt="Application menus change language live" width="960" /></p>
<p><sub><code>APP_MENU_BAR_TOUR=1 cargo run -p yard dev</code>: Switch the menu labels to Vietnamese, then back to English. Native macOS menus appear in the system menu bar outside the window.</sub></p>

Feature page: [Application menu bar](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/app-menu-bar.md)

### Close protection

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/close_tour.gif" alt="Close: Edit the document, then save it and watch the dirty status clear." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Close protection</b>: Edit the document, then save it and watch the dirty status clear.</sub></p>

Feature page: [Close protection](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/close-guard.md)

### Extension toggle

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/toggle_tour.gif" alt="Extension toggle tour: Press the extension shortcut twice and watch its count increase" width="960" /></p>
<p><sub><code>TOGGLE_TOUR=on cargo run -p yard dev</code>: Press the extension shortcut twice and watch its count increase.</sub></p>

Feature page: [Extension toggle](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/extension-toggle.md)

### Layout

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/layout_tour.gif" alt="Selecting the b, c and a cards in the layout's tabs" width="960" /></p>
<p><sub><code>LAYOUT_TOUR=tabs cargo run -p yard dev</code>: Select b, then c, then a, and read the selected card's node name.</sub></p>

Feature page: [Layout](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/layout.md)

### Window

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/window_tour.gif" alt="Window tour: Open the modal layer, then dismiss it with Escape" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Window</b>: Open the modal layer, then dismiss it with Escape.</sub></p>

Feature page: [Window](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/windows.md)

### Window bars

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/window_bars_tour.gif" alt="Window bars: Reveal the left and right sidebars, then open Recent Files from the status bar." width="960" /></p>
<p><sub><code>WINDOW_BARS_TOUR=plain cargo run -p yard dev</code>: Reveal the left and right sidebars, then open Recent Files from the status bar.</sub></p>

Feature page: [Window bars](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/window-bars.md)

### Window options

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/window_options_tour.gif" alt="Requesting a small window and reading the completion status" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Window options</b>: Open a small window and read Window opened. In a native run a 480 by 320 window opens beside this card.</sub></p>

Feature page: [Window options](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/window-options.md)

## Controls

### Context menu

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/context_menu_tour.gif" alt="Context menu tour: Right click the file target, select Date with the keyboard, and close the menu" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Context menu</b>: Right click the file target, select Date with the keyboard, and close the menu.</sub></p>

Feature page: [Context menu](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/context-menu.md)

### Data table

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/data_table_tour.gif" alt="Data table: Select a table cell and move the selection down and right." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Data table</b>: Select a table cell and move the selection down and right.</sub></p>

Feature page: [Data table](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/data-table.md)

### Date pickers

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/date_pickers_tour.gif" alt="Date pickers: Open the bounded date picker, move to the next date and select it." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Date pickers</b>: Open the bounded date picker, move to the next date and select it.</sub></p>

Feature page: [Date pickers](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/date-pickers.md)

### Feedback

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/feedback_tour.gif" alt="Feedback tour: Advance the progress indicator and watch the result" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Feedback</b>: Advance the progress indicator and watch the result.</sub></p>

Feature page: [Feedback](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/feedback.md)

### Form controls

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/form_controls_tour.gif" alt="Toggling the Wrap lines checkbox" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Form controls</b>: Toggle Wrap lines and inspect the checked state.</sub></p>

Feature page: [Form controls](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/form-controls.md)

### Settings editor

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/settings_editor_tour.gif" alt="Settings editor: Open the tour settings section and change its Preview toggle among the generated field types." width="960" /></p>
<p><sub><code>SETTINGS_EDITOR_TOUR=1 cargo run -p yard dev</code>: Open the tour settings section and change its Preview toggle among the generated field types.</sub></p>

Feature page: [Settings editor](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/settings-ui.md)

### Tree view

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/tree_view_tour.gif" alt="Expanding a folder in the large tree" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Tree view</b>: Open the first folder and move selection down to a child row.</sub></p>

Feature page: [Tree view](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/tree-view.md)

### Virtual list

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/virtual_list_tour.gif" alt="Virtual list: Jump to the middle and end of the virtual list." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Virtual list</b>: Jump to the middle and end of the virtual list.</sub></p>

Feature page: [Virtual list](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/virtual-list.md)

## Text and input

### Clipboard and drag

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/clipboard_dnd_tour.gif" alt="Clipboard dnd: Copy and paste text through the in-memory clipboard, then read the pasted text and length." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Clipboard and drag</b>: Copy and paste text through the in-memory clipboard, then read the pasted text and length.</sub></p>

Feature page: [Clipboard and drag](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/clipboard-dnd.md)

### Keyboard layout

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/keyboard_layout_tour.gif" alt="Press layout-aware bracket and shifted shortcuts and watch the recorded action names." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Keyboard layout</b>: Press layout-aware bracket and shifted shortcuts and watch the recorded action names.</sub></p>

Feature page: [Keyboard layout](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/keyboard-layouts.md)

### Keys

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/keys_tour.gif" alt="Keys tour: Press the window shortcut twice and watch both cards receive the ping" width="960" /></p>
<p><sub><code>KEYS_TOUR=all cargo run -p yard dev</code>: Press the window shortcut twice and watch both cards receive the ping.</sub></p>

Feature page: [Keys](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/key-bindings.md)

### Markdown

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/markdown_tour.gif" alt="Markdown tour: Select and copy a report with headings, lists, code, and a table" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Markdown</b>: Read a Markdown report and select text across its blocks.</sub></p>

Feature page: [Markdown](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/markdown.md)

### Rich text

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/rich_text_tour.gif" alt="Rich text tour: Focus the selectable rich text and select its contents" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Rich text</b>: Focus the selectable rich text and select its contents.</sub></p>

Feature page: [Rich text](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/rich-text.md)

### Spellcheck

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/spellcheck_tour.gif" alt="Spellcheck: Turn spelling marks off and back on in the seeded fields." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Spellcheck</b>: Turn spelling marks off and back on in the seeded fields.</sub></p>

Feature page: [Spellcheck](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/spellcheck.md)

### Text area

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/text_area_tour.gif" alt="Text area tour: Focus the notes area and type a short multi-line note" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Text area</b>: Focus the notes area and type a short multi-line note.</sub></p>

Feature page: [Text area](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/text-area.md)

### Undo stack

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/undo_stack_tour.gif" alt="Undo stack: Add two items, rename the first, then undo and redo the rename." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Undo stack</b>: Add two items, rename the first, then undo and redo the rename.</sub></p>

Feature page: [Undo stack](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/undo-stack.md)

## Data and files

### Cache folder

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/cache_tour.gif" alt="Cache folder tour: Write the sample cache file and read its path and completion status" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Cache folder</b>: Write the sample cache file and read its path and completion status.</sub></p>

Feature page: [Cache folder](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/cache-dir.md)

### Data store

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/data_tour.gif" alt="Data: Add two notes and watch the temporary database update the list." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Data store</b>: Add two notes and watch the temporary database update the list.</sub></p>

Feature page: [Data store](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/data-store.md)

### Documents

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/documents_tour.gif" alt="Documents: Open two notes with the same filename and inspect the recent-document entries." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Documents</b>: Open two notes with the same filename and inspect the recent-document entries.</sub></p>

Feature page: [Documents](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/documents.md)

### File dialogs

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/file_dialog_tour.gif" alt="Requesting a file through the headless dialog service" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>File dialogs</b>: Press Open file and leave the result area visible. In a native run the system file chooser appears outside this window.</sub></p>

Feature page: [File dialogs](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/file-dialogs.md)

### File open

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/file_open_tour.gif" alt="The startup file handler reports the delivered note" width="960" /></p>
<p><sub><code>FILE_OPEN_TOUR=on cargo run -p yard dev</code>: Deliver a sample note through the startup file event and read the Opened 1 file toast. Native runs receive these paths when the system opens an associated file.</sub></p>

Feature page: [File open](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/file-associations.md)

### Migrate

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/migrate_tour.gif" alt="A warning about saved files from a newer application version" width="960" /></p>
<p><sub><code>MIGRATE_TOUR=newer cargo run -p yard dev</code>: Start with saved files from a newer version and read the real warning toast. The newer files are left untouched.</sub></p>

Feature page: [Migrate](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/data-migrations.md)

### Settings

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/settings_tour.gif" alt="Settings: Increase the registered size setting twice and watch the displayed value update." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Settings</b>: Increase the registered size setting twice and watch the displayed value update.</sub></p>

Feature page: [Settings](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/settings.md)

## Look and language

### Built-in icons

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/icon_set_tour.gif" alt="Built-in icons tour: Search the built-in icon gallery for a named icon" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Built-in icons</b>: Search the built-in icon gallery for a named icon.</sub></p>

Feature page: [Built-in icons](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/icon-set.md)

### Colors

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/colors_tour.gif" alt="Switch to the dark theme and watch the registered accent and badge swatches change." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Colors</b>: Switch to the dark theme and watch the registered accent and badge swatches change.</sub></p>

Feature page: [Colors](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/theme-color-registry.md)

### Images

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/images_tour.gif" alt="Images tour: Compare images loaded from bytes, files, and application assets" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Images</b>: Compare images loaded from bytes, files, and application assets.</sub></p>

Feature page: [Images](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/images.md)

### Locale formats

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/locale_formats_tour.gif" alt="Locale formats: Switch the number, date and currency examples to Vietnamese and back to English." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Locale formats</b>: Switch the number, date and currency examples to Vietnamese and back to English.</sub></p>

Feature page: [Locale formats](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/locale-formats.md)

### Localization

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/i18n_tour.gif" alt="I18n: Change the greeting and plural forms to Vietnamese, then open the translated command palette." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Localization</b>: Change the greeting and plural forms to Vietnamese, then open the translated command palette.</sub></p>

Feature page: [Localization](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/i18n.md)

### Product icons

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/icons_tour.gif" alt="Toggle the beacon tab with its registered icon button, then show a toast using registered product icons." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Product icons</b>: Toggle the beacon tab with its registered icon button, then show a toast using registered product icons.</sub></p>

Feature page: [Product icons](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/icon-registry.md)

### Registered themes

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/themes_tour.gif" alt="Switch to dark mode, select the registered dark theme and compare its swatch." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Registered themes</b>: Switch to dark mode, select the registered dark theme and compare its swatch.</sub></p>

Feature page: [Registered themes](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/vscode-themes.md)

### Theme

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/theme_tour.gif" alt="Switch from the light theme to the dark theme and compare the text and palette samples." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Theme</b>: Switch from the light theme to the dark theme and compare the text and palette samples.</sub></p>

Feature page: [Theme](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/themes.md)

## Accessibility

### Accessibility

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/a11y_tour.gif" alt="A11y: Change the selected choice and open the accessible About dialog." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Accessibility</b>: Change the selected choice and open the accessible About dialog.</sub></p>

Feature page: [Accessibility](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/accessibility.md)

### Accessibility preferences

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/a11y_prefs_tour.gif" alt="A11y prefs: Show a toast using the effective accessibility preferences." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Accessibility preferences</b>: Show a toast using the effective accessibility preferences.</sub></p>

Feature page: [Accessibility preferences](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/a11y-preferences.md)

### Keyboard navigation

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/keyboard_nav_tour.gif" alt="Keyboard navigation tour: Move keyboard focus through the button, icon button, and switch" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Keyboard navigation</b>: Move keyboard focus through the button, icon button, and switch.</sub></p>

Feature page: [Keyboard navigation](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/keyboard-navigation.md)

### Windows forced colors

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/windows_forced_colors_tour.gif" alt="Windows forced colors: Toggle the switch and checkbox in the system-color control preview." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Windows forced colors</b>: Toggle the switch and checkbox in the system-color control preview.</sub></p>

Feature page: [Windows forced colors](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/windows-forced-colors.md)

## System

### Autostart

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/autostart_tour.gif" alt="Autostart: Enable and disable the memory login item. A native run adds and removes the application in the system login items." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Autostart</b>: Enable and disable the memory login item. A native run adds and removes the application in the system login items.</sub></p>

Feature page: [Autostart](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/autostart.md)

### Background jobs

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/background_jobs_tour.gif" alt="Background jobs tour: Advance a background job and inspect its progress" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Background jobs</b>: Advance a background job and inspect its progress.</sub></p>

Feature page: [Background jobs](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/background-jobs.md)

### Dock and taskbar

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/dock_taskbar_tour.gif" alt="Dock taskbar: Set and clear the memory badge. A native run shows the badge in the system Dock or taskbar outside the window." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Dock and taskbar</b>: Set and clear the memory badge. A native run shows the badge in the system Dock or taskbar outside the window.</sub></p>

Feature page: [Dock and taskbar](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/dock-taskbar.md)

### Global shortcuts

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/global_shortcuts_tour.gif" alt="Global shortcuts tour: Register and release the shortcut with the memory service" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Global shortcuts</b>: Register and release the shortcut with the memory service. In a native run the system delivers this shortcut even while another application is focused.</sub></p>

Feature page: [Global shortcuts](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/global-shortcuts.md)

### HTTP

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/http_tour.gif" alt="HTTP: fetch a local sample response served inside the recording" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>HTTP</b>: Fetch a local sample served in memory inside the recording, then read its successful status, byte count and elapsed time.</sub></p>

Feature page: [HTTP](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/http-client.md)

### Lifecycle

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/lifecycle_tour.gif" alt="Lifecycle tour: Inspect the window with the keep-alive policy enabled" width="960" /></p>
<p><sub><code>LIFECYCLE_TOUR=keep-alive cargo run -p yard dev</code>: Inspect the window with the keep-alive policy enabled. Closing its final window in a native run leaves the application running.</sub></p>

Feature page: [Lifecycle](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/app-lifecycle.md)

### Log

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/log_tour.gif" alt="Log tour: Inspect the application after the logging demonstration" width="960" /></p>
<p><sub><code>LOG_TOUR=levels cargo run -p yard dev</code>: Inspect the application after the logging demonstration. The lifecycle trace records nested work, warnings, and the deliberate failed document load.</sub></p>

Feature page: [Log](building/logging.md)

### Managed configuration

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/managed_config_tour.gif" alt="Managed configuration tour: Inspect the locked policy values and open Settings to see the managed fields" width="960" /></p>
<p><sub><code>MANAGED_CONFIG_TOUR=locked cargo run -p yard dev</code>: Inspect the locked policy values and open Settings to see the managed fields.</sub></p>

Feature page: [Managed configuration](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/managed-config.md)

### Notifications

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/notification_tour.gif" alt="Notification: Post a notification and read its status. A native run next shows the system notification banner outside the window." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Notifications</b>: Post a notification and read its status. A native run next shows the system notification banner outside the window.</sub></p>

Feature page: [Notifications](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/os-notifications.md)

### Open externally

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/external_open_tour.gif" alt="Unsafe external URLs are refused inside the application" width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Open externally</b>: Attempt to open a JavaScript URL and read the refusal. Valid URLs in a native run next open the browser outside the window.</sub></p>

Feature page: [Open externally](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/external-open.md)

### Printing

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/printing_tour.gif" alt="Printing: Export the sample as A4 PDF and read its completion status. A native Print operation next opens a system dialog outside the window." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Printing</b>: Export the sample as A4 PDF and read its completion status. A native Print operation next opens a system dialog outside the window.</sub></p>

Feature page: [Printing](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/printing.md)

### Secrets

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/secrets_tour.gif" alt="Secrets: Store, read and delete a secret in memory. Native runs use the system credential store." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>Secrets</b>: Store, read and delete a secret in memory. Native runs use the system credential store.</sub></p>

Feature page: [Secrets](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/secrets.md)

### System events

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/system_events_tour.gif" alt="System events: Acquire and release an in-memory keep-awake request." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>System events</b>: Acquire and release an in-memory keep-awake request.</sub></p>

Feature page: [System events](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/system-events.md)

### System tray

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/tray_tour.gif" alt="Tray: Show, update and remove the memory tray icon. In a native run the system tray shows the icon and its updated menu outside the window." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>System tray</b>: Show, update and remove the memory tray icon. In a native run the system tray shows the icon and its updated menu outside the window.</sub></p>

Feature page: [System tray](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/tray.md)

### WebSocket

<p><img src="https://raw.githubusercontent.com/Riso-platform-factory/YARD/main/docs/src/images/tours/websocket_tour.gif" alt="Websocket: Connect to the local echo server, send text and close the connection." width="960" /></p>
<p><sub><code>cargo run -p yard dev</code>, tab <b>WebSocket</b>: Connect to the local echo server, send text and close the connection.</sub></p>

Feature page: [WebSocket](https://github.com/Riso-platform-factory/YARD/blob/main/docs/src/development/websocket.md)
