# How Blaze works: architecture of a native Swift AI coding agent

Blaze is two executables installed together by Homebrew, plus a set of Swift libraries linked into them. This page covers the whole system, the life of one task, and what the background service does. Related pages: [Frameworks](FRAMEWORKS.md), [IPC and BlazeBinary](IPC.md), [The planner](PLANNER.md).

Everything here was checked against the source of releases 0.2.4 and 0.2.5 (they differ only in the database key). Where something exists in the code but is off, unused or legacy, it is labelled.

## System diagram

*Diagram: the CLI process, the IPC stack, the daemon and the external services, with the direction of each call.*

```mermaid
flowchart TB
  user([Developer])

  subgraph cli["blaze · AgentCLI (user-facing process)"]
    route["Command routing<br/>run · fix · setup · doctor · approve ..."]
    syn["Model-free edit engine<br/>SwiftSyntax, 13 tools"]
    iso["Workspace isolation<br/>git worktree + uncommitted overlay"]
    audit["Scope audit<br/>after the run"]
    review["diff · approve · undo · rollback<br/>+ snapshots"]
  end

  subgraph ipc["Interprocess communication"]
    client["AgentDaemonClient"]
    wire["BlazeShared<br/>wire types, framing, socket path"]
    bb["BlazeBinary<br/>serialization"]
    sock{{"Unix domain socket<br/>mode 0600, uid check"}}
  end

  subgraph daemon["blaze-daemon · AgentDaemon (launchd job)"]
    srv["Socket server and request router"]
    kit["AgentKit<br/>planner, runtime, tools"]
    edit["BlazeEdit<br/>anchored edits"]
    verify["Language-aware verification<br/>and repair"]
    mem[("BlazeDB<br/>agent memory")]
  end

  subgraph ext["External and OS services"]
    api[("Anthropic API<br/>HTTPS")]
    launchd["launchd<br/>RunAtLoad + KeepAlive"]
    git["git"]
    fs[("Your working tree")]
  end

  user --> route
  route --> syn
  route --> iso
  iso --> git
  route --> client
  client --> wire --> bb --> sock --> srv
  srv --> kit
  kit --> edit
  kit --> verify
  kit --> mem
  kit -- "model calls" --> api
  launchd -. "starts and restarts" .-> srv
  kit -- "events and result" --> srv
  srv --> sock
  route --> audit --> review
  review --> fs
```

Reading the diagram:

- **Everything that edits your files goes through the isolated copy first** (inside git). `blaze approve` is the only step that writes to your working tree.
- **Only the daemon talks to the model provider.** The CLI process makes no model call for `blaze "…"`, `blaze run` or `blaze fix`. (The experimental `blaze conv`, hidden from `--help`, calls the model from the CLI process.)
- **Active components** in the diagram are all linked into the shipped binaries. Which libraries are essential, optional or legacy is in the [framework table](FRAMEWORKS.md).

## The two executables

| Binary | Role |
|---|---|
| `blaze` | The command you type. Parses arguments, routes the task, runs the model-free editing engine, creates the isolated copy, shows progress and results, runs the scope audit, applies or discards changes, manages the service (`blaze daemon …`). |
| `blaze-daemon` | A per-user background service (launchd job `com.blaze.agentdaemon`). Holds the model credentials, plans and generates edits with AgentKit, writes them, runs the language checks, persists task state. |

## Life of a task

*Diagram: from the command to a pending change, showing where the model-free and model-assisted paths split and rejoin.*

```mermaid
flowchart TD
  A["blaze 'sentence'  or  blaze run 'sentence'"] --> B{"Command routing"}
  B -- "one unknown word" --> X["Refused, exit 64, 'did you mean'"]
  B -- "known command" --> C["That command"]
  B -- "task sentence" --> D{"Inside a git repository?"}
  D -- "no" --> E["Model-free engine edits the folder in place"]
  D -- "yes" --> F["Find repository root, keep the working subfolder"]
  F --> G["git worktree of HEAD under /tmp/blaze-beam"]
  G --> H["Overlay your uncommitted changes<br/>withhold untracked secrets and files over 10 MB<br/>record baseline commit"]
  H --> I{"Does the model-free engine recognise the whole task?"}
  I -- "yes" --> J["Deterministic SwiftSyntax edit, swift build"]
  I -- "no" --> K["Index workspace, build context"]
  K --> L["Plan request to daemon over the socket"]
  L --> M["One schema-constrained planner call"]
  M --> N["Per step: anchored edits, 2 tries"]
  N -- "both fail" --> O["Labelled whole-file rewrite"]
  N --> P["Language-aware check"]
  O --> P
  P -- "fails" --> Q["Retry or repair, up to 2 repair attempts, else revert"]
  Q --> P
  J --> R["Scope audit"]
  P -- "passes" --> R
  R -- "over the limit" --> S["Copy discarded"]
  R -- "ok" --> T["Pending change: blaze diff"]
  T --> U{"Your decision"}
  U -- "approve" --> V{"Files edited since run started?"}
  V -- "yes" --> W["Refused unless --force"]
  V -- "no" --> Y["Snapshot, then apply to your tree"]
  U -- "undo" --> Z["Copy discarded"]
  Y --> AA["blaze rollback restores the snapshot"]
```

The deterministic and model-assisted paths diverge at the "does the engine recognise the whole task?" decision, and converge at the scope audit and the pending diff. They share isolation, approval and rollback.

### Isolation and approval

*Diagram: the states of a change in a git repository, from the run to your working tree.*

```mermaid
stateDiagram-v2
  [*] --> Working: blaze run (copy of HEAD + your uncommitted changes)
  Working --> Discarded: Ctrl+C, a failed run, or the scope audit rejects it
  Working --> Pending: checks pass (blaze diff shows it)
  Pending --> Discarded: blaze undo
  Pending --> Conflict: you edited a touched file after the run started
  Conflict --> Applied: blaze approve --force
  Conflict --> Pending: save or revert your edit, run again
  Pending --> Applied: blaze approve (snapshot taken first)
  Applied --> RolledBack: blaze rollback
  Discarded --> [*]
  RolledBack --> [*]
```

Outside a git repository there is no `Working` copy: the folder is edited in place, so there is no `Pending` state. `--direct` also edits in place and requires a clean tree.

### Steps in detail

1. **Route.** A sentence is a task. A known command word (`doctor`, `run`, …) is that command. A single word that is not a command (`blaze doctr`) is refused with a suggestion; it is never sent to the model.
2. **Isolate (git only).** Blaze finds the repository root from any subfolder (`git rev-parse --show-toplevel`, never `/` or your home directory), checks out `HEAD` as a worktree under `/tmp/blaze-beam/<hash>/run-<id>`, and works in the same subfolder of the copy. Relative `.package(path:)` dependencies are linked into the copy so Swift packages build.
3. **Preserve uncommitted work.** Modified and untracked (not ignored) files are copied into the worktree and your deletions are applied, then the state is recorded as a baseline commit so the diff shows only what the run changed. **Not copied:** ignored files; untracked files that look like secrets (dotenv files, keys, certificates, `id_*`, anything under `.git` or `.ssh`); untracked files over 10 MB. Blaze prints which ones it left out.
4. **Model-free engine.** A deterministic engine built on SwiftSyntax handles tasks it recognises exactly: rename, replace, add a property, enum case, conformance, import or parameter, change a method body or keyword, format, remove. It builds the result (falling back to a syntax-only check, labelled as such) and reverts on failure. If the task is not wholly recognised it hands over to the model path. In git this engine runs in the isolated copy, so even a model-free edit waits for `blaze approve`. Outside git it edits the folder directly.
5. **Plan and edit (model path).** See [The planner](PLANNER.md). One model call produces a short plan of file steps; each step is applied as anchored find/replace edits, retried once with the failure reason, and only then rewritten whole, labelled as such.
6. **Check.** Each changed file is checked by its language (see [The planner](PLANNER.md#verification-and-repair)): Swift package → `swift build`, otherwise `swiftc -parse`; Python → `ast.parse`; shell → `bash -n`; JavaScript → `node --check`; JSON parsed; anything else is reported as unchecked. A step whose build errors lie in files of later edits is held and checked together with them. If the final check fails there are up to two repair attempts, then the work is reverted.
7. **Scope audit.** After the run the CLI compares the diff with limits derived from your sentence (may files be created, deleted or renamed; how many files and lines). A run over the limits is discarded. This is a check on the result, not a sandbox; see [SECURITY.md](../SECURITY.md).
8. **Review.** `blaze diff` shows the change. `blaze approve` snapshots the files it will overwrite, applies the change, and refuses if a file it touches was edited after the run started (`--force` overrides). `blaze undo` discards a pending change. `blaze rollback` reverses an approved one from the snapshot.

### `blaze "task"`, `blaze run` and `blaze fix`

| | `blaze "task"` | `blaze run "task"` | `blaze fix "…"` |
|---|---|---|---|
| In a git repository | Same as `blaze run` | Isolated worktree, waits for `approve` | Its own checkout under `~/.blaze/worktrees` |
| Outside git | Model-free engine edits in place; a task it cannot do exactly is handed to `blaze run` | Edits in place | Uses its own checkout, see `blaze fix --help` |
| Engine | Model-free first, then planner | Planner (the model-free engine is tried first inside the copy) | A separate tool-using loop |
| Model | Sonnet-class | Sonnet-class | Starts on the small (Haiku-class) model, escalates once |
| Who decides "done" | Language checks | Language checks | The tests: "done" is re-run and must have evidence |
| Writes limited to | The workspace | The workspace | A scope shown to you and agreed before it starts |

`blaze fix` is documented in [CLI.md](CLI.md). It keeps records of each run in `~/.blaze/runs` (`blaze runs`).

## What the Blaze daemon does

`blaze-daemon` is a per-user background service. launchd starts it at login and restarts it if it exits (`RunAtLoad`, `KeepAlive`); a lock file (`~/.blaze/daemon.lock`) guarantees one instance.

**It is responsible for:**

- Listening on the Unix socket and checking that the caller is you.
- Holding the Anthropic credentials (from `~/.blaze/credentials`, or `ANTHROPIC_API_KEY` in its environment) and making every model call for the documented commands.
- Planning, executing steps, writing files atomically, running the language checks and repair.
- Persisting plan, step and state-machine progress in an embedded database so a task can be resumed (`blaze resume`).
- Task status (`getTaskStatus`) and progress events for the CLI.
- Optional features: the Radar board (off unless asked) and hardware support (off unless started with `BLAZE_HARDWARE=1`).

**It does not:** do the isolation, approval, diff or rollback (those are in the CLI), serve any network port, or run anything as another user.

**Startup and restart.** When a command needs the service and it is not running, the CLI first tries to start it (the launchd job, otherwise the `blaze-daemon` beside `blaze`) and only then reports an error and points to `blaze setup`. `blaze doctor` answers without starting it. Models load on first use, so an idle service does no model work. Idle CPU and memory were not measured for this release; no figure is claimed.

**Recovery.** A task detached with Ctrl-C keeps running in the daemon and can be resumed. A crashed run is marked stale by a write-ahead journal in `<project>/.blaze/`. The client does not retry a failed request in a loop; it restarts the service once if the failure looks recoverable.

**Upgrades.** There is no version negotiation on the socket. After `brew upgrade` the old service keeps running until `blaze daemon restart`; `blaze doctor` warns when the running service is not the installed one, and the client says "restart the daemon" if it receives a reply in a shape it does not recognise.

## Models

Planning and editing use `claude-sonnet-5-5`; judgements and `blaze fix` start on `claude-haiku-5-5`; a large tier is `claude-opus-5-5`. The ids live in one place in the source (a retired id once silently broke planning when it was hard-coded in several packages) and can be overridden with `BLAZE_CLAUDE_MODEL`, `BLAZE_CLAUDE_CHEAP_MODEL` and `BLAZE_CLAUDE_LARGE_MODEL`. The only supported provider for the documented commands is Anthropic; a request that names no model can fall back to a local Ollama server on `localhost:11434`.

## What is stored, and where

| Path | Contents |
|---|---|
| `~/.blaze/credentials` | Your API key, mode `0600` |
| `~/.blaze/db.key` | Random key for the local databases, mode `0600` (0.2.5+) |
| `~/.blaze/daemon.lock` | The running service's process id |
| `~/.blaze/logs/` | Service stdout and stderr |
| `~/.blaze/runs/`, `~/.blaze/worktrees/` | Records and checkouts for `blaze fix` |
| `~/.blaze/anchored.log` | One line per edit: `APPLIED` or `FALLBACK` and why |
| `~/Library/LaunchAgents/com.blaze.agentdaemon.plist` | The launchd job (written by `blaze setup`) |
| `/tmp/blaze-beam/` | Isolated checkouts for `blaze run` |
| `<project>/.blaze/` | Run journal, snapshots for rollback, pending change, agent memory database (encrypted with the per-user key). Ignored by git from the first run |

## Network

The documented commands (`blaze "…"`, `run`, `fix`) send requests only to the Anthropic API, from the service. There is no telemetry or update check. The experimental `blaze conv` (hidden) calls Anthropic from the CLI process and uses an OpenAI-compatible host only with `BLAZE_ALLOW_OPENAI=1`. Other operator commands (Cursor integration and similar) are not covered by these docs' guarantees.

## What Blaze does not guarantee

- It is not an operating-system sandbox and does not confine network access. Build and test commands run project code with your privileges.
- Model output can be wrong; successful compilation does not prove correct behaviour.
- Selected source files and build/test output are sent to Anthropic. Protected-file rules do not detect a secret written into a source file.
- Git isolation is not security isolation. Outside git there is no approval step.
- A change applied while you edit the same file is refused, but only for files the change touches.
- Supported: macOS 15+ on Apple Silicon, Anthropic models. Experimental or unverified: `blaze conv`, Cursor integration commands, Radar, hardware support.

The precise list of what is enforced while Blaze runs, what is checked afterwards and what is not confined is in [SECURITY.md](../SECURITY.md).

## Optional: Radar

Radar is a shared "whiteboard" for several agents working in one repository. It is off for ordinary runs (enable per run with `--radar` or `BLAZE_RADAR_SYNC=1`). It is hosted in the same daemon and uses wire request types 23–29.
