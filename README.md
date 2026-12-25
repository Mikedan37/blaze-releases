# Blaze (Homebrew formula `blazeagent`)

**An AI coding agent for the macOS terminal, written in Swift. Small changes come back built and tested, usually in under a minute, ready for you to approve.** Blaze works in an isolated copy of your Git repository, so your own files stay as they are until then. [Measured runs](docs/PERFORMANCE.md#runs-made-to-check-0212)

- **Who it is for:** developers on Apple Silicon Macs with Swift, Python or JavaScript projects, who want evidence before a change reaches their files.
- **What is different:** a result is called `verified` only when a build and tests that cover the change passed. Otherwise it is called `built`, `partial`, `failed` or `unverified`, and the reason is shown.
- **What you need:** macOS 15 or later (declared, not tested on macOS 15), Apple Silicon, [Homebrew](https://brew.sh), Git, and your own [Anthropic API key](https://console.anthropic.com/settings/keys). Anthropic bills you for the usage.
- **Before you install:** this is an early preview. The binaries are closed source, signed with a Developer ID and notarized by Apple.

```bash
brew install mikedan37/tools/blazeagent
```

[Quickstart](#quickstart) · [Reading the result](#reading-the-result) · [Limits](#limits) · [Usage and cost](#usage-and-cost) · [Scripts](#scripts) · [Upgrade and remove](#upgrade-and-remove) · [All pages](#documentation)

## Quickstart

**1. Install and set up.** At a terminal Homebrew 7 asks whether to trust the formula: press `y`.

```bash
brew install mikedan37/tools/blazeagent
blaze setup      # asks for your Anthropic API key and starts the background service
blaze doctor     # checks the service, the key, and the tools your projects need
```

`blaze setup` does not echo the key. It asks Anthropic whether the key is accepted, saves it in `~/.blaze/credentials` (readable only by you), and starts a small service that makes the model requests. It is safe to run again.

**2. Make a small project.** Blaze needs a Git repository with at least one commit.

```bash
mkdir calc-demo && cd calc-demo && git init -q

cat > calc.py <<'EOF'
def add(a, b):
    """Return the sum of a and b."""
    return a + b
EOF

cat > test_calc.py <<'EOF'
import unittest

from calc import add


class CalcTests(unittest.TestCase):
    def test_add(self):
        self.assertEqual(add(2, 3), 5)


if __name__ == "__main__":
    unittest.main()
EOF

echo "__pycache__/" > .gitignore
git add -A && git commit -qm "Initial commit"
```

**3. Ask for a change and a test for it.**

```bash
blaze "Add a subtract function to calc.py and a test for it"
```

You see the plan, each step and each check while they run. Then the result (a recorded run of 0.2.12; times and costs vary):

```text
  ✔ Verified  build passed, 2 tests passed (test_calc.py)
    ✔ new tests: 1 test added in test_calc.py
    ✔ calc.py modified
  ✔ Analyze  ✔ Plan  ✔ 2 steps  ✔ Build 274ms  ✔ Test 1.1s  ✔ Request

  2 files modified  +9 -1
    ~ calc.py       +5 -0
    ~ test_calc.py  +4 -1

  calc.py
     3       return a + b
     4 +
     5 +
     6 + def subtract(a, b):
     7 +     """Return the difference of a and b."""
     8 +     return a - b
  test_calc.py
     3 - from calc import add
     3 + from calc import add, subtract
    10 +     def test_subtract(self):
    11 +         self.assertEqual(subtract(5, 3), 2)
    12 +

  11.6s  3 model requests  4.5k tokens in, 650 out  est. cost $0.01
  The change waits in an isolated copy. Your files are not changed.

  [a] apply  [d] diff  [u] undo  [Enter] decide later:
```

**4. Review and approve.** At a terminal the run ends with a question: `d` shows the diff, `a` applies the change, `u` discards it, and Enter leaves it for later. A change that is not verified is applied only if you type the whole word `apply`. The same choices are commands:

```bash
blaze diff       # exactly what approval would write, new files included
blaze approve    # apply it to your files
blaze undo       # or discard it
```

**Ask for a test in your request.** Existing tests that still pass say nothing about new behaviour, so without a new test the usual result is `built`. A request to rename or refactor is the exception: there your existing tests are the judge.

## Reading the result

| State | What it means | What to do |
|---|---|---|
| `verified` | The build passed, everything the request asked for is in the change, and tests that cover the change ran and passed. | Read the diff and approve it. |
| `built` | It compiles, but no test speaks for the new behaviour. | Ask for a test, or try the change yourself. |
| `partial` | Something you asked for is missing (a test, a named file, documentation), or an existing test was removed. | The result names it. Run again, or add it yourself. |
| `failed` | The build failed, or a test failed or crashed. Up to two repair attempts did not fix it. | Read the failure, then `blaze undo`, or approve and finish it by hand. |
| `unverified` | The checks could not decide: none applies to these files, a tool could not start, or the tests did not run. | The result gives the reason. `blaze doctor` lists the tools. |

In a Git repository the change waits for you in every state.

| Exit code of `blaze run` | Meaning |
|---|---|
| 0 | The change is verified. |
| 4 | The run finished and the change is not verified. **This is not a crash:** the change is there to review. |
| 2 | Nothing changed, or the request was refused (for example, an earlier change still waits). |
| 1 | An error ended the run, or it could not start. |
| 124, 130 | No progress for 180 seconds; cancelled. |

With `--json` a waiting change always exits 3. The exact rules are in [Run states](docs/RUN-STATES.md).

## Which command when

| You want to | Use |
|---|---|
| Make a change | `blaze "describe the change"`, or `blaze run "..."` when you need options |
| See the plan and confirm it first | `blaze run --confirm "..."` |
| See a plan and change nothing | `blaze preview "..."` |
| Fix a bug that a Swift test can judge | `blaze fix "what should be different"`: a longer loop. You agree which files may change and which tests decide |
| Look at, apply or discard the waiting change | `blaze diff`, `blaze approve`, `blaze undo` |
| Reverse a change you already approved | `blaze rollback` |
| See what earlier runs did | `blaze history`, `blaze history --last --details`, `blaze history --summary` |
| See or stop a running task | `blaze ps`, `blaze stop`, or Ctrl+C in its terminal |

Every command and flag: [Command reference](docs/CLI.md).

**Outside a Git repository,** and in a folder the repository ignores, there is no copy and no approval step: the folder is edited in place. Blaze saves the files first, and `blaze undo` puts them back as they were before the run.

## Limits

**What can be verified depends on the project.**

| Project | How it is checked | Best possible result |
|---|---|---|
| Swift package | `swift build` including the tests, then the tests that cover the change | `verified` |
| Swift files without a package | `swiftc`, their own tests, and a short start of the program | `verified` |
| Python | compiled, then pytest or unittest | `verified` |
| JavaScript | `node --check`, then `node --test` for files that use `node:test` | `verified` |
| Xcode project | built for macOS; its tests are not run | `built` |
| TypeScript, Go, Rust, C, Java, shell and everything else | not checked | `unverified` |

**`verified` does not mean correct.** Blaze often writes the new test itself. Read the diff.

**One waiting change per repository.** A new run stops until you approve or discard the earlier change, or add `--replace-pending`.

**Blaze is not a sandbox.** Before you see the diff it builds the changed project and runs tests, including tests the model just wrote, with your permissions and network access. Only standalone Swift programs run in a restricted sandbox.

**What is sent to Anthropic:** your request, the files being edited, parts of your other source files, and build and test output. Files Git ignores and untracked files that look like secrets are left out of the copy. A secret written into a source file is not recognised. Details: [Security](SECURITY.md).

**Some commands skip the copy.** `blaze edit` and `blaze run --direct` change your files directly.

**Not shipped:** editor integration, ACP, MCP. Linux, Windows and Intel Macs are not supported.

## Usage and cost

Blaze has no price today. Anthropic bills model usage to your key.

- Every run ends with one line: time, model requests, tokens in and out, and estimated cost.
- `blaze run --verbose`, or `blaze history --last --details` afterwards, splits this by phase and by model.
- `blaze usage` shows today, the last seven days and the total on this Mac. `--project` shows one project and what a verified change cost there, failed runs included. `--last` shows one run by phase and by model.

Costs are estimates from Anthropic's list prices. Your Anthropic bill is authoritative. A number that is not known is shown as `n/a`, never as zero; runs with `--confirm` or `--max-files` always show `n/a`. No typical cost per run is given here, because none has been measured for this release.

`blaze run` plans and edits with `claude-sonnet-5-5` (`--model` names another), with short checks on `claude-haiku-5-5`. `blaze fix` starts on `claude-haiku-5-5` and moves to `claude-sonnet-5-5` if needed.

These numbers stay on your Mac. Blaze has no telemetry and no update check.

## Scripts

In a Git repository, `blaze run --auto` exits 0 only for a verified change, so this applies nothing else:

```bash
blaze run --auto "Add a subtract function to calc.py and a test for it" && blaze approve
```

With `--auto --json`, standard output is exactly one line holding one JSON object. Read three keys. None stands in for another:

- `run_state`: what the checks found (`verified`, `built`, `partial`, `failed`, `unverified`, or `null`)
- `approval`: `pending`, `not_required` or `none`
- `applied`: whether the change is in your files

```bash
out=$(blaze run --auto --json "Add a subtract function to calc.py and a test for it") || true
if [ "$(printf '%s' "$out" | jq -r '"\(.approval) \(.run_state)"')" = "pending verified" ]; then
  blaze approve
fi
```

When output is not a terminal, or with `--plain`, progress is one plain line per change of state, with no colour codes. All keys, exit codes and reason codes: [Run states](docs/RUN-STATES.md#how-a-run-ends).

## Upgrade and remove

```bash
brew upgrade blazeagent && blaze daemon restart
```

The restart moves the background service to the new version. If the service does not start, run `blaze setup`: it keeps your key.

To remove Blaze, in this order:

```bash
blaze daemon uninstall        # stops the service and removes its launchd job
brew uninstall blazeagent
```

This keeps your key, logs and history. To delete those too, see [Remove everything](docs/TROUBLESHOOTING.md#remove-everything). Do not delete `~/.blaze` as a whole if you also use the Rust build tool named Blaze: it keeps its own files in the same folder.

## Known issues

- **Another tool is also called `blaze`.** If `blaze` starts the wrong program, `which -a blaze` shows both. The formula also installs this command as `blazeagent`.
- **The copy has no ignored files.** `node_modules`, `.venv` and `.build` are not in it. JavaScript tests that import installed packages fail there. For Python, activate your virtual environment before the run.
- **Every run builds a Swift package from scratch,** because every run gets a new copy.
- **The same request can end differently** on another run, because the model's answer varies.

## Where things are stored

| Place | What is there |
|---|---|
| `~/.blaze/` | your key, logs, usage records, and the isolated copies of changes that wait |
| `.blaze/` in each project | run history, the record of the waiting change, and saved files for undo and rollback; ignored by Git |
| `~/Library/LaunchAgents/com.blaze.agentdaemon.plist` | the background service's launchd job |

Most of these files are plain text. The full list, with permissions and what is encrypted, is in [Security](SECURITY.md#what-is-stored).

## How it works

```mermaid
flowchart LR
  you([You]) --> cli["blaze<br/>the command"]
  cli -- "makes" --> copy["Isolated copy<br/>of your repository"]
  cli -- "Unix socket" --> svc["blaze-daemon<br/>background service"]
  svc -- "HTTPS" --> api[("Anthropic API")]
  svc -- "edits, builds, tests,<br/>up to two repairs" --> copy
  copy --> state["verified, built, partial,<br/>failed or unverified"]
  state --> decide{"You decide"}
  decide -- "blaze approve" --> files["Your files"]
  decide -- "blaze undo" --> gone["Discarded"]
```

Some Swift edits (a rename, a new property, an import) are made without a model and are checked the same way.

## Demo

![Screen recording of Blaze 0.2.10. First, blaze run is asked for input validation and tests for a configuration parser; the clip cuts away before that run's result. Then blaze is asked to add a property to a Swift type and does it without a model. The result says "Compiles; behaviour not exercised", and blaze approve applies it with the warning "Applying a change that was not verified (built)".](docs/media/blaze-demo.gif)

Recorded on 0.2.10, with the waiting time shortened. The progress display and the result look different since 0.2.12. The clip does not show a verified result.

## Documentation

- [Run states](docs/RUN-STATES.md): the exact rules, exit codes and the JSON object
- [Command reference](docs/CLI.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Changelog](CHANGELOG.md)
- [Security](SECURITY.md) · [Licensing](LICENSING.md)
- For the curious: [Architecture](docs/ARCHITECTURE.md) · [Planner](docs/PLANNER.md) · [IPC](docs/IPC.md) · [Frameworks](docs/FRAMEWORKS.md) · [Performance](docs/PERFORMANCE.md)

This repository holds the binaries, release notes and documentation. The source is private, and no license has been attached to the binaries yet: see [Licensing](LICENSING.md).

Something wrong? Start with [Troubleshooting](docs/TROUBLESHOOTING.md), then [open an issue](https://github.com/Mikedan37/blaze-releases/issues). Report vulnerabilities privately with **Security → Report a vulnerability**.
