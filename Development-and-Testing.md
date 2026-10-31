# Development and testing

Start with [Building from source](https://github.com/AmyrAhmady/ompide/wiki/Building-from-Source)
for prerequisites, tool preparation, and build commands. This page covers the
parts that are useful once the development application runs.

## Source layout

| Path                                                 | Responsibility                                                       |
| ---------------------------------------------------- | -------------------------------------------------------------------- |
| `src/app/`                                           | Commands, document/workspace state, and application behavior.        |
| `src/editor/` and `src/language/`                    | Monaco models, language integration, and LSP synchronization.        |
| `src/explorer/`, `src/search/`, `src/sourceControl/` | Workspace views and Git controls.                                    |
| `src/build/` and `src/terminal/`                     | Build output and interactive terminal sessions.                      |
| `src/settings/` and `src/locales/`                   | Preferences, themes, and English UI resources.                       |
| `src-tauri/src/`                                     | Tauri commands and native service ownership.                         |
| `src-tauri/crates/pawn-core/`                        | Filesystem, project, compiler, Git, process, PTY, and protocol code. |
| `scripts/`                                           | Tool preparation and integration checks.                             |
| `toolchain/`                                         | Pins, patches, provenance, and upstream licenses.                    |

Keep language parsing, analysis, linting, and formatting in pawnlsp. Rust owns
native file/process operations, and the frontend presents their typed results.
The language bridge uses standard LSP framing over Tauri IPC, without a network
listener. Preserve the aligned Monaco package versions when changing dependencies.

See [Security and workspace trust](https://github.com/AmyrAhmady/ompide/wiki/Security-and-Workspace-Trust) for the
file-access rules, subprocess permissions, and Git behavior.

## Formatting and localization

`npm run format` formats `src` and applies spacing around functions and class
members. `npm run format:check` checks without writing. Prefer readable blocks
over several statements packed onto one line.

Application-owned text belongs in `src/locales/en.json`, referenced by translation
keys. Preserve interpolation names when adding messages. Rust errors use codes
and parameters that the frontend translates; raw compiler/LSP output stays
verbatim. `npm run audit:localization` checks resource shapes, keys, error codes,
and literal UI copy. Translator tests cover fallback, interpolation, and plurals.

Only English is packaged. The helper in `src/lib/i18n.ts` accepts a locale and
partial resources with English fallback; adding another language also needs
runtime selection and resource packaging.

## Native smoke-test setup

Most desktop smoke tests connect to a development app through a temporary,
loopback WebView2 inspection port. Start `npm run dev` in one PowerShell terminal.
In another, launch the already-built debug executable:

```powershell
$env:WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS = '--remote-debugging-port=9222 --remote-debugging-address=127.0.0.1'
try {
  & .\src-tauri\target\debug\ompide.exe
} finally {
  Remove-Item Env:WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS
}
```

Use a development executable built with `npm.cmd run tauri -- dev`. An executable
from `tauri build` embeds the production frontend and is used for the separate
production smoke test. The ordinary desktop scripts need Vite's development
modules.

Run one smoke script at a time from a third terminal. Many scripts close the
application; launch a fresh copy before the next one. They use disposable
workspaces and back up/restore preferences, but they still drive the real
application and some use the desktop mouse. Avoid interacting with that window
while a test runs. Evidence goes under the ignored `test-results/` directory.

Do not enable the inspection port for ordinary use or distributed builds. Stop
the app and development server afterward, and check ports 1420 and 9222 are free.

## Checks by area

Run these with `node scripts/<name>` unless another command is shown:

| Script                  | Coverage                                                                                                                                                                   |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `native-smoke.mjs`      | Editing, save/undo, completion, navigation, external changes, diagnostics, and persisted settings. `--close` also tests multi-document exit cancellation/discard.          |
| `explorer-smoke.mjs`    | Create/rename/recycle, collisions, path rejection, dirty-folder cancellation, history, keyboard actions, and fixture restoration.                                          |
| `search-smoke.mjs`      | Workspace search, unsaved overlays, Unicode, replacement previews/apply/Undo/Save All, and stale previews.                                                                 |
| `commands-smoke.mjs`    | Palette, shortcuts, command availability, settings, reopen, and focus.                                                                                                     |
| `layout-smoke.mjs`      | Pointer/keyboard resize, cancellation, persistence, scaled windows, and conflict notices.                                                                                  |
| `theme-smoke.mjs`       | Import, validation, customization, Monaco colors, and persistence. `--audit` captures more views in Light/Dark/custom themes.                                              |
| `build-smoke.mjs`       | Actual compilation, configuration, named builds, YAML, includes, diagnostics, cancellation, and external tools.                                                            |
| `language-smoke.mjs`    | Hover/signatures, references, rename, symbols, formatting, actions, unsaved includes, and server recovery.                                                                 |
| `git-smoke.mjs`         | Real diffs, staging, commits/amend/undo, branches, tags, stashes, local-remote operations, and cancellation. `--appearance-only` focuses on themes/layout.                 |
| `security-smoke.mjs`    | Native scope enforcement, forged requests, traversal/junctions, protected entries, stale sessions, and history authority.                                                  |
| `performance-smoke.mjs` | Typing and frame latency with large files/trees/search results and dirty-window shutdown. `--baseline` records without typing limits; `--profile` adds profiling overhead. |
| `menu-smoke.mjs`        | Menus, dismissal, keyboard use, themes, and a scaled viewport. It launches its own headless Edge and temporary Vite server; no native app is needed.                       |

Prepare the official open.mp fixture before the build and language suites:

```powershell
npm.cmd run fixtures:prepare -- --download
```

It verifies the pinned standard-library archive and copies headers/license into
the ignored `fixtures/openmp/.vendor/` directory. Without the flag, preparation
uses the supplied cache. See the fixture's README for provenance.

The terminal/window suite also needs the selected test application's process ID:

```powershell
node scripts/terminal-smoke.mjs --pid <app-pid>
```

It checks real PTYs, shell input/output, Unicode, clipboard wiring with an isolated
browser clipboard, resize, independent sessions, child cleanup, dirty close,
reload, title controls, and Windows snapping. The native window helper is
`scripts/window-probe.ps1`; snap-flyout screenshots need visual inspection.

## Git authentication checks

`node scripts/git-auth-smoke.mjs` tests real HTTPS Git push/pull through the native
panel using a disposable Git Credential Manager store and loopback smart-HTTP
backend. Its certificate is trusted only by the disposable repository, without
changing global Windows trust. It covers authentication, HTTP/network/TLS
failures, rejected pushes, divergence, and cancellation.

`node scripts/verify-github-auth.mjs` is an optional live, read-only check of cached
GitHub authentication and a private-repository HEAD query. It does not fetch
source or modify a remote. Reports exclude credentials and private repository
names. Missing credentials fail the check. Fresh provider sign-in dialogs still
need manual verification.

## Encodings and large files

`node scripts/text-files-smoke.mjs` checks actual disk codecs, encoding conversion,
unrepresentable edits, dirty reopen cancellation, watcher reloads, and a large
Monaco buffer. Add `--native-dialogs` to exercise native Open and Save As too;
the script prints the disposable paths to select and waits for you to choose them.
The test uses disposable files, restores preferences and closes the application.
It also checks real Pawn symbols in a UTF-16 source buffer and all encoding choices
through native IPC. Encoding screenshots are recorded in Light and Dark themes.

## Production and installed builds

Build with `npm.cmd run tauri -- build --debug --no-bundle`, launch the executable
with the same temporary inspection setup, and run
`node scripts/production-smoke.mjs`. It requires the production `tauri.localhost`
origin and checks embedded frontend assets, IPC, tools, editing, language behavior,
and closing without Vite.

That executable still uses Rust's debug profile. A release-optimized installer,
installed-copy resource placement, CSP, and the complete install/edit/build
workflow require separate verification. Linux/macOS behavior remains unverified.

For tool-specific tests and patches, see the
[toolchain notes](https://github.com/AmyrAhmady/ompide/blob/master/toolchain/README.md).
