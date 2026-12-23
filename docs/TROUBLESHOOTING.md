# Troubleshooting

Start with `blaze doctor`. It prints what is wrong and the command that fixes it.

| You see | Meaning | Do |
|---|---|---|
| `✖ Daemon not running` | The background service is not up. | `blaze setup` (or `blaze daemon start`) |
| `The daemon has no Anthropic key` / `no cloud model` | The service cannot find a key. | `blaze setup --replace-key` |
| `blaze: 'xyz' is not a command.` | A single word that is not a command was refused so it is not run as a task. | Use the suggested command, or describe the task in a sentence: `blaze "xyz the …"` |
| `Cannot find the Blaze background service (blaze-daemon)` | `blaze-daemon` is not beside `blaze`. | `brew reinstall blazeagent` |
| Tasks fail with an API error | Key rejected, out of credit, or no network. | Check the key at console.anthropic.com; `blaze setup --replace-key` |
| After `brew upgrade`, behaviour did not change | The old service is still running. | `blaze daemon restart` |
| `blaze` runs an old build | Another `blaze` earlier in `PATH` shadows Homebrew's. | `which -a blaze`; remove the other one |
| A Swift task is slow the first time | A cold `swift build` in the isolated copy. | Wait; later runs reuse the build |
| `Not applied: N files were changed after this run started` | You edited a file the change also touches, and applying would replace your version. | Save or revert your edit and run again, or `blaze approve --force` to replace it |
| `Refusing to load formula … from untrusted tap` | Homebrew 7 and later refuse formulae from a tap you have not trusted. | `brew install mikedan37/tools/blazeagent` (trusts that one formula), or `brew trust --formula mikedan37/tools/blazeagent` |
| `brew install` says an unsatisfied requirement failed | Blaze needs Apple Silicon and macOS 15 or later; Intel Macs and older macOS are not supported. | Nothing to fix on this Mac. Check with `uname -m` (must be `arm64`) and `sw_vers -productVersion` |
| `Planning failed: …` with an API message, or tasks stall | Anthropic returned an error (rate limit, overloaded, out of credit) or the network is down. Blaze does not retry the model call in a loop. | Read the message; check your usage and limits at console.anthropic.com; retry later. Details: `tail -50 ~/.blaze/logs/daemon.stderr.log` |
| A Swift package with `.package(path: "../X")` does not build in the copy | The dependency is outside the repository. | Blaze links relative path dependencies into the copy; if one is missing, run `swift build` in your own tree to confirm the path is right |
| `Anthropic rejected that key (HTTP 401). Nothing was saved.` | The key is wrong, revoked or from another account. | Create one at console.anthropic.com/settings/keys, then `blaze setup` |
| `Could not check the key with Anthropic …; saving it anyway` | `blaze setup` could not reach api.anthropic.com (offline, proxy). | Fine if you are offline now; run `blaze doctor` later. `blaze setup --skip-key-check` skips the check |
| `Scope violation: fileLimitExceeded … Changes discarded` | The change touched more files than your sentence allows (a vague request gets a low limit). | Say how wide you mean: "…in every .py file", "update all call sites", or name the files |
| `Steps completed but no source files changed` | The model's edit changed nothing (often because the code already does it). | Rephrase more specifically, or check the file; nothing was applied |
| `blaze status` / `ps` say the service is down at once | They report; they do not start it (commands that need it do). | `blaze daemon start` |
| `The running daemon does not speak the same protocol as this blaze` | The service was not restarted after an upgrade. | `blaze daemon restart` |
| `BlazeDB … Layout signature verification failed` in `~/.blaze/logs/daemon.stderr.log`, once per project after upgrading to 0.2.5 | The service probed an older agent-memory database with the new key before moving it to the per-user key. Expected, one time. | Nothing; the next line says how many records were moved |
| Agent memory (saved plans, history) is empty after deleting files in `~/.blaze` | `~/.blaze/db.key` was removed, so older databases could not be opened. Blaze backed them up (`.blaze/.agentkit.db.corrupted.*`) and started fresh. Your code is not affected. | Restore `db.key` from a backup if you have one; otherwise nothing is needed |

## Commands

```bash
blaze doctor                 # health: service, key, workspace
blaze daemon restart         # restart the service (after an upgrade)
blaze daemon uninstall       # remove the launchd job, keep ~/.blaze
tail -50 ~/.blaze/logs/daemon.stderr.log
```

## Start over

```bash
blaze daemon uninstall
brew uninstall blazeagent
rm -rf ~/.blaze            # also deletes your saved key and run history
brew install mikedan37/tools/blazeagent && blaze setup
```


## Undo

`blaze undo` discards a change that is still pending (before `blaze approve`). To reverse a change you already approved, run `blaze rollback`. `blaze run` starts from your working tree, including uncommitted changes, and only offers what the run changed.

## Where a bad edit came from

`~/.blaze/anchored.log` has one line per edit: `APPLIED attempt=1 …` is the normal case. `FALLBACK …` means the targeted edit could not be applied twice and the file was rewritten whole; read that diff carefully.
