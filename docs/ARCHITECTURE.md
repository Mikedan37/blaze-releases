# How Blaze works: architecture of a native Swift AI coding agent

Blaze is two executables installed together by Homebrew, plus a set of Swift libraries linked into them. This page covers the whole system, the life of one task, and what the background service does. Related pages: [Frameworks](FRAMEWORKS.md), [IPC and BlazeBinary](IPC.md), [The planner](PLANNER.md).

This page describes release 0.2.12. Where something exists in the code but is off, unused or legacy, it is labelled. What a result may be called, and the exit codes, are in [Run states](RUN-STATES.md).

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
    verify["Checks of the result<br/>build, covering tests, asks, repair"]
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

- **In a Git repository `blaze run` edits an isolated copy**, and `blaze approve` is the step that writes to your files. `blaze edit` and `blaze run --direct` edit your files in place, and `blaze fix` copies back what it kept from its own checkout.
- **Only the daemon talks to the model provider.** The CLI process makes no model call for `blaze "…"`, `blaze run` or `blaze fix`. (The experimental `blaze conv`, hidden from `--help`, calls the model from the CLI process.)
- **Active components** in the diagram are all linked into the shipped binaries. Which libraries are essential, optional or legacy is in the [framework table](FRAMEWORKS.md).

## The two executables

| Binary | Role |
|---|---|
| `blaze` | The command you type. Parses arguments, routes the task, runs the model-free editing engine, creates the isolated copy, shows progress and results, runs the scope audit, applies or discards changes, keeps the run history, manages the service (`blaze daemon …`). |
| `blaze-daemon` | A per-user background service (launchd job `com.blaze.agentdaemon`). Holds the model credentials, plans and generates edits with AgentKit, writes them, builds and tests the result, asks for repairs, records usage, persists task state. |

## Life of a task

*Diagram: from the command to a pending change, showing where the model-free and model-assisted paths split and rejoin.*

```mermaid
flowchart TD
  A["blaze 'sentence'  or  blaze run 'sentence'"] --> B{"Command routing"}
  B -- "one unknown word" --> X["Refused, exit 64, 'did you mean'"]
  B -- "known command" --> C["That command"]
  B -- "task sentence" --> D{"Inside a Git repository?"}
  D -- "no" --> E["Save the folder's files,<br/>then work in place"]
  D -- "yes, but no commit yet" --> X2["Refused: commit first"]
  D -- "yes" --> F["Find repository root, keep the working subfolder"]
  F --> G["git worktree of HEAD under ~/.blaze/copies"]
  G --> H["Overlay your uncommitted changes<br/>withhold untracked secrets and files over 10 MB<br/>record baseline commit"]
  E --> I
  H --> I{"Does the model-free engine recognise the whole task?"}
  I -- "yes" --> J["Deterministic SwiftSyntax edit"]
  J --> JC{"The same checks:<br/>do they contradict it?"}
  JC -- "yes, or nothing changed" --> K
  I -- "no" --> K["Index workspace, build context"]
  K --> L["Plan request to daemon over the socket"]
  L --> M["One schema-constrained planner call"]
  M --> N["Per step: anchored edits, 2 tries"]
  N -- "both fail" --> O["Labelled whole-file rewrite"]
  N --> P["The step's own check"]
  O --> P
  P -- "fails" --> Q["Retry or fix the step, else revert the plan"]
  Q --> P
  P -- "all steps passed" --> V1["Checks of the result:<br/>build, covering tests, asks in the request"]
  V1 -- "failed or partial" --> RP["Repair, at most twice"]
  RP --> V1
  V1 -- "state decided" --> R["Scope audit"]
  R -- "over the limit" --> S["Discarded"]
  R -- "ok" --> T["The change with its state:<br/>verified, built, partial, failed or unverified"]
  JC -- "no" --> T
  T -- "made in place" --> T2["Already in your files<br/>blaze undo puts them back"]
  T -- "in a copy: it waits, in every state" --> U{"Your decision"}
  U -- "approve" --> V{"Files edited since run started?"}
  V -- "yes" --> W["Refused unless --force"]
  V -- "no" --> Y["Snapshot, then apply to your tree"]
  U -- "undo" --> Z["Copy discarded"]
  Y --> AA["blaze rollback restores the snapshot"]
```

The deterministic and model-assisted paths part at the question "does the engine recognise the whole task?". Both are judged by the same checks, and both share isolation, approval and rollback. The scope audit applies to changes the model made.

### Isolation and approval

*Diagram: the states of a change in a git repository, from the run to your working tree.*

```mermaid
stateDiagram-v2
  [*] --> Working: blaze run (copy of HEAD + your uncommitted changes)
  Working --> Discarded: Ctrl+C, an error, or the scope audit rejects it
  Working --> Pending: the run finished, whatever its state (blaze diff shows it)
  Pending --> Discarded: blaze undo
  Pending --> Conflict: you edited a touched file after the run started
  Conflict --> Applied: blaze approve --force
  Conflict --> Pending: save or revert your edit, run again
  Pending --> Applied: blaze approve (snapshot taken first)
  Applied --> RolledBack: blaze rollback
  Discarded --> [*]
  RolledBack --> [*]
```

Outside a git repository there is no `Working` copy: the folder is edited in place, so there is no `Pending` state, and `blaze undo` puts the files back from a copy made before the run. `--direct` also edits in place and requires a clean tree; there Git has the earlier versions. A repository holds one pending change at a time.

### Steps in detail

1. **Route.** A sentence is a task. A known command word (`doctor`, `run`, …) is that command. A single word that is not a command (`blaze doctr`) is refused with a suggestion; it is never sent to the model.
2. **Isolate (git only).** Blaze finds the repository root from any subfolder (`git rev-parse --show-toplevel`, never `/` or your home directory), checks out `HEAD` as a worktree under `~/.blaze/copies/<project>-<hash>/run-<id>` (readable only by you), and works in the same subfolder of the copy. The repository needs at least one commit. Relative `.package(path:)` dependencies are linked into the copy so Swift packages build.
3. **Preserve uncommitted work.** Modified and untracked (not ignored) files are copied into the worktree and your deletions are applied, then the state is recorded as a baseline commit so the diff shows only what the run changed. **Not copied:** ignored files; untracked files that look like secrets (dotenv files, keys, certificates, `id_*`, anything under `.git` or `.ssh`); untracked files over 10 MB. Blaze prints which ones it left out.
4. **Model-free engine.** A deterministic engine built on SwiftSyntax handles tasks it recognises exactly: rename, replace, add a property, enum case, conformance, import or parameter, add a keyword to a method, format, remove. The result goes through the same checks as any other. If the task asks for anything beyond that one edit, if nothing changed, or if the checks contradict the edit, the request goes to the model path. In git this engine runs in the isolated copy, so even a model-free edit waits for `blaze approve`. Outside git it edits the folder directly.
5. **Plan and edit (model path).** See [The planner](PLANNER.md). One model call produces a short plan of file steps; each step is applied as anchored find/replace edits, retried once with the failure reason, and only then rewritten whole, labelled as such.
6. **Check.** There are two levels. *Each step* is compiled or syntax-checked as it is written: `swift build` in a Swift package, a syntax check of the file elsewhere (see [The planner](PLANNER.md#a-steps-own-check)). *The finished result* is then judged as a whole by the service: the build, the tests that cover the change, and what your request asked for. A `failed` or `partial` result goes back to the model at most twice. The state that comes out is one of five, and only `verified` is a success. A result that is still `failed` is kept and labelled, not reverted. The rules are in [Run states](RUN-STATES.md).
7. **Scope audit.** After the run the CLI compares the diff with limits derived from your sentence (may files be created, deleted or renamed; how many files and lines). A run over the limits is discarded. This is a check on the result, not a sandbox; see [SECURITY.md](../SECURITY.md).
8. **Review.** `blaze diff` shows exactly what approval would write, created files included. `blaze approve` snapshots the files it will overwrite, applies the change, and refuses if a file it touches was edited after the run started (`--force` overrides). `blaze undo` discards a pending change. `blaze rollback` reverses an approved one from the snapshot.

### `blaze "task"`, `blaze run` and `blaze fix`

| | `blaze "task"` | `blaze run "task"` | `blaze fix "…"` |
|---|---|---|---|
| In a git repository | Same as `blaze run` | Isolated worktree, waits for `approve` | Its own checkout under `~/.blaze/worktrees` |
| Outside git | Same as `blaze run` | Edits in place; `blaze undo` puts the files back | Uses its own checkout, see `blaze fix --help` |
| Engine | Same as `blaze run` | Model-free first, then planner | A separate tool-using loop |
| Model | Sonnet-class | Sonnet-class | Starts on the small (Haiku-class) model, escalates once |
| Who decides the result | The checks (five states) | The checks (five states) | The tests: "done" is re-run and must have evidence |
| Writes limited to | The workspace | The workspace | A scope shown to you and agreed before it starts |

`blaze fix` is documented in [CLI.md](CLI.md). It keeps records of each run in `~/.blaze/runs` (`blaze runs`).

## What the Blaze daemon does

`blaze-daemon` is a per-user background service. launchd starts it at login and restarts it if it exits (`RunAtLoad`, `KeepAlive`); a lock file (`~/.blaze/daemon.lock`) guarantees one instance.

**It is responsible for:**

- Listening on the Unix socket and checking that the caller is you.
- Holding the Anthropic credentials (from `~/.blaze/credentials`, or `ANTHROPIC_API_KEY` in its environment) and making every model call for the documented commands.
- Planning, executing steps, writing files atomically, building and testing the result, and asking for repairs.
- Recording the usage of every model request (time, model, tokens, estimated cost) by run.
- Persisting plan, step and state-machine progress in an embedded database so a task can be resumed (`blaze resume`).
- Task status (`getTaskStatus`) and progress events for the CLI.
- Optional features: the Radar board (off unless asked) and hardware support (off unless started with `BLAZE_HARDWARE=1`).

**It does not:** do the isolation, approval, diff or rollback (those are in the CLI), serve any network port, or run anything as another user.

**Startup and restart.** When a command needs the service and it is not running, the CLI first tries to start it (the launchd job, otherwise the `blaze-daemon` beside `blaze`) and only then reports an error. Before every start it checks that the job names a program that exists, and repairs the job if not. `BLAZE_DAEMON_AUTOSTART=0` turns automatic starts off. `blaze doctor` answers without starting it. Models load on first use, so an idle service does no model work. Idle CPU and memory were not measured for this release; no figure is claimed.

**Stopping and recovery.** Ctrl+C stops a run in every mode: the CLI tells the service to stop, and an isolated copy is discarded. A crashed run is marked stale by a write-ahead journal in `<project>/.blaze/`. The client does not retry a failed request in a loop; it restarts the service once if the failure looks recoverable.

**Upgrades.** There is no version negotiation on the socket. After `brew upgrade` the old service keeps running until `blaze daemon restart`, which also repairs a launchd job that still names a deleted file (0.2.11 and earlier left one behind). The client says "restart the daemon" if it receives a reply in a shape it does not recognise. A 0.2.12 command works with a 0.2.11 service and the reverse; what the older side does not send is shown as `n/a`.

## Models

`blaze run` always names its model: `claude-sonnet-5-5`, or the one given with `--model`. Short judgements, such as the review of a plan with free-form steps, use `claude-haiku-5-5`. `blaze fix` starts on `claude-haiku-5-5` and moves to `claude-sonnet-5-5` if needed.

A request that names no model uses the service's own settings: `BLAZE_CLAUDE_MODEL`, `BLAZE_CLAUDE_CHEAP_MODEL` and `BLAZE_CLAUDE_LARGE_MODEL` (default `claude-opus-5-5`). To change them, set them in your shell and run `blaze daemon install && blaze daemon restart`. The only supported provider for the documented commands is Anthropic. A local Ollama server is used only when one is configured for the service.

## Storage and network

Everything Blaze writes, with permissions and what is encrypted, is listed in [SECURITY.md](../SECURITY.md#what-is-stored). What is sent to Anthropic, and the few other connections Blaze can make, are in [SECURITY.md](../SECURITY.md#what-is-sent-to-anthropic). There is no telemetry or update check.

## What Blaze does not guarantee

- It is not an operating-system sandbox and does not confine network access. Build and test commands run project code with your privileges.
- Model output can be wrong. A `verified` result means that the checks passed, not that the change is correct.
- Selected source files and build/test output are sent to Anthropic. Protected-file rules do not detect a secret written into a source file.
- Git isolation is not security isolation. Outside git there is no approval step, only `blaze undo`.
- A change applied while you edit the same file is refused, but only for files the change touches.
- Supported: macOS 15 or later (declared, not tested on macOS 15) on Apple Silicon, Anthropic models. Experimental or unverified: `blaze conv`, Cursor integration commands, Radar, hardware support.

The precise list of what is enforced while Blaze runs, what is checked afterwards and what is not confined is in [SECURITY.md](../SECURITY.md).

## Optional: Radar

Radar is a shared "whiteboard" for several agents working in one repository. It is off for ordinary runs (enable per run with `--radar` or `BLAZE_RADAR_SYNC=1`). It is hosted in the same daemon and uses wire request types 23–29.
