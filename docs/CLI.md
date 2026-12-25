# Command reference

Generated from the `--help` output of release 0.2.12. `blaze <command> --help` is always the authority for your installed version. Hidden operator and harness commands (Cursor integration, benchmarks, replay and similar) still run but are not documented here and may change without notice.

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
  init                    Write this project's local Blaze config
                          (.blaze/config.json)

CODING TASKS SUBCOMMANDS:
  run                     Plan and execute a goal
  fix                     Say what should be different; Blaze fixes it,
                          verifies it, and shows the evidence
  preview                 Preview an execution plan without running it
  plan                    Generate a work plan from a natural language goal
  edit                    Iterative edit loop on your working tree (no isolated
                          copy): plan, execute, verify, repair until green
  simulate                Predict the impact of a goal without executing
                          anything
  suggest                 Scan workspace and suggest improvements

REVIEWING CHANGES SUBCOMMANDS:
  diff                    Show diff of pending isolated changes
  approve                 Apply pending changes (same as apply)
  apply                   Apply pending isolated changes to working tree
  undo                    Discard the pending change, or put back the files of
                          the last run that edited this folder in place
  reject                  Discard pending isolated changes
  rollback                Revert a specific approved operation
  runs                    Past fixes: what ran, what changed, what the tests
                          said
  history                 Show this folder's runs by state, or a summary of
                          them (--summary)

RUNNING TASKS SUBCOMMANDS:
  ps                      Show running and recent tasks
  tasks                   Manage execution tasks
  resume                  Reattach to the most recent active task
  stop                    Stop an active task

SERVICE AND USAGE SUBCOMMANDS:
  daemon                  Manage AgentDaemon lifecycle
  status                  Check AgentDaemon status
  usage                   Model requests, tokens and estimated cost, and what
                          one verified change costs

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

**Status:** Supported. Answers at once with the service down. Lists the tools the checks would use, and another program named `blaze` that comes first on your PATH.

```text
OVERVIEW: Check workspace health

USAGE: blaze doctor [<workspace>] [--deep] [--watch] [--strict] [--setup] [--system] [--timeout-seconds <timeout-seconds>] [--watch-max-ticks <watch-max-ticks>]

ARGUMENTS:
  <workspace>             Workspace path (defaults to current directory)
                          (default: .)

OPTIONS:
  --deep                  Thorough validation (tests, Ollama, disk, orphaned
                          files)
  --watch                 Continuous monitoring: re-check every 30s
  --strict                Exit non-zero if a gate or any check fails (CI/script
                          friendly)
  --setup                 Check what blaze init wrote for this workspace
                          (config, verify command)
  --system                Service diagnostic: socket, daemon, model, tasks (USB
                          and firmware rows are informational)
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

**Status:** Works. Writes a config file into the repository (untracked).

```text
OVERVIEW: Write this project's local Blaze config (.blaze/config.json)

USAGE: blaze init [--workspace <workspace>] [--verify-cmd <verify-cmd>] [--overwrite] [--auto]

OPTIONS:
  --workspace <workspace> Workspace root to initialize. Defaults to current
                          directory.
  --verify-cmd <verify-cmd>
                          Override verify command.
  --overwrite             Overwrite an existing config file.
  --auto                  Auto-detect optional integrations and run setup
                          doctor.
  --version               Show the version.
  -h, --help              Show help information.
```

## Coding Tasks

### `blaze run`

**Status:** Supported. Git repository: isolated copy, then approve. The result is `verified`, `built`, `partial`, `failed` or `unverified` (see docs/RUN-STATES.md); a change that waits for approval exits 3 with `--json`. With `--auto`, exit 0 only for `verified`. Ctrl+C stops the run.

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
  --json                  Print one JSON object on stdout and nothing else
                          (requires --auto)
  --model <model>         LLM model override
  --debug                 Enable full deterministic debug output (with --json
                          it goes to stderr)
  --plain                 Show progress as plain lines: no colour, nothing
                          redrawn in place (the default when stdout is not a
                          terminal)
  --verbose               After the result, also show time by phase, model
                          usage, what each check said and the repairs
  --planner-timeout-sec <planner-timeout-sec>
                          Stop the run when the service reports no progress for
                          this many seconds while it plans and edits (0
                          disables; its checks are not counted) (default: 180)
  --direct                Skip worktree isolation — edit working tree directly
                          (unsafe)
  --radar                 Join the Radar board for this run (off by default;
                          adds a few seconds)
  --max-files <max-files> Fail-closed if planned blast radius exceeds this file
                          count
  --require-verification  Accepted for older scripts: only a verified result is
                          ever reported as a success
  --replace-pending       Discard a change that still waits for approval in
                          this repository and start this run in its place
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

**Status:** Works. Edits your working tree directly (no isolated copy, no `approve`); reverse with `blaze rollback`. Prints what the checks found.

```text
OVERVIEW: Iterative edit loop on your working tree (no isolated copy): plan,
execute, verify, repair until green

Unlike `blaze run`, which works in an isolated copy and waits for `blaze
approve`, `blaze edit` changes your files directly and keeps editing until the
build is green. Every run is journaled with a snapshot: reverse it with `blaze
rollback`. For a change you want to review first, use `blaze run`.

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

**Status:** Supported. Discards a waiting change. Outside Git, and after `--direct`, puts your files back as they were before the run.

```text
OVERVIEW: Discard the pending change, or put back the files of the last run
that edited this folder in place

USAGE: blaze undo [--workspace <workspace>] [--include-later]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --include-later         Also put back files that were changed after a run
                          that was cut short had ended
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze reject`

**Status:** Same as undo.

```text
OVERVIEW: Discard pending isolated changes

USAGE: blaze reject [--workspace <workspace>] [--include-later]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --include-later         Also put back files that were changed after a run
                          that was cut short had ended
  --version               Show the version.
  -h, --help              Show help information.
```

### `blaze rollback`

**Status:** Supported. Reverses an approved change. Edits you made after the approval are moved to `.blaze/snapshots/`, not deleted.

```text
OVERVIEW: Revert a specific approved operation

USAGE: blaze rollback [<operation-id>] [--workspace <workspace>] [--include-later]

ARGUMENTS:
  <operation-id>          Operation ID (e.g. OP-12345-678)

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --include-later         Also put back files that were changed after a run
                          that was cut short had ended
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
OVERVIEW: Show this folder's runs by state, or a summary of them (--summary)

USAGE: blaze history [--workspace <workspace>] [--limit <limit>] [--summary] [--last] [--details]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --limit <limit>         Maximum entries to show (default: 20)
  --summary               Counts and times of this folder's runs, computed from
                          its journal only; nothing leaves the machine
  --last                  Show only the last run
  --details               With --last: its files, time by phase, model usage,
                          what each check said and the repairs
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

**Status:** Stops a running `blaze run`, a plan you approved while it runs, or a `blaze fix`. The run ends at its next step, with exit code 130. Ctrl+C in its terminal does the same.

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

**Status:** Supported. Today, the last seven days and lifetime; one project with `--project`; one run by phase and by model with `--last`. Costs are estimates at list prices.

```text
OVERVIEW: Model requests, tokens and estimated cost, and what one verified
change costs

Without an option: all projects, today, the last 7 days and since the service
first ran, with local and remote inference apart, then the runs of this
project. The numbers come from ~/.blaze/usage on this Mac, where the service
writes one line per model request and keeps it for 30 days. Costs are estimates
at list prices.

USAGE: blaze usage [--workspace <workspace>] [--last] [--project] [--json]

OPTIONS:
  --workspace <workspace> Project folder (defaults to the current directory)
                          (default: .)
  --last                  The last run: by phase and by model, its repairs, and
                          the time of its phases
  --project               This project only
  --json                  One JSON object on one line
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
