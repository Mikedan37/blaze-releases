# Changelog

## 0.2.12
Fixes from an audit of 0.2.11. Read the first two lists: one is about your files, one about scripts that call Blaze.

**Blaze could lose your own work. These are fixed:**
- **`--direct` could destroy uncommitted work.** When the change went beyond the request, Blaze reset the whole repository, so uncommitted edits in every folder were lost. Now only the folder the run worked in is put back, and what is taken out of it is kept in `.blaze/snapshots/`. **On 0.2.11 or earlier, commit your work before you use `--direct`.**
- **`blaze rollback` deleted edits made after the approval.** It now moves them to `.blaze/snapshots/` and says where.
- With Git's `status.showUntrackedFiles=no`, a `--direct` run removed untracked files. They now count as uncommitted changes and stop the run. Blaze no longer uses `git stash`.
- When Git could not read the repository (broken developer tools, for example), Blaze took the folder for one without Git and edited your files directly. It now refuses to start.
- An edit made without the model could follow `..` or a link out of the copy and change your real files without approval. It now stays inside.
- A pending record in a repository someone else made could name any folder for deletion. Blaze now deletes only copies it made.

**Changes that can affect a script**
- **Exit codes:**
  - A run whose plan had no steps ended 0 with status `success`. It now ends 2 with status `failure`.
  - Without `--json`, a run that changed no file ended 1. It now ends 2, as it already did with `--json`.
  - A run ended by `blaze stop` ended 1. It now ends 130, like Ctrl+C. SIGTERM and a closed terminal do the same.
  - A run that hit the service's own time limit ended 1. It now ends 124.
  - With `--json` in a Git repository, an edit made without the model ended 0 or 4 and printed no JSON. It now ends 3 with the object, like every waiting change.
  - `blaze doctor --strict` now exits 1 when any check fails.
- **`status` for a waiting change** is now `awaiting_approval`. It was `failure`, even when the change was verified. The exit code is still 3.
- **`--json` prints exactly one line, one JSON object, on every ending,** refusals and errors included. New keys say separately what the checks found (`run_state`), whether a change waits (`approval`, `pending`) and whether it is in your files (`applied`). See [Run states](docs/RUN-STATES.md#the-json-object).
- **Three existing keys carry other values:** `workspace` is always your folder, not the copy. `evidence.reason_code` says `execution_failed` where it said `executor_error`. `evidence.failure_class` says `NO_RESULT` or `TIMEOUT_OR_HANG` when a run ended without a result; it said `TEST_FAILED`.
- **A waiting change is no longer replaced silently.** A second run in the same repository stops with exit code 2 and the reason `pending_exists`. With `--replace-pending` the earlier change is discarded when the new run has a change to save, and stays if it has none.
- **Two runs no longer work in one folder at the same time.** After 300 seconds of waiting the second stops with exit code 2. It used to go ahead.
- **`--planner-timeout-sec` works.** The default is 180 seconds without progress. It was 45 and had no effect.
- **At a terminal, a run ends with a question** (apply, diff, undo, later). `--auto` turns it off.
- **Isolated copies moved** from `/tmp/blaze-beam` to `~/.blaze/copies`. A change that 0.2.11 left waiting can still be approved or discarded.
- `--json` with `--adaptive` is refused. `blaze init` no longer writes a `./blaze` script.

**Reliability**
- **Correct steps are no longer undone.** 0.2.11 asked a small model to judge every step, and reverted edits that had compiled. A step now counts when it passed its own check, and a retry that succeeds counts too.
- **A step is sent the parts of the project it needs, chosen by name, instead of a list of everything.** The amount follows the step and no longer grows with the project.
- A step is told what related Swift files declare, wherever they are in the project. In a project without a package, declaring the same function in two files is caught and retried.
- **Blaze edits without the model only when that one edit is the whole request.** "Add import os and log every failed load" got the import and nothing else. A method, a guard, logging or validation is always written by the model: Blaze used to insert an empty function or a line that meant nothing.
- **The service no longer stops answering after about 120 runs.** It kept two files open for every run until it was restarted.
- A run suspended with Ctrl-Z for more than 30 seconds no longer loses its result.
- An answer that changes nothing is reported as no change. Generated Markdown files keep their code blocks.
- A replacement is made without the model only when that is the whole request. Before, two quoted strings anywhere in a request could be taken as the pair.

**What a result may be called**
- **A new test counts only when it was seen to run and pass.** An older test in the same file is not enough. Otherwise the result is `built` and names the test.
- A change that stops pytest from starting, or a program that exits in the middle of a test, is now `failed`.
- **A run in one folder of a repository is checked properly.** The checks looked for its files at the wrong path, so a correct change ended `failed` after repairs it did not need. A requested file with accents in its name ended `partial`.
- **The checks use your shell's tools and virtual environment.** A tool that cannot start makes the result `unverified`, is named, and starts no repair. Before, it counted as a failed build or test, and repairs were paid for.
- A request for documentation is checked for what it asked for. A file you only mention is no longer required to change.
- Skipped tests are no longer counted, and failing swift-testing tests are.

**Review safety**
- **`blaze diff` shows files the run created.** It shows exactly what `blaze approve` writes. At a terminal, control characters in names and changed lines are written out, so nothing in a file can hide a change from you.
- The question at the end of a run is about the change on the screen. If another run's change took its place meanwhile, your answer does nothing.
- **Outside Git, `blaze undo` puts your files back** as they were before the run. A folder that its repository ignores works the same way. If a run was cut short, files you changed or added after it are left alone unless you add `--include-later`.
- **`blaze stop` reaches a plan you approved while it runs** (`--confirm`, `--max-files`). It was answered as stopped and went on.
- Every file a run changed is listed, also one with accents in its name and one that Blaze had not saved.
- **Ctrl+C stops the run in every mode.** Outside Git and with `--direct` it used to leave the service editing.
- `blaze diff`, `approve` and `undo` find the waiting change from any folder of the repository.

**Terminal**
- **Progress is real.** The plan's steps, the checks and each numbered repair are shown as they happen. A pipe or a CI job gets plain lines. The old spinner followed the clock.
- One result block: the state and its evidence, the files, the first lines of the diff, the repairs, and where the change is. `--verbose` shows more, `--plain` turns the live display off.
- `blaze history` lists runs by state. `--last --details` shows one run in full, `--summary` counts them.

**Usage and cost**
- **Every run shows its time, model requests, tokens and estimated cost,** in the terminal and in `--json`.
- **`blaze usage` answers more:** today, the last seven days and in total, one project (`--project`), one run by phase and by model (`--last`), and what a verified change cost, failed runs included. It needs runs made with 0.2.12.
- Cached tokens are counted and priced. A model without a known price shows no cost instead of a wrong one.
- Requests that name no model use a local Ollama server only if you configured one. Before, short requests went there whether or not it existed.

**Install and upgrade**
- **`brew upgrade blazeagent && blaze daemon restart` works.** The service's launchd job named a file that the upgrade deleted. Starting or restarting now repairs the job, waits for the service to answer, and says why when it does not.
- The programs are signed with a Developer ID and notarized by Apple.
- The formula installs shell completions, and the command under a second name, `blazeagent`. The old completions were for a command named `agent`.
- `blaze doctor` names another program called `blaze` that comes first on your PATH.
- `blaze doctor` lists the tools the checks would use. It no longer prints a reliability figure, which never included runs.
- A repository without a commit gets a clear message. `blaze daemon uninstall` works when the job file is already gone.

**Security**
- A hidden command that opened a network port without a password is no longer in release builds.
- The service no longer reads a dotenv file unless `BLAZE_DOTENV` names one, and uses the key saved by `blaze setup`.
- Isolated copies are readable only by you. Blaze's logs are capped at 5 MB.
- [SECURITY.md](SECURITY.md) now lists what runs on your Mac before you see a change, and what is stored in plain text. It said that a copied `.blaze` folder was unreadable. That was wrong: only the databases in it are encrypted.

## 0.2.11
Found by using 0.2.10 on real projects (a sort script, Two Sum with tests, a multi-file macOS system monitor).
- **A request that changed nothing is no longer reported as done.** The model-free engine could match no target, or apply a transformation with no effect, and the run ended with "build passed" and "nothing changed". A model-free edit is now final only if it changed a file and the checks do not contradict it; otherwise the request goes on to the model, which is checked and repaired the same way. `blaze "<request>"` outside Git now goes through `blaze run`, so it gets the same checks (it printed its own "build pass" before).
- **Programs that are not packages are checked.** A script, a folder of files with `main.swift`, or a `Sources`/`Tests` layout is compiled with `swiftc`, run for a few seconds in a sandbox when that is safe, and its own test program or XCTest files run. An Xcode project is only built, with `xcodebuild` for one scheme; its tests are not run. (Corrected with 0.2.12: this entry said that they were.) A program that starts processes, uses the network or deletes files is compiled but not run, and the result says so. See [RUN-STATES.md](docs/RUN-STATES.md).
- **Change reporting is accurate outside Git.** A file that already existed was reported as created, paths lacked their folder, and "no Python file changed" appeared in Swift projects. The folder is now compared with a snapshot taken before the run.
- **Honest wording.** Unchecked requirements are no longer shown with a check mark, "Looks good" appears only for verified results, `blaze diff`/`approve` is not suggested for changes already in your folder, "Deterministic steps done" is not printed when none ran, and "Architecture: 0%" is gone.
- **A request that names a failing existing test is judged by that test.** Fixing the one failing check of 42 is now `verified` at 42/42 and `failed` at 41/42.
- **Direct daemon clients cannot edit a Git repository in place by accident.** The daemon refuses an unmarked execute request there (`direct_edit_requires_opt_in`); a client opts in with `directEdit: true`. See [IPC](docs/IPC.md#editing-a-repository-in-place).
- Generated text files end with a newline; a duplicate declaration across files and a "cannot find in scope" error get specific repair hints; a failing-check summary line is no longer counted as a second failing check.

## 0.2.10
- `blaze ps` lists a task while its result is being checked, and `blaze stop` ends the checks (a stopped check is reported as `unverified`, never as a pass). A `unittest` run that executes no tests is no longer counted as a pass.

## 0.2.9
- **A result is called "Verified" only when checks say so.** 0.2.8 printed "Done" and "build ✔" for any run whose edits were applied, with the build flag written in by the code itself. Nothing had compiled the result or run a test: a change whose new tests crashed was reported as finished (1 of 10 runs of the demo request; see [RUN-STATES.md](docs/RUN-STATES.md)). The daemon now checks the result before it answers: the build (test code included), the tests that cover the change (targeted, never the whole suite), and the asks in the request (new tests, a named file, documentation) against the diff. Five states, one success: `verified`, `built`, `partial`, `failed`, `unverified`. Anything but `verified` exits 4; `--json` carries `run_state` and `checks`; `blaze approve` warns when the state was not `verified`.
- **Bounded repair.** A build error, failing test or missing ask goes back to the planner, at most twice (`BLAZE_REPAIR_ATTEMPTS`), within a time budget (`BLAZE_DAEMON_VERIFY_BUDGET`, default 300 s).
- **One answer for every client.** The checks run in the daemon and travel in the plan response (`verification`, a tail field older clients ignore), so `blaze run`, `blaze edit` and direct daemon clients report the same state. The daemon client dropped every response field after the sixth; it now reads the shared format.
- **Requests with several parts work.** "...and add tests" was split into separate `--direct` sub-runs that lost what "it" meant and failed on the second step: none of 10 Python, JavaScript and docs trials produced a result on 0.2.8. They run as one request now. The scope audit lets a request create the files it names or implies.
- **A rename that broke the tests is no longer a "100% direct edit".** Model-free edits were checked with `swift build`, which never compiles test targets (3 of 3 trials on 0.2.8).
- **Existing tests are not deleted to make new ones pass,** and a documentation file must say something.
- `blaze doctor` no longer scans millions of files in a folder that is not a project; it stops after a bound and says so. `blaze watch` sees a run in its isolated copy. `blaze edit` says it changes your working tree directly (reverse with `blaze rollback`). `blaze demo` is hidden (use `blaze doctor`).
- The Homebrew formula loads under Rosetta (it failed with "formula requires at least a URL"); an Intel terminal now gets the real reason.

## 0.2.8
- **A change Blaze makes without the model is now checked by the real build.** For requests it can do directly (for example "Add a property port of type Int to Settings"), a failed `swift build` used to be hidden behind a syntax-only check and reported as passing. A failing build is no longer reported as verified; the request falls through to the model.

## 0.2.7
- **`blaze stop` now stops a running `blaze run`, and `blaze ps` and `blaze tasks` list it.** `stop` used to say "No active tasks" while a run was working, and when a task was listed it still ran to the end. Two causes: a run in a git repository works in an isolated copy, so the project folder never matched it; and the service's timeout wrapper did not pass a cancellation on to the work. A stopped run now ends within a couple of seconds with "Stopped. Nothing was applied." and leaves no pending change. Ctrl+C in the terminal running it still cancels too.
- `blaze ps` and `blaze tasks list` crashed as soon as there was a task to show (a formatting bug no one had hit because nothing could be listed). Fixed.

## 0.2.6
Found by testing every public command in an isolated install.
- **`blaze preview` no longer changes your files.** It asked the service to execute the plan while printing "no changes made". It now asks for a plan only.
- **Python and JavaScript requests that mention a function no longer hit a Swift-only tool.** "Add a docstring to the function a() in a.py" matched the add-a-method pattern: nothing was written to the Python file, the step was marked done and the run ended with "no source files changed" (in a JavaScript file it would have inserted a Swift method). The method, import, let-to-var and format tools now apply to `.swift` files only, and a tool that returns the file unchanged no longer counts as a finished step.
- **`blaze setup` checks the key with Anthropic before saving it.** A well-formed but wrong key used to be saved and reported as "Ready"; the first task then failed. A rejected key is not saved; `--skip-key-check` is for offline use.
- **Ctrl+C cancels an isolated run** and discards its copy. It used to detach and leave the service finishing into a copy nobody could approve.
- **The scope audit understands "every m*.py file" / "each module"** instead of capping the change at three files and discarding the work.
- `blaze usage` shows the service's real totals (it read files nothing wrote and told you to set a variable the service ignores).
- `blaze status`, `ps`, `tasks`, `stop` and `resume` answer at once when the service is down instead of waiting 20 s to start it. `blaze run ""` is refused before any work. A mistyped command gets a suggestion only when it is plausible (`blaze deploy` no longer suggests `replay`).
- `blaze --help` is organised by workflow (Getting started, Coding tasks, Reviewing changes, Running tasks, Service and usage, Advanced); internal harness commands are hidden but still work.
- `blaze fix` keeps its records and checkouts under `$HOME`'s `.blaze`, like everything else, instead of the account's home.

## 0.2.5
- **Local databases are encrypted with a per-user key.** The agent-memory database (and the consent store) in each project's `.blaze/` folder used one password compiled into every build, so anyone with the binary could open a copied database. They now use a random key generated on first use and kept in `~/.blaze/db.key` (mode `0600`). Existing databases are moved to the new key the first time they are opened: every record is copied (ids preserved) into a new database, verified from disk, and swapped in; if anything fails the original stays in place and keeps working, and a crash during the swap is repaired on the next open. You may see a few `BlazeDB` "signature verification" lines in the service log once per database during that first open; they are the expected probe of the old key.
- Documentation: new pages for the architecture, IPC and BlazeBinary format, frameworks, planner and performance evidence; the README now has usage examples and a FAQ.

## 0.2.4
- **Every edit in a git repository now waits for `blaze approve`.** The model-free editing engine used to change your folder directly when you ran `blaze "task"`, and an explicit `blaze run` of a model-free edit finished inside the isolated copy and left nothing to approve (the edit was lost). Both now go through isolation and approval. Outside git the engine still edits in place.
- **Your uncommitted changes are respected.** The isolated copy starts from your working tree, not only your last commit; only what the run changes is offered, and `blaze approve` refuses to overwrite a file you edited after the run started (`--force` overrides).
- The daemon client now says "restart the daemon" when it receives a reply in a shape it does not recognise (a daemon left running across an upgrade), and shows the daemon's own message when it refuses a request, instead of "AgentDaemon is not available".
- Repair no longer skips the real fix attempt for common compile errors in favour of a refactor tool that could not run, and the planner is no longer told about that tool.
- Hardware (USB board) discovery, tools and fast path are off unless the service runs with `BLAZE_HARDWARE=1`; before, the service listed USB devices every two seconds and opened any it recognised.
- `blaze conv` (experimental) is hidden from `--help`, uses the current model id, reports HTTP errors instead of silently falling back, and uses an OpenAI-compatible host only with `BLAZE_ALLOW_OPENAI=1`.
- **Secrets stay out of the isolated copy.** Untracked files that look like secrets (dotenv files, keys, certificates, `id_*`, anything under `.git` or `.ssh`) and untracked files over 10 MB are not copied in, and Blaze says which. Ignored files were never copied.
- **The model's file-reading tool refuses secret files**, the same rule that already stopped it writing them. `blaze fix` could previously be asked to read an untracked dotenv file in its checkout.
- `SECURITY.md` now states what the model receives, what is enforced while Blaze runs, and what the post-run scope audit does and does not do (it is a check on the result, not a sandbox).
- The release script can sign with a Developer ID and notarize (opt in); `PROVENANCE.txt` records how, and the SHA-256 of each shipped binary.

## 0.2.3
- **`blaze run` works from any folder inside a git repository.** Blaze finds the repository root, isolates the whole repository, and does the work in the same subfolder of the copy; `blaze approve` and `blaze rollback` map changes back by repository-relative path. Before, only a folder with its own `.git` was isolated and a subfolder was edited in place.
- Rollback snapshots restore correctly when the project path goes through a symlink (for example `/tmp`).
- The Homebrew service name `blaze-daemon` is recognised by the "don't start a second daemon" check.
- Interactive `blaze setup` is covered by a test that drives a real terminal: the key is not echoed, a wrong key saves nothing, the file is mode 0600.
- Each archive now includes `THIRD_PARTY_NOTICES.txt` (license and NOTICE text of the Apache-2.0 and MIT packages Blaze is built with).
- `blaze` runs the installed (Homebrew) build everywhere except inside Blaze's own development checkouts, so a development build cannot shadow the release on the developer's machine.
- Failed anchored edits are covered by tests: a miss is retried once with the reason, a batch with one bad anchor changes nothing, an empty edit list counts as a failure, and a whole-file rewrite is labelled.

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
