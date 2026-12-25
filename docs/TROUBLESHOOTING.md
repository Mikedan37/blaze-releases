# Troubleshooting

Start with `blaze doctor`. It names what is wrong and the command that fixes it.

**On this page:** [install and service](#install-and-service) · [runs and results](#runs-and-results) · [reading `blaze doctor`](#reading-blaze-doctor) · [after an upgrade](#the-service-does-not-start-after-an-upgrade) · [undo](#undo) · [remove everything](#remove-everything) · [logs](#logs)

## Install and service

| You see | Meaning | Do |
|---|---|---|
| `Do you want to proceed with the trust change? [y/n]` | Homebrew 7 asks before it loads a formula from a tap you have not used. | Press `y`. It trusts this one formula. |
| `Refusing to load formula … from untrusted tap` | You tapped the repository first and then used the short name. | `brew install mikedan37/tools/blazeagent` |
| `brew install` says an unsatisfied requirement failed | Blaze needs Apple Silicon and macOS 15 or later. | Nothing to fix on this Mac. `uname -m` must print `arm64`. |
| `blaze` starts a different program | Another tool is also called `blaze` and comes first on your `PATH`. | `which -a blaze` shows both. Use the name `blazeagent`, or change the order in your `PATH`. |
| `Anthropic rejected that key (HTTP 401). Nothing was saved.` | The key is wrong or revoked. | Create one at [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys), then run `blaze setup` again. |
| `Could not check the key with Anthropic …; saving it anyway` | `blaze setup` could not reach Anthropic. | Fine if you are offline now. `blaze setup --skip-key-check` skips the check. |
| `No Anthropic key is saved` | The service has no key. | `blaze setup` |
| `AgentDaemon is not running`, or `Daemon not running` in `blaze doctor` | The background service is down. | `blaze daemon start`, or `blaze setup` if you never set it up. |
| `Cannot find the Blaze background service (blaze-daemon)` | The install is incomplete. | `brew reinstall blazeagent` |
| `The running daemon does not speak the same protocol as this blaze` | The service was not restarted after an upgrade. | `blaze daemon restart` |
| `blaze: 'xyz' is not a command.` | A single unknown word is refused, so that a typo is not sent to the model. | Use the command it suggests, or describe the task in a sentence. |

## Runs and results

| You see | Meaning | Do |
|---|---|---|
| Exit code 4 | The run finished and the change is not verified. It is not a crash. | Read the result, then `blaze diff`. See [Run states](RUN-STATES.md). |
| `This repository has no commit yet` | A run starts from your last commit, and there is none. | `git add -A && git commit -m "Initial commit"` |
| `A change from an earlier run still waits for approval, so this run did not start.` | A repository holds one waiting change. | `blaze diff`, then `blaze approve` or `blaze undo`. To discard it and run now, add `--replace-pending`. |
| `Existing tests pass; the new behaviour is not tested` | No new test speaks for the change, so the state is `built`. | Ask for one: "... and a test for it". |
| `… was not found, so this check did not run` | A tool the checks need is not on your `PATH` or the service's. The state is `unverified`. | Install it, or start the run from a shell where it works. `blaze doctor` lists what is found. |
| `pytest cannot be imported by …` | Your tests need pytest, and the `python3` the checks use does not have it. | Activate your virtual environment before the run, or run `python3 -m pip install pytest`. |
| `the tests could not be loaded: … current architecture` | The service was started from an Intel (Rosetta) terminal, so it cannot load Apple silicon tests. | `blaze daemon restart` starts it natively. |
| `XCTest is not available …` | Only the Command Line Tools are installed. | Install Xcode. |
| A test fails only in Blaze, with a missing package or module | The copy has no ignored files such as `node_modules` or `.venv`. | For Python, activate the environment before the run. For JavaScript there is no fix yet. |
| `Not applied: N files were changed after this run started` | You edited a file the change also touches. | Save or revert your edit and run again, or `blaze approve --force` to replace it. |
| `Not applied: the copy at … no longer exists` | The files of a waiting change are gone. Versions up to 0.2.11 kept them in `/tmp`, which macOS cleans after three days. | `blaze undo` clears the record. Then run the task again. |
| `Another blaze run (PID …) was still working in this folder` | One run at a time works in a repository. | Wait for it, or `blaze stop`. |
| `The change went beyond what the request allows` | The change touched more files, or other kinds of files, than your sentence allows. | Say how wide you mean: name the files, or say "in every .py file". |
| `Steps completed but no source files changed` | The model's edit changed nothing, often because the code already does it. | Say more precisely what should be different. |
| Exit code 124 | The service reported no progress for 180 seconds. | Try again, or raise the limit with `--planner-timeout-sec`. |
| `Planning failed: …` with a message from Anthropic | Anthropic returned an error: a rate limit, no credit, or an outage. | Read the message and check your account at console.anthropic.com. |
| A Swift run is slow | Every run gets a new copy, so the package is built from scratch each time. | Nothing to fix. |
| A Swift package with `.package(path: "../X")` does not build in the copy | Blaze links relative path dependencies into the copy. The path may be wrong. | Run `swift build` in your own folder to check it. |

## Reading `blaze doctor`

It checks the machine and the folder you run it in. `✔` is fine, `⚠` is a warning, `✖` must be fixed before runs work.

| Line | Meaning |
|---|---|
| `Daemon reachable` | The background service answers. |
| `Daemon binary` | Which service program is running, and for how long. |
| `Daemon is not the installed version`, `Daemon is older than its binary on disk` | The old service still runs after an upgrade: `blaze daemon restart`. |
| `Cloud model on` | The service has a key. The line under it says which model does what. It does not prove that the key has credit. |
| `Cloud model off: the daemon has no Anthropic key` | `blaze setup` |
| `Service job names a file that is gone` | The launchd job points at a program an upgrade deleted: `blaze daemon restart` repairs it. |
| `Workspace unlocked` | No other operation holds this folder. |
| `Build succeeded`, `Build failed` | In a Swift package, doctor runs `swift build` in your folder. |

**Verification tools** lists `git`, `swift`, `python3`, `pytest` and `node` as a run started from this shell would find them. `not found` means that the checks needing that tool cannot run, so the result ends `unverified`. You need only the tools of your own language. `(on the service PATH only)` means that your shell does not have the tool, but the service does.

The score at the end covers the service, the folder and its build. It says nothing about the quality of Blaze's changes. `blaze history --summary` shows how your runs ended.

`--strict` makes doctor exit 1 when something fails. In a folder without a `.blaze` folder, doctor writes nothing.

## The service does not start after an upgrade

Versions up to 0.2.11 stored a path in the launchd job that `brew upgrade` deletes. From 0.2.12 on, starting or restarting the service repairs the job:

```bash
blaze --version          # must say 0.2.12 or later
blaze daemon restart
```

If that still reports an error, write the job again. This keeps your saved key:

```bash
blaze setup
```

If it still does not start, the reason is at the end of the service's error log:

```bash
tail -50 ~/.blaze/logs/daemon.stderr.log
```

## Undo

| You want to | Use |
|---|---|
| Discard a change that waits | `blaze undo` |
| Reverse a change you approved | `blaze rollback`. It puts the files back as they were before the approval. Edits you made since are moved to `.blaze/snapshots/`, and it says where. |
| Take back a run outside Git | `blaze undo` in the folder where you started the run |
| Take back a run that was cut short, and everything changed since | `blaze undo --include-later` |
| Take back a `--direct` run in a Git repository | `git status`, then `git restore <file>` |

## Remove everything

**1. Optional extras,** only if you installed them: run `blaze radar uninstall` in each repository that uses Radar, and delete the completion file that `blaze completions install` named.

**2. The program:**

```bash
blaze daemon uninstall        # stops the service and removes its launchd job
brew uninstall blazeagent
```

If you ran `brew uninstall` first, remove the service by hand:

```bash
launchctl bootout gui/$(id -u)/com.blaze.agentdaemon
rm ~/Library/LaunchAgents/com.blaze.agentdaemon.plist
```

**3. Your data.** The steps above keep it. This deletes it, including your saved key and any change that still waits for approval:

```bash
(cd ~/.blaze && rm -rf credentials db.key daemon.lock logs usage copies runs worktrees probes radar stability \
  failures.log failures.log.1 anchored.log anchored.log.1)
rm -rf /tmp/blaze-beam /tmp/blaze
rm -rf ~/Library/Caches/blaze ~/Library/Caches/blaze-daemon ~/Library/HTTPStorages/blaze ~/Library/HTTPStorages/blaze-daemon
```

The first command names Blaze's own files on purpose: the Rust build tool that is also called Blaze keeps its files in `~/.blaze` too. If you do not use that tool, you can delete the whole folder.

**4. In each project** where you used Blaze:

```bash
rm -rf .blaze                 # history, saved files and the agent's memory for this project
git worktree prune            # forgets the copies you deleted in step 3
```

The other tool named Blaze also uses a `.blaze` folder in projects. If you use both, look inside before you delete it.

To start over, run steps 2 and 3, then `brew install mikedan37/tools/blazeagent && blaze setup`.

## Logs

| File | Contents |
|---|---|
| `~/.blaze/logs/daemon.stderr.log`, `daemon.stdout.log` | What the service did. It can hold your requests and parts of your source. |
| `~/.blaze/failures.log` | One line per run and per failed step, with the start of the request |
| `~/.blaze/anchored.log` | One line per edit. `APPLIED` is the normal case. `FALLBACK` means the file was rewritten whole: read that diff with care |
| `~/.blaze/usage/<day>.jsonl` | One line per model request: tokens, time, estimated cost. Kept 30 days. `blaze usage` reads it |
| `.blaze/operations.jsonl` in a project | The history `blaze history` shows |

`failures.log` and `anchored.log` are capped at 5 MB, with one earlier file kept (`.1`).

Read a log before you share it, and remove names and paths. What each file holds is listed in [Security](../SECURITY.md#what-is-stored).
