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

1. **Build.** Swift: `swift build --build-tests` (a test that does not compile is a failure). Python: `py_compile` of the changed files. JavaScript: `node --check` of the changed files. Other: skipped, and the state cannot be `verified`.
2. **Tests, targeted.** Only tests that cover the change run: the test classes or files the change touched, plus tests that name a type or module declared in a changed file. Never the whole suite after a small edit. Swift: `swift test --filter`. Python: pytest (or unittest) on the chosen files. JavaScript: `node --test` on files that use `node:test`. A filter that matches nothing is "no tests ran", never a pass.
3. **Asks in the request**, from its wording and checked against the diff: new tests (a test function must be added, not just a test file touched), a file named to be created or changed, documentation (a documentation file or doc comments).
4. **Repair.** When the check finds a build error, a failing test or a missing ask, the findings go back to the same planner for at most two repair attempts (`BLAZE_REPAIR_ATTEMPTS`, default 2), each re-checked from scratch.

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
