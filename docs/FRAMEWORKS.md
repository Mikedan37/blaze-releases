# Blaze frameworks and packages

Blaze is built from a set of Swift packages. This page says what each one does, why it is separate, what uses it, and whether it is active in the shipped binaries. It describes release 0.2.12. Dependencies were read from each package's `Package.swift` and the imports; arrows below are real package dependencies, not conceptual links.

"Private" means the source repository is not public; the library is still compiled into the binaries.

## Dependency diagram

*Diagram: package dependencies read from each Package.swift. Dotted arrows are optional or unused.*

```mermaid
flowchart TB
  CLI["AgentCLI<br/>blaze"]
  DAEMON["AgentDaemon<br/>blaze-daemon"]
  CLIENT["AgentDaemonClient"]
  KIT["AgentKit"]
  SHARED["BlazeShared<br/>(+ BlazeFixFlow)"]
  BB["BlazeBinary"]
  EDIT["BlazeEdit"]
  DB["BlazeDB"]
  FSM["BlazeFSM"]
  CORE["AgentCore"]
  RADAR["BlazeRadar<br/>RadarCore"]
  PICO["blaze-pico<br/>PicoLEDControl"]
  SS["swift-syntax"]
  AP["swift-argument-parser"]

  CLI --> CLIENT
  CLI --> KIT
  CLI --> SHARED
  CLI --> BB
  CLI --> SS
  CLI --> AP
  CLIENT --> SHARED
  SHARED --> BB
  KIT --> SHARED
  KIT --> EDIT
  KIT --> DB
  KIT -. "imported, not used" .-> FSM
  DAEMON --> KIT
  DAEMON --> SHARED
  DAEMON --> BB
  DAEMON --> DB
  DAEMON --> CORE
  DAEMON --> RADAR
  DAEMON -. "opt-in BLAZE_HARDWARE=1" .-> PICO
  CORE --> FSM
  CORE --> DB
  RADAR --> DB
  PICO --> BB
```

## Framework reference

| Package | Responsibility | Why it is separate | Used by | Status | Source |
|---|---|---|---|---|---|
| **AgentCLI** | The `blaze` executable: command routing, the model-free SwiftSyntax edit engine, workspace isolation, scope audit, diff/approve/undo/rollback, service management | It is the only part the user runs; keeps the model, credentials and long-running state out of the user's shell process | – (executable) | Active | Private |
| **AgentDaemon** | The `blaze-daemon` executable: socket server, request router, model-provider calls, AgentKit host, Radar host | A persistent process keeps credentials, runtimes and task state across commands | – (executable) | Active | Private |
| **AgentDaemonClient** | Socket client, request serialization, daemon auto-start and recovery, frame classification | Lets any front end talk to the daemon without linking the runtime | AgentCLI | Active | Private |
| **AgentKit** | The agent runtime: `AgentStrategy` (planning prompts, structured output, edit generation), `AgentRuntime` (executor and step state machine), tool interfaces, the check of each step and the repairs while a plan runs, memory | The "brain", separate from both the process that hosts it and the wire protocol | AgentDaemon; AgentCLI (for shared types such as language detection) | Active | Private |
| **BlazeShared** | Wire types (`AgentRequest`, `AgentResponse`, `PlanWorkRequest`, `WorkPlan`…), `BinaryFrame`, `SocketConnection`, socket and lock paths, `BlazeHome`, the single list of model identifiers; the checks that decide what a result may be called (build, covering tests, asks of the request) and the repair loop after a plan; `BlazeFixFlow` (client side of `blaze fix`) | Client and server must agree on every byte and on every result state; one definition prevents drift | AgentCLI, AgentDaemonClient, AgentDaemon, AgentKit | Active | Private |
| **BlazeBinary** | The serialization codec: `BlazeBinaryEncoder`/`Decoder`, `BlazeBinaryCodable`; also framing helpers, compression, an optional encrypted session | A reusable codec independent of Blaze's types | BlazeShared (so everything), AgentCLI, AgentDaemon, blaze-pico | Active (codec only; its crypto, compression and handshake are unused on Blaze's socket) | [Public, MIT](https://github.com/Mikedan37/BlazeBinary) |
| **BlazeEdit** | Anchored edits: `Edit` (find, replace), `EditValidator` (exactly one match), `EditApplier`, `BatchEditApplier` (all-or-nothing), diff generation, acceptance report | Pure string logic with no model or file dependencies, so it is unit-testable in isolation | AgentKit | Active | Private |
| **BlazeDB** | An embedded database for Swift (single file, no server) | A general library that predates Blaze; Blaze uses it for agent memory | AgentKit, AgentDaemon, AgentCore, BlazeRadar | Active | [Public, MIT](https://github.com/Mikedan37/BlazeDB) |
| **BlazeFSM** | A small generic state-machine runner | A general library | AgentCore. AgentKit imports it but does not use it; its workflow state machine is hand-written | **Imported but unused by the agent runtime**; used by AgentCore | [Public, MIT](https://github.com/Mikedan37/BlazeFSM) |
| **AgentCore** | A separate refactoring engine with its own state machine | Earlier design | AgentDaemon, only for consent-record types. The refactoring tool that would call it is a stub that always returns an error, so the planner is no longer told about it | **Legacy / mostly unused** | Private |
| **BlazeRadar** (library `RadarCore`) | A shared board of "who is working on what" for several agents in one repository | Optional multi-agent awareness | AgentDaemon | Optional, off unless `--radar` or `BLAZE_RADAR_SYNC=1` | [Public](https://github.com/Mikedan37/blaze-radar) |
| **blaze-pico** (`PicoLEDControl`) | USB-serial control of a Raspberry Pi Pico board | A hardware experiment | AgentDaemon | **Optional, off** unless the service starts with `BLAZE_HARDWARE=1` | [Public](https://github.com/Mikedan37/blaze-pico) |

Third-party packages in the binaries: **swift-syntax** (parsing and editing Swift in the model-free engine), **swift-argument-parser** (CLI parsing), **swift-crypto** and **swift-asn1** (pulled in by BlazeBinary; not used on Blaze's socket). Licenses are in `THIRD_PARTY_NOTICES.txt` inside each archive.

## Why this split

- **Wire types in their own package (BlazeShared)** so the client and the daemon compile against one definition, and the client does not link the runtime.
- **A separate client library** so lifecycle code (start, recover, classify a reply) is testable without the CLI.
- **The runtime (AgentKit) is independent of the process** hosting it, which is how the daemon, the tests and the CLI's shared types all use it.
- **Pure-logic libraries (BlazeEdit, BlazeBinary)** have no dependence on the rest, so their guarantees (one match per anchor, all-or-nothing batches, strict decoding limits) are tested in isolation.

## Package notes

### BlazeBinary

See [IPC and BlazeBinary](IPC.md) for the byte format, limits, endianness and a real annotated message. In short: schema-less, fixed field order, varint integers, length-prefixed strings and data, no encryption or compression on Blaze's socket.

### BlazeDB

Used here as the agent's memory: saved plans, step results, run history, the persisted workflow-state record (so a task can resume after a crash) and a log, stored in a database file under the project's `.blaze/` folder. It runs inside the daemon process; there is no database server. Recovery limits that matter to Blaze: the database allows one writer, so the daemon keeps one runtime per workspace and releases handles before another component opens the same folder; a corrupted or unreadable file is backed up and recreated rather than repaired. **Encryption.** Since 0.2.5 the database is encrypted with a random per-user key in `~/.blaze/db.key` (owner-only). Earlier releases opened it with one password shared by every build, which anyone with the binary and the file could recover; on first use 0.2.5 copies each such database record by record (ids preserved) into a new one under the per-user key, verifies the copy from disk, then swaps it in, and leaves the original untouched if any step fails. The key protects the databases in a copied `.blaze/` folder. It does not protect the plain-text files beside them, or anything from processes running as you (see [SECURITY.md](../SECURITY.md#what-is-stored)).

### BlazeEdit

- **Anchored edit:** `{find, replace}`. `find` must occur **exactly once** in the file, otherwise the edit is rejected.
- **Batch:** a list of edits applies all-or-nothing. If any anchor is missing, ambiguous or overlaps another, **nothing** is changed and the failure says which one.
- **Find-and-replace** is exact, character for character; surrounding content is not touched, so unrelated lines keep their formatting.
- **Failed anchors:** AgentKit asks the model for edits, applies the batch, and on failure sends the reason back for one more attempt (two attempts total). If both fail, it falls back to asking for the whole file, runs size and sanity guards (a reply that kept under half the lines is rejected), and labels the result "whole-file rewrite after anchored edits failed". Every outcome is logged in `~/.blaze/anchored.log`: `APPLIED`, `RETRY_OR_FALLBACK`, `FALLBACK`, or `NO_CHANGE` for an answer that left the file as it was.
- After each write the file is read back and compared.

### AgentKit

- **`AgentStrategy`**: builds the planning prompt, calls the model with a JSON schema, generates anchored edits, whole-file patches, new files and fixes, and reviews loose plans.
- **`AgentRuntime`**: the executor. Runs the plan step by step through a workflow state machine (executing, retrying, fixing, validating), persists every transition, and finalizes the plan as completed or failed.
- **Planner**: see [The planner](PLANNER.md).
- **Tools**: a registry of tools with a common interface (read file, write file, shell, git, tests…). The shell tool allows only a fixed set of commands; file writes are refused outside the workspace and for secret files; the file-reading tool refuses outside-workspace and secret files.
- **Model interaction**: one provider interface; Anthropic over HTTPS (with prompt caching and schema-constrained replies) is the one used for the documented commands.
- **Checks while a plan runs**: per-language checks (`FileLanguage`), `swift build` in a package, repair attempts screened against destructive "fixes". They do not decide what the result is called: the checks in BlazeShared do, after the plan (see [Run states](RUN-STATES.md)).
- **Memory**: the BlazeDB-backed store above.

### BlazeShared

The shared contract: request and response envelopes, the numeric request types, plan and step models, event models, `BinaryFrame` and `SocketConnection`, the socket path (`AGENTD_SOCKET_PATH` or `/tmp/blaze_agent.sock`), the lock path, `BlazeHome` (honours `$HOME`, so an install can be tried in a scratch home), the one file that lists the model identifiers, and the checks of a finished result with their repair loop. The service runs those checks, so every client gets the same state for the same request.

### AgentCore and BlazeFSM

Both are retained from earlier designs. AgentCore is linked into the daemon only for consent-record types; the refactoring tool that would use it is not operational. BlazeFSM is a dependency of AgentKit by import only; the workflow state machine in AgentKit is a hand-written transition table. Neither is part of what a task does at run time. They are kept to avoid a refactor with no user-visible benefit.
