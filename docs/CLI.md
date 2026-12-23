# Command reference

Generated from `blaze --help` of release 0.2.4. `blaze <command> --help` is always the authority for your installed version.

A **task** is a sentence: `blaze "describe the change"`. Anything that is a single word and not a command is refused rather than run as a task, so a typo never reaches the model.

| Command | Purpose |
|---|---|
| `blaze setup` | One-time setup: model key and background service |
| `blaze "<task>"` | Plan, edit and check a change |
| `blaze run "<task>"` | Same; inside a git repository it edits an isolated copy |
| `blaze diff` / `approve` / `undo` | Review, apply or discard the pending change |
| `blaze fix "<what should be different>"` | Fix with an evidence report |
| `blaze runs` | Past runs |
| `blaze doctor` | Check the service, the key and the workspace |
| `blaze daemon install\|start\|stop\|restart\|uninstall` | Manage the background service |
| `blaze --version`, `blaze version` | Version, commit and build date |

Other commands in `blaze --help` are operator and development tooling. They are not covered here and may change without notice.

## `blaze setup`

```text
OVERVIEW: Set up Blaze for this user: model key and background service

Run once after installing. Asks for your Anthropic API key (not echoed), keeps
it in ~/.blaze/credentials readable only by you, installs and starts the
background service, and checks that the service can reach the model. Safe to
run again. For scripts: blaze setup --key-stdin < keyfile

USAGE: blaze setup [--key-stdin] [--replace-key] [--no-key]

OPTIONS:
  --key-stdin             Read the API key from one line of standard input
                          instead of prompting
  --replace-key           Replace a key that is already saved
  --no-key                Install and start the service only; do not ask for a
                          key
  --version               Show the version.
  -h, --help              Show help information.
```

## `blaze run`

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

## `blaze diff`

```text
OVERVIEW: Show diff of pending isolated changes

USAGE: blaze diff [--workspace <workspace>]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --version               Show the version.
  -h, --help              Show help information.
```

## `blaze approve`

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

## `blaze undo`

```text
OVERVIEW: Discard pending changes (alias for reject)

USAGE: blaze undo [--workspace <workspace>]

OPTIONS:
  --workspace <workspace> Workspace path (default: .)
  --version               Show the version.
  -h, --help              Show help information.
```

## `blaze fix`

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

## `blaze runs`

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

## `blaze doctor`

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

## `blaze daemon`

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

## `blaze daemon install`

```text
OVERVIEW: Install launchd plist for AgentDaemon

USAGE: blaze daemon install

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.
```

## `blaze daemon start`

```text
OVERVIEW: Start AgentDaemon via launchd

USAGE: blaze daemon start

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.
```

## `blaze daemon stop`

```text
OVERVIEW: Stop AgentDaemon via launchd

USAGE: blaze daemon stop

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.
```

## `blaze daemon restart`

```text
OVERVIEW: Restart AgentDaemon

USAGE: blaze daemon restart

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.
```

## `blaze daemon uninstall`

```text
OVERVIEW: Stop the daemon and remove its launchd job (keeps ~/.blaze)

USAGE: blaze daemon uninstall

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.
```

## Environment

| Variable | Effect |
|---|---|
| `HOME` | Where `~/.blaze` and the launchd job live (an existing absolute directory) |
| `ANTHROPIC_API_KEY` | Key for a service started from this shell; `blaze setup` stores it in `~/.blaze/credentials` instead |
| `AGENTD_SOCKET_PATH` | Socket between `blaze` and the service (default `/tmp/blaze_agent.sock`) |
| `BLAZE_DAEMON_LABEL` | Name of the launchd job (default `com.blaze.agentdaemon`); lets a trial install run beside a working one |
| `BLAZE_EDIT_MODE=wholefile` | Turn off anchored edits and rewrite whole files |
| `BLAZE_RADAR_SYNC=1` | Enable Radar multi-agent sync for `run` |

## Exit status

`0` success; `64` unknown command; `1` the task or check failed; `2` needs manual intervention.
