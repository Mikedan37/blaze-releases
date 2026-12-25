# Blaze performance: what is measured and what is not

**No speed or cost figure is published for release 0.2.12.** Earlier versions of this page listed timings from releases 0.2.2 to 0.2.5 and a development benchmark made before 0.2.0 was released. Those runs did not build and test the finished result, as every run has done since 0.2.9, so they do not describe a run today. They have been removed.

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

## What takes time in a run

- The model's answers: a run makes several requests.
- The build: every run works in a new copy, so a Swift package is built from scratch.
- The tests that cover the change.
- Repairs, at most two, each with its own model requests, build and tests.

## What is not measured or claimed

- No typical time or cost per run, and no success rate, for this release.
- No figure for start-up time, idle use, large repositories, or the time after sleep and wake.
- No comparison with any other tool.
- No claim that the Unix socket or the message format is fast. Their time was never measured on its own.
- A `verified` result says that the checks passed. It is not a measurement of correctness.
