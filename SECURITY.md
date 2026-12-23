# Security

This page says what Blaze can touch, what it sends to a model provider, which protections are enforced *while it
runs*, and which are only *checks afterwards*. Blaze is **not a sandbox**: see "What is not confined".

## What Blaze can touch

- **Your files.** Inside a git repository, `blaze "…"` and `blaze run` edit an isolated copy and wait for `blaze approve`; `blaze undo` discards it. Outside a git repository they edit in place.
- **Your Anthropic API key.** `blaze setup` stores it in `~/.blaze/credentials` with mode `0600` (owner only). Blaze never prints it, never puts it on a command line and does not copy it into the launchd job when that file exists. Only `blaze-daemon` reads it.
- **The network.** The documented commands (`blaze "…"`, `blaze run`, `blaze fix`) contact only the Anthropic API (`https://api.anthropic.com`), from the background service. `blaze setup` makes one `GET /v1/models?limit=1` request from the CLI itself to check that your key is accepted; the key goes in a header over TLS, nothing else is sent, and `--skip-key-check` turns it off. There is no telemetry or update check. The experimental `blaze conv` (hidden from `--help`) calls Anthropic from the CLI process and sends your workspace's source for some actions; it uses an OpenAI-compatible host only when you set `BLAZE_ALLOW_OPENAI=1`. A request that names no model can go to a local Ollama server on `localhost:11434`. The service does not touch USB devices unless started with `BLAZE_HARDWARE=1`.
- **Local databases.** Each project keeps an agent-memory database in its `.blaze/` folder (saved plans and goals, step results and compiler messages, run history, a log, resumable task state). Since 0.2.5 it is encrypted with a random per-user key kept in `~/.blaze/db.key` (mode `0600`, beside your API key). A copy of a project's `.blaze/` folder is unreadable without that file. Releases before 0.2.5 used one password that was the same in every build, which protected nothing; 0.2.5 moves existing databases to the per-user key on first use without losing records. See "Known limits".
- **The local socket.** The CLI talks to `blaze-daemon` over a Unix socket (`/tmp/blaze_agent.sock`, mode `0600`, and the daemon checks the caller's user id), so only your user can reach it.
- **Your disk.** Isolated copies go to `/tmp/blaze-beam/`, state to `~/.blaze` and a `.blaze/` folder (ignored by git) in each project, and `blaze fix` keeps a checkout under `~/.blaze/worktrees`.

## What the model receives

For `blaze "…"` and `blaze run`, the service sends the model:

- your request;
- the full contents of each file a step edits or creates;
- context from the project: the declared functions and types of the Swift files under `Sources/`, the contents of small Swift files under `Sources/` and `Tests/`, and ranked excerpts of source files (Swift, Python, JavaScript/TypeScript, Go, Rust, Java, Kotlin, Ruby, C-family) chosen by the CLI from the isolated copy, hidden files and folders skipped;
- compiler, test and check output.

**Not sent, by construction:**

- Files git ignores (`.gitignore`): they are not copied into the isolated copy.
- Untracked files that look like secrets, or are larger than 10 MB: dotenv files, private keys, certificates (`.pem`, `.key`, `.p12`, `.pfx`, `.keystore`), `id_*` SSH keys, anything under `.git` or `.ssh`. They are left out of the copy even though they are in your working tree, and Blaze says which ones. (`.env.example`-style files are not treated as secrets.)
- Anything that is not a source file, unless a step names it.
- Secret files cannot be read through the model's file-reading tool either (0.2.4); the same rule that stops Blaze writing them.

**Can still be sent:** the contents of any source file that is tracked, or untracked-but-not-ignored, and that is selected as context or edited, **including a secret written into that source** (a key hard-coded in `config.py`). Keep secrets in ignored files or the environment, not in source. Output from your build and tests is also sent, so a test that prints a secret will send it.

`blaze fix` uses its own checkout (`~/.blaze/worktrees`) which mirrors your working tree including untracked, non-ignored files (secrets among them) on your disk. The model's tools cannot read secret files in it, but the files sit on your disk there until a later `blaze fix` resets that checkout.

## What is enforced while Blaze runs

These stop an action before it happens:

- **Isolation.** A run changes a copy; your tree changes only when you approve, and `blaze approve` refuses to overwrite a file you edited after the run started.
- **Writes.** Every file write the service makes is refused if the real path (symlinks resolved) is outside the workspace, inside `.git` or `.ssh`, or a secret file by name (dotenv files, keys, certificates).
- **Commands.** The service's shell tool runs only `swift build`, `swift test`, a few `swift package` subcommands, `xcodebuild`, and a subset of `git` (`status`, `diff`, `log`, `show`, `add`, `commit`, `ls-files`, `rev-parse`, `blame`, `grep`). There are no shells, no git options that write files or run programs, and environment variables whose names contain KEY, TOKEN, SECRET, PASSWORD, CREDENTIAL or AUTH are removed from the child process.
- **`blaze fix` write scope.** The model-driven loop may write only inside the scope you agreed to, and "done" requires the tests to pass.
- **Reads.** The model's file-reading tool refuses paths outside the workspace and secret files.

## What is checked afterwards (the scope audit)

After a `blaze "…"` or `blaze run` task finishes, the CLI compares the change with limits derived from your sentence, and rejects the run if it exceeds them. This is a **check on the result, not a preventive control**:

- **What it compares:** the git diff of the isolated copy against limits chosen by classifying your request (add, rename, remove, replace, generate, refactor): whether files may be created, deleted or renamed, the maximum number of files and the maximum lines changed. Phrases such as "all call sites" widen the file limit on purpose.
- **What happens on a violation:** in an isolated run, the copy is discarded and nothing reaches your tree. With `--direct` (no copy, clean tree required), the changes are rolled back from a snapshot taken at the start.
- **What it can't do:** it runs after the model and the build/test commands have finished, so it cannot stop anything those did while running; it judges size and kind of change, not whether the change is correct or safe; its limits come from keyword classification of one sentence, so a vague request gets a conservative limit and a long one may get a loose limit; it sees only changes inside the workspace that git reports (not ignored files, `.blaze`, `.build`, `node_modules`, `__pycache__`, or anything outside the workspace); and **outside a git repository it finds nothing to check**, because there is no diff to read.

## What is not confined

Blaze runs as you, with your permissions and network access. There is no operating-system sandbox around the service or its child processes.

- `swift build` and `swift test` execute the project's own code (package manifests, tests, build plugins). A model-written test or manifest runs with your privileges. The write and command rules above govern what *Blaze* does, not what that code does.
- Reads are confined for the model's file-reading tool, not for the tools it asks to run.
- A model's output is untrusted. Review `blaze diff` before `blaze approve`.

## Verifying a download

Each release lists the archive's SHA-256 (also in the Homebrew formula). `blaze-<version>-arm64-macos.tar.gz` contains `blaze`, `blaze-daemon`, `PROVENANCE.txt` (the commit of every component, the toolchain, how the binaries were signed, and the SHA-256 of each binary) and `THIRD_PARTY_NOTICES.txt`. Binaries are ad-hoc signed, not notarized.

## Reporting a vulnerability

Please do not put exploit details in a public issue. Use **Security → Report a vulnerability** on this repository: GitHub private vulnerability reporting sends it to the maintainer only. Include the Blaze version (`blaze --version`) and how to reproduce it.

Supported: the latest release only.

## Known limits

- **Database encryption protects a copied `.blaze/` folder, not you.** The key is a file your user can read, so anything running as you can open the databases. If you delete `~/.blaze/db.key`, existing agent-memory databases cannot be opened: Blaze backs them up and starts with empty memory (your code is not affected). Do not back up `~/.blaze/db.key` into the same place as your project folders. Fragments of your source can appear in stored compiler messages, so treat `.blaze/` as sensitive.
- The optional Radar board's database (off unless you use Radar) still uses a fixed password that is part of Radar's public source, so it is obfuscation, not protection. It holds agent names, task titles and file paths, not file contents.
- The API key is stored in a file readable by your user. Anything running as you can read it. Use a key with a spend limit.
- Binaries are ad-hoc signed, not notarized. Homebrew installs are not quarantined, so Gatekeeper does not block them; a browser-downloaded archive may need `xattr -d com.apple.quarantine blaze blaze-daemon`.
- Blaze's checks show that files parse or build, not that a change is correct.
