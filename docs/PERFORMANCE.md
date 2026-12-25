# Blaze performance: what is measured and what is not

**There is no benchmark of release 0.2.12.** The few runs made to check it before the release are listed below. Earlier versions of this page listed timings from releases 0.2.2 to 0.2.5 and a development benchmark made before 0.2.0 was released. Those runs did not build and test the finished result, as every run has done since 0.2.9, so they do not describe a run today. They have been removed.

## What you can measure on your own projects

Every run reports its own numbers. Nothing is sent anywhere.

| Number | Where |
|---|---|
| Time, model requests, tokens, estimated cost of a run | the last lines of the result, and `duration_ms` and `usage` in `blaze run --auto --json` |
| The same by phase (plan, edit, check, repair) and by model | `blaze run --verbose`, or `blaze history --last --details` later |
| Runs by state, and the median time of the runs that made a change, in this folder | `blaze history --summary` |
| Requests, tokens and estimated cost on this Mac: today, the last seven days, in total, by model | `blaze usage` |
| Cost and time per verified change in a project, runs that failed included | `blaze usage --project` |

Costs are estimates from Anthropic's list prices, cached tokens included. Your Anthropic bill is authoritative.

## Runs made to check 0.2.12

On an Apple M4 Max with `claude-sonnet-5-5`, 24 December 2026. Every run ended `verified` without a repair. For the first two requests a separate script also confirmed that the change did what was asked.

| Request | Runs | Time | Model requests | Estimated cost |
|---|---|---|---|---|
| Add a function and a test to a small Swift package | 8 | 21 to 28 s | 3 | $0.013 to $0.014 |
| Add input validation and tests to the same package | 5 | 26 to 30 s | 3 | $0.022 to $0.024 |
| Add a function and a test to a generated Swift package of 340 files | 2 | 26 and 27 s | 3 | $0.027 |

Release 0.2.11 needed 44 s, 4 requests and $0.95 for one run of the last request, because every step was sent a list of the whole project's functions.

These are samples of three requests, on three builds of 0.2.12 (one run of the first and one of the last request on the published one). They are not a success rate.

## What takes time in a run

- The model's answers: a run makes several requests.
- The build: every run works in a new copy, so a Swift package is built from scratch.
- The tests that cover the change.
- Repairs, at most two, each with its own model requests, build and tests.

## What is not measured or claimed

- No typical time or cost per run, and no success rate, for this release: the runs above are too few.
- No figure for start-up time, idle use, repositories of more than 340 files, or the time after sleep and wake.
- No comparison with any other tool.
- No claim that the Unix socket or the message format is fast. Their time was never measured on its own.
- A `verified` result says that the checks passed. It is not a measurement of correctness.
