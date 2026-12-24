# Command reference

Generated from the `--help` output of release 0.2.8. `blaze <command> --help` is always the authority for your installed version. Hidden operator and harness commands (Cursor integration, benchmarks, replay and similar) still run but are not documented here and may change without notice.

A **task** is a sentence: `blaze "describe the change"`. A single word that is not a command is refused with a suggestion, so a typo never reaches the model. `blaze run`, `blaze fix` and `blaze "…"` are compared in the [README](../README.md#which-command-when).

## Top level

```text
OVERVIEW: Fix code from a sentence, with the evidence to trust it.

Getting started
  blaze setup        once: save your Anthropic key, start the service
  blaze doctor       check that everything is wired up

Coding tasks
  blaze "describe a change"
      plan, edit and check it; in a git repo it waits for approval
  blaze run "describe a change"
      the same, spelled out; takes options such as --confirm
  blaze fix "what should be different"
      for bugs: you agree what may change, tests decide when done

Reviewing changes
  blaze diff         see what changed
  blaze approve      apply it to your files
  blaze undo         discard it
  blaze rollback     reverse a change you already approved

Problems: blaze doctor, or docs/TROUBLESHOOTING.md in
https://github.com/Mikedan37/blaze-releases

USAGE: blaze <subcommand>

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.

GETTING STARTED SUBCOMMANDS:
  setup                   Set up Blaze for this user: model key and background
                          service
  doctor                  Check workspace health
  init                    Initialize local Blaze config and wrapper for this
                          repo
  demo                    Run a guided demo to verify Blaze works end-to-end

CODING TASKS SUBCOMMANDS:
  run                     Plan and execute a goal
  fix                     Say what should be different; Blaze fixes it,
                          verifies it, and shows the evidence
  preview                 Preview an execution plan without running it
  plan                    Generate a work plan from a natural language goal
  edit                    Iterative edit loop — plan, execute, verify, repair
                          until green
  simulate                Predict the impact of a goal without executing
                          anything
  suggest                 Scan workspace and suggest improvements

REVIEWING CHANGES SUBCOMMANDS:
  diff                    Show diff of pending isolated changes
  approve                 Apply pending changes (same as apply)
  apply                   Apply pending isolated changes to working tree
  undo                    Discard pending changes (alias for reject)
  reject                  Discard pending isolated changes
  rollback                Revert a specific approved operation
  runs                    Past fixes: what ran, what changed, what the tests
                          said
  history                 Show operation history

RUNNING TASKS SUBCOMMANDS:
  ps                      Show running and recent tasks
  tasks                   Manage execution tasks
  resume                  Reattach to the most recent active task
  stop                    Stop an active task
  watch                   Stream live execution events from a running task

SERVICE AND USAGE SUBCOMMANDS:
  daemon                  Manage AgentDaemon lifecycle
  status                  Check AgentDaemon status
  usage                   Show model usage and cost telemetry

ADVANCED SUBCOMMANDS:
  quickstart              Fast workspace sanity path (advanced/operator usage)
  run-session             Run a multi-phase session file as one atomic objective
  chat                    Interactive conversational agent mode
  run-plan                Execute a work plan from JSON file
  analyze                 Analyze a workspace structure
  trust                   Show agent trust telemetry
  investigate             Investigate code: callers, references, explain,
                          trace, why
  completions             Generate or install shell completions
  index                   Build or inspect workspace index
  transaction             Multi-file coordinated fix with rollback support
  create                  Feature-flagged greenfield project creation mode
  scaffold                Generate a project from a natural language goal
  scaffold-test           Verify scaffold service detection, template
                          composition, and config generation
  observe                 Launch a binary, detect readiness, and probe HTTP
                          endpoints
  spawn                   Spawn a named agent with explicit goals
  agents                  Manage spawned agents
  radar                   Observe parallel agent work (awareness layer)
  transact                Execute goals as a single atomic transaction

  See 'blaze help <subcommand>' for detailed help.
```

## Getting Started

### `blaze setup`

**Status:** Supported. Checks the key with Anthropic before saving it (0.2.6).

```text
OVERVIEW: Set up Blaze for this user: model key and background service

Run once after installing. Asks for your Anthropic API key (not echoed), keeps
it in ~/.blaze/credentials readable only by you, installs and starts the
background service, and checks that the service can reach the model. Safe to
run again. For scripts: blaze setup --key-stdin < keyfile

USAGE: blaze setup [--key-stdin] [--replace-key] [--no-key] [--skip-key-check]

OPTIONS:
  --key-stdin             Read the API key from one line of standard input
                          instead of prompting
  --replace-key           Replace a key that is already saved
  --no-key                Install and start the service only; do not ask for a
                          key
  --skip-key-check        Save the key without asking Anthropic whether it is
                          accepted (offline or behind a proxy)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze doctor`

**Status:** Supported. Answers at once with the service down.

```text
OVERVIEW: Check workspace health

USAGE: blaze doctor [<workspace>] [--deep] [--watch] [--strict] [--setup] [--system] [--timeout-seconds <timeout-seconds>] [--watch-max-ticks <watch-max-ticks>]

ARGUMENTS:
  <workspace>             Workspace path (defaults to current directory)
                          (default: .)

OPTIONS:
  --deep                  Thorough validation (tests, Ollama, disk, orphaned
                          files)
  --watch                 Continuous monitoring — re-check every 30s
  --strict                Exit non-zero if any gate check fails (CI/script
                          friendly)
  --setup                 Validate local blaze init wiring for this workspace
  --system                Full system diagnostic: daemon, socket, LLM, USB,
                          firmware, tasks
  --timeout-seconds <timeout-seconds>
                          Timeout seconds for one-shot doctor run (default:
                          120) (default: 120)
  --watch-max-ticks <watch-max-ticks>
                          Max watch ticks before exiting (0 = unlimited)
                          (default: 0)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze init`

**Status:** Works. Writes a `blaze` wrapper script and config into the repository (untracked).

```text
OVERVIEW: Initialize local Blaze config and wrapper for this repo

USAGE: blaze init [--workspace <workspace>] [--verify-cmd <verify-cmd>] [--overwrite] [--auto]

OPTIONS:
  --workspace <workspace> Workspace root to initialize. Defaults to current
                          directory.
  --verify-cmd <verify-cmd>
                          Override verify command.
  --overwrite             Overwrite existing config and wrapper files.
  --auto                  Auto-detect optional integrations and run setup
                          doctor.
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze demo`

**Status:** Found misleading in 0.2.8: it reports "partially ready" even with a working key. Use `blaze doctor`. Hidden from help in the next release.

```text
OVERVIEW: Run a guided demo to verify Blaze works end-to-end

USAGE: blaze demo

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.
```

## Coding Tasks

### `blaze run`

**Status:** Supported. Git repository: isolated copy, then approve. Ctrl+C cancels (0.2.6).

```text
OVERVIEW: Plan and execute a goal

USAGE: blaze run [<options>] <goal>

ARGUMENTS:
  <goal>                  Natural language goal (e.g. "fix failing tests")

OPTIONS:
  --workspace <workspace> Workspace path (defaults to current directory)
                          (default: .)
  --confirm               Require explicit confirmation before execution
  --auto                  Explicitly enable live auto-execution (proposal +
                          apply collapsed into one transaction)
  --json                  Emit machine-readable JSON result only (requires
                          --auto)
  --model <model>         LLM model override
  --debug                 Enable full deterministic debug output
  --planner-timeout-sec <planner-timeout-sec>
                          Planner hard timeout in seconds (0 disables)
                          (default: 45)
  --direct                Skip worktree isolation — edit working tree directly
                          (unsafe)
  --radar                 Join the Radar board for this run (off by default;
                          adds a few seconds)
  --max-files <max-files> Fail-closed if planned blast radius exceeds this file
                          count
  --require-verification  Require successful verification for success status
  --adaptive              Let the agent choose each action from what it
                          observes, until the tests pass
  --write-scope <write-scope>
                          Workspace-relative paths the agent may change,
                          comma-separated. Required with --adaptive
  --read-only             With --adaptive: investigate and report, changing
                          nothing. Can run alongside other runs
  --max-turns <max-turns> Most actions an adaptive run may take (default: 25)
  --max-seconds <max-seconds>
                          Longest an adaptive run may take (default: 900)
  --test-filter <test-filter>
                          Only these tests decide whether an adaptive run
                          succeeded
  --escalate-to <escalate-to>
                          With --adaptive: if the run ends unverified, run once
                          more on this model with the first attempt's record in
                          the goal
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze fix`

**Status:** Supported for Swift packages (tests chosen with --tests decide). Other languages: not verified.

```text
OVERVIEW: Say what should be different; Blaze fixes it, verifies it, and shows
the evidence

USAGE: blaze fix [<file-path>] [--dry-run] [--auto] [--last-failed] [--goal-mode] [--workspace <workspace>] [--model <model>] [--scope <scope>] [--tests <tests>] [--commit] [--direct]

ARGUMENTS:
  <file-path>             What should be different, in quotes. A file path
                          instead runs the older single-file mode

OPTIONS:
  --dry-run               Show what would run, then stop
  --auto                  Start without asking
  --last-failed           Target the file from the last failed build
  --goal-mode             Force natural-language goal mode
  --workspace <workspace> Workspace path (defaults to current directory)
                          (default: .)
  --model <model>         LLM model override for goal mode
  --scope <scope>         Goal mode: paths the agent may change,
                          comma-separated. Replaces the inferred scope
  --tests <tests>         Goal mode: the tests that decide success, as a swift
                          test --filter pattern. Replaces the inferred one
  --commit                Goal mode: after a verified fix, commit the changed
                          files without asking
  --direct                Goal mode: work in the tree itself instead of a copy
                          (a git worktree under ~/.blaze/worktrees)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze preview`

**Status:** Supported since 0.2.6 (it used to execute the plan).

```text
OVERVIEW: Preview an execution plan without running it

USAGE: blaze preview <goal> [--workspace <workspace>] [--model <model>]

ARGUMENTS:
  <goal>                  Natural language goal (e.g. "fix failing tests")

OPTIONS:
  --workspace <workspace> Workspace path (defaults to current directory)
                          (default: .)
  --model <model>         LLM model override
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze plan`

**Status:** Supported. Writes `workplan.json` in the current folder.

```text
OVERVIEW: Generate a work plan from a natural language goal

USAGE: blaze plan <workspace> --goal <goal> [--out <out>]

ARGUMENTS:
  <workspace>             Workspace path

OPTIONS:
  --goal <goal>           Natural language goal description
  --out <out>             Output file path for plan JSON (defaults to
                          workplan.json in workspace)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze edit`

**Status:** Works (verified 0.2.8). Edits your working tree directly with no isolated copy and no `approve` step, so use it in a clean git tree.

```text
OVERVIEW: Iterative edit loop — plan, execute, verify, repair until green

USAGE: blaze edit <goal> [--workspace <workspace>] [--model <model>] [--tests] [--confirm] [--max-iterations <max-iterations>] [--beam <beam>] [--max-parallel <max-parallel>] [--focus <focus>] [--planner-trace]

ARGUMENTS:
  <goal>                  Natural language goal (e.g. "fix failing tests")

OPTIONS:
  --workspace <workspace> Workspace path (defaults to current directory)
                          (default: .)
  --model <model>         LLM model override
  --tests                 Also run tests as verification (not just build)
  --confirm               Require confirmation before each iteration
  --max-iterations <max-iterations>
                          Maximum repair iterations (default: 5)
  --beam <beam>           Beam search: generate N candidate fixes and pick the
                          best (default: 1 = off) (default: 1)
  --max-parallel <max-parallel>
                          Max parallel candidates during beam search (default:
                          2) (default: 2)
  --focus <focus>         Focus hint: file name, symbol, or keyword (e.g.
                          "AuthService", "authenticate", "database")
  --planner-trace         Emit machine-readable planner score breakdown trace
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze simulate`

**Status:** Works. A local estimate, no model call; low confidence on free-form goals.

```text
OVERVIEW: Predict the impact of a goal without executing anything

USAGE: blaze simulate [--workspace <workspace>] [<goal> ...]

ARGUMENTS:
  <goal>                  The goal to simulate

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze suggest`

**Status:** Works.

```text
OVERVIEW: Scan workspace and suggest improvements

USAGE: blaze suggest [<workspace>]

ARGUMENTS:
  <workspace>             Workspace path (defaults to current directory)
                          (default: .)

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.
```

## Reviewing Changes

### `blaze diff`

**Status:** Supported.

```text
OVERVIEW: Show diff of pending isolated changes

USAGE: blaze diff [--workspace <workspace>]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze approve`

**Status:** Supported. Refuses to overwrite a file you edited after the run (`--force`).

```text
OVERVIEW: Apply pending changes (same as apply)

USAGE: blaze approve [--workspace <workspace>] [--force]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --force                 Apply even if files the change touches were edited
                          after it was made (your edits to them are replaced)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze apply`

**Status:** Same as approve.

```text
OVERVIEW: Apply pending isolated changes to working tree

USAGE: blaze apply [--workspace <workspace>] [--force]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --force                 Apply even if files the change touches were edited
                          after it was made (your edits to them are replaced)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze undo`

**Status:** Supported. Discards a pending change.

```text
OVERVIEW: Discard pending changes (alias for reject)

USAGE: blaze undo [--workspace <workspace>]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze reject`

**Status:** Same as undo.

```text
OVERVIEW: Discard pending isolated changes

USAGE: blaze reject [--workspace <workspace>]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze rollback`

**Status:** Supported. Reverses an approved change from its snapshot.

```text
OVERVIEW: Revert a specific approved operation

USAGE: blaze rollback [<operation-id>] [--workspace <workspace>]

ARGUMENTS:
  <operation-id>          Operation ID (e.g. OP-12345-678)

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze runs`

**Status:** Supported (records of `blaze fix` runs).

```text
OVERVIEW: Past fixes: what ran, what changed, what the tests said

USAGE: blaze runs [<id>] [--transcript] [--limit <limit>]

ARGUMENTS:
  <id>                    A run id, a unique part of one, or 'latest'. Omit to
                          list recent runs.

OPTIONS:
  --transcript            Print the full transcript of that run
  --limit <limit>         How many runs to list (default: 15)
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze history`

**Status:** Supported.

```text
OVERVIEW: Show operation history

USAGE: blaze history [--workspace <workspace>] [--limit <limit>]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --limit <limit>         Maximum entries to show (default: 20)
  --version               Show the version.
  -h, --help              Show help information.
```

## Running Tasks

### `blaze ps`

**Status:** Lists running and saved tasks, including a `blaze run` working in its isolated copy (0.2.7).

```text
OVERVIEW: Show running and recent tasks

USAGE: blaze ps [--workspace <workspace>] [--json]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --json                  Output as JSON
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze tasks`

**Status:** Lists running and saved incomplete tasks (0.2.7).

```text
OVERVIEW: List incomplete tasks

USAGE: blaze tasks list [--workspace <workspace>] [--json]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --json                  Output as JSON
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze resume`

**Status:** Reattaches to a saved task.

```text
OVERVIEW: Reattach to the most recent active task

USAGE: blaze resume [<task-id>] [--workspace <workspace>] [--list]

ARGUMENTS:
  <task-id>               Task ID (omit to resume most recent)

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --list                  List recent tasks instead of resuming
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze stop`

**Status:** Stops a running `blaze run` (ends within seconds, nothing applied) or an adaptive (`fix`) run (0.2.7). Ctrl+C in its terminal also cancels.

```text
OVERVIEW: Stop an active task

USAGE: blaze stop [<task-id>] [--workspace <workspace>] [--force]

ARGUMENTS:
  <task-id>               Task ID (omit to stop most recent)

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --force                 Skip confirmation prompt
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze watch`

**Status:** Found in 0.2.8: it does not see a `blaze run` working in its isolated copy ("No active tasks"). Use `blaze ps` and `blaze stop`. Hidden from help in the next release.

```text
OVERVIEW: Stream live execution events from a running task

USAGE: blaze watch [--workspace <workspace>] [--task-id <task-id>]

OPTIONS:
  --workspace <workspace> Workspace path (defaults to current directory)
                          (default: .)
  --task-id <task-id>     Task ID to watch (auto-detects if omitted)
  --version               Show the version.
  -h, --help              Show help information.
```

## Service And Usage

### `blaze daemon`

**Status:** Supported: install, start, stop, restart, uninstall all verified.

```text
OVERVIEW: Manage AgentDaemon lifecycle

USAGE: blaze daemon <subcommand>

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.

SUBCOMMANDS:
  install                 Install launchd plist for AgentDaemon
  start                   Start AgentDaemon via launchd
  stop                    Stop AgentDaemon via launchd
  restart                 Restart AgentDaemon
  uninstall               Stop the daemon and remove its launchd job (keeps
                          ~/.blaze)

  See 'blaze help daemon <subcommand>' for detailed help.
```

### `blaze status`

**Status:** Supported. Reports at once; does not start the service.

```text
OVERVIEW: Check AgentDaemon status

USAGE: blaze status [--watch]

OPTIONS:
  --watch                 Watch status continuously
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze usage`

**Status:** Supported since 0.2.6: the service's lifetime totals (all projects), estimated from token counts.

```text
OVERVIEW: Show model usage and cost telemetry

USAGE: blaze usage [--workspace <workspace>] [--detail]

OPTIONS:
  --workspace <workspace> Workspace path (defaults to current directory)
                          (default: .)
  --detail                Show detailed per-request breakdown
  --version               Show the version.
  -h, --help              Show help information.
```

## Advanced

Operator and development tooling. Present in the binary; not covered by the guarantees in these docs unless listed above.

| Command | Purpose |
|---|---|
| `blaze quickstart` | Fast workspace sanity path (advanced/operator usage) |
| `blaze run-session` | Run a multi-phase session file as one atomic objective |
| `blaze chat` | Interactive conversational agent mode |
| `blaze run-plan` | Execute a work plan from JSON file |
| `blaze analyze` | Analyze a workspace structure |
| `blaze trust` | Show agent trust telemetry |
| `blaze investigate` | Investigate code: callers, references, explain, trace, why |
| `blaze completions` | Generate or install shell completions |
| `blaze index` | Build or inspect workspace index |
| `blaze transaction` | Multi-file coordinated fix with rollback support |
| `blaze create` | Feature-flagged greenfield project creation mode |
| `blaze scaffold` | Generate a project from a natural language goal |
| `blaze scaffold-test` | Verify scaffold service detection, template composition, and config generation |
| `blaze observe` | Launch a binary, detect readiness, and probe HTTP endpoints |
| `blaze spawn` | Spawn a named agent with explicit goals |
| `blaze agents` | Manage spawned agents |
| `blaze radar` | Observe parallel agent work (awareness layer) |
| `blaze transact` | Execute goals as a single atomic transaction |
