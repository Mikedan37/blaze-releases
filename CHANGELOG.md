# Changelog

## 0.2.2
- `blaze setup`: one command to save your key (hidden prompt, or `--key-stdin`), install and start the background service, and confirm the cloud model is on. Safe to run again.
- `blaze daemon uninstall` removes the launchd job (keeps `~/.blaze`).
- `blaze help`, `blaze version`, `blaze --help` and `blaze --version` never start a task. A single unknown word such as `blaze doctr` is refused with a suggestion instead of being sent to the model as a task; a sentence is still a task.
- The credentials file accepts `anthropic_api_key=` and `ANTHROPIC_API_KEY=`. In 0.2.1 only the second spelling reached the service, so the first, which the 0.2.1 README recommended, left the cloud model off.
- Blaze state (`~/.blaze`, the launchd job) follows `$HOME`, so an install can be tried in a scratch home. `BLAZE_DAEMON_LABEL` names a separate launchd job for such a trial.
- The CLI finds the Homebrew-installed `blaze-daemon` when it starts the service itself.
- Anchored edits retry once, telling the model why the first attempt failed, before any whole-file rewrite. A rewrite is labelled in the result.
- `blaze run` keeps Blaze's `.blaze/` state out of your repository's `git status` from the first run, and says when it edits in place (a subfolder of a repository).
- `blaze doctor` answers at once when no service is running (it used to wait 20 s) and warns when the running service is not the installed one, which is the state after `brew upgrade`.
- Top-level help names `blaze setup` and points to these docs instead of a private path.
- `PROVENANCE.txt` also records the toolchain; every component commit in a release is on a remote.

## 0.2.1
- Fixes the Homebrew install: no `post_install` step (it cannot write launchd files from Homebrew's sandbox).
- Change summaries for a package nested in a git repository list only what changed.
- `blaze --version` prints `blaze <version> (<commit>) built <date>`.

## 0.2.0 (superseded by 0.2.1)
- Anchored edits by default: a one-line change no longer rewrites unrelated lines.
- Isolated copies link relative `.package(path:)` dependencies so Swift packages with local dependencies build.
- Fewer pre-model steps; edit context no longer builds a dependency graph it does not use.
- Language-aware generation and checks (Python, JavaScript, shell, JSON, Swift, text).
- Radar sync is opt-in (`--radar` or `BLAZE_RADAR_SYNC=1`).
