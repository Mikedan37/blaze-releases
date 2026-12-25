# Security

This page says what Blaze can touch, what runs on your Mac before you see a change, what is sent to Anthropic, and what is stored in plain text. It describes release 0.2.12. Blaze is **not a sandbox**.

**On this page:** [your files](#your-files) · [what runs on your Mac](#what-runs-on-your-mac) · [what is sent to Anthropic](#what-is-sent-to-anthropic) · [your API key](#your-api-key) · [what is stored](#what-is-stored) · [enforced limits](#what-is-enforced-while-blaze-runs) · [reporting a vulnerability](#reporting-a-vulnerability)

## Your files

- **In a Git repository,** `blaze "..."` and `blaze run` work in an isolated copy. Your files change only when you approve. `blaze approve` refuses to overwrite a file you edited after the run started, unless you add `--force`.
- **Outside Git, and with `blaze edit` or `blaze run --direct`,** your files are edited in place.
- **`blaze fix`** works in its own checkout and copies back the edits it kept. It skips a file you changed in the meantime.

The isolated copy is a Git worktree. It keeps a change apart from your files. It does not confine the programs that run in it.

## What runs on your Mac

During a run, **before you see the diff**, Blaze runs these without asking:

| What | When |
|---|---|
| A build or a syntax check of each edited file: `swift build`, or `swiftc`, `python3`, `node`, `bash -n` | After each step |
| `swift build` | Before planning, when your request mentions fixing, errors or compiling |
| The build check: `swift build --build-tests`, `swiftc`, `xcodebuild`, `python3 -m py_compile`, or `node --check` | At the end, and after each of up to two repairs |
| The tests that cover the change: `swift test`, `python3 -m pytest` or `unittest`, `node --test` | The same |
| A standalone Swift program, for up to 4 seconds, and its own test program | The same |

- **They run as you,** with your files and your network access. Building and testing executes the project's own code: package manifests, build plugins, `conftest.py`, and tests, **including tests the model has just written**.
- **Only standalone Swift programs are confined.** They run in a macOS sandbox with no network and no writes outside a temporary folder. They can still read your files. A program whose source starts processes, uses the network or deletes files is compiled and not started.
- **Python and JavaScript tests, and the tests of a Swift package, are not confined.**
- Making the copy runs `git worktree add`, so a `post-checkout` hook in your repository runs too.
- `blaze doctor` runs `swift build` in your own folder when it is a Swift package, and asks each tool for its version.

If you do not trust a project's code, do not run Blaze on it. The same goes for building it by hand.

The background service (`blaze-daemon`) starts at login, runs as you, and waits for requests on a Unix socket that only your user can open. It listens on no network port.

## What is sent to Anthropic

The service sends these to `https://api.anthropic.com`:

- your request;
- the full contents of each file a step edits, and what a new file needs to know about the others;
- parts of your other source files that Blaze selects: excerpts, declarations, and whole short files;
- compiler, test and check output, for repairs.

Any source file in the copy can be selected. **Not sent from a Git repository**, because these files are not in the copy:

- files Git ignores;
- untracked files that look like secrets: dotenv files, `.pem`, `.key`, `.p12`, `.pfx`, `.keystore` and `.mobileprovision` files, SSH keys, anything under `.ssh`;
- untracked files over 10 MB.

Blaze names the files it held back. Outside Git there is no copy, but the same secret files cannot be read by the model's file tool.

**Blaze cannot recognise a secret inside a source file.** A key written into `config.py` is sent when that file is selected. A test that prints a secret sends it too.

Nothing else leaves your Mac through `blaze run`, `blaze edit`, `blaze fix`, `blaze preview` or `blaze plan`. There is no telemetry and no update check. Other connections:

- `blaze setup` asks Anthropic once whether your key is accepted.
- A local Ollama server is used only when you configure one for the service. `blaze chat` and `blaze doctor --deep` look for one on this Mac.
- The hidden, experimental `blaze conv` calls Anthropic directly, or an OpenAI-compatible host if you set `BLAZE_ALLOW_OPENAI=1`.
- `blaze spawn` and `blaze transact` send an iMessage when you have named a recipient in `BLAZE_NOTIFY` or a `notify.conf` file.

## Your API key

`blaze setup` saves the key in `~/.blaze/credentials`, readable only by you. It is never printed or put on a command line.

The service uses the first key it finds, in this order:

1. `ANTHROPIC_API_KEY` in the service's own environment;
2. the key saved by `blaze setup`;
3. the key in the file that `BLAZE_DOTENV` names. No other dotenv file is read: not one in your project, not one in the current folder.

The service's log says which source was used, never the value. If you install the service with `ANTHROPIC_API_KEY` set in your shell and no saved key, the key is written into the launchd job file (readable only by you), and the builds and tests of your runs can see it. Running `blaze setup` avoids that.

Any program that runs as you can read the saved key, and that includes your project's tests. Use a key with a spend limit.

## What is stored

**Only the databases are encrypted. Everything else is plain text.** Some of it holds your requests, file names, compiler messages and source.

"Only you" means that the file is created readable by your user only. "Default" means the usual permissions of your account, which often let other users of the Mac read it.

### On this Mac

| Path | Contents | Readable by |
|---|---|---|
| `~/.blaze/credentials` | your API key | only you |
| `~/.blaze/db.key` | the random key of the encrypted databases | only you |
| `~/.blaze/copies/` | isolated copies: your source, uncommitted work included. One stays until you approve or undo its change. Left out of Time Machine backups | only you |
| `~/.blaze/usage/<day>.jsonl` | one line per model request: time, model, token counts, estimated cost, project folder. Deleted after 30 days | only you |
| `~/.blaze/usage/agentkit-totals.json` | lifetime totals | default |
| `~/.blaze/logs/daemon.stdout.log`, `daemon.stderr.log` | the service's output. **It holds whole requests with the project context sent with them, and the model's raw replies** | default |
| `~/.blaze/logs/decode_failures.jsonl` | model replies that could not be read | only you |
| `~/.blaze/failures.log` | one line per run and per failed step: the first 120 characters of the request, file names, the start of the error | owner only (a file 0.2.11 made keeps its mode) |
| `~/.blaze/anchored.log` | one line per edit: file name and how it was applied | owner only (the same) |
| `~/.blaze/runs/` | `blaze fix` only: the request and a transcript, with the file contents the agent read | default |
| `~/.blaze/worktrees/`, `~/.blaze/probes/` | `blaze fix` only: its checkouts, **including untracked files that look like secrets**, and small test programs | default |
| `~/.blaze/radar/` | Radar only (off unless you use it): agent names, task titles, file paths. Its database password is public, so treat it as plain text | default |
| `~/.blaze/daemon.lock`, `~/.blaze/stability/` | the service's process id; counters | default |
| `~/Library/LaunchAgents/com.blaze.agentdaemon.plist` | the launchd job | only you |
| `/tmp/blaze_agent.sock` | the service's socket | only you |
| `~/Library/Caches/blaze*`, `~/Library/HTTPStorages/blaze*` | created by macOS for programs that use the network | default |

Each log in `~/.blaze/logs/`, and `failures.log` and `anchored.log`, is capped at 5 MB, with one earlier file kept (`.1`). The two output logs are capped only when the service starts, so they can grow larger in between. The service also writes to the macOS log (subsystem `com.danylchuk.agentdaemon`), including project paths and the first 100 characters of what it was asked.

### In each project: `.blaze/`

The folder ignores itself in Git. In a Git repository, the agent's own working files are written in the isolated copy and go away with it.

| Path | Contents |
|---|---|
| `operations.jsonl`, `execution_log.jsonl` | the run history: the first 100 characters of each request, file names, paths, states, and what the checks said |
| `pending.json` | while a change waits: the whole request, the state, and where the copy is |
| `snapshots/`, `undo/` | **earlier contents of your files**, saved for `blaze rollback` and `blaze undo` |
| `symbol_index.json`, `index/`, `architecture*.json`, `operation_graph.json` | names of your files, types and functions |
| `agentkit.db` and the files beside it, `consent.db` | the agent's memory: requests, plans and approvals, step results, compiler messages. **Encrypted** with `~/.blaze/db.key` |
| `verify-env.json` | your `PATH`, the active virtual environment, the project path |
| `*_telemetry.jsonl`, `logs/`, `metrics/`, `tasks/`, `memory/` | timings, counts, file names, check results, task state. Local only |
| `config.json`, `*.lock` | settings from `blaze init`; locks |

All of these have default permissions. If the project folder cannot be written to, the same files go to `/tmp/blaze/`.

- **Treat `.blaze/` as you treat your source.** Anyone who has a copy of the folder can read your requests, your file names and the saved file contents. They cannot open the databases without `~/.blaze/db.key`.
- The encryption does not protect the databases from programs that run as you.
- If you delete `~/.blaze/db.key`, the databases cannot be opened. Blaze sets them aside and starts with empty memory. Your code is not affected.
- Versions up to 0.2.11 kept copies in `/tmp/blaze-beam`, where other users of the Mac could read them. 0.2.12 creates nothing there.

Files in the temporary folder (build output, test programs) are removed after use. How to delete everything: [Remove everything](docs/TROUBLESHOOTING.md#remove-everything).

## What is enforced while Blaze runs

These stop an action before it happens:

- **Writes.** The service refuses to write outside the folder it works in (links are resolved first), inside `.git` or `.ssh`, or to a file that looks like a secret.
- **Reads.** The model's file tool refuses files outside that folder and files that look like secrets.
- **Commands.** The model can ask for `swift build`, `swift test`, a few `swift package` commands, `xcodebuild`, and a fixed set of `git` commands. There is no shell. Variables that look like keys, tokens or passwords are removed from the environment of these commands. The builds and tests at the end of a run get the service's environment without that filter.
- **In place in a repository.** The service refuses to edit a Git repository in place unless the client says that this is wanted.
- **`blaze fix`** may write only to the files you agreed to.

After a run, the change is also compared with what your sentence allows: how many files, and whether files may be created or deleted. A change that goes too far is discarded, or rolled back with `--direct`. This is a check on the result. It cannot stop what a build or a test did while it ran, and it does not apply outside Git.

## What Blaze does not protect you from

- **Wrong changes.** Checks show that a change builds and that tests pass, not that it is right. The model often writes the new tests itself. Read the diff.
- **Code that runs as you.** See [What runs on your Mac](#what-runs-on-your-mac).
- **Instructions hidden in a project.** Text in your source files reaches the model. A malicious file could try to steer it. Review the diff before you approve.

## Verifying a download

Each release lists the archive's SHA-256. The Homebrew formula carries the same value, and Homebrew checks it for you. By hand:

```bash
shasum -a 256 -c blaze-0.2.12-arm64-macos.tar.gz.sha256
```

The archive holds `blaze`, `blaze-daemon`, `PROVENANCE.txt` (the commit of every component, the toolchain, how the binaries were signed, and the SHA-256 of each) and `THIRD_PARTY_NOTICES.txt`.

From 0.2.12 on, both programs are signed with a Developer ID and notarized by Apple. To check an installed copy:

```bash
codesign --verify --strict --check-notarization -R="notarized" "$(brew --prefix)/bin/blaze" && echo notarized
```

A single program file cannot carry its notarization ticket with it, so macOS asks Apple for it the first time you start a copy downloaded in a browser. That needs a network connection.

## Reporting a vulnerability

Please do not put exploit details in a public issue. Use **Security → Report a vulnerability** on this repository. Only the maintainer sees it. Include the output of `blaze --version` and how to reproduce the problem.

Only the latest release is supported.
