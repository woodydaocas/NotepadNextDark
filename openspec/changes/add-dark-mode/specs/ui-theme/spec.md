## Purpose

Defines how the application decides whether it presents itself light or dark, and which surfaces that decision governs - window chrome, editor surfaces and syntax highlighting - so the appearance is consistent and follows the user's desktop unless they override it.

## ADDED Requirements

### Requirement: Theme setting

The application SHALL provide a persisted theme setting with exactly three values: System, Light and Dark. The default SHALL be System. The setting SHALL be exposed in the Preferences dialog.

#### Scenario: First launch

- **WHEN** the application starts with no previously stored theme setting
- **THEN** the theme is System

#### Scenario: Setting survives restart

- **WHEN** the user selects Dark and restarts the application
- **THEN** the application starts in Dark

### Requirement: System mode follows the desktop

When the theme is System, the application SHALL resolve its effective appearance from the desktop color scheme reported by the platform, and SHALL re-resolve it when the desktop color scheme changes while the application is running.

#### Scenario: Desktop is dark at launch

- **WHEN** the desktop color scheme is dark and the theme is System
- **THEN** the application presents itself dark

#### Scenario: Desktop switches while running

- **WHEN** the theme is System and the user changes the desktop color scheme from light to dark
- **THEN** the application switches to dark without a restart

#### Scenario: Desktop reports no preference

- **WHEN** the platform reports an unknown or unset color scheme and the theme is System
- **THEN** the application presents itself light

### Requirement: Explicit override ignores the desktop

When the theme is Light or Dark, the application SHALL present that appearance regardless of the desktop color scheme, and SHALL NOT change appearance when the desktop color scheme changes.

#### Scenario: Dark override on a light desktop

- **WHEN** the desktop color scheme is light and the theme is Dark
- **THEN** the application presents itself dark

#### Scenario: Override ignores a desktop change

- **WHEN** the theme is Light and the desktop switches to dark
- **THEN** the application stays light

### Requirement: Theme changes apply without restart

A change to the effective appearance SHALL be applied to all open windows, editors and docks while the application is running. The user SHALL NOT be required to restart the application for a theme change to take effect.

#### Scenario: Switching theme in Preferences

- **WHEN** the user changes the theme in Preferences and confirms
- **THEN** window chrome, every open editor and every open dock repaint in the new appearance immediately

#### Scenario: Editors opened after the change

- **WHEN** the theme has been changed and the user then opens a further file
- **THEN** that editor is created in the current appearance

### Requirement: Editor surfaces follow the theme

The editor SHALL render its non-syntax surfaces in the effective appearance. This covers at minimum: default text foreground and background, caret line, inactive selection, whitespace markers, fold margin, fold markers and fold lines, line number margin, brace match and brace mismatch highlighting, and indent guides.

#### Scenario: Dark editor background

- **WHEN** the effective appearance is dark and a file is open
- **THEN** the editor text area, its line number margin and its fold margin are dark, and the text is readable against them

#### Scenario: Surfaces survive a language load

- **WHEN** the effective appearance is dark and the user switches the document language
- **THEN** line numbers, brace matching and indent guides remain in the dark appearance

### Requirement: Syntax highlighting follows the theme

Language syntax styles SHALL be translated to the effective appearance at language load time. A style declaring the canonical light foreground or the canonical light background SHALL be remapped to the theme's corresponding color. A style declaring any other color SHALL be left unchanged.

#### Scenario: Default-colored style is remapped

- **WHEN** the effective appearance is dark and a language style declares black text on a white background
- **THEN** that style renders as the theme's default foreground on the theme's default background

#### Scenario: Deliberate color is preserved

- **WHEN** the effective appearance is dark and a language style declares a specific color such as a keyword blue
- **THEN** that color is rendered as declared

### Requirement: No third-party stylesheet dependency

The theming SHALL be implemented using the Qt facilities and the application's own stylesheets. It SHALL NOT introduce a third-party theming or stylesheet package as a build or runtime dependency.

#### Scenario: Dependency manifest is unchanged

- **WHEN** the change is built
- **THEN** no theming package has been added to the project's dependency declarations
