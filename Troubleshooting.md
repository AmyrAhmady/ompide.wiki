# Troubleshooting

## The browser opens, but files and language tools do not work

`npm run dev` runs only the frontend. Start the desktop application with
`npm.cmd run tauri -- dev` to use files, language services, compilation, Git,
and terminal sessions. See
[Building from source](https://github.com/AmyrAhmady/ompide/wiki/Building-from-Source) for setup.

## A tool is missing or has the wrong version

On a source checkout, run the explicit preparation step in [Building from source](https://github.com/AmyrAhmady/ompide/wiki/Building-from-Source). A fresh
language-server build needs Go 1.26.5 and the pinned sources. Preparation never
runs automatically when a workspace opens.

For a manual installation, explicitly select compatible external tools in the
application's tool/project settings. The compiler needs its accompanying DLL.
Do not rename a random executable to bypass a version or checksum error.

## Completion or diagnostics stopped updating

Check the language-server status, make sure the document is a saved `.pwn` or
`.inc` file, and verify the workspace/project and include paths. An untitled
buffer is not a project file. Use **Restart Language Server** when available;
unsaved buffers should remain intact.

If one include cannot be resolved, check the configured directory rather than
the spelling of the file alone. The IDE does not install project libraries.

## The wrong script is being built

Open **Build → Configure Project…** and review the manifest, named build, and
displayed entry point. A named build can override the default entry. Save a
changed manifest and **Refresh Configuration** before compiling again.

Compiler messages appear when compilation finishes. If a build fails, inspect
Build Output and Problems rather than using an older AMX left elsewhere.

## Unicode paths or file encodings fail

Source text may contain Unicode, but the current Windows compiler workflow
requires ASCII project, compiler, entry, and include paths. Move the build inputs
to a suitable location if that check fails.

The editor supports Unicode and common legacy encodings. Click the encoding in
the status bar and use **Reopen with Encoding** if detection picked the wrong
one. For a file that cannot be opened automatically, use **File → Open File with
Encoding…**. **Save with Encoding** converts the current text; a save is refused
if characters cannot be represented. For example, an emoji cannot be saved in
Windows-1252. Use a Unicode encoding to keep those characters.

Text files are bounded to 128 MiB on disk and after decoding to UTF-8. Files at
8 MiB or 4,194,304 editor UTF-16 units use large-file mode. That turns off language
and expensive rendering features while retaining editing, save, undo, and local
find. Workspace content search and Git comparisons have separate 8 MiB limits;
use file-name lookup or open the file directly when it is too large for those
views. The compiler's supported source encodings are independent of the editor.

## Git reports no repository or cannot authenticate

Install Git and open the repository root as the workspace. The panel does not
initialize or clone a repository just because you open a folder.

For HTTPS authentication, use your installed Git credential helper. Check the
remote URL, repository access, and saved credentials. Fresh sign-in dialogs
depend on that setup. Panel operations do not accept terminal password prompts.
Pull is fast-forward only; diverged histories need to be resolved with Git.

## A terminal is empty or shows an old folder

A restored Terminal tab starts empty until you explicitly create a session.
Choose an installed shell and press **+**. A running session keeps its original
working directory after you change workspaces. Create a new session for the
new workspace, or change directories in the shell yourself.

If a command is stuck, try **Ctrl+C**. Kill the session if it cannot recover.
Terminals do not survive application exits or WebView reloads.

## Port 1420 is already in use

Stop the earlier development command with **Ctrl+C**. If it was left running,
identify the listener before terminating it:

```powershell
Get-NetTCPConnection -LocalPort 1420 -State Listen |
  Select-Object LocalAddress, LocalPort, OwningProcess
```

Check the owning process and close it only if it belongs to your old development
session. Do not terminate an unrelated service just to free the port.

## Reporting a problem

Include your Windows version, the steps to reproduce the issue, the relevant
error message, and a small example when possible. Remove credentials and private
project details from logs and screenshots. Note whether the issue happens in a
development build or an installed application.
