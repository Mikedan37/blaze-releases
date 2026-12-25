# The Blaze planner and execution loop

How a sentence becomes a set of file changes. This page describes release 0.2.12. What the finished result may be called is decided afterwards, by checks: see [Run states](RUN-STATES.md). Plan generation and step execution both happen inside `blaze-daemon`, in AgentKit; the CLI sends the request and shows the result.

## Overview

*Diagram: from the goal to a finished plan, with the one planning call, the review of loose plans, and the retry loop.*

```mermaid
flowchart TD
  G["Goal + workspace context<br/>(from the CLI)"] --> P["Prompt contract<br/>fixed rules, then goal"]
  P --> M["One planner call<br/>JSON-schema-constrained"]
  M --> PL["Plan: 1 to 6 steps"]
  PL --> C{"Concrete plan?"}
  C -- "yes (edit/add/refactor steps with targets)" --> X
  C -- "no" --> CR["Review call (one iteration)"] --> X
  X["Execute step i"] --> AE["Anchored edits, up to 2 tries"]
  AE -- "both fail" --> WF["Whole-file rewrite, labelled"]
  AE --> V["The step's own check"]
  WF --> V
  V -- "ok" --> N{"More steps?"}
  N -- "yes" --> X
  N -- "no" --> F["Final validation<br/>repair up to 2 attempts"]
  V -- "fails" --> R["Retry step, then fix attempt"]
  R --> X
  F -- "passes" --> D["Plan completed:<br/>the result is checked as a whole"]
  F -- "still fails" --> E["Plan failed, its edits reverted"]
```

## Inputs

For `blaze run` the CLI sends one `plan` request containing:

- the workspace path (the isolated copy);
- the goal, preceded by project context the CLI selected: ranked source excerpts, declared symbols, hints derived from keywords in your sentence (hidden files skipped; see [SECURITY.md](../SECURITY.md) for what reaches the model);
- the model (`claude-sonnet-5-5` unless `--model` is given), and "execute" mode so the daemon plans and runs in one request.

## Prompt contract

The service builds the planning prompt from a fixed contract, then the request. The contract states the rules the planner must follow: never claim success without verification; make the smallest change; update every call site when a signature changes; plan only steps that change the repository; each edit step names one change and does not contain full file bodies; do not redeclare existing members; trust symbols the task names; use only file types valid for the project (no `swift build` step in a project that has no Swift package); one to six steps of the kinds `editFile`, `addFile`, `refactor`, `analysis`, `testFix`, `toolCall`, `custom`. Everything stable comes first and the goal comes last, so the stable prefix is identical between requests and is marked for the provider's **prompt cache**; the workspace path, mode and goal follow the cache boundary. A short single-file Swift "change/replace/rename" goal uses a smaller "smallest possible edit" prompt instead.

## Structured output

The planner call asks Anthropic to enforce a JSON schema (steps with `id`, `kind`, `targetFiles`, `description`). The response therefore always parses; there is no prose to salvage and no retry for malformed output. **A schema constrains the shape of the reply, not whether the plan is right**: the model can still choose the wrong file, a wrong approach, or an incomplete set of steps. A plan with no steps changes nothing: the run ends with exit code 2.

## Plan model

A plan has an id, the goal, a status and ordered steps. A step has a kind, target files, a description, a status (`pending`, `running`, `done`, `failed`, `skipped`), a retry count (default maximum 3) and the last error. Step kinds are free-form strings; the planner is offered the seven above and the executor additionally understands tool, shell, git, test and fix-test kinds. A plan is limited to six steps in the prompt contract.

## Is a plan reviewed?

Usually not. A plan is executed as it is when it has a single step, or when it is concrete: one to eight steps, all `editFile`, `addFile` or `refactor`, each with target files and a description. Any other plan gets one review by the small model before anything is written. For ordinary edit tasks a plan costs one model call.

## Executing a step

1. **Deterministic first.** A single-target step is tried against the deterministic edit tools (pattern-matched Swift edits without a model). If that builds, the step is done. A literal replacement is made this way only when it is the whole request.
2. **Anchored edits.** Otherwise the model returns `{"edits":[{"find","replace"}]}` for that file. Each `find` must occur exactly once; the batch applies all-or-nothing ([BlazeEdit](FRAMEWORKS.md#blazeedit)). Two attempts; the second is told why the first failed. An answer that changes nothing is asked for once more; two of them end the step as skipped, with nothing written.
3. **Whole-file fallback.** After two failures the model returns the whole file. Guards reject a reply that dropped over half the lines, introduced Swift into a non-Swift file or looks risky, and the result is labelled as a rewrite.
4. **New files** are generated using the file's language and written atomically; Swift code in a non-Swift file is rejected. The model is told what other Swift files in the project declare. In a Swift project without a package, a step that declares a function or type again, although another file clearly has it, fails and is retried with that reason.
5. **Write and read back.** Writes are atomic; the file is read back and compared.
6. **Check.** Per language (below). A step whose compile errors lie in files of later steps is held and checked with them.

No model judges a step. A step that was written and passed its own check is done. (0.2.11 also asked a small model after each step, and reverted edits that had compiled.)

## A step's own check

| File | Check |
|---|---|
| Swift in a Swift package | `swift build` (first 10 `error:` lines kept) |
| Swift without a package | `swiftc -parse` |
| Python | `ast.parse` |
| Shell | `bash -n` |
| JavaScript | `node --check` (when `node` is installed) |
| JSON | parsed |
| Other | written and non-empty; reported as unchecked |

A plan that only read files, or whose edits changed nothing, fails with "no change" unless the goal was already satisfied. If the request mentions fixing, errors or compiling, a `swift build` runs first and the first diagnostics are added to the planning goal.

## Two repair loops

| | While the plan runs | After the plan |
|---|---|---|
| What fails | a step's own check, or the build after the last step | the build, the covering tests, or an ask of the request |
| What happens | the step is retried up to 3 times, then a fix is generated from the compiler error; after the last step up to 2 repairs (`BLAZE_VERIFY_REPAIRS`), screened so that they cannot delete what the goal names or shrink a file below half | the findings go back as a new request, at most 2 times (`BLAZE_REPAIR_ATTEMPTS`), and the result is checked again from scratch |
| If it still fails | the edits are reverted and the plan is marked failed | the change is kept and labelled `failed` or `partial` |
| Limit you can rely on | the service's 180 s for planning and editing | about 300 s for all checks and repairs together |

A repair after the plan is planned and executed like any request, so the first loop can run again inside it. The result counts and lists only the repairs of the second loop.

## Model selection

`blaze run` always names its model (`claude-sonnet-5-5`, or the one given with `--model`), so tier-based escalation is not used for it. The small model (`claude-haiku-5-5`) reviews loose plans. `blaze fix` starts on the small model and, if unverified, starts over once on the configured model. See [How Blaze works](ARCHITECTURE.md#models).

## Failure behaviour

A failed plan prints which steps failed and why, discards the isolated copy (nothing reaches your tree), and exits non-zero: 2 when the request produced no change, 1 for an error, 124 at a time limit. A provider refusal is surfaced as a refusal, not resent. Ctrl+C stops the run, discards the copy and exits 130.

## Example

A made-up example that shows the shapes involved:

Goal: `Add a subtract(a, b) function to calc.py`

```json
{
  "steps": [
    {
      "id": "1",
      "kind": "editFile",
      "targetFiles": ["calc.py"],
      "description": "Add subtract(a, b) returning a - b, below add()"
    }
  ]
}
```

The model then returns the edit for that step as an anchor and its replacement (one `find` that occurs once, plus the same text with the new function appended), applied in one batch, checked with `ast.parse`, and shown by `blaze diff`:

```diff
+def subtract(a, b):
+    """Return the difference."""
+    return a - b
```

The line written for it in `~/.blaze/anchored.log` has this form: `<time> APPLIED attempt=1 edits=1 file=calc.py`.
