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
brew install blazeagent && blaze setup
```

| `Not applied: N files were changed after this run started` | You edited a file the change also touches, and applying would replace your version. | Save or revert your edit and run again, or `blaze approve --force` to replace it |
| `The running daemon does not speak the same protocol as this blaze` | The service was not restarted after an upgrade. | `blaze daemon restart` |

## Undo

`blaze undo` discards a change that is still pending (before `blaze approve`). To reverse a change you already approved, run `blaze rollback`. `blaze run` starts from your working tree, including uncommitted changes, and only offers what the run changed.

## Where a bad edit came from

`~/.blaze/anchored.log` has one line per edit: `APPLIED attempt=1 …` is the normal case. `FALLBACK …` means the targeted edit could not be applied twice and the file was rewritten whole; read that diff carefully.
