# How Blaze works

```
 you ──▶ blaze (CLI) ──unix socket──▶ blaze-daemon ──HTTPS──▶ Anthropic API
            │                              │
            │                              └─ plans, writes edits, checks results
            └─ shows progress, the diff, approve / undo
```

Two executables, installed together by Homebrew:

| Binary | Role |
|---|---|
| `blaze` | The command you type. Parses arguments, runs a small model-free editing engine, shows progress and results, manages the service (`blaze daemon …`), applies or discards changes. |
| `blaze-daemon` | A per-user background service (launchd job `com.blaze.agentdaemon`). Holds the model credentials, calls the model, plans and generates edits, runs the checks. |

## How they talk

- **Transport:** a Unix domain socket, `/tmp/blaze_agent.sock` (override `AGENTD_SOCKET_PATH`), mode `0600`. The daemon also checks the connecting process's user id, so only you can use it. Nothing listens on a network port.
- **Wire format:** each message is a 4-byte little-endian length followed by a compact binary payload (BlazeBinary), at most 8 MiB. A request carries an id, a numeric request type and a typed body; a reply carries a success flag, a message and a typed body.
- **One request per connection.** A long task streams progress frames on its connection before the final reply; the CLI polls task status on a second connection for the progress display. There is no version negotiation: `blaze doctor` warns when the running service is not the installed one.
- **Service lifecycle:** `blaze setup` installs the launchd job (`RunAtLoad` and `KeepAlive`, so it starts at login and restarts if it exits). The service holds a lock (`~/.blaze/daemon.lock`), so there is only ever one. When a command needs the service and it is not running, the CLI first tries to start it (the launchd job, otherwise the `blaze-daemon` beside `blaze`); only if that fails does it say so and point to `blaze setup`.

## What happens to a task

1. **Route.** `blaze "…"` with a sentence is a task; a known command word (`doctor`, `run`, …) is that command. A single unknown word is refused, never run as a task.
2. **Model-free first pass.** A deterministic editing engine built on SwiftSyntax (add a property or enum case, add a conformance or import, change a parameter, replace, remove, format) handles tasks it recognises exactly, with no model. Inside a git repository `blaze "task"` is the same as `blaze run "task"`: the engine runs in the isolated copy and its edit also waits for `blaze approve`. Outside git there is no copy to work in, so the engine edits the folder directly.
3. **Isolate.** Inside a git repository, from the top level or any subfolder, Blaze finds the repository root and checks out `HEAD` as a worktree under `/tmp/blaze-beam/`, then copies in your uncommitted changes (modified and untracked files, your deletions; ignored files, untracked secrets such as dotenv files and keys, and untracked files over 10 MB stay out) and records that as the starting point. The work happens in the matching subfolder of the copy. Only what the run changes is offered for approval, and `blaze approve` refuses to overwrite a file you edited after the run started (`blaze approve --force` overrides). Relative `.package(path:)` dependencies are linked into the copy so Swift packages build. Outside git, edits happen in place.
4. **Plan.** One model call turns the request into a short plan of file steps (`editFile`, `addFile`, `refactor`, …). The reply is constrained to a JSON schema, and the stable part of the prompt is marked for the API's prompt cache. A plan made only of concrete edits skips the extra "critic" call.
5. **Edit.** For each step the model returns *anchored edits*: exact text to find and its replacement. Every `find` must occur exactly once and edits apply all-or-nothing. If anchors do not match, the model is told why and tries once more; only then is a whole-file rewrite used, and the result says so. A one-line request stays a one-line diff.
6. **Check.** Each changed file is checked by its own language: Swift (`swift build` in a package, else `swiftc -parse`), Python (`ast.parse`), shell (`bash -n`), JavaScript (`node --check`), JSON (parsed). Other files are only checked to be non-empty and are reported as unchecked. A step whose build errors are in files of later edits is held and checked together with them. If the final check fails, up to two repair attempts follow, then the work is reverted.
7. **Scope audit.** When the run finishes, the CLI compares the change with limits derived from your sentence (may files be created, deleted or renamed; how many files and lines). A run over the limits is discarded. This is a check on the result, not a sandbox: see [SECURITY.md](../SECURITY.md) for exactly what it does and does not cover.
8. **Review.** `blaze diff` shows the change; `blaze approve` applies it to your tree; `blaze undo` discards a change that is still pending. To reverse a change you already approved, use `blaze rollback`.

`blaze fix "…"` is a second, separate engine: a tool-using loop that starts on the small model, may only write inside an agreed scope, treats the tests (not the model) as the judge of "done", and rolls back what it cannot verify. It uses its own checkout under `~/.blaze/worktrees` and keeps records in `~/.blaze/runs` (see `blaze runs`).

## Models

Planning and editing use `claude-sonnet-5-5`; judgements and `blaze fix` start on `claude-haiku-5-5`; a large tier is `claude-opus-5-5`. The ids are set in one place and can be overridden with `BLAZE_CLAUDE_MODEL`, `BLAZE_CLAUDE_CHEAP_MODEL` and `BLAZE_CLAUDE_LARGE_MODEL`.

## What is stored, and where

| Path | Contents |
|---|---|
| `~/.blaze/credentials` | Your API key, mode `0600` |
| `~/.blaze/daemon.lock` | The running service's process id |
| `~/.blaze/logs/` | Service stdout/stderr |
| `~/.blaze/runs/`, `~/.blaze/worktrees/` | Records and checkouts for `blaze fix` |
| `~/.blaze/anchored.log` | One line per edit: `APPLIED` or `FALLBACK` and why |
| `~/Library/LaunchAgents/com.blaze.agentdaemon.plist` | The launchd job (written by `blaze setup`) |
| `/tmp/blaze-beam/` | Isolated checkouts for `blaze run` |
| `<project>/.blaze/` | Per-project state: run journal, snapshots for rollback, pending change. Ignored by git from the first run |

## Network

The documented commands (`blaze "…"`, `run`, `fix`) send requests only to the Anthropic API, from the service. The experimental `blaze conv` (hidden from `--help`) calls the model from the CLI process itself, with the same key and a current model id; it never uses an OpenAI-compatible host unless `BLAZE_ALLOW_OPENAI=1`. Requests that name no model can go to a local Ollama server (`http://localhost:11434`). Other operator commands (Cursor integration and similar) are not covered by these docs' guarantees. Hardware support (USB serial boards) is off unless the service is started with `BLAZE_HARDWARE=1`; with it off the service never looks at USB devices.

## Optional: Radar

Radar is a shared "whiteboard" for several agents working in one repository. It is off for ordinary runs. Enable it per run with `--radar` or with `BLAZE_RADAR_SYNC=1`.
