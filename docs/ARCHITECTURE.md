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
| `blaze` | The command you type. Parses arguments, shows progress and results, manages the service (`blaze daemon …`), applies or discards changes. |
| `blaze-daemon` | A per-user background service (launchd job `com.blaze.agentdaemon`). Holds the model credentials, calls the model, plans and generates edits, runs the checks. |

They talk over a Unix socket at `/tmp/blaze_agent.sock`, mode `0600`. `blaze setup` installs the service as a launchd job that starts at login and is restarted if it exits. If it is not running, commands say so and point to `blaze setup` (or `blaze daemon start`).

## A task, step by step

1. **Route.** `blaze "…"` with a sentence is a task; a known command word (`doctor`, `run`, …) is that command. A single unknown word is refused, never run as a task.
2. **Isolate.** At the top level of a git repository (the folder has a `.git`), `blaze run` makes an isolated copy of the working tree under `/tmp/blaze-beam/`. Relative `.package(path:)` dependencies are linked into it so Swift packages build. In a subfolder of a repository, or outside git, edits happen in place and Blaze says so.
3. **Plan.** One model call turns the request into a short plan of file steps. The prompt is split so its stable part is cached by the API.
4. **Edit.** For an existing file the model returns *anchored edits*: exact text to find and its replacement. They apply atomically, so either every edit matches or the file is untouched. If anchors do not match, the model is told why and tries once more; only then is a whole-file rewrite used, and the result says so. This keeps a one-line request to a one-line diff.
5. **Check.** Each changed file is checked by its own language: Swift (`swift build` in a package, else `swiftc -parse`), Python (`ast.parse`), shell (`bash -n`), JavaScript (`node --check`), JSON (parsed). Other files are only checked to be non-empty and are reported as unchecked. Blaze reports only the checks it ran.
6. **Review.** `blaze diff` shows the change; `blaze approve` applies it to your tree; `blaze undo` discards it.

## What is stored, and where

| Path | Contents |
|---|---|
| `~/.blaze/credentials` | Your API key, mode `0600` |
| `~/.blaze/logs/` | Service stdout/stderr |
| `~/.blaze/runs/` | Run records used by `blaze runs` |
| `~/.blaze/anchored.log` | One line per edit: `APPLIED` or `FALLBACK` and why |
| `~/Library/LaunchAgents/com.blaze.agentdaemon.plist` | The launchd job (written by `blaze setup`) |
| `/tmp/blaze-beam/` | Isolated copies of the repositories you ran in |

## Network

The service contacts the Anthropic API and nothing else. A local Ollama server at `http://localhost:11434` is an optional alternative inside the service; it is not part of the documented setup and is not covered by these docs' guarantees.

## Optional: Radar

Radar is a shared "whiteboard" for several agents working in one repository. It is off for ordinary runs. Enable it per run with `--radar` or with `BLAZE_RADAR_SYNC=1`.
