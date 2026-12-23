# Security

## What Blaze can touch

- **Your files.** Blaze edits files in the directory you run it in. In a git repository `blaze run` edits an isolated copy and waits for `blaze approve`; `blaze undo` discards it. Outside a git repository it edits in place.
- **Your Anthropic API key.** `blaze setup` stores it in `~/.blaze/credentials` with mode `0600` (owner only). Blaze never prints it, never puts it on a command line and does not copy it into the launchd job when that file exists. Only `blaze-daemon` reads it.
- **The network.** The documented commands (`blaze "…"`, `blaze run`, `blaze fix`) contact only the Anthropic API (`https://api.anthropic.com`), from the background service. There is no telemetry or update check. The text sent is your request plus the parts of your files the task needs. Other commands listed in `blaze --help` (`chat`, `create`, `scaffold`, Cursor integration) are operator tooling: some call a model from the CLI process itself, and a request that names no model can go to a local Ollama server on `localhost:11434`. Do not use them with a key you cannot spare until you have read their `--help`.
- **The local socket.** The CLI talks to `blaze-daemon` over a Unix socket (`/tmp/blaze_agent.sock`, mode `0600`), so only your user can reach it.

## What Blaze does not do

- It does not run as root and does not ask for elevated privileges.
- It does not upload your repository, history or credentials anywhere except the model API calls above.
- It does not install anything outside `/opt/homebrew` (Homebrew) and, when you run `blaze setup`, the launchd job `~/Library/LaunchAgents/com.blaze.agentdaemon.plist` and `~/.blaze`. It also writes isolated checkouts to `/tmp/blaze-beam/` and a `.blaze/` folder in each project you run it in.

## Verifying a download

Each release lists the archive's SHA-256 (also in the Homebrew formula). `blaze-<version>-arm64-macos.tar.gz` contains `blaze`, `blaze-daemon` and `PROVENANCE.txt`, which names the source commit of every component and the toolchain. Binaries are ad-hoc signed, not notarized.

## Reporting a vulnerability

Please do not put exploit details in a public issue. Use **Security → Report a vulnerability** on this repository: GitHub private vulnerability reporting sends it to the maintainer only. Include the Blaze version (`blaze --version`) and how to reproduce it.

Supported: the latest release only.

## Known limits

- The API key is stored in a file readable by your user. Anything running as you can read it. Use a key with a spend limit.
- Binaries are ad-hoc signed, not notarized. Homebrew installs are not quarantined, so Gatekeeper does not block them; a browser-downloaded archive may need `xattr -d com.apple.quarantine blaze blaze-daemon`.
- Model output is untrusted. Blaze's checks show that files parse or build, not that a change is correct. Review `blaze diff` before `blaze approve`.
