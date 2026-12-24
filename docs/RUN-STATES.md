# Run states: what `blaze run` may call a result

A result is described by checks, never by the model's own account of its work.

| State | Meaning | Exit code | `--json` `status` |
|---|---|---|---|
| `verified` | The build passes (test code included), every explicit ask in the request is present in the change (new tests, a named file, documentation), and tests that cover the change ran and passed. | 0 | `success` |
| `built` | It compiles. Nothing exercised the behaviour: no test covers the changed files, or none was asked for and none exists. | 4 | `failure`, reason `not_verified_built` |
| `partial` | It compiles, but an explicit ask is missing from the change (for example "and add tests" and no test function was added). | 4 | `failure`, reason `not_verified_partial` |
| `failed` | The build fails, or a test failed or crashed. | 4 | `failure`, reason `not_verified_failed` |
| `unverified` | No check applies (no build system, not a git repository), the checks could not finish, or tests were asked for but none could run. | 4 | `failure`, reason `not_verified_unverified` |

Exit code 1 is a failed run (nothing usable was produced), 2 is "no change needed" or a rejection, 3 is the machine-mode "awaiting approval" report. Only `verified` is a success.

The change is applied to an isolated copy in every state. `blaze diff` shows it, `blaze approve` applies it (it prints a warning when the state was not `verified`), `blaze undo` discards it.

## Where the state is recorded

- Terminal: the first line of the result, then one line per check.
- `blaze run --json`: `run_state` and a `checks` object (`build`, `tests`, `requirements`, `repairAttempts`, `seconds`).
- `.blaze/pending.json` (the pending approval): `state` and `stateDetail`, read by `blaze approve` and `blaze diff`.

## What is checked

1. **Build.** Swift package: `swift build --build-tests` (a test that does not compile is a failure). Swift without a package (a script, a folder of files with `main.swift`, a `Sources`/`Tests` layout): `swiftc -typecheck` over the non-test files. Xcode project: `xcodebuild` for the one scheme (or the project-named scheme) on the macOS destination. Python: `py_compile` of the changed files. JavaScript: `node --check` of the changed files. Other: skipped, and the state cannot be `verified`.
2. **Tests, targeted.** Only tests that cover the change run: the test classes or files the change touched, plus tests that name a type or module declared in a changed file. Never the whole suite after a small edit. Swift: `swift test --filter`. Python: pytest (or unittest) on the chosen files. JavaScript: `node --test` on files that use `node:test`. A filter that matches nothing is "no tests ran", never a pass.
3. **Asks in the request**, from its wording and checked against the diff: new tests (a test function must be added, not just a test file touched), a file named to be created or changed, documentation (a documentation file or doc comments).
4. **Repair.** When the check finds a build error, a failing test or a missing ask, the findings go back to the same planner for at most two repair attempts (`BLAZE_REPAIR_ATTEMPTS`, default 2), each re-checked from scratch.

### Programs outside a package

Checks are distinct levels and a result says which ones ran: **compiles**, **runs** (smoke), **the program's own checks / tests**, and **every ask in the request**.

- *Smoke run:* an executable is compiled with `-O` and run for at most 4 s (`BLAZE_SMOKE_SECONDS`) under `sandbox-exec` (no network, writes only to a temporary folder). "Ran for 4 s without crashing, then was stopped" is a pass; a crash or non-zero exit is a failure. A program whose sources start processes, use the network or delete files is compiled but **not run**, and the result says so.
- *Executable tests:* a test file with top-level checks is compiled with the non-test sources and run in the same sandbox; `PASS:`/`FAIL:` lines or an "N tests passed" summary give the counts. XCTest files outside a package are built in a temporary package. A script that prints its own PASS/FAIL lines counts as "the program's own checks".
- *Not a Git repository:* the folder is snapshotted before the run (in memory, size and hash, small text kept) and compared afterwards. Files that existed before are reported **modified**, not created; the paths shown are relative to the folder. The change is already in the folder, so the output says "these changes are already in your folder" and does not suggest `blaze diff` or `blaze approve`.

## Four things that are not the same

| Question | Where it is answered |
|---|---|
| Did the request reach the daemon and get an answer? (transport) | the response itself; `success: false` with an `error` is a transport or contract failure |
| Did the plan's steps run? (execution completion) | `PlanWorkResponse.success`, `plan_status` |
| Is the result checked? (verification outcome) | `PlanWorkResponse.verification` (`verified`, `built`, `partial`, `failed`, `unverified`) |
| Is the change waiting for approval, or already in the folder? | `.blaze/pending.json` (isolated run) or "applied" in the output (non-Git folder, direct client) |

**An absent, unknown or unparseable `verification` is never `verified`.** A client that has no verification must show the result as "steps applied, not checked".

## Model-free edits

A model-free (deterministic) edit is final only if it changed at least one file and the checks do not contradict it. If it changed nothing (no target matched, or the transformation had no effect) or the checks fail or miss an ask, the request continues through the model-assisted path, which is verified and repaired the same way. Only `no change needed` is reported when the tool can show the target already has what was asked.

## Direct daemon clients and isolation

`blaze run` edits an isolated copy and waits for `blaze approve`. A client that calls the daemon directly would edit the folder in place, so for an execute request in a Git repository the daemon refuses with `direct_edit_requires_opt_in` unless the request is marked (`AgentDaemonClient.planWork(... directEdit: true)`, or `AgentDaemonClient.directEditByDefault = true` for a whole process), the path is an isolated copy under `/tmp/blaze-beam`, or `BLAZE_ALLOW_DIRECT_GIT=1` is set. Outside Git there is nothing to isolate and the request is accepted.

## What is not checked

Behaviour no test covers. A change can be `verified` and still wrong where nothing tests it; `built` says so when nothing ran. Requirements are extracted only when their wording is unambiguous, so a request with an unusual shape is judged by its build and tests alone.

## Who owns the checks, and how every client gets the same answer

The checks run in **the daemon**, in the workspace the request names (the isolated copy for `blaze run`, the folder itself for a direct client), at the end of an executed plan. The logic is one library, `BlazeShared` (`RunVerifier`, `RepairLoop`), and the result travels in the plan response as an optional tail field, `PlanWorkResponse.verification` (JSON-encoded `RunVerification`, about 290 bytes). `success` keeps its old meaning, "the plan's steps were applied", so existing clients keep working; `verification` says whether the result may be called done.

- **Every client reads the daemon's value.** `blaze run`, `blaze edit` and a direct `AgentDaemonClient` caller (an editor or mobile integration built on the daemon client) receive the same `verification` for the same request. No client runs the checks itself when the daemon did, so none can disagree.
- **The final event agrees.** The daemon holds the success `finalVerdict` event until the checks have run. Its `toolName` is `success` only for a verified result, `unverified` for built, partial or unverified results and `failure` for a failed one, and its message is the state's headline. A client that only watches events cannot be told "ready" before the checks have spoken.
- **Older daemons.** When the response carries no `verification` (an older daemon, or an approval-gated plan the daemon executed in a separate request), the CLI runs the same library itself. Older clients ignore the tail field.
- **Cost.** The checks add the build and the targeted tests (about 9 s for the small Swift demo project, a few seconds for Python and JavaScript) plus, when they find a problem, up to two repair attempts, all within `BLAZE_DAEMON_VERIFY_BUDGET` (default 300 s). The daemon's route timeout for execute requests grows by the same budget. `BLAZE_DAEMON_VERIFY=0` turns the daemon's checks off.
- **Cancellation.** The checks stop, and their build and test processes are ended, when the client cancels the task. Isolation, approval and conflict detection are unchanged: the daemon verifies in the directory it was given and does not create or apply copies.

A client that does not read `verification` and treats `success` as "done" will report a change as finished when its checks found a problem. Read `verification` (or the final event's `toolName`) instead.
