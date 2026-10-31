# Getting started

The **Help** menu links to the project repository. **Credits** lists the creator
and the tools used by ompide, with GitHub and donation links. **Donate** opens
the donation page in your default browser.

## Open a project

Choose **File → Open Folder…** and select your project directory. The Explorer
lists its files; open a `.pwn` or `.inc` file to begin editing. You can also open
an individual file, but a workspace gives language tools and search the project
context they need.

If you use Source Control, open the repository root rather than a subfolder.
Recent files and workspaces are available from the File menu.

## Editing and language features

Tabs sit above the editor. A dirty marker means a file has unsaved changes.
Save with **Ctrl+S**, use **Save As…** for a new path, or **Save All** to write
all open documents. Closing a changed file asks whether to save or discard it.
Cancelling keeps your edits.

The status bar shows the file's encoding. Click it to **Reopen with Encoding**
or **Save with Encoding**. Reopen reads the disk bytes again and asks about
unsaved edits; Save converts the current text. If the selected encoding cannot
represent a character, saving stops without changing the file. **File → Open
File with Encoding…** lets you choose an encoding before opening a file.

UTF-8 is the default for new files. Byte-order marks identify UTF-8, UTF-16 and
UTF-32 files. Unmarked legacy text is detected automatically, but a guess may
be wrong, especially for short files. Use Reopen with Encoding if the text looks
wrong. Normal Save and Save As retain the file's selected encoding and BOM.

Files up to 128 MiB on disk or as decoded UTF-8 can be edited. At 8 MiB or
4,194,304 UTF-16 editor units, large-file mode turns off language analysis,
syntax highlighting, formatting, folding, wrapping, and the minimap. Editing,
saving, undo, and search within the file remain available. A buffer that grows
into this mode stays in it until it is reopened or reloaded.

Pawn language tools come from pawnlsp. Completion, hover information, signature
help, diagnostics, definitions, references, rename, symbols, folding, formatting,
and code actions depend on the server's supported capabilities and the current
document. Untitled files do not have the same project context as saved Pawn files.

Use **Format Document** with **Shift+Alt+F**. Format on save is available in
Settings. Diagnostics appear in the editor and in the Problems tab; selecting
a problem opens its source location.

## Explorer

Use the toolbar or a folder's context menu to create files and folders.
Arrow keys navigate the tree, Enter opens a file or expands a folder, **F2**
renames, and **Delete** asks to recycle an item. **Shift+F10** opens the context
menu. **Ctrl+Shift+E** reveals the current workspace file in the Explorer.

On Windows, deletion uses the Recycle Bin on local fixed drives. Restore files
through Windows if needed. Network and removable locations do not offer this
deletion workflow. Renaming or deleting a folder checks affected unsaved files
before proceeding.

## Find files and text

**Ctrl+P** searches workspace file paths. **Ctrl+Shift+F** opens content search,
with case matching and a path filter. Search respects ignore files and skips
unsupported, binary, linked, and oversized files.
Workspace content search skips files above its separate 8 MiB bound and reports
skipped files. Unsaved large buffers are excluded rather than searching stale
disk content. A replacement preview with a skipped large file cannot apply;
narrow the path filter to the files you intend to replace. File-name search can
still find larger files.

For replacements, use **Preview Replace All…** to review the changes first.
Applying the preview edits document buffers; **Save All** writes them to disk.
Undo remains available. If a buffer or file changes after the preview, make a
new preview before applying it. Search results refresh when the query changes
or you explicitly refresh them.

## Commands and shortcuts

Press **F1** or **Ctrl+Shift+P** to search commands by name or shortcut. The
palette shows when an action is unavailable in the current context.

| Action                             | Shortcut                                   |
| ---------------------------------- | ------------------------------------------ |
| New / Open File                    | Ctrl+N / Ctrl+O                            |
| Open Folder                        | Ctrl+K, Ctrl+O                             |
| Save / Save As / Save All          | Ctrl+S / Ctrl+Shift+S / Ctrl+Alt+S         |
| Close / Reopen Editor              | Ctrl+W / Ctrl+Shift+T                      |
| Find / Replace                     | Ctrl+F / Ctrl+H                            |
| Definition / References / Rename   | F12 / Shift+F12 / F2                       |
| Editor / Workspace Symbols         | Ctrl+Shift+O / Ctrl+T                      |
| Format Document                    | Shift+Alt+F                                |
| Build Project                      | Ctrl+Shift+B                               |
| Explorer / Search / Source Control | Ctrl+Shift+E / Ctrl+Shift+F / Ctrl+Shift+G |
| Toggle Sidebar / Bottom Panel      | Ctrl+B / Ctrl+J                            |
| Toggle Terminal / New Terminal     | Ctrl+Backquote / Ctrl+Shift+Backquote      |
| Settings                           | Ctrl+,                                     |

Next: [configure a project and build it](https://github.com/AmyrAhmady/ompide/wiki/Project-Configuration).
