# Project configuration

Choose **Build → Configure Project…** before your first build. Check the selected
manifest, entry point, target profile, include directories, named build, and
compiler. If the workspace contains several projects, choose one explicitly.

## Existing projects

The IDE reads `pawn.json`, `pawn.yaml`, and `pawn.yml` locally. It keeps those
names and does not replace an existing manifest. Use **Edit Manifest** to open
one, then save and **Refresh Configuration** after making changes.

A small JSON configuration can look like this:

```json
{
  "entry": "gamemodes/main.pwn",
  "preset": "openmp",
  "pawnkit": {
    "schemaVersion": 1,
    "profile": "openmp",
    "includePaths": ["include"]
  }
}
```

The entry and include directories must exist inside the selected project scope.
The open.mp profile supplies language context; it does not install headers.
Install the libraries your project needs and point the configuration at them.

If there is no manifest, Configure Project offers entry-point and include-folder
selection, a configuration preview, and **Create pawn.json**. Reviewing the
preview does not write anything; creation is an explicit action.

## Named builds

Use `build` for shared compiler settings and `builds` for named variants:

```json
{
  "entry": "gamemodes/main.pwn",
  "preset": "openmp",
  "pawnkit": {
    "schemaVersion": 1,
    "includePaths": ["include"]
  },
  "build": {
    "args": ["-d1"],
    "constants": { "TEST_BUILD": 0 }
  },
  "builds": [
    { "name": "default" },
    { "name": "test", "constants": { "TEST_BUILD": 1 } }
  ]
}
```

Select the variant in Configure Project. Named builds inherit shared settings;
their constants merge with shared constants, with the selected build's values
taking precedence. A build can also set its own `input`, `args`, and `includes`.
Nonempty `args` and `includes` arrays replace their shared counterparts.

The native builder reads these fields:

| Field                                    | Purpose                          |
| ---------------------------------------- | -------------------------------- |
| `entry`                                  | Default `.pwn` entry point.      |
| `preset` / `pawnkit.profile`             | Project/language profile.        |
| `include_path`                           | An additional include directory. |
| `pawnkit.includePaths`                   | Project include directories.     |
| `build.input` / `builds[].input`         | Entry override for a build.      |
| `build.args` / `builds[].args`           | Supported compiler arguments.    |
| `build.includes` / `builds[].includes`   | Extra build include directories. |
| `build.constants` / `builds[].constants` | Compiler constants.              |

This is build and language configuration, not a dependency manager. Other tools
may use similarly named manifests; inspect an existing file before editing it.

## Compile

Press **Ctrl+Shift+B** or choose **Build Project**. Open documents are saved
first. Cancelling a Save As dialog stops the build from starting.

The default compiler is the pinned
[open.mp compiler 3.10.11](https://github.com/openmultiplayer/compiler/releases/tag/v3.10.11).
A compatible external compiler can be selected explicitly. The IDE writes
`output/<entry-name>.amx` beneath the selected project. It checks both the exit
status and the AMX artifact before reporting success.

Build Output shows the compiler's messages when compilation finishes. Problems
provides file/line navigation for recognized diagnostics. **Cancel Build** stops
the owned compiler process; editing remains available while it runs. Failed or
cancelled builds remove stale or partial output.

The Windows compiler workflow currently requires ASCII project, compiler, entry,
and include paths. The editor itself supports Unicode source text.

Response files, extra source arguments, output redirection, alternate working
directories, and listing/assembly/report modes are rejected. The IDE owns the
entry point and output path. Building does not launch a game server or run
project-defined scripts.
