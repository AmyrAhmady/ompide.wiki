# Themes

Open Settings with **Ctrl+,** and choose Light, Dark, or your saved custom theme.
Application colors and editor syntax colors change together.

## Make a custom theme

Choose **Customize Theme…** to edit a JSON copy of the current theme. To start
from a file, choose **Load Theme File…**. Review the JSON and select **Apply
Custom Theme**. **Cancel Theme Changes** keeps the previous theme; invalid data
reports the field to fix without replacing the active theme.

The IDE stores one custom snapshot in its preferences. Applying another replaces
that snapshot. Imported files are not modified or watched, and the saved theme
does not depend on the original file remaining in place. Keep separate JSON
files if you want several variants.

Here is a small example:

```json
{
  "schemaVersion": 1,
  "name": "My Theme",
  "base": "dark",
  "colors": {
    "editor.background": "#10232a",
    "terminal.background": "#10232a",
    "focusBorder": "#70d5dc"
  },
  "tokenColors": [
    {
      "scope": "constant.numeric",
      "settings": { "foreground": "#ff9e65" }
    }
  ]
}
```

The [Ocean example](https://github.com/AmyrAhmady/ompide/blob/master/examples/themes/ocean.json)
is another starting point.

## Theme format

Version 1 requires `schemaVersion: 1`, a nonempty name of at most 64 characters,
and a `base` of `light` or `dark`. `colors` and `tokenColors` are optional.
Omitted UI colors inherit the base theme; omitting `tokenColors` retains the
base syntax rules. Supplied syntax rules use TextMate scopes and are applied
over the editor's base syntax theme.

UI colors accept `#RRGGBB` or `#RRGGBBAA`. Syntax foregrounds must be opaque
`#RRGGBB`. Each syntax rule needs a nonempty scope of at most 256 characters.
Files may contain up to 500 rules and 256 KiB of JSON. UTF-8 BOMs are accepted;
JSON comments are not. Unknown color tokens, invalid rules, and unsupported
schema versions are rejected.

This is ompide's theme format. It does not import VS Code theme files directly.
Theme files contain data; they cannot load executable code, CSS, or remote assets.

## Color tokens

| Area                    | Examples                                                                                                                                                                                 |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Editor                  | `editor.background`, `editor.foreground`, `editor.selectionBackground`, `editor.lineHighlightBackground`, `editorLineNumber.foreground`, `editorCursor.foreground`                       |
| Widgets and diagnostics | `editorWidget.background`, `editorWidget.border`, `editorSuggestWidget.selectedBackground`, `editorError.foreground`, `editorWarning.foreground`                                         |
| Sidebar                 | `sideBar.background`, `sideBar.foreground`, `activityBar.background`                                                                                                                     |
| Title bar               | `titleBar.activeBackground`, `titleBar.activeForeground`, `titleBar.inactiveBackground`, `titleBar.inactiveForeground`, `windowControl.closeBackground`, `windowControl.closeForeground` |
| Tabs and panels         | `tab.activeBackground`, `tab.inactiveBackground`, `panel.background`, `panel.border`, `panelTab.activeBackground`, `panelTab.activeForeground`                                           |
| Terminal                | `terminal.background`, `terminal.foreground`, `terminalCursor.foreground`, `terminal.selectionBackground`, and the sixteen `terminal.ansi*` colors                                       |
| Toolbar                 | `toolbar.buttonBackground`, `toolbar.buttonHoverBackground`, `toolbar.buttonBorder`                                                                                                      |
| Status bar              | `statusBar.background`, `statusBar.foreground`                                                                                                                                           |
| Interaction             | `focusBorder`, `list.hoverBackground`, `list.activeSelectionBackground`, `button.background`, `button.foreground`                                                                        |
| Inputs                  | `input.background`, `input.foreground`, `input.border`, `descriptionForeground`                                                                                                          |

The complete token names and default values are in the
[Dark](https://github.com/AmyrAhmady/ompide/blob/master/src/settings/themes/dark.json)
and [Light](https://github.com/AmyrAhmady/ompide/blob/master/src/settings/themes/light.json)
theme files.
