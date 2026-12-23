# Blaze

Say what should change; Blaze plans it, edits the files, checks the result, and leaves the changes for you to approve or undo.

```bash
blaze "Create hello.txt with hello world and a Python script that prints it"
```

This repository holds the prebuilt binaries, release notes and documentation. Blaze's source is private.

## Install

Requires macOS 15 or later on Apple Silicon.

```bash
brew tap mikedan37/tools
brew install blazeagent
blaze setup
```

`blaze setup` asks for your Anthropic API key (not echoed), keeps it in `~/.blaze/credentials` readable only by you, installs and starts the background service that makes the model calls, and checks that the model is reachable. It never prints the key and is safe to run again. You do not need Swift or Xcode.

```bash
blaze doctor      # service, key and workspace health
```

## Use it

```bash
cd my-project
blaze "Add a subtract(a, b) function to calc.py"       # plan, edit, check
blaze run "Add a subtract(a, b) function to calc.py"   # in a git repo: edits an isolated copy
blaze diff       # see the pending change
blaze approve    # apply it
blaze undo       # discard it
```

Inside a git repository, from the top level or any subfolder, `blaze "…"` and `blaze run "…"` work in an isolated copy of the repository (your uncommitted changes included) and wait for `blaze approve`; the copy and Blaze's own state never show up in `git status`. In a folder that is not a git repository it edits in place. A single word that is not a command (`blaze doctr`) is refused with a suggestion instead of being run as a task. `blaze --help` lists commands; `blaze <command> --help` documents each one.

## What it checks

Blaze reports only the checks it ran.

| Files | Check |
|---|---|
| Swift | `swift build` when the project is a Swift package, otherwise `swiftc -parse` |
| Python | syntax (`ast.parse`) |
| Shell | `bash -n` |
| JavaScript | `node --check` (when `node` is installed) |
| JSON | parsed |
| Anything else | written and non-empty; reported as unchecked |

Swift packages with `.package(path: "../Sibling")` dependencies build in the isolated copy.

## Measured

Apple Silicon Mac, releases 0.2.2 and 0.2.3, Anthropic Sonnet 5.5, run from the downloaded archive in an isolated home directory with no Blaze source, daemon or configuration present. Model time is included, so task times vary with the API and the Mac's load.

| | Time |
|---|---|
| `blaze --version`, `blaze --help` | under 15 ms |
| `blaze doctor` with no service running | 0.1 s (it said `blaze setup`) |
| `blaze setup` (install job, save key, start service, confirm model) | 11.5 s |
| `blaze "…"`: create a text file and a Python script that prints it | 6.5 s and 8.6–18 s on later runs |
| `blaze run "…"`: add a function to a Python file (git repo) | 3.6–14 s |
| `blaze run "…"`: edit a Swift package whose dependency is outside the repo | 5.7–21 s |

Download 13.3 MB; installed 35.8 MB.

## Upgrade, restart, remove

```bash
brew upgrade blazeagent && blaze daemon restart   # the running service keeps the old version until restarted; blaze doctor says so
blaze daemon uninstall                            # remove the background service (keeps ~/.blaze)
brew uninstall blazeagent
```

## Documentation

- [Command reference](docs/CLI.md)
- [How Blaze works](docs/ARCHITECTURE.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Security](SECURITY.md) · [Licensing status](LICENSING.md) · [Changelog](CHANGELOG.md)

## Limits

- macOS 15+ on Apple Silicon only.
- Needs an Anthropic API key and network access for every task.
- A cold Swift build in the isolated copy can take a minute or more on a large package.
- Blaze is not a sandbox: see [SECURITY.md](SECURITY.md) for what is enforced and what is only checked afterwards.
- Review the diff before you approve. Checks show the files parse or build, not that the change is what you meant.
- Binaries are ad-hoc signed, not notarized (see [SECURITY.md](SECURITY.md)).

## Releases

Each release archive contains `PROVENANCE.txt`: the commit of every component and the toolchain. Every listed commit is on a remote, so the release can be rebuilt from source by its owner. Verify a download with the `.sha256` file in the release or the checksum in the Homebrew formula.
