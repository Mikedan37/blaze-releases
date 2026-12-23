# Blaze

Say what should change; Blaze plans it, edits the files, checks the result, and leaves the changes for you to approve or undo.

```bash
blaze "Create hello.txt with hello world and a Python script that prints it"
```

This repository holds the prebuilt binaries and release notes. Blaze's source is private.

## Install

Requires macOS 15 or later on Apple Silicon.

```bash
brew tap mikedan37/tools
brew install blazeagent
```

Blaze runs a small background service (`com.blaze.agentdaemon`, started below) that makes the model calls. You do not need Swift or Xcode to install or run Blaze.

## Set up your model key

Blaze calls the Anthropic API. Save your key where the service can read it, then install and start the service:

```bash
mkdir -p ~/.blaze
printf 'anthropic_api_key=%s\n' "PASTE_YOUR_KEY_HERE" > ~/.blaze/credentials
chmod 600 ~/.blaze/credentials
blaze daemon install && blaze daemon start
blaze doctor
```

`blaze doctor` should show the daemon reachable and the cloud model on. Blaze never prints the key.

## Use it

```bash
cd my-project
blaze "Add a subtract(a, b) function to calc.py"   # plan, edit, check
blaze run "Add a subtract(a, b) function to calc.py"   # in a git repo: edits an isolated copy
blaze diff       # see the pending change
blaze approve    # apply it
blaze undo       # discard it
```

In a git repository `blaze run` works in an isolated copy and waits for `blaze approve`. In a folder that is not a git repository it edits in place. `blaze --help` lists every command; `blaze <command> --help` documents each one.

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

Apple Silicon Mac, release build 0.2.1, Anthropic Sonnet 5.5 through the background service, one run each from a clean install in a scratch home directory. Model time is included.

| | Time |
|---|---|
| `blaze --version`, `blaze --help` | 13 ms |
| Service ready after start | 0.11 s |
| `blaze doctor` | 24 ms |
| `blaze "…"`: create a text file and a Python script that prints it | 6.4 s |
| `blaze run "…"`: add a function to a Python file (git repo) | 4.9 s |
| `blaze run "…"`: edit a Swift package with a local path dependency | 7.2 s |

Download 13.9 MB; installed 36 MB.

## Limits

- macOS 15+ on Apple Silicon only.
- Needs an Anthropic API key and network access for every task.
- A cold Swift build in the isolated copy can take a minute or more on a large package.
- Review the diff before you approve. Checks show the files parse or build, not that the change is what you meant.

## Releases

Each release lists the commit of every component in `PROVENANCE.txt` inside the archive. Verify a download with the `.sha256` file shown in the formula.
