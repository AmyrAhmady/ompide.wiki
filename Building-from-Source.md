# Building ompide

These instructions cover Windows x64, the platform currently used for development
and testing. The tool-preparation scripts do not support Linux or macOS yet.

Commands below use PowerShell and run from the repository root unless noted.
Examples that pass options through npm use `npm.cmd` to avoid PowerShell's
`npm.ps1` argument-forwarding differences.

## Prerequisites

Install the following before building:

| Tool                            | Notes                                                                                                        |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Node.js and npm                 | The tested setup uses Node.js 22.14 or later in the Node 22 line, with npm 10.9.2. Use npm for this project. |
| Rust                            | Install the Windows MSVC toolchain through rustup. Rust 1.91.1 was used for the verified builds.             |
| Visual Studio C++ Build Tools   | Select **Desktop development with C++**, including the MSVC compiler and Windows SDK.                        |
| Microsoft Edge WebView2 Runtime | Required by the desktop application. It is usually already installed on Windows 10 and 11.                   |
| Git                             | Used for the checkout, language-server patch preparation, and the IDE's Source Control view.                 |
| Windows `tar`                   | Used to unpack the pinned tool archives.                                                                     |
| Go 1.26.5, Windows x64          | Required to build the bundled language server on a fresh checkout. See the preparation step below.           |

See [Tauri's prerequisites](https://v2.tauri.app/start/prerequisites/#windows)
for the native Windows setup, and [Go downloads](https://go.dev/dl/) for Go.
Node.js, Rust, and Go are build tools; the packaged application does not need
them installed to run.

## Get the source

```powershell
git clone https://github.com/AmyrAhmady/ompide.git
cd ompide
npm ci
```

Use the committed `package-lock.json`. The repository's `.npmrc` keeps the
explicit Monaco dependencies aligned and works around npm's optional-peer
resolution issue. Keep that configuration when installing dependencies.

## Prepare the language server and compiler

The application bundles a patched, pinned build of pawnlsp and the open.mp
compiler. The executables are prepared locally rather than committed to Git.
Go is not downloaded automatically.

Point the preparation script at your Go 1.26.5 installation. Adjust the path if
you installed Go somewhere else:

```powershell
$env:OMPIDE_GO = 'C:\Program Files\Go\bin\go.exe'
npm.cmd run tools:prepare -- --download
```

The download flag explicitly allows fetching the pinned compiler archive,
language-server source, and Go module dependencies. Preparation verifies hashes,
applies the checked-in language-server patch, runs its upstream tests, and checks
the resulting executable against the pinned hash. A matching prepared pawnlsp
executable is reused without requiring Go again.

Prepared files go under `src-tauri/binaries/`; caches go under `.tools-cache/`.
Both directories are ignored by Git. Do not substitute a different upstream
pawnlsp release: the application relies on the checked-in patch and version pin.

For an offline machine, first provide the pinned archives and populated module
cache described in the [toolchain notes](https://github.com/AmyrAhmady/ompide/blob/master/toolchain/README.md), then run:

```powershell
npm run tools:prepare
```

This uses cached files only and reports anything missing. Opening a project in
the IDE never runs preparation or downloads tools.

## Run in development

```powershell
npm.cmd run tauri -- dev
```

Tauri starts Vite on port **1420**, compiles the native application, and opens
the window. Keep the command running while working; stop it with **Ctrl+C** when
finished. Avoid starting a second copy on the same port.

For frontend-only layout work, `npm run dev` starts Vite without compiling Rust.
The browser view cannot open native files, run pawnlsp, compile Pawn, or create
terminal sessions. Use the desktop app to check those features.

Changes to frontend files normally use hot reload. Rust changes need native
compilation; documentation changes do not need a rebuild.

## Build the application

For a native debug executable with the production frontend embedded, without
creating an installer:

```powershell
npm.cmd run tauri -- build --debug --no-bundle
```

The executable is written to
`src-tauri/target/debug/ompide.exe`. Tauri builds the frontend as part
of this command; there is no need to run `npm run build` first. Keep the prepared
resources and tools with the executable when testing outside the development
launcher. A loose executable is not a complete portable distribution.

To request a release build and Windows installer bundles:

```powershell
npm.cmd run tauri -- build
```

Release output is under `src-tauri/target/release/`, with installers under
`src-tauri/target/release/bundle/`. Installer creation and clean installed-copy
verification are still pending. Do not treat a successful compile as confirmation
that a distributable release has been tested. Windows installer prerequisites
are covered in [Tauri's installer guide](https://v2.tauri.app/distribute/windows-installer/).

The bundles must retain the compiler DLL, sidecars, resources, and notices from
`toolchain/licenses/` and `src-tauri/licenses/`. The native window-control
adaptation is credited in `src-tauri/licenses/windows-chrome.txt`.

## Check a change

Run the checks that cover the files you changed. The frontend checks are:

```powershell
npm run format:check
npm run lint
npm run audit:localization
npm run typecheck
npm test
npm run build
```

`npm run build` checks and builds the frontend only. `npm run format` formats
supported files under `src` and adds the required spacing around functions.

For native changes:

```powershell
cargo fmt --manifest-path src-tauri/Cargo.toml --all --check
cargo test --manifest-path src-tauri/Cargo.toml -p pawn-core
cargo clippy --manifest-path src-tauri/Cargo.toml --workspace --all-targets -- -D warnings
```

Core unit tests do not need the Pawn tools. To check the real language server
and compiler after preparation:

```powershell
npm run test:tools
```

That command builds the small bridge harness and runs the real protocol/compiler
tests. It does not build the desktop application. The toolchain notes describe
the additional compiler integration test and fixture preparation.
