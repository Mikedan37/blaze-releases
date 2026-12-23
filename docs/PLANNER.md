# The Blaze planner and execution loop

How a sentence becomes a set of verified file changes. Verified against the 0.2.4 and 0.2.5 sources (the planner is identical in both). Plan generation and step execution both happen inside `blaze-daemon`, in AgentKit; the CLI sends the request and shows the result.

## Overview

*Diagram: from the goal to a verified result, with the one planning call, the critic skip, and the retry and repair loops.*

```mermaid
flowchart TD
  G["Goal + workspace context<br/>(from the CLI)"] --> P["Prompt contract<br/>fixed rules, then goal"]
  P --> M["One planner call<br/>JSON-schema-constrained"]
  M --> PL["Plan: 1 to 6 steps"]
  PL --> C{"Concrete plan?"}
  C -- "yes (edit/add/refactor steps with targets)" --> X
  C -- "no" --> CR["Critic call (one iteration)"] --> X
  X["Execute step i"] --> AE["Anchored edits, up to 2 tries"]
  AE -- "both fail" --> WF["Whole-file rewrite, labelled"]
  AE --> V["Verify (language-aware)"]
  WF --> V
  V -- "ok" --> N{"More steps?"}
  N -- "yes" --> X
  N -- "no" --> F["Final validation<br/>repair up to 2 attempts"]
  V -- "fails" --> R["Retry step, then fix attempt"]
  R --> X
  F --> D["Plan completed or failed, then revert"]
```

## Inputs

For `blaze run` the CLI sends one `plan` request containing:

- the workspace path (the isolated copy);
- the goal, preceded by project context the CLI selected: ranked source excerpts, declared symbols, hints derived from keywords in your sentence (hidden files skipped; see [SECURITY.md](../SECURITY.md) for what reaches the model);
- the model (`claude-sonnet-5-5` unless `--model` is given), and "execute" mode so the daemon plans and runs in one request.

## Prompt contract

The service builds the planning prompt from a fixed contract, then the request. The contract states the rules the planner must follow: never claim success without verification; make the smallest change; update every call site when a signature changes; plan only steps that change the repository; each edit step names one change and does not contain full file bodies; do not redeclare existing members; trust symbols the task names; use only file types valid for the project (no `swift build` step in a project that has no Swift package); one to six steps of the kinds `editFile`, `addFile`, `refactor`, `analysis`, `testFix`, `toolCall`, `custom`. Everything stable comes first and the goal comes last, so the stable prefix is identical between requests and is marked for the provider's **prompt cache**; the workspace path, mode and goal follow the cache boundary. A short single-file Swift "change/replace/rename" goal uses a smaller "smallest possible edit" prompt instead.

## Structured output

The planner call asks Anthropic to enforce a JSON schema (steps with `id`, `kind`, `targetFiles`, `description`). The response therefore always parses; there is no prose to salvage and no retry for malformed output. **A schema constrains the shape of the reply, not whether the plan is right**: the model can still choose the wrong file, a wrong approach, or an incomplete set of steps. An empty plan is an error.

## Plan model

A plan has an id, the goal, a status and ordered steps. A step has a kind, target files, a description, a status (`pending`, `running`, `done`, `failed`, `skipped`), a retry count (default maximum 3) and the last error. Step kinds are free-form strings; the planner is offered the seven above and the executor additionally understands tool, shell, git, test and fix-test kinds. A plan is limited to six steps in the prompt contract.

## Is there a critic?

A second "critic" call may refine the plan. It is **skipped** when the plan is concrete: one to eight steps, all `editFile`, `addFile` or `refactor`, each with target files and a description. It is also skipped for single-step plans and trivial goals. For ordinary edit tasks a plan costs one model call. (Earlier versions always ran the critic and often regenerated the plan; the skip was measured in the [development benchmark](PERFORMANCE.md).)

## Executing a step

1. **Deterministic first.** A single-target step is tried against the deterministic edit tools (pattern-matched Swift edits without a model). If that builds, the step is done.
2. **Anchored edits.** Otherwise the model returns `{"edits":[{"find","replace"}]}` for that file. Each `find` must occur exactly once; the batch applies all-or-nothing ([BlazeEdit](FRAMEWORKS.md#blazeedit)). Two attempts; the second is told why the first failed.
3. **Whole-file fallback.** After two failures the model returns the whole file. Guards reject a reply that dropped over half the lines, introduced Swift into a non-Swift file or looks risky, and the result is labelled as a rewrite.
4. **New files** are generated using the file's language and written atomically; Swift code in a non-Swift file is rejected.
5. **Write and read back.** Writes are atomic; the file is read back and compared.
6. **Verify.** Per language (below). A step whose compile errors lie in files of later steps is held and verified with them.
7. **Semantic evaluation.** After a step, a model judgement (on the small model) can mark it success, partial or failure; a failure reverts and retries. It is skipped for single-step plans, new files and tiny files.

## Verification and repair

| File | Check |
|---|---|
| Swift in a Swift package | `swift build` (first 10 `error:` lines kept) |
| Swift without a package | `swiftc -parse` |
| Python | `ast.parse` |
| Shell | `bash -n` |
| JavaScript | `node --check` (when `node` is installed) |
| JSON | parsed |
| Other | written and non-empty; reported as unchecked |

Limits: a step is retried up to its maximum (3), then a fix attempt is generated from the compiler error; the same compiler error repeating aborts early. After the last step, if the final check fails, up to **two** repair attempts follow (`BLAZE_VERIFY_REPAIRS`), each screened so it cannot delete usages the goal names, remove parameters, or shrink the file below half. If it still fails, the whole held change is reverted and the plan is marked failed. A plan that only read files, or whose edits changed nothing, fails with "no change" unless the goal was already satisfied. If the request mentions fixing, errors or compiling, a `swift build` runs first and the first diagnostics are added to the planning goal.

## Model selection

`blaze run` always names its model (`claude-sonnet-5-5`), so tier-based escalation is not used for it; the step retry and repair loop above is. The small model (`claude-haiku-5-5`) answers the judgement calls. `blaze fix` starts on the small model and, if unverified, starts over once on the configured model. See [How Blaze works](ARCHITECTURE.md#models).

## Failure behaviour

A failed plan prints which steps failed and why, discards the isolated copy (nothing reaches your tree), and exits non-zero (2 when the request produced no change, 1 otherwise). A provider refusal is surfaced as a refusal, not resent. A request that runs past its time limit is stopped by the service. Ctrl-C detaches: the task keeps running in the daemon and `blaze resume` can pick it up.

## Example

A synthetic example of the shapes involved (the plan is illustrative of the schema; the diff is real output from the 0.2.4 archive):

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

Log line written for it: `APPLIED attempt=1 edits=1 file=calc.py`.
