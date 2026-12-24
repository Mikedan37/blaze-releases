# Blaze — Native Swift AI Coding Agent for the Terminal

Blaze is a terminal AI coding agent for macOS, written in Swift. Describe a change in a sentence; Blaze plans it, edits only the lines that need to change, checks the result with the language's own tools, and leaves the change for you to review, approve or discard.

```bash
blaze "Add a subtract(a, b) function to calc.py"
```

It runs as a small command-line tool (`blaze`) plus a persistent per-user background service (`blaze-daemon`) that makes the model calls. They talk over a Unix domain socket with a compact binary protocol. Inside a git repository every change is made in an isolated worktree and applied only when you run `blaze approve`.

> **Source availability.** This repository holds the prebuilt binaries, release notes and documentation. Blaze's main source code is private; Blaze is not open source. Some of its libraries are public and MIT-licensed ([BlazeBinary](https://github.com/Mikedan37/BlazeBinary), [BlazeDB](https://github.com/Mikedan37/BlazeDB), [BlazeFSM](https://github.com/Mikedan37/BlazeFSM)). See [LICENSING.md](LICENSING.md).

## See it work

![Blaze running a real task, then making a verified edit without the model](docs/media/blaze-demo.gif)

A real recording of the released 0.2.10 build: `blaze run` makes a change in an isolated copy, then a model-free edit is checked by a real `swift build` and labelled honestly (it compiles; no test covers it). Waiting time is compressed (the clip says so on screen). No output is edited.

**Three steps**

```bash
brew install mikedan37/tools/blazeagent   # 1. install
blaze setup                               # 2. paste your Anthropic API key (not echoed), start the service
blaze run "Add input validation to the parser"   # 3. in a git repository; then: blaze diff, blaze approve
```

How it fits together: [architecture diagram](docs/media/blaze-architecture.svg) · [Architecture](docs/ARCHITECTURE.md) · [Command reference](docs/CLI.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Security](SECURITY.md)

## Quick start

Requires macOS 15 or later on Apple Silicon, and an **Anthropic API key** (you pay Anthropic for model usage; Blaze includes no key and no subscription). You do not need Swift or Xcode.

```bash
brew install mikedan37/tools/blazeagent
blaze setup
```

Installing by the full name taps the repository and, on Homebrew 7 and later, trusts this one formula. (If you ran `brew tap mikedan37/tools` first, a plain `brew install blazeagent` is refused as "untrusted tap" on those versions: run `brew trust --formula mikedan37/tools/blazeagent`, or use the command above.)

`blaze setup` asks for your Anthropic API key (not echoed), asks Anthropic whether it is accepted (one free `GET /v1/models` request; a rejected key is not saved), saves it in `~/.blaze/credentials` (mode `0600`, readable only by you), installs and starts the background service as a launchd job, and confirms the model is reachable. Offline or behind a proxy: `blaze setup --skip-key-check`. It never prints the key and is safe to run again. Anthropic is the only supported model provider for the documented commands.

First task, in any folder:

```bash
blaze "Create a hello.txt file containing Hello World"
```

Real output from the 0.2.4 release archive:

```text
  Done. I changed 2 files (+16 lines total). This was AI-generated — I'd recommend reviewing the changes before committing.
  ┌ hello.txt (created, +1/-0)
  ┌ print_hello.py (created, +15/-0)
  🧠 ai-generated · 70% confidence · 6.6s · checks ✔
```

(That run was `blaze "Create hello.txt with hello world and a Python script that prints it"`.) Outside a git repository Blaze edits the folder in place; there is no copy to approve.

### In a git repository: review, then approve

```bash
cd my-project
blaze run "Add input validation to the configuration parser"
blaze diff        # what the run changed, in the isolated copy
blaze approve     # apply it to your working tree
blaze undo        # ...or discard it instead
blaze rollback    # reverse a change you already approved
```

`blaze "…"` and `blaze run "…"` are the same thing inside a git repository. Your working tree is untouched until `blaze approve`, and `git status` never shows Blaze's own state.

**A result is only called verified when checks say so** (build, targeted tests, the asks in your request); otherwise it is `built`, `partial`, `failed` or `unverified`. See [Run states](docs/RUN-STATES.md).

Cancel a running task with Ctrl+C in its terminal, or `blaze stop` from another; the copy is discarded and your files are untouched. `blaze ps` lists what is running.

### Which command when

| You want to | Use | What happens |
|---|---|---|
| Describe a change in a sentence | `blaze "…"` | In a git repository: the change is made in an isolated copy and waits for `blaze approve`. Elsewhere: the folder is edited in place. A change Blaze can make exactly (rename, add a property…) uses no model. |
| The same, with options | `blaze run "…"` | Identical to the above; takes `--confirm` (show the plan first), `--direct` (edit your tree, clean tree required), `--model`. Use it in scripts. |
| Fix a bug that tests can judge (Swift packages) | `blaze fix "…"` | A separate, longer loop: you agree which files it may change and which tests decide, it works in its own checkout, "done" means the tests pass with evidence, and it rolls back what it cannot verify. |
| See a plan without changing anything | `blaze preview "…"` | Prints the plan. Nothing is written. |

`blaze --help` is organised the same way: Getting started, Coding tasks, Reviewing changes, Running tasks, Service and usage, Advanced. Internal harness commands are hidden from it and not covered by these docs.

Check the install, upgrade and remove:

```bash
blaze --version                 # blaze 0.2.10 (06afa19) built 2026-12-23
blaze doctor                    # service, key and workspace health
brew upgrade blazeagent && blaze daemon restart
blaze daemon uninstall          # removes the launchd job, keeps ~/.blaze
brew uninstall blazeagent
```

After `brew upgrade` the old service keeps running until you restart it; `blaze doctor` says so.

## Why Blaze

Each claim below was checked against the released code and is explained in [How Blaze works](docs/ARCHITECTURE.md).

- **Native and small.** Two Swift executables, a 13.3 MB download, 35.8 MB installed. No Node, Python or Electron runtime. `blaze --version` and `--help` return in under 15 ms.
- **Persistent local service.** The service holds your credentials and warm state, so each command is a short socket request instead of a new process talking to the network.
- **Targeted edits.** The model returns exact find/replace anchors, applied all-or-nothing; a one-line request stays a one-line diff. If anchors fail, the model is told why and retries once; only then is a whole-file rewrite used, and the result says so ([BlazeEdit](docs/FRAMEWORKS.md#blazeedit)).
- **Deterministic edits when possible.** Renames, adding a property, enum case, conformance, import or parameter, replace, remove and format on Swift code are done by a SwiftSyntax engine with no model call ("direct edit — no AI generation involved").
- **Reviewable by default.** Inside git, edits happen in an isolated worktree under `/tmp/blaze-beam/` and wait for `blaze approve`. `blaze approve` refuses to overwrite a file you edited after the run started.
- **Your uncommitted work is preserved.** The copy starts from your working tree, not only your last commit. Untracked secrets (dotenv files, keys, certificates) and untracked files over 10 MB are not copied.
- **Language-aware checks.** Swift, Python, shell, JavaScript and JSON are each verified with their own tool; anything else is reported as unchecked rather than called passing.

Blaze does **not** claim to be faster or better than other coding agents: no comparative testing has been done. See [Performance](docs/PERFORMANCE.md).

## Real usage examples

Outputs below are from the 0.2.4 release archive in an isolated test home, trimmed. Task times include model time and vary with the API.

**Edit an existing function (Python, git repo):**

```bash
blaze run "Add a subtract(a, b) function to calc.py"
blaze diff
blaze approve
```
```text
  🧠 ai-generated · 75% confidence · 4.8s · checks ✔
    ~ calc.py
+def subtract(a, b):
+    """Return the difference."""
+    return a - b
  ✔ Changes applied
```

**Swift package with a dependency outside the repository (checked with `swift build`):**

```text
  Isolated worktree: /tmp/blaze-beam/…/run-…
  🧠 ai-generated · 75% confidence · 6.3s · build ✔
    ~ Sources/App/main.swift
```

**From a nested folder** — Blaze finds the repository root, isolates the whole repository and works in the same subfolder of the copy:

```text
$ cd svc/api && blaze run "…"
  Isolated worktree: /tmp/blaze-beam/…/run-…/svc/api
    ~ svc/api/api.py
```

**A repository with uncommitted changes.** Your edits are in the copy; only what the run changes is offered, and a file you edit after the run started is protected:

```text
  Your uncommitted changes are included in the copy; only what this run changes is offered for approval.
  Not copied (untracked, and a secret or very large file): .env.local, deploy.key, id_rsa, server.pem
✖ Not applied: 1 file was changed after this run started        # blaze approve
✔ Changes applied                                               # blaze approve --force
```

**A deterministic edit (no model call):**

```text
  Done. This was a direct edit — no AI generation involved, so it's exact.
  ⚡ deterministic · 95% confidence · 690ms · build ✔
```

**Fixing a compiler error.** `blaze run "Fix the compile error in Sources/App/Parser.swift"` — a request that mentions fixing, errors or compiling makes the service run `swift build` first and give the planner the compiler's first diagnostics. For test-driven fixes use `blaze fix` ([command reference](docs/CLI.md)), whose "done" is decided by the tests, not by the model. (No transcript is shown here because none was captured from the release archive.)

**Service health:**

```text
$ blaze doctor
  ✔ Daemon reachable (0ms)
  ✔ Cloud model on
  ✔ Workspace unlocked
```

The Swift and Python examples above passed on the release archive; JavaScript and shell files are checked with `node --check` and `bash -n`.

## Architecture at a glance

*Diagram: the `blaze` command, its model-free engine and isolation, the Unix-socket link to `blaze-daemon`, and the Anthropic API.*

```mermaid
flowchart LR
  you([You]) --> cli["blaze<br/>AgentCLI"]
  cli --> det["Model-free edits<br/>SwiftSyntax"]
  cli --> iso["Git worktree isolation<br/>/tmp/blaze-beam"]
  cli -- "Unix socket<br/>length-prefixed BlazeBinary" --> d["blaze-daemon<br/>AgentDaemon"]
  d --> kit["AgentKit<br/>planner and runtime"]
  kit -- HTTPS --> model[("Anthropic API")]
  kit --> edit["BlazeEdit<br/>anchored edits"]
  kit --> ver["Language-aware checks"]
  kit --> mem[("BlazeDB<br/>agent memory")]
  cli --> rev["diff / approve / undo / rollback"]
```

Full diagrams, the framework table, the IPC protocol and the planner are in:

- [How Blaze works](docs/ARCHITECTURE.md): system diagram, task lifecycle, daemon, what is and is not guaranteed
- [Frameworks](docs/FRAMEWORKS.md): every package, its role, who uses it, active or legacy
- [IPC and BlazeBinary](docs/IPC.md): socket, framing, serialization, a real annotated message, comparison with XPC
- [The planner](docs/PLANNER.md)
- [Performance](docs/PERFORMANCE.md)
- [Command reference](docs/CLI.md) · [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Security](SECURITY.md) · [Licensing](LICENSING.md) · [Changelog](CHANGELOG.md)

## What Blaze does not guarantee

- It is **not an operating-system sandbox**. Isolation is a git worktree, not security isolation; `swift build` and `swift test` run project code with your privileges and network access.
- Model output can be wrong. A passing build or syntax check does not mean the change does what you meant. Review `blaze diff`.
- Selected source files and build/test output are sent to Anthropic. Protected-file rules (dotenv files, keys, certificates) cannot detect a secret hard-coded inside a source file.
- The post-run scope audit checks the size and kind of a change after the work is done; it cannot prevent anything.
- Outside a git repository there is no copy and no approval step; `blaze rollback` relies on snapshots Blaze took itself.
- A running service keeps the old version after an upgrade until `blaze daemon restart`.
- macOS 15+ on Apple Silicon only; Anthropic only; an API key and network access are required for every task.

Details: [SECURITY.md](SECURITY.md).

## FAQ

**Does it cost money?** Blaze has no price today; model usage is billed by Anthropic to your API key. In the development benchmark a small edit cost about half a cent ([Performance](docs/PERFORMANCE.md)). No license has been attached to the binaries yet, so their terms are not yet defined: see [LICENSING.md](LICENSING.md).

**Is it open source?** No. Binaries and docs are public; the main source is private.

**Which models?** Planning and editing use `claude-sonnet-5-5`, judgements and `blaze fix` start on `claude-haiku-5-5`, and a large tier uses `claude-opus-5-5`; override with `BLAZE_CLAUDE_MODEL`, `BLAZE_CLAUDE_CHEAP_MODEL`, `BLAZE_CLAUDE_LARGE_MODEL`.

**Linux, Intel Mac, Windows?** Not supported. The wire protocol is plain Unix sockets, but only macOS on Apple Silicon is built and tested.

**Where is my key stored?** `~/.blaze/credentials`, mode `0600`. Only `blaze-daemon` reads it. Blaze does not print it or put it on a command line.

**Does it send telemetry?** No telemetry or update check. The documented commands contact only `api.anthropic.com`: the background service for tasks, and `blaze setup` once to check your key.

**Something is wrong.** [Troubleshooting](docs/TROUBLESHOOTING.md), then [open an issue](https://github.com/Mikedan37/blaze-releases/issues). For vulnerabilities use **Security → Report a vulnerability** on this repository (private reporting), not a public issue.

## Releases and provenance

[All releases](https://github.com/Mikedan37/blaze-releases/releases). Each archive contains `blaze`, `blaze-daemon`, `PROVENANCE.txt` (commit of every component, toolchain, signing state, SHA-256 of each binary) and `THIRD_PARTY_NOTICES.txt`. Verify a download with the `.sha256` file or the checksum in the Homebrew formula. Binaries are ad-hoc signed, not notarized.
