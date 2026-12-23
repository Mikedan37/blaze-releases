# Blaze performance: what has been measured

This page lists the measurements that exist, with their conditions. It does not combine them into a single "speedup" and makes no comparison with other coding agents or with Apple XPC, because no equivalent comparative testing has been done. Numbers that include model time depend on the Anthropic API and on load, and are not stable across days.

All measurements were taken on one Mac (Apple M4 Max, 36 GB, macOS 27) using Anthropic Claude Sonnet 5.5, by the developer. They are small samples, not a benchmark suite.

## 1. Release archive, 0.2.2–0.2.4 (installed-build behaviour)

**Method.** The downloaded release archive was run in an isolated home directory with no Blaze source, daemon or configuration present, using a scratch launchd label. Each timing is one run unless a range is shown (ranges are the min and max over the runs made across releases 0.2.2 and 0.2.3, 2–3 runs each). The task rows **include model inference**; Swift rows **include `swift build`**.

| Measurement | Result | Includes model? |
|---|---|---|
| `blaze --version`, `blaze --help` | under 15 ms | no |
| `blaze doctor` with no service running | 0.1 s | no |
| `blaze setup` (install job, save key, start service, confirm model) | 11.5 s | one small model call |
| `blaze "…"` create a text file and a Python script that prints it | 6.5 s; 8.6–18 s on later runs | yes |
| `blaze run "…"` add a function to a Python file (git repo) | 3.6–14 s | yes |
| `blaze run "…"` edit a Swift package whose dependency is outside the repo | 5.7–21 s | yes, plus build |
| Model-free (SwiftSyntax) edit with build, 0.2.4 | 690 ms (one run) | no |
| Idle background service, release 0.2.5 (one sample, 75 s after start, no task running) | 13.9 MB resident, 3.9 MB physical footprint (`footprint`), 0.0% CPU, CPU time 0.02 s in 75 s, 2 threads, 12 open files | no |
| Recovery after `kill -9` of the service (launchd `KeepAlive`) | new process within 4 s; the next command worked | no |
| Workspace index of a 138-file repository (1.7 MB), 0.2.5 | 44 ms cold, 8–12 ms repeated | no |
| `git worktree add` of that repository (the isolated copy) | 38 ms | no |
| Download size | 13.3 MB | – |
| Installed size | 35.8 MB (`blaze` 25.6 MB, `blaze-daemon` 12.0 MB) | – |

Not measured: daemon cold-start time as a separate figure, behaviour after sleep and wake, repositories larger than a few hundred files, anchored-edit generation time on its own, and end-to-end time on large projects. Resident memory counts shared system libraries; use the physical footprint figure for what the service itself holds.

## 2. Development benchmark: effect of the 0.2.0 latency work

**What it is.** Six small synthetic tasks (create one file, create a file and a script, edit a Python file, edit a Node file, add a package with tests, rename across files), each run 3 times, median reported. Run on 2026-12-22 against **development builds** of the CLI and service, "before" and "after" the latency changes that shipped in 0.2.0 (one planning call instead of several, prompt caching of the stable prompt prefix, anchored edits instead of whole-file rewrites, fewer pre-model steps). It is a before/after of those changes on tiny workloads, **not a measurement of a release**. All answers were checked for correctness by running the produced code; 17 of 18 "before" runs and 18 of 18 "after" runs passed (the failing "before" run was the package-with-tests task).

| Task | Time before → after | Model calls | Input tokens | Output tokens | Cost per task |
|---|---|---|---|---|---|
| Create a file and a script | 11.3 s → 5.7 s (−49%) | 4 → 3 | −89% | −54% | $0.0192 → $0.0053 |
| Create one file | 6.2 s → 4.0 s (−36%) | 2 → 2 | −84% | −12% | $0.0069 → $0.0026 |
| Edit a Python file | 10.2 s → 5.2 s (−49%) | 2 → 2 | −58% | −26% | $0.0106 → $0.0061 |
| Edit a Node file | 8.9 s → 4.7 s (−47%) | 2 → 2 | −58% | −28% | $0.0111 → $0.0064 |
| Add a package with tests | 19.7 s → 9.3 s (−52%) | 5 → 4 | −85% | −44% | $0.0300 → $0.0124 |
| Rename across files | 19.4 s → 8.2 s (−58%) | 4 → 3 | −65% | −61% | $0.0304 → $0.0118 |

Costs are Anthropic API charges at the time for the tokens used, from the benchmark's own accounting. The "after" runs read about 2,600 tokens per request from the prompt cache. An earlier run of the same changes, made while the machine was busier, measured 6.1–12.8 s per task (medians), so a single timing moves a lot; the table is the later, quieter run.

**Interpretation limits.** The workloads are tiny, the model's response time dominates, the sample is 3 per task, and the time reduction comes mostly from making fewer and smaller model calls, not from the local IPC or serialization code. This result says nothing about large repositories.

## 3. What is not claimed

- No claim that Blaze is faster, cheaper or more accurate than Claude Code, Codex, Cursor, Aider or any other tool.
- No claim about BlazeBinary or the Unix-socket IPC being faster than XPC or any other serialization or transport. IPC time was never isolated; it is small compared with model time.
- No claim about idle resource use or large-repository behaviour.
- A successful build or syntax check is not a correctness measurement; the benchmark above checked task outputs, but only for those six tasks.

## Reproducing

The release-archive checks follow the steps in [Troubleshooting](TROUBLESHOOTING.md) and [the README](../README.md): install into a scratch home, run `blaze setup`, then run the commands above. The development benchmark harness is not published.
