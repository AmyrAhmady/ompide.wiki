# Terminal and layout

Problems, Build Output, and Terminal share the bottom panel. Select a tab to
switch views. Hiding the panel or changing tabs keeps terminal sessions alive.

## Start and manage a shell

Use **Terminal → New Terminal** or **Ctrl+Shift+Backquote**. Choose an installed
shell from the header before pressing **+** to create another session. Windows
profiles include PowerShell 7 when installed, Windows PowerShell, and Command
Prompt. Supplied profiles disable their startup profiles/hooks.

New sessions start in the workspace folder, or your home folder if no workspace
is open. Existing sessions keep their working directory when you change
workspaces; the displayed path records where they started.

The session selector switches between up to eight sessions. **Kill Terminal**
ends the selected session and its child processes. These controls appear on the
right side of the header only while Terminal is selected. Opening a workspace
or restoring the panel does not automatically start a shell.

## Keyboard use

| Action                                 | Shortcut             |
| -------------------------------------- | -------------------- |
| Show/hide Terminal                     | Ctrl+Backquote       |
| New Terminal                           | Ctrl+Shift+Backquote |
| Hide/restore the selected bottom panel | Ctrl+J               |
| Interrupt a command                    | Ctrl+C               |
| Copy selected terminal text            | Ctrl+Shift+C         |
| Paste                                  | Ctrl+Shift+V         |

With a panel tab focused, use arrow keys, Home, and End to move between tabs.
Pasting follows the shell's bracketed-paste support. Review commands before
running them; they execute with your normal user permissions.

Sessions retain up to 5,000 lines of scrollback. They do not survive an application
exit or WebView reload. Closing the application terminates owned sessions and
descendants. Cancelling an unsaved-file close leaves them running.

## Resize and arrange panels

Drag the divider beside the sidebar or above the bottom panel. A focused divider
also accepts arrow keys: 10 pixels per step, or 50 with Shift. Home and End move
to its limits, double-click resets its size, and Escape cancels a drag.

**Ctrl+B** hides or restores the sidebar without losing Explorer expansion or
Search input. Panel sizes, visibility, and selected views are saved. Small
windows temporarily constrain sizes without replacing your preferred dimensions.
Use **View → Reset Layout** to return to the defaults.

## Window controls

Drag the title area to move the window, or double-click it to maximize/restore.
The integrated title bar has minimize, maximize/restore, and close buttons.
Windows edge resizing, snap layouts, and system shortcuts remain available.
Closing through the title bar uses the same unsaved-change prompts as Exit.

The Light/Dark theme and custom theme colors apply to the title bar, panels, and
terminal. See [Themes](https://github.com/AmyrAhmady/ompide/wiki/Themes) to customize them.
