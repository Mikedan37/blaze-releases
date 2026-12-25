# Run states: what `blaze run` may call a result

A result is described by checks, never by the model's own account of its work. This page describes release 0.2.12.

**On this page:** [the states](#the-five-states) · [the exact rule](#the-exact-rule) · [languages](#what-is-checked-by-language) · [tools](#where-the-checks-find-their-tools) · [repairs](#repairs) · [exit codes and JSON](#how-a-run-ends) · [waiting changes](#one-waiting-change-per-repository) · [taking a change back](#taking-a-change-back) · [terminal output](#what-the-terminal-shows)

## The five states

| State | Meaning |
|---|---|
| `verified` | No check failed, everything the request asked for is in the change, and tests that speak for the change ran and passed. |
| `built` | It compiles, or tests passed, but no test speaks for the new behaviour. |
| `partial` | Something the request asked for is missing from the change, or an existing test was removed. |
| `failed` | The build failed, or a test failed or crashed. |
| `unverified` | The checks could not decide: none applies, a tool could not start, or tests that were asked for did not run. |

Only `verified` is a success. It means that these checks passed, not that the change is correct.

## The exact rule

The first line that applies decides:

1. **`failed`**: the build failed, a test failed or crashed, or a standalone Swift program crashed at start.
2. **`unverified`**: a check needed a tool that could not start.
3. **`unverified`**: the change cannot be measured, and neither the build nor the tests passed.
4. **`partial`**: an ask of the request is not met (new tests, a named file, documentation), or an existing test was removed.
5. **`unverified`**: the request asked for tests, and no test ran.
6. **Tests ran and passed**: `verified` when they speak for the change, otherwise `built`.
7. **`built`**: the build passed and no test ran.
8. **`unverified`**: anything else.

Passing tests **speak for the change** when one of these holds:

- A test from a test file that this run added or changed was **seen to run and pass** in the test runner's own output. The file name alone is not enough.
- The run changed neither code nor test files.
- The request makes the existing tests the judge: it asks to rename, refactor, reformat, reorganise, restructure, extract, move, simplify, clean up, deprecate or migrate, or to fix a failing test.
- A standalone Swift program printed its own passing checks, and the run changed a Swift file.

When a changed test file was not seen to run, the result names the file and the reason. A build step can be skipped (nothing to compile, or it ran out of time) in a `verified` result, as long as the tests ran.

### With and without existing tests

| Request | Tests that cover the changed code exist | No such tests |
|---|---|---|
| "Add X **and a test for it**" | `verified` when the new test runs and passes | the same |
| "Add X" | `built`, unless the model adds a test on its own | `built`, unless the model adds a test on its own |
| "Rename X", "Refactor X" | `verified` when they pass | `built` |
| "Fix the failing test Y" | `verified` when it passes | not applicable |

A change to documentation or configuration alone ends `built` in a Swift project, and `unverified` in a Python or JavaScript one, where there is nothing to compile or run.

### What counts as asked for

Asks are read from the wording of your request, and only where the wording is clear. Everything else is left to the build and the tests.

- **New tests**: "add tests", "and a test for it". Met when the change adds at least one test.
- **A named file**: "add a divide function to calc.py", "create notes.md". The file must be in the change. A file you only mention, or one you say to leave alone, is never required.
- **Documentation**: a README, doc comments, build, run, usage or installation instructions, or a named section. Instructions must be there in a usable form: build instructions need a build command in a code block or code span.

## What is checked, by language

Blaze treats the folder you run it in as one kind of project: the first match from the top.

| Project | Recognised by | Build check | Tests that run | Best result |
|---|---|---|---|---|
| Swift package | `Package.swift` | `swift build --build-tests` | `swift test --filter`: test classes in changed test files, and those that mention a type declared in a changed file | `verified` |
| Xcode project | `.xcodeproj`, `.xcworkspace` | `xcodebuild` for macOS, when there is one scheme or one named like the project | none | `built` |
| JavaScript | `package.json` | `node --check` on changed files | `node --test` on test files that use `node:test` | `verified` |
| Python | `pyproject.toml`, `setup.py`, `requirements.txt`, `pytest.ini` or a `tests` folder | `py_compile` on changed files | pytest on changed test files, and those that import a changed module; unittest when pytest is not installed and the tests are written for unittest | `verified` |
| Swift without a package | `.swift` files | `swiftc -typecheck` | the program's own test file, or XCTest files in a temporary package | `verified` |
| Python or JavaScript files alone | `.py`, `.js` or `.mjs` files in the folder | as above | as above | `verified` |
| Anything else | | none | none | `unverified` |

- **Not checked at all:** TypeScript, Go, Rust, C and C++, Java, Kotlin, Ruby, shell, HTML and everything else not listed. In a JavaScript project, TypeScript files are skipped, and so are tests written for Jest, Vitest or Mocha.
- **Only covering tests run,** never the whole suite. A filter that matches nothing is "no tests ran", never a pass. Skipped tests are not counted.
- **Several packages in one repository:** run Blaze in the folder of the one you are changing.
- **Swift without a package:** the program is also compiled and started for up to 4 seconds in a sandbox with no network and no writes outside a temporary folder. A program whose source starts processes, uses the network or deletes files is compiled and not started, and the result says so. Starting without a crash never makes a result `verified`.
- **While it edits,** Blaze also checks each file's syntax (Swift, Python, JavaScript, shell, JSON). That catches broken files early and does not count towards `verified`.

## Where the checks find their tools

The checks run in the background service, but they use your shell's tools. Each run records your `PATH` and `VIRTUAL_ENV`. A tool is looked for there first, then on the service's own `PATH` (`/usr/local/bin:/usr/bin:/bin:/opt/homebrew/bin`). `blaze doctor` shows what a run from this shell would find.

- **A tool that cannot start never counts as a failure.** That covers a tool that is not found, one that cannot be executed, and Apple's placeholders when the developer tools are missing. The check did not run, the result is `unverified`, the tool is named, and no repair starts.
- **pytest** must be importable by the first `python3` found. If it is not, and your tests need it, they do not run.
- **XCTest** comes with Xcode. With only the Command Line Tools, a package whose tests import XCTest is built without them and ends `unverified`.
- **The copy's sources come first** on `PYTHONPATH`, so an editable install cannot make the tests import your unchanged files.
- **The copy has no ignored files.** A test that needs `node_modules` or another ignored folder fails there, and that counts as a failed test.

## Repairs

When the result is `failed` or `partial`, the findings go back to the model, at most twice. Each repair is checked again from scratch. A repair that changes nothing usable ends the attempts. All checks and repairs of a run share about 300 seconds, and no repair starts with less than 90 seconds left. Repairs cost model requests and are counted in the run's usage.

The result lists every attempt: what was found, and whether the check after it passed.

Separately, each step of the plan is compiled or syntax-checked as it is written, and is retried when that fails. Those retries are part of the edit, not of this limit: see [The planner](PLANNER.md#two-repair-loops).

Two settings change the limits: `BLAZE_REPAIR_ATTEMPTS` (default 2) and `BLAZE_DAEMON_VERIFY_BUDGET` (default 300 seconds). The service reads them from its own environment, so setting them in your shell for one run has no effect on it.

## How a run ends

Three facts are reported separately. None stands in for another.

| Fact | JSON key | Values |
|---|---|---|
| Verification | `run_state` | `verified`, `built`, `partial`, `failed`, `unverified`, or `null` when nothing was checked |
| Approval | `approval` | `pending`: a change waits for `blaze approve` or `blaze undo`. `not_required`: it was made in place. `none`: there is no change |
| Application | `applied` | `true` when the change is in your files |

### Exit codes

A waiting change is the one ending whose code depends on `--json`.

| Ending | With `--json` | Without `--json` |
|---|---|---|
| A change waits for approval, `verified` | 3 | 0 |
| A change waits for approval, any other state | 3 | 4 |
| A change made in place, `verified` | 0 | 0 |
| A change made in place, any other state | 4 | 4 |
| Nothing changed | 2 | 2 |
| Refused: an earlier change still waits, another run is still working in the folder, `--max-files` exceeded, `--json` without `--auto` or with `--adaptive` | 2 | 2 |
| Refused: the folder does not exist, the repository has no commit, `--direct` with uncommitted changes, a request that is refused or too broad to act on | 1 | 1 |
| An error ended the run without a result | 1 | 1 |
| No progress within the planner limit, or the service's own time limit | 124 | 124 |
| Cancelled: Ctrl+C, SIGTERM, a closed terminal or `blaze stop` | 130 | 130 |
| Arguments that cannot be parsed | 64 | 64 |
| You answered no at the `--confirm` question | not possible | 0 |

Two codes differ from 0.2.11: a plan with no steps ended 0 and now ends 2, and without `--json` a run that changed no file ended 1 and now ends 2. The [changelog](../CHANGELOG.md#0212) lists every change that can affect a script.

### The JSON object

`blaze run --auto --json "..."` prints exactly one line on standard output, on every ending. Standard error is empty unless you add `--debug`.

A recorded run of the README's quickstart request (exit code 3), printed over several lines here, with the user's folder shortened:

```json
{
  "applied": false,
  "approval": "pending",
  "checks": {
    "build": {"detail": "", "status": "passed"},
    "changedFiles": ["calc.py", "test_calc.py"],
    "outcome": "verified",
    "repairAttempts": 0,
    "requirements": [
      {
        "evidence": "1 test added in test_calc.py",
        "kind": "new_tests",
        "met": true,
        "text": "new tests"
      },
      {"evidence": "calc.py modified", "kind": "file", "met": true, "text": "calc.py"}
    ],
    "seconds": 2.77,
    "tests": {"count": 2, "detail": "", "status": "passed", "targets": ["test_calc.py"]}
  },
  "duration_ms": 11279,
  "evidence": {
    "blast_radius": 2,
    "decision": "execute",
    "failure_class": null,
    "reason_code": "awaiting_approval"
  },
  "exit_code": 3,
  "files": [
    {"added": 5, "change": "modified", "path": "calc.py", "removed": 0},
    {"added": 4, "change": "modified", "path": "test_calc.py", "removed": 1}
  ],
  "goal": "Add a subtract function to calc.py and a test for it",
  "pending": true,
  "pending_copy": "/Users/you/.blaze/copies/calc-demo-f4858de3d7172210/run-13724e17",
  "phases": [
    {"ms": 1268, "name": "analyze"},
    {"ms": 2581, "name": "plan"},
    {"ms": 3956, "name": "edit"},
    {"ms": 2969, "name": "check"}
  ],
  "repairs": 0,
  "run_id": "1580C4D9-700B-4483-8C50-B99486621155",
  "run_state": "verified",
  "status": "awaiting_approval",
  "summary": "Verified. Build passed. 2 tests passed (test_calc.py). Not applied yet: blaze diff shows the change, blaze approve applies it, blaze undo discards it.",
  "undo": "blaze undo",
  "usage": {
    "cache_read_tokens": 2641,
    "cache_write_tokens": 0,
    "estimated_cost_usd": 0.0103841,
    "failed_requests": 0,
    "input_tokens": 1855,
    "output_tokens": 641,
    "requests": 3
  },
  "verification": {"attempts": 1, "duration_ms": 2766, "passed": true},
  "version": "0.2.12",
  "workspace": "/Users/you/calc-demo"
}
```

| `status` | Meaning |
|---|---|
| `success` | The change is applied and verified. |
| `awaiting_approval` | A change was saved for review and nothing was applied. Read `run_state` for what the checks found. |
| `failure` | Applied but not verified, nothing changed, an error, the planner limit, or cancelled. |
| `rejected` | Refused before any work. |

**Always present:** `status`, `summary`, `goal`, `workspace`, `run_state`, `verification` (`passed`, `attempts`, `duration_ms`), `evidence` (`decision`, `blast_radius`, `reason_code`, `failure_class`), `approval`, `pending`, `pending_copy`, `applied`, `undo`, `exit_code`, `files` (each with `path` from `workspace`, `change`, `added`, `removed`), `run_id`, `version`, `duration_ms`, `repairs`.

**Sometimes present:** `checks`, when something was checked. `usage` and `phases`, when the service reported the whole run. They are left out with `--confirm` or `--max-files`.

An unknown value is `null`, never zero. `change` is `created`, `modified` or `deleted`. `undo` is `"blaze undo"` when that command can take the change back, otherwise `null`. `verification.passed` is `true` only for `verified`.

### Reason codes

`evidence.reason_code` names the ending.

| Code | Ending |
|---|---|
| `verified` | The change is in your files and verified. |
| `not_verified_built`, `not_verified_partial`, `not_verified_failed`, `not_verified_unverified` | The change is in your files and not verified. |
| `awaiting_approval` | A change waits for approval, whatever its state. |
| `no_changes` | The run changed no file, or the plan had no steps. |
| `pending_exists` | An earlier change still waits. |
| `rejected_busy` | Another run was still working in the folder after the wait. |
| `explicit_intent_required`, `max_files_exceeded`, `rejected_usage`, `rejected_workspace`, `rejected_no_commit`, `rejected_uncommitted_changes`, `rejected_validation`, `rejected_broad_goal`, `rejected_adaptive_json`, `rejected_declined` | Other refusals. |
| `daemon_unavailable`, `planner_error`, `plan_decode_failed`, `plan_encode_error`, `execution_failed`, `error_copy_failed`, `error_scope_violation`, `error_protocol_mismatch`, `error_pending_not_saved`, `error_pending_conflict`, `error_unexpected` | Errors. |
| `planner_timeout` | No progress within the limit. |
| `cancelled` | Ctrl+C, SIGTERM, a closed terminal or `blaze stop`. |

### The planner limit

`--planner-timeout-sec N` (default 180, 0 turns it off) stops a run when the service reports no progress for N seconds while it plans and edits. Time spent in builds and tests is not counted.

## One waiting change per repository

A repository holds at most one waiting change. `blaze diff`, `blaze approve` and `blaze undo` find it from any folder of the repository. Starting a run while one waits:

- **At a terminal,** Blaze shows the earlier request, its state and age, and asks whether to keep it and stop, or replace it. Enter keeps it.
- **Everywhere else,** and with `--auto` or `--json`, the run stops with the reason `pending_exists` and exit code 2.
- **With `--replace-pending`,** the run starts. The earlier change is discarded when the new run has a change of its own to save. If it ends without one, the earlier change still waits, and the ending says so.

`blaze approve` refuses when you edited one of the same files after the run started. `--force` replaces your version.

Two runs in one repository do not work at the same time. The second waits up to 300 seconds (`BLAZE_RUN_LOCK_WAIT`), then stops with `rejected_busy`.

## Taking a change back

| Where the change is | Command | What it does |
|---|---|---|
| Waiting in the isolated copy | `blaze undo` | Discards the copy. Your files were never changed. |
| Applied with `blaze approve` | `blaze rollback` | Puts the files back as they were before the approval. What it replaces, your later edits included, is moved to `.blaze/snapshots/<run>-undone/`. |
| Made in place, outside Git | `blaze undo` | Puts back the files the last run changed or deleted, and removes the files it created. |
| Made in place with `--direct` in a Git repository | Git | The run started from a clean folder: `git status` and `git restore`. |

With `--direct`, a change that goes beyond the request is taken out again: only in the folder the run worked in, and what it had written is kept in `.blaze/snapshots/<run>-undone/`.

**Outside Git,** and in a folder that its repository ignores, Blaze copies the folder's files to `.blaze/undo/` before the run changes anything.

- **Not saved:** files over 10 MB, more than 200 MB in all, symbolic links, more than 5,000 files, and folders named `target`, `Pods`, `venv`, `.venv`, `DerivedData`, `node_modules` or `.swiftpm`. Blaze names the files over these limits before the run starts. If the run changes a file that was not saved, the result lists it and says that `blaze undo` cannot bring it back.
- **`blaze undo` deletes nothing.** A file it replaces or removes is moved to `.blaze/undo/<run>/undone/`.
- **A run that was cut short** left no list of its changes, so `blaze undo` compares the whole folder with the saved copy. Files that were changed, or moved into the folder, after the run ended may be your own work: at a terminal it asks about them, elsewhere it leaves them and names them. `blaze undo --include-later` puts them back too.
- Run `blaze undo` in the folder where you started the run. It is refused while a run is still working there.

**Ctrl+C** stops the run in every mode, also while the copy is still being made. In a Git repository the copy is discarded. In place, the ending says how many files were already changed and how to put them back.

## What the terminal shows

At a terminal one block is redrawn in place: the request, the plan's steps, the checks, any repair, and the model request at work with the usage so far. Every mark comes from something that happened. A step is done when it was written and passed its own check, not when the model replied.

```text
  blaze  Give the config parser a tagline, with a test      isolated copy  0:27
  ✔ Analyze    5 files in scope
  ✔ Plan       2 steps
  ✔ 1 edit     Sources/ConfigKit/ConfigParser.swift                       +6 -1
  ✔ 2 create   Tests/ConfigKitTests/TaglineTests.swift                   +12 -0
  ✔ Build      passed                                                      6.2s
  ⠹ Test
    3 requests  11.6k in / 1.2k out  est. $0.05
  Ctrl+C cancels and discards the copy
```

The end is one block. This one failed after two repairs:

```text
  ✖ Failed verification  build passed
    ✖ tests failed: testHours: XCTAssertEqual failed: ("1h") is not equal to ("1h 0m")
  ✔ Analyze  ✔ Plan  ✔ 1 step  ✖ Repair 1 of 2  ✖ Repair 2 of 2  ✔ Build 3.0s  ✖ Test 2.2s

  1 file modified  +2 -1
    ~ Sources/Uptime/Uptime.swift  +2 -1

  Sources/Uptime/Uptime.swift
     2   public func uptime(_ seconds: Int) -> String {
     3 -     return "\(seconds) s"
     3 +     let hours = seconds / 3600
     4 +     return hours > 0 ? "\(hours)h" : "\(seconds / 60)m"

  2 repairs
    ✖ attempt 1: tests: testHours: XCTAssertEqual failed: ("60m") is not equal to ("1h 0m")
    ✖ attempt 2: tests: testHours: XCTAssertEqual failed: ("1h") is not equal to ("1h 0m")

  36.6s  4 model requests  9.2k tokens in, 750 out  est. cost $0.04
  The change waits in an isolated copy. Your files are not changed.
  It is not verified: look at the diff before you approve it.

  blaze approve  apply the change
  blaze undo     discard it
  blaze diff     see the full diff
```

*Both samples were printed by Blaze's own display tests with a stand-in service. The layout is exact. The times, token counts and costs are sample values, not measurements.*

| Output | When |
|---|---|
| Live block | Standard output is a terminal. `NO_COLOR` removes the colour. |
| Plain lines | Standard output is not a terminal, or `--plain`, `TERM=dumb`, or a CI job. One line per change of state, no colour codes, and a sign of life after 30 quiet seconds. |
| Raw events | `--debug` |
| Nothing but the object | `--json` |

A run that leaves a change waiting and ends at a terminal then asks: `[a] apply  [d] diff  [u] undo  [Enter] decide later`. A change that is not verified needs the whole word `apply`. Your answer does not change the exit code. The question is not asked with `--auto` or `--json`, or in a CI job.

`--verbose` adds time by phase, usage by phase and by model, what each check said, and the repairs. `blaze history --last --details` prints the same later. A run with `--confirm` or `--max-files` shows `n/a` for requests, tokens and cost.

## Where the state is recorded

- **The result** in the terminal, and `run_state` in the JSON object.
- **`.blaze/operations.jsonl`** in the folder you started the run in: one final line per run with its state, reason, duration and usage. `blaze history` reads it. `blaze history --summary` counts runs by state and shows times. Nothing is sent anywhere.
- **`.blaze/pending.json`** at the repository root, while a change waits.

## Model-free edits

Blaze can make some Swift edits without a model, such as a rename or an added import. It does so only when that one edit is the whole request. The edit is final only if it changed a file and the checks do not contradict it. Otherwise the request goes to the model.

## What is not checked

Behaviour that no test covers. A change can be `verified` and still be wrong where nothing tests it, or where the model's own test expects the wrong thing.
