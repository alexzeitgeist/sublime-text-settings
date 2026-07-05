# Sublime Text Settings Reference

Sublime Text is configured entirely through settings files — there is no visual preferences page. This reference lists the available settings, their defaults, and what they do.

## Editing settings

- **`Preferences → Settings`** opens two panes: the default settings (read‑only, for reference) on the left, and your personal `Preferences.sublime-settings` on the right. Anything you put on the right overrides the default.
- **Syntax‑specific settings** — put settings in a per‑language file such as `Packages/User/Python.sublime-settings` to apply them only to files of that type. Open the right file for the current view with `Preferences → Settings – Syntax Specific`.
- **Project settings** — a project's `.sublime-project` file can carry a `"settings": { … }` block that applies to that project only.

Settings apply in layers, with later layers winning:

```
built-in defaults  →  platform defaults  →  view defaults (widget / minimap / …)
→  syntax-specific  →  your user settings  →  your syntax-specific settings  →  project settings
```

So a value in your user file always beats the defaults, and a project or syntax‑specific value beats your global user file.

Two settings accept `"auto"` to follow your operating system's light/dark appearance:

- `theme: "auto"` switches between `light_theme` and `dark_theme`.
- `color_scheme: "auto"` switches between `light_color_scheme` and `dark_color_scheme`.

A note on fonts: `font_face` and `font_size` are set per‑platform in the default settings, so setting them in the *default* file has no effect. Set them in your **user** `Preferences.sublime-settings`.

---

## Appearance — color scheme & theme

| Setting | Default | Description |
|---------|---------|-------------|
| `color_scheme` | `"Mariana.sublime-color-scheme"` | Colors used in the text area. Set to `"auto"` to follow the OS appearance. |
| `light_color_scheme` | `"Breakers.sublime-color-scheme"` | Used when `color_scheme` is `"auto"` in light mode. |
| `dark_color_scheme` | `"Mariana.sublime-color-scheme"` | Used when `color_scheme` is `"auto"` in dark mode. |
| `theme` | `"auto"` | Overall look of the UI. Set to a specific `*.sublime-theme`, or `"auto"` to follow the OS. |
| `light_theme` | `"Default.sublime-theme"` | Used when `theme` is `"auto"` in light mode. |
| `dark_theme` | `"Default Dark.sublime-theme"` | Used when `theme` is `"auto"` in dark mode. |
| `themed_title_bar` | `true` | Theme the title bar to match (Adaptive theme). On Windows this also enables the hamburger menu. |
| `file_tab_style` | `"rounded"` | Tab shape: `"rounded"`, `"square"`, or `"angled"` (Sublime Text 3 style). |
| `inactive_sheet_dimming` | `true` | Slightly dim inactive panes to make the focused one obvious. |
| `adaptive_dividers` | `false` | Draw divider lines between UI sections (Adaptive theme). |
| `popup_shadows` | `true` | Draw shadows under popup windows. |

---

## Fonts & text rendering

| Setting | Default | Description |
|---------|---------|-------------|
| `font_face` | `"Menlo"` (macOS), `"Monospace"` (Linux), `"Consolas"` (Windows) | Editor font. |
| `font_size` | `12` (macOS), `10` (Linux), `11` (Windows) | Editor font size. |
| `default_font_size` | matches `font_size` | Size restored by "Reset Size". |
| `font_options` | `[]` | Rendering flags. Common values: `no_bold`, `no_italic`, `no_antialias`, `gray_antialias`, `subpixel_antialias`, `no_liga`, `no_clig`, `no_calt`, `dlig`, `ss01`–`ss10`. Windows: `directwrite`, `gdi`, `dwrite_cleartype_classic`, `dwrite_cleartype_natural`. macOS: `no_round`. |
| `theme_font_options` | `[]` | Same as `font_options` for UI text; `no_bold`/`no_italic` not supported. |
| `line_padding_top` | `0` | Extra pixels above each line. |
| `line_padding_bottom` | `0` | Extra pixels below each line. |
| `draw_unicode_white_space` | `"punctuation"` | Draw non‑ASCII whitespace codepoints: `"none"`, `"punctuation"`, `"all"`. |
| `draw_unicode_bidi` | `true` | Draw unicode bidirectional characters as codepoints. |
| `control_character_style` | `"hex"` | Draw control characters as `"hex"` (`<0xA0>`) or `"names"` (`<NBSP>`). |
| `draw_shadows` | `true` | Draw shadows at the scroll edges. |

---

## Gutter, rulers & minimap

| Setting | Default | Description |
|---------|---------|-------------|
| `line_numbers` | `true` | Draw line numbers in the gutter. |
| `relative_line_numbers` | `false` | Draw line numbers relative to the caret line (handy with Vintage). |
| `gutter` | `true` | Show the gutter. |
| `margin` | `4` | Spacing between the gutter and the text. |
| `fold_buttons` | `true` | Show the fold triangles in the gutter. |
| `fade_fold_buttons` | `true` | Hide fold buttons until the mouse is over the gutter. |
| `fold_style` | `"auto"` | Code folding style: `"auto"`, `"force_indentation"`, `"scope_only"`. |
| `mini_diff` | `true` | Modified‑line indicators in the gutter: `true`, `false`, or `"auto"` (tracked Git files only). |
| `rulers` | `[]` | Vertical ruler columns. Each entry may be a column, or `[column, style, width]`, e.g. `[[80, "solid", 2], 78]`. |
| `ruler_style` | `"dotted"` | Ruler line style: `"dotted"`, `"stippled"`, `"solid"`. |
| `ruler_width` | `1.0` | Ruler line width. |
| `draw_indent_guides` | `true` | Draw indentation guides. |
| `indent_guide_options` | `["draw_normal"]` | Combine `draw_normal`, `draw_active`, `draw_active_single`, and/or `solid`. |
| `draw_minimap_border` | `false` | Draw a border around the minimap viewport. |
| `always_show_minimap_viewport` | `false` | Always show the viewport rectangle, not just on hover. |
| `minimap_horizontal_scrolling` | `false` | Let the minimap scroll horizontally with the viewport. |
| `highlight_line` | `false` | Highlight the line containing the caret. |
| `highlight_gutter` | `true` | Highlight the gutter of the caret line. |
| `highlight_line_number` | `true` | Highlight the caret's line number. |
| `draw_centered` | `false` | Center text in the window instead of left‑aligning. |

---

## Caret

| Setting | Default | Description |
|---------|---------|-------------|
| `caret_style` | `"solid"` | Caret animation: `"smooth"`, `"phase"`, `"blink"`, `"solid"`, `"wide"`. |
| `caret_extra_top` | `4` | Pixels the caret extends above the line. |
| `caret_extra_bottom` | `4` | Pixels the caret extends below the line. |
| `caret_extra_width` | `1` | Extra caret width. |
| `block_caret` | `false` | Draw the caret as a block the width of the current character. |
| `wide_caret` | `false` | Draw a wider caret (also enabled by `caret_style: "wide"`). |
| `inverse_caret_state` | `false` | Invert the caret blink phase. |
| `caret_blink_interval` | `0` | Caret blink interval; `0` uses the built‑in rate. |

---

## Indentation & whitespace

| Setting | Default | Description |
|---------|---------|-------------|
| `tab_size` | `4` | Number of spaces a tab represents. |
| `translate_tabs_to_spaces` | `false` | Insert spaces instead of a tab when typing. |
| `use_tab_stops` | `true` | Tab and backspace move to the next/previous tab stop. |
| `detect_indentation` | `true` | Detect tabs vs. spaces when a file loads. |
| `auto_indent` | `true` | Automatically indent on Enter. |
| `smart_indent` | `true` | Add an extra indent after opening statements (requires `auto_indent`). |
| `indent_to_bracket` | `false` | Align to the opening bracket when indenting (requires `auto_indent`). |
| `trim_automatic_white_space` | `true` | Remove auto‑indent whitespace when the caret leaves the line. |
| `indent_subsequent_lines` | `true` | Indent wrapped continuation lines to match. |
| `trim_trailing_white_space_on_save` | `"none"` | Trim trailing whitespace on save: `"none"`, `"all"`, or `"not_on_caret"` (leave the caret's line alone). |
| `trim_only_modified_white_space` | `true` | Only trim whitespace in regions you modified. |
| `ensure_newline_at_eof_on_save` | `false` | Ensure the file ends with a newline on save. |
| `draw_white_space` | `["selection"]` | When whitespace characters are drawn (see refinements below). |

**`draw_white_space` refinements** — the base values (`"selection"`, `"leading"`, `"enclosed"`, `"trailing"`, `"isolated"`, `"all"`, `"none"`) can be combined in a list and suffixed with `_none`, `_tabs`, `_spaces`, `_mixed`, `_mixed_tabs`, or `_mixed_spaces`. Options apply in order. For example, `["selection", "trailing"]` draws whitespace under the selection and at line ends; `["all_mixed"]` draws only whitespace that doesn't match the file's indentation style; `["all", "selection_none"]` draws it everywhere *except* under the selection.

---

## Word wrap

| Setting | Default | Description |
|---------|---------|-------------|
| `word_wrap` | `"auto"` | `"auto"` wraps everything except source code; `true`/`false` force it on/off. |
| `wrap_width` | `0` | Force wrapping at this column (`0` = window width). |
| `wrap_width_style` | `"constant"` | How `wrap_width` applies: `"constant"` (always) or `"min"` (or less, if space is tight). |

---

## Brackets, tags & selection

| Setting | Default | Description |
|---------|---------|-------------|
| `match_brackets` | `true` | Underline brackets surrounding the caret. |
| `match_brackets_content` | `true` | Only highlight brackets when the caret is next to one. |
| `match_brackets_square` | `true` | Highlight `[ ]` (requires `match_brackets`). |
| `match_brackets_braces` | `true` | Highlight `{ }` (requires `match_brackets`). |
| `match_brackets_angle` | `false` | Highlight `< >` (requires `match_brackets`). |
| `match_brackets_parens` | `true` | Highlight `( )` (requires `match_brackets`). |
| `match_tags` | `true` | Highlight the matching HTML/XML tag. |
| `match_selection` | `true` | Highlight other occurrences of the selected text. |
| `auto_match_enabled` | `true` | Automatically pair quotes, brackets, etc. |
| `auto_close_tags` | `true` | Automatically close HTML/XML tags when you type `</`. |

---

## Spell check

| Setting | Default | Description |
|---------|---------|-------------|
| `spell_check` | `false` | Enable spell checking. |
| `dictionary` | `"Packages/Language - English/en_US.dic"` | Dictionary used for spell checking (may be a list of paths). |
| `spelling_selector` | *(scope selector)* | Which scopes are spell‑checked. |
| `added_words` | `[]` | Words you've added to the dictionary. |
| `ignored_words` | `[]` | Words to ignore for this session. |

---

## Encoding & line endings

| Setting | Default | Description |
|---------|---------|-------------|
| `fallback_encoding` | `"Western (Windows 1252)"` | Encoding used when it can't be detected automatically. |
| `default_encoding` | `"UTF-8"` | Encoding for new files and files opened with an undefined encoding. |
| `enable_hexadecimal_encoding` | `true` | Open files containing null bytes as hexadecimal. |
| `default_line_ending` | `"system"` | Line endings for new files: `"system"`, `"windows"`, `"unix"`. |

---

## Word separators

| Setting | Default | Description |
|---------|---------|-------------|
| `word_separators` | ``./\()"'-:,.;<>~!@#$%^&*\|+=[]{}`~?`` | Characters that separate words. |
| `sub_word_separators` | `_` | Characters that separate sub‑words (for sub‑word movement). |

---

## Auto‑complete

| Setting | Default | Description |
|---------|---------|-------------|
| `auto_complete` | `true` | Trigger auto‑complete automatically while typing. |
| `auto_complete_delay` | `50` | Delay in milliseconds before the popup appears. |
| `auto_complete_selector` | *(scope selector)* | Scopes in which auto‑complete triggers. |
| `auto_complete_triggers` | *(HTML/XML tags, accessors)* | Extra situations that trigger auto‑complete. |
| `auto_complete_commit_on_tab` | `false` | Commit the completion on Tab rather than Enter. |
| `auto_complete_with_fields` | `false` | Show auto‑complete while snippet fields are active. |
| `auto_complete_cycle` | `false` | Wrap around when moving past the first/last item. |
| `auto_complete_use_index` | `true` | Offer completions from other indexed files. |
| `auto_complete_use_history` | `false` | Re‑select previously chosen completions. |
| `auto_complete_preserve_order` | `"some"` | How results reorder as you type: `"none"`, `"some"`, `"strict"`. |
| `auto_complete_trailing_symbols` | `false` | Add trailing symbols (`.`, `()`) when likely. |
| `auto_complete_trailing_spaces` | `true` | Add a trailing space when likely. |
| `auto_complete_include_snippets` | `true` | Include snippets in the completion list. |
| `auto_complete_include_snippets_when_typing` | `true` | Include snippets while typing (not only when triggered explicitly). |
| `auto_complete_include_words` | `true` | Include words from the current buffer. |
| `auto_complete_size_limit` | `4194304` | Maximum file size (bytes) for automatic triggering. |
| `auto_complete_when_likely` | `true` | Only pop up automatically when a completion is likely. |
| `auto_complete_enable_plugins` | `true` | Allow plugins to contribute completions. |
| `mini_auto_complete` | `false` | Enable a reduced auto‑complete mode. |
| `auto_complete_disabled` | `false` | Disable auto‑complete entirely for a view. |
| `tab_completion` | `true` | Pressing Tab inserts the best matching completion. |
| `show_definitions` | `true` | Show a hover popup listing definition locations (requires `index_files`). |
| `ignored_snippets` | `[]` | Wildcard patterns of snippet files to ignore, e.g. `["C++/*"]`. |

---

## Find & replace

| Setting | Default | Description |
|---------|---------|-------------|
| `find_selected_text` | `true` (macOS `false`) | Copy the selection into the Find panel when it opens. |
| `regex_auto_escape` | `true` | Auto‑escape selected text pasted into a regex search. |
| `auto_find_in_selection` | `false` | Auto‑enable "Find in Selection" for multi‑line selections. Also `"find_only"` / `"replace_only"`. |
| `close_find_after_find_all` | `true` | Close the Find panel after "Find All". |
| `close_find_after_replace_all` | `true` | Close the Find panel after "Replace All". |
| `highlight_find_results_in_scrollbar` | `true` | Highlight find results in the scrollbar. |
| `find_scroll_highlights_limit` | `8192` | Maximum scrollbar find highlights (`0` = no limit). |
| `find_highlight_matches_max_size` | `16777216` | Maximum file size (bytes) for "Highlight matches". |
| `find_regex_highlight_matches_max_size` | `1048576` | Same, when regex is enabled. |
| `find_in_files_max_result_size` | `16777216` | Maximum total Find‑in‑Files output (bytes). |
| `find_in_files_max_file_size` | `104857600` | Skip files larger than this (bytes). |
| `find_in_files_side_by_side` | `false` | Open Find‑in‑Files results in a side‑by‑side pane. |
| `find_in_files_context_lines` | `2` | Context lines shown per result. |
| `find_in_files_context_characters` | `300` | Context characters shown around a result (`0` = no limit). |
| `find_in_files_suppress_errors` | `false` | Suppress file open/search errors from the results. |
| `use_find_clipboard` | `true` | macOS: use the global find clipboard. |

---

## Tabs & window

| Setting | Default | Description |
|---------|---------|-------------|
| `native_tabs` | `"system"` | macOS native tabs (one project per native tab): `"system"`, `"preferred"`, `"disabled"`. |
| `click_through` | `"always"` | macOS clicks on an unfocused window: `"always"`, `"never"`, `"native"`. |
| `open_tabs_after_current` | `true` | Open new tabs after the current tab rather than at the end. |
| `enable_tab_scrolling` | `true` | Scroll tabs left/right instead of shrinking them. |
| `hide_tab_scrolling_buttons` | `false` | Hide the tab scroll buttons (use trackpad/wheel). |
| `hide_new_tab_button` | `false` | Hide the new‑tab button. |
| `highlight_modified_tabs` | `false` | Make tabs with unsaved changes more visible. |
| `show_tab_close_buttons` | `true` | Show close buttons on tabs. |
| `show_tab_close_buttons_on_left` | `false` | Put close buttons on the left of tabs. |
| `overlay_scroll_bars` | `"system"` (Linux `"disabled"`) | Overlay scroll bars: `"system"`, `"enabled"`, `"disabled"`. |
| `show_sidebar_button` | `true` | Show the sidebar toggle button in the status bar. |
| `sidebar_on_right` | `false` | Move the sidebar to the right side. |
| `bold_folder_labels` | `false` | Show sidebar folder names in bold. |
| `auto_hide_menu` | `false` | Hide the menu while typing (moving the mouse shows it again). |
| `auto_hide_tabs` | `false` | Hide tabs while typing. |
| `auto_hide_status_bar` | `false` | Hide the status bar while typing. |
| `reveal_tabs_with_timeout` | `false` | With `auto_hide_tabs`, briefly reveal tabs when switching files. |
| `reveal_menu` | `true` | Let Alt reveal the hidden menu (Linux/Windows). |
| `hide_pointer_while_typing` | `true` | Hide the mouse pointer while typing (no effect on macOS). |

---

## Status bar

| Setting | Default | Description |
|---------|---------|-------------|
| `show_git_status_in_status_bar` | `true` | Show Git status in the status bar (requires `show_git_status`). |
| `show_encoding` | `false` | Show the file encoding. |
| `show_line_endings` | `false` | Show the line‑ending style. |
| `show_indentation` | `true` | Show the indentation setting. |
| `show_syntax` | `true` | Show the current syntax. |
| `show_spelling_errors` | `true` | Show the misspelled‑word count. |
| `show_line_column` | `"enabled"` | Line/Column indicator: `"enabled"`, `"compact"`, `"disabled"`. |

---

## Sidebar & file lists

| Setting | Default | Description |
|---------|---------|-------------|
| `folder_exclude_patterns` | `[".svn", ".git", ".hg", "CVS", ".Trash", ".Trash-*"]` | Folders hidden from the sidebar. |
| `file_exclude_patterns` | *(build artifacts, `.DS_Store`, `*.sublime-workspace`, …)* | Files hidden from the sidebar. |
| `binary_file_patterns` | `["*.jpg", "*.png", "*.ttf", "*.pdf", "*.zip", …]` | Shown in the sidebar but excluded from Goto Anything and Find in Files. |
| `image_file_patterns` | `["*.png", "*.jpg", "*.gif", "*.webp", …]` | Opened by the image viewer rather than as text. |
| `preview_on_click` | `true` | Preview files when clicked in the sidebar. Also `"only_left"`. |
| `select_across_groups` | `false` | Clicking an already‑open file selects it in any group, not just the focused one. |

---

## Indexing & Goto

| Setting | Default | Description |
|---------|---------|-------------|
| `index_files` | `true` | Build a symbol index of sidebar files (required for Goto Definition). |
| `index_workers` | `0` | Indexer threads (`0` = auto‑detect). Requires restart. |
| `index_exclude_gitignore` | `true` | Skip git‑ignored files when indexing. |
| `index_skip_unknown_extensions` | `true` | Skip files with unrecognised extensions. |
| `index_exclude_patterns` | `["*.log"]` | Files never indexed. |
| `index_include_patterns` | `[]` | Extra patterns to force into the index. |
| `goto_anything_exclude_gitignore` | `false` | Exclude git‑ignored files from Goto Anything. |
| `goto_anything_file_preview` | `true` | Preview file contents in Goto Anything. |
| `syntax_detection_size_limit` | `16777216` | Skip syntax detection for files larger than this (`0` = always detect). |

---

## Git integration

| Setting | Default | Description |
|---------|---------|-------------|
| `show_git_status` | `true` | Show Git status in the sidebar and status bar. Requires restart. |
| `allow_git_home_dir` | `false` | Allow Git status for a repository in your home directory (off by default to avoid heavy CPU use). |
| `git_diff_target` | `"index"` | Diff tracked files against the `"index"` or `"head"`. |
| `sublime_merge_path` | `""` | Path to the Sublime Merge executable (set `null` to hide Sublime Merge integrations). |
| `terminal_command` | `""` | Command to open a terminal at a location; `$dir` expands to the target. Set `null` to disable the menu items. |

---

## Files, saving & startup

| Setting | Default | Description |
|---------|---------|-------------|
| `save_on_focus_lost` | `false` | Save automatically when switching to another file or application. |
| `atomic_save` | `false` | Save by writing to a temporary file and renaming it into place. |
| `allow_quiet_save` | `true` | Allow saving without a dialog in situations that would otherwise prompt. |
| `hot_exit` | `"always"` | Preserve unsaved files and windows on exit and restore them next launch: `"always"`, `"only_on_quit"`, `"disabled"`. |
| `hot_exit_projects` | `true` | Same behaviour for projects (stored in the workspace file). |
| `remember_full_screen` | `false` | Start in full screen if it was exited in full screen. |
| `remember_workspace` | `true` | Remember which OS workspace each window was in. |
| `remember_layout` | `false` | Restore the last layout (only when `hot_exit` is disabled). |
| `remember_open_files` | `false` | Reopen previously open files on startup. |
| `remember_undo_history` | `"checked"` | Persist undo history across restarts. |
| `reload_file_on_change` | `true` | Reload a file when it changes on disk. |
| `always_prompt_for_file_reload` | `false` | Always prompt before reloading, even for unmodified files. |
| `reload_file_in_background` | `false` | Reload changed files while Sublime Text is not focused. |
| `close_deleted_files` | `true` | On reopen, close saved files that were deleted from disk. |
| `open_files_in_new_window` | `"never"` (macOS `"finder_only"`) | Whether opening files externally makes a new window: `"never"`, `"always"`, `"finder_only"`. |
| `create_window_at_startup` | `true` | macOS: create an empty window at startup. |
| `close_windows_when_empty` | `false` (macOS `true`) | Close a window when its last file closes (unless a folder is open). |
| `show_full_path` | `true` (macOS `false`) | Show the full file path in the title bar. |
| `show_rel_path` | `false` | Show the path relative to the project for sidebar files. |
| `show_project_first` | `false` | Show `"project - file"` instead of `"file - project"` in the title bar. |
| `show_navigation_bar` | `true` | macOS: show recent files on the Touch Bar. |
| `update_system_recent_files` | `true` | Update the OS's recent‑files list. |
| `update_check` | `true` | Automatically check for updates. |
| `console_max_history_lines` | `3000` | Maximum lines kept in the console (`0` = no limit). |
| `shell_environment` | `true` | macOS: run your login shell to pick up its environment variables. May be a shell path. Requires restart. |

---

## Build results

Used by the build system output panel.

| Setting | Default | Description |
|---------|---------|-------------|
| `show_panel_on_build` | `true` | Show the Build Results panel when building. |
| `show_errors_inline` | `true` | Show build errors inline, under the offending line. |

---

## Editing behaviour

| Setting | Default | Description |
|---------|---------|-------------|
| `copy_with_empty_selection` | `true` | Copy/cut acts on the whole line when nothing is selected. |
| `drag_text` | `true` | Click‑drag selected text to move it. |
| `focus_on_file_drop` | `false` (Windows `true`) | Take focus when a file is dropped onto Sublime Text. |
| `shift_tab_unindent` | `false` | Make Shift+Tab always unindent instead of inserting a tab. |
| `scroll_past_end` | `true` (macOS `false`) | Allow scrolling past the end of the buffer. Also accepts `0.0`–`1.0` for how far. |
| `scroll_context_lines` | `0` | Context lines kept visible when scrolling to a selection. |
| `move_to_limit_on_up_down` | `false` (Linux/macOS `true`) | Up/Down on the first/last line moves to start/end of the line. |
| `selection_description_column_type` | `"virtual"` | Column counting for "Line X, Column Y": `"virtual"` (tabs count as width) or `"real"` (tabs count as one). |

---

## Scrolling & animation

| Setting | Default | Description |
|---------|---------|-------------|
| `scroll_speed` | `1.0` | Scroll speed multiplier (`0` disables smooth scrolling). |
| `smooth_scroll` | `true` | Smooth scrolling. |
| `scroll_reset_distance` | `0.0` | Distance before scroll momentum resets. |
| `animation_enabled` | `true` | Animation throughout the application. |
| `tree_animation_enabled` | `true` | Animate sidebar folder expand/collapse. |

---

## Performance & advanced

| Setting | Default | Description |
|---------|---------|-------------|
| `io_workers` | `2` | Threads for background file operations (minimum 2). Requires restart. |
| `ignore_inodes` | `false` | Ignore inodes when watching files (useful on some network filesystems). |
| `index_files_sanity_limit` | `524288` | Upper bound on the number of files the indexer will process. |
| `hardware_acceleration` | `"none"` (macOS `"opengl"`) | GPU‑accelerated rendering (`"opengl"` needs OpenGL 4.1+). Requires restart. |
| `ui_scale` | `0.0` | Magnify the entire UI. `1.0` is normal; `0.0` auto‑detects. Requires restart. |
| `use_simple_full_screen` | `false` | macOS: use "simple" full screen (no separate Space). |
| `want_vertical_scroll_bar` | `true` | Show the vertical scroll bar. |
| `want_horizontal_scroll_bar` | `true` | Show the horizontal scroll bar. |
| `disable_plugin_host_3.3` | `false` | Disable the legacy Python 3.3 plugin host. |
| `ignored_packages` | `["Vintage"]` | Packages to disable. A restart may be needed if a package has plugins. |

---

## Vintage (vi mode)

The Vintage package is disabled by default (it's in `ignored_packages`). Remove it from that list to enable vi key bindings, then:

| Setting | Default | Description |
|---------|---------|-------------|
| `vintage_start_in_command_mode` | `false` | Open files in command mode rather than insert mode. |
| `vintage_use_clipboard` | `false` | Yank to the system clipboard. |
| `vintage_ctrl_keys` | `false` | Let `ctrl+<key>` bindings act as they do in vim. |

---

## Diagnostics

Off by default; useful for troubleshooting.

| Setting | Default | Description |
|---------|---------|-------------|
| `draw_debug` | `false` | Draw debugging overlays. |
| `rendering_debug` | `""` | Enable rendering diagnostics. |

---

## View‑specific defaults

Sublime Text adjusts some settings automatically for certain views. You can override any of them in your user settings.

- **Widgets** (the small single‑line inputs used by Find, Goto, the command palette, etc.): line numbers, gutter, indent guides, auto‑complete, and word wrap are off; `margin` is `1`.
- **Console input**: auto‑complete is disabled.
- **Minimap**: no gutter, no indent guides, no rulers.
- **Distraction Free mode**: no line numbers or gutter, text is centered, word wrap on at column 80.

---

## Platform differences

A few defaults differ per operating system:

| Setting | Linux | macOS | Windows |
|---------|-------|-------|---------|
| `font_face` | `Monospace` | `Menlo` | `Consolas` |
| `font_size` | `10` | `12` | `11` |
| `scroll_past_end` | `true` | `false` | `true` |
| `move_to_limit_on_up_down` | `true` | `true` | `false` |
| `overlay_scroll_bars` | `disabled` | `system` | `system` |
| `find_selected_text` | `true` | `false` | `true` |
| `close_windows_when_empty` | `false` | `true` | `false` |
| `show_full_path` | `true` | `false` | `true` |
| `open_files_in_new_window` | `never` | `finder_only` | `never` |
| `hardware_acceleration` | `none` | `opengl` | `none` |
| `focus_on_file_drop` | `false` | `false` | `true` |

---

## Settings that require a restart

- `hardware_acceleration`
- `ui_scale`
- `io_workers`
- `index_workers`
- `show_git_status`
- `shell_environment` (macOS)
- `ignored_packages` — only when the package you toggled contains plugins
