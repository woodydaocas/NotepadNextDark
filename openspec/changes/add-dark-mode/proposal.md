> **Stopped 2026-08-30, handed over.** The rebase and the macOS build are done and green. Two macOS defects remain and belong to the upstream PR's author. See tasks.md section 0.

## Why

Dark mode is the most frequently filed request in the tracker. Issue #407 has been open since June 2023, with #171, #288, #553, #720, #930 and #1029 all raised for the same thing and closed as duplicates of it. On a dark desktop the editor is white.

Two community pull requests exist and neither has been merged. This change adopts the newer one, rebases it onto current master and builds and tests it on macOS, which is the platform neither author had. What that testing found is in tasks.md.

## What Changes

- Adds a tristate application theme setting: **System** (default), **Light**, **Dark**, exposed in Preferences.
- In System mode the application follows the desktop color scheme through `QStyleHints::colorScheme()` and reacts live when the desktop preference changes.
- Light and Dark are explicit overrides independent of the desktop.
- Theme changes apply live. No application restart.
- Qt widget chrome, the Scintilla editor surfaces (caret line, selection, fold margin, line numbers, brace match, indent guides) and Lua-driven syntax highlighting all follow the resolved theme.
- Syntax colors are translated at load time: a language style declaring the canonical light foreground/background is remapped to the theme's colors. Deliberate per-language colors are left untouched.
- No third-party stylesheet dependency is added.

## Capabilities

### New Capabilities
- `ui-theme`: how the application resolves, applies and persists its light/dark appearance across window chrome, editor surfaces and syntax highlighting.

### Modified Capabilities

None. The repository has no existing specs.

## Impact

**Source:** 14 files, +379 / -69.

- `src/ApplicationSettings.{h,cpp}` - new `theme` setting, `effectiveDarkMode()` resolution, `effectiveDarkModeChanged(bool)` signal
- `src/NotepadNextApplication.{h,cpp}` - injects the resolved mode into the Lua state
- `src/EditorManager.{h,cpp}` - applies editor theme and named styles per editor
- `src/dialogs/MainWindow.cpp` - stylesheet and palette switching
- `src/dialogs/PreferencesDialog.{cpp,ui}` - the theme selector
- `src/docks/LuaConsoleDock.{h,cpp}` - console colors follow the theme
- `src/scripts/init.lua` - theme table and syntax color translation
- `src/stylesheets/npp-dark.css` (new), `src/resources.qrc`

**Dependencies:** none added. Uses `QStyleHints::colorScheme()`, which requires Qt 6.5+; the project already requires Qt 6.5.

**Upstream:** this is the work of [PR #1040](https://github.com/dail8859/NotepadNext/pull/1040) by @aniro, rebased. [PR #411](https://github.com/dail8859/NotepadNext/pull/411) by @wayne-zhang is the older attempt and is not adopted - see design.md.
