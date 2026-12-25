# IPC and BlazeBinary: how `blaze` talks to `blaze-daemon`

Blaze uses a small custom RPC stack over a Unix domain socket. This page documents it as implemented in release 0.2.12. The framing, the envelope and the codec are the same as in 0.2.4; later releases only appended optional fields to replies. Three layers are easy to conflate:

| Layer | What it does | Where it lives |
|---|---|---|
| **Serialization** | Turns a Swift value into bytes and back | [BlazeBinary](https://github.com/Mikedan37/BlazeBinary) (public, MIT) |
| **Framing** | Marks where one message ends on a byte stream | `BlazeShared` (`BinaryFrame`, `SocketConnection`) |
| **Transport + RPC dispatch** | Moves bytes; picks a handler from a numeric request type | Unix socket; `AgentDaemonClient` (client) and `AgentDaemon` router (server) |

## Layered diagram

*Diagram: the client and server stacks, from the command down to the socket and back up to the AgentKit runtime.*

```mermaid
flowchart LR
  subgraph C["blaze process"]
    c1["AgentCLI<br/>command"] --> c2["AgentDaemonClient<br/>builds AgentRequest"]
    c2 --> c3["BlazeShared wire types<br/>PlanWorkRequest ..."]
    c3 --> c4["BlazeBinary encoder"]
    c4 --> c5["Frame: UInt32 LE length + payload"]
  end
  c5 == "Unix domain socket<br/>/tmp/blaze_agent.sock" ==> s5
  subgraph S["blaze-daemon process"]
    s5["Frame reader<br/>max 8 MiB"] --> s4["BlazeBinary decoder"]
    s4 --> s3["AgentRequest<br/>requestID, type, payload"]
    s3 --> s2["Router: switch on type"]
    s2 --> s1["AgentKit<br/>plan and execute"]
  end
  s1 -. "event frames, then final reply" .-> c5
```

## Message framing and serialization

*Diagram: the bytes of one framed request, and how decoding reads them back in the same order.*

```mermaid
flowchart LR
  subgraph frame["Frame on the socket"]
    direction LR
    len["4 bytes<br/>payload length<br/>UInt32, little-endian"] --> payload["payload<br/>(BlazeBinary bytes)"]
  end
  subgraph env["AgentRequest payload"]
    direction LR
    rid["requestID<br/>varint length 36<br/>+ UUID text"] --> typ["type<br/>Int, zigzag varint"] --> body["payload<br/>varint length<br/>+ bytes"]
  end
  subgraph inner["Request body (for example PlanWorkRequest)"]
    direction LR
    f1["field 1<br/>String or Int"] --> f2["field 2"] --> f3["field n"]
  end
  payload --> env
  body --> inner
```

The decoder reads fields in the order the encoder wrote them; nothing on the wire names a field.

## One request, end to end

1. The user runs `blaze run "…"`. `AgentCLI` routes the command.
2. `AgentDaemonClient` builds an `AgentRequest` (request id, request type, payload).
3. The request payload is a typed struct from `BlazeShared` (for `blaze run`, a `PlanWorkRequest`), which is serialized with BlazeBinary and stored as bytes inside the envelope.
4. BlazeBinary serializes the envelope.
5. The framing layer prepends a 4-byte little-endian length.
6. The bytes are written to the Unix domain socket.
7. The kernel delivers them to the daemon's accepted connection.
8. `AgentDaemon` checks the caller, reads one frame, decodes the `AgentRequest`, and dispatches on the request type.
9. `AgentKit` plans and executes. While it works, the daemon writes progress ("event") frames on the same connection.
10. The daemon builds and tests the result, asks for repairs if needed, writes a final reply frame and closes the connection.
11. The client decodes the reply and the CLI prints the result. The live display is drawn from the event frames. With `--confirm` or `--max-files` the approved plan runs in a second request (`executePlan`), which asks for event frames with a trailing field; a service older than 0.2.12 sends none there, and the CLI then polls `getTaskStatus` on another connection every 1.5 s.

*Diagram: one `plan` request that executes, with its progress frames and the checks before the reply.*

```mermaid
sequenceDiagram
  participant CLI as blaze (AgentCLI)
  participant CL as AgentDaemonClient
  participant S as Unix socket
  participant D as blaze-daemon
  participant K as AgentKit
  participant A as Anthropic API
  CLI->>CL: planWork(goal, workspace)
  CL->>S: connect, write frame (type 3, plan)
  S->>D: accept, uid check
  D->>D: decode AgentRequest, route
  D->>K: run(goal)
  K->>A: planner request (HTTPS)
  A-->>K: structured plan
  K->>A: edit requests per step
  A-->>K: anchored edits
  D-->>CL: event frames (progress)
  K-->>D: finished plan
  D->>D: build, covering tests, up to two repairs
  D-->>CL: event frames (checks)
  D-->>CL: final PlanWorkResponse frame
  D->>S: close connection
  CL-->>CLI: result
```

## Transport facts

| Item | Value |
|---|---|
| Socket | Unix domain stream socket. Path `/tmp/blaze_agent.sock`; override with `AGENTD_SOCKET_PATH` |
| Permissions | Mode `0600`, set right after `bind` |
| Peer identity | The daemon calls `getpeereid` and closes the connection unless the caller's user id equals its own |
| Network | None. Nothing listens on a TCP port |
| Frame header | `UInt32`, **little-endian**, number of payload bytes; no magic number, flags or version |
| Frame limit | 8 MiB in each direction; length 0 is invalid |
| Connection lifecycle | **One request per connection.** The server handles one frame, replies and closes; the client closes after each reply |
| Streaming | During a `plan` request, and an `executePlan` request that asks for it, the server may write extra event frames before the final reply on the same connection |
| Server limits | 256 connections, 12 concurrent requests; beyond that the reply says the daemon is saturated |
| Timeouts | Per request class on the server. A `plan` request that executes gets 180 s for planning and editing plus the budget for checks and repairs (`BLAZE_DAEMON_VERIFY_BUDGET`, 300 s): 480 s by default. A `plan` request that only plans, and `executePlan`, get 300 s. Most other requests get 8 s. The client waits up to 660 s for the next frame of a run, and the CLI stops a run earlier when nothing is reported for 180 s (`--planner-timeout-sec`) |
| Optional token | The daemon can require a 32-byte token (`AGENTD_AUTH=1`), but the shipped client does not send one. It is off by default and should be left off |

The socket's real protection is filesystem mode plus the uid check; there is no handshake and no encryption on the socket. Both ends run as you on one machine.

## Request identifiers and dispatch

A request has a UUID **request id** (a string on the wire) and a numeric **request type**. The reply carries the same request id. Types in use (stable wire values; adding a value is compatible, changing one is not):

| Type | Name | Used for |
|---|---|---|
| 0, 7 | `fixError`, `fixFile` | Older fix pipeline |
| 1 | `analyze` | Workspace analysis |
| 2 | `executePlan` | Execute an approved plan; streams events when the request asks for them |
| 3 | `plan` | **Main entry for `blaze run` and `blaze fix`**: plan and, if asked, execute; streams events |
| 4 | `toolCall` | Run one tool |
| 8 | `runtimeStatus` | Liveness and version probe (`blaze doctor`) |
| 14–16 | `listIncompleteTasks`, `resumeTask`, `getTaskStatus` | Task lifecycle and progress polling |
| 17 | `subscribeTaskEvents` | Event stream of one task |
| 21 | `cancelPlan` | Stop a task (Ctrl+C, `blaze stop`) |
| 23–29 | `registerAgent` … `markClosed` | Radar board |
| 11–13 | hardware requests | Only with `BLAZE_HARDWARE=1` |
| 19, 20, 22 | `approvePlan`, `executeApprovedPlan`, `getPlan` | Declared, **not implemented** |

## BlazeBinary: how values become bytes

BlazeBinary is a hand-written, schema-less binary codec. Types conform to `BlazeBinaryCodable` and write their fields in a fixed order; the decoder reads the same fields in the same order. There are no field tags, names or type markers on the wire, so a field cannot be added, removed or reordered without both ends agreeing.

| Swift type | Encoding |
|---|---|
| `Int` | Zigzag mapping, then unsigned LEB128 varint (1–10 bytes) |
| `UInt16`, `UInt32`, `UInt64` | Fixed width, **big-endian** |
| `Bool` | One byte, `0x00` or `0x01` (any other value is a decode error) |
| `Float`, `Double` | IEEE 754 bit pattern, big-endian |
| `String` | Varint byte count, then UTF-8 bytes |
| `Data` | Varint byte count, then raw bytes |
| `[T]` | Varint element count, then each element |
| `T?` | A `Bool` presence flag, then the value if present |
| Enum with raw values (`RequestType`) | The raw value as an `Int` |
| Struct | Its fields in declaration order; a nested struct is written inline, or as a `Data` blob when the outer type stores a pre-encoded payload (as `AgentRequest.payload` does) |

Notes that matter in practice:

- **Two byte orders.** The frame header is little-endian; BlazeBinary's fixed-width integers and floats are big-endian. Most Blaze fields are `Int` (varint, no byte order) or strings.
- **Limits.** The decoder rejects a single field or array longer than 10 MiB by default, and rejects a varint longer than 10 bytes. A truncated buffer is a decode error, not a crash.
- **Errors.** Decoding throws `BlazeBinaryError` (truncated, invalid varint, invalid value). The daemon answers a malformed request with a failure reply where it can.
- **Compatibility.** The codec itself can prefix a schema version byte pair, but Blaze does not use it. Compatibility is by convention: the response envelope carries a protocol version (currently 2) and optional trailing fields are appended at the end, but a request carries no version and the two ends do not negotiate. A client and daemon from different releases may disagree about a payload; that is why `blaze doctor` warns when the running daemon is not the installed one, and why the client reports "restart the daemon" if a reply does not decode as the type it expects.
- **What it is not.** Blaze does not use BlazeBinary's optional encryption, handshake or compression on the socket, and does not claim zero-copy or a speed advantage. The BlazeBinary library contains those features (and `swift-crypto` is linked because of them); they are unused here.

### A real message, byte by byte

Generated by encoding synthetic values with the actual `BlazeShared` and BlazeBinary code from the 0.2.4 sources: a `runtimeStatus` request (type 8, empty payload) with request id `00000000-0000-4000-8000-000000000001`.

```text
27 00 00 00                       frame header: payload is 0x27 = 39 bytes (UInt32, little-endian)
24                                requestID: string, varint length 0x24 = 36
30 30 30 30 30 30 30 30 2d 30 30 30 30 2d 34 30 30 30 2d 38 30 30 30 2d
30 30 30 30 30 30 30 30 30 30 30 31    "00000000-0000-4000-8000-000000000001" (UTF-8)
10                                type: Int 8 → zigzag 16 = 0x10
00                                payload: Data of length 0
```

And the reply to it, here a success with the message `ok provider=anthropic` (the real daemon's message has more key=value pairs):

```text
40 00 00 00                       frame header: 64-byte payload
04                                version: Int 2 → zigzag 4
24 <36 bytes of UUID text>        requestID (same as the request)
01                                success: true
15 6f 6b 20 70 72 6f 76 69 64 65 72 3d 61 6e 74 68 72 6f 70 69 63
                                  message: length 0x15 = 21, "ok provider=anthropic"
00                                patches: count 0
00                                errorDetails: absent (Bool false)
00                                data: absent (Bool false)
```

A `plan` request (type 3) differs only in the type byte (`06`, zigzag of 3) and in carrying a `PlanWorkRequest` (workspace path, goal, model, execution flags) as the payload bytes.

### Decoding replies

A `plan` reply can be a stream of progress frames followed by a final frame, and frames have no type tag. The client therefore decodes by trying the expected shapes in order (the final plan response, then a generic reply, then an event), and classifies the result: final, refusal, event, a reply for a different request id, or undecodable. A frame that matches none gives the "restart the daemon" message rather than being silently treated as progress. This is the least rigid part of the protocol; a leading type tag would fix it but would break compatibility in both directions, so it was deliberately not changed.

## What a plan reply carries

| Field | Answers |
|---|---|
| `success` | Were the plan's steps applied? |
| `verification` | What did the checks find? One of `verified`, `built`, `partial`, `failed`, `unverified`, with the build, the tests, the asks of the request and the repair attempts |
| `report` | What did it cost? Run id, time by phase, model usage by phase and by model (since 0.2.12) |

`verification` and `report` are optional JSON fields at the end of the reply, which an older client ignores. **`success` alone does not mean that the result is good.** An absent `verification` must never be read as `verified`. The states are defined in [Run states](RUN-STATES.md).

## Editing a repository in place

A request that executes edits the folder it names. `blaze run` names its isolated copy. For any other folder inside a Git repository the daemon refuses with `direct_edit_requires_opt_in`, unless the client marks the request as a direct edit, the folder is one of Blaze's copies, or the service runs with `BLAZE_ALLOW_DIRECT_GIT=1`. Outside Git there is nothing to isolate, and the request is accepted.

## Daemon lifecycle and the socket

- **launchd.** `blaze setup` writes `~/Library/LaunchAgents/com.blaze.agentdaemon.plist` (`RunAtLoad`, `KeepAlive`, logs under `~/.blaze/logs/`) and starts it. The job names a path that survives an upgrade (`/opt/homebrew/opt/blazeagent/bin/blaze-daemon`), and carries `HOME`, a short `PATH`, the model settings that were set in your shell, and `AGENTD_SOCKET_PATH` when it was set. The key is read from `~/.blaze/credentials`, not copied into the plist, when that file exists.
- **Process lock.** The daemon takes an exclusive `flock` on `~/.blaze/daemon.lock` and writes its pid. The operating system drops the lock on any exit, including SIGKILL, so a crash never leaves a stale lock.
- **Stale sockets.** The client removes a socket file only if connecting to it is refused.
- **Auto-start.** If the daemon is not running, the client loads the installed launchd job, after rewriting its program if that file is gone, or else starts the `blaze-daemon` that sits beside `blaze`. Set `BLAZE_DAEMON_AUTOSTART=0` to turn this off.
- **Restart.** `blaze daemon restart` after an upgrade. Starting and restarting wait up to 30 s for the socket to answer, and exit 1 with the reason when it does not.

## Comparison with Apple XPC

Blaze did not use XPC; it implements a small RPC stack over Unix sockets. This is a description of the differences, not a claim that either is better. **No latency or throughput comparison with XPC has been measured, and none is claimed.**

| | Blaze IPC | Apple XPC |
|---|---|---|
| Client abstraction | `AgentDaemonClient`, a hand-written async client with a request serializer | `NSXPCConnection` / `xpc_connection_t`; Swift remote-object proxies |
| Interface definition | Swift structs in `BlazeShared` plus a numeric `RequestType` enum | An Objective-C protocol (`NSXPCConnection`) or dictionary messages (`xpc_object_t`) |
| Serialization | BlazeBinary (varint/big-endian fields, no tags) | Secure coding (`NSSecureCoding`) or the `xpc_object_t` dictionary types |
| Framing | A 4-byte little-endian length prefix, max 8 MiB, one request per connection | Handled by the system; messages are discrete, not a byte stream |
| Transport | Unix domain stream socket on the filesystem | Mach ports, managed by the system |
| Kernel primitives | `socket`, `bind`, `listen`, `accept`, `send`/`recv` | Mach messaging |
| Dispatch | A `switch` on the numeric request type in the router | The exported object's methods |
| Process identity | `getpeereid` uid check plus socket file mode | Audit tokens; code-signing requirements can be enforced by the system |
| Service lifecycle | A launchd job with `KeepAlive` managed by `blaze setup`, plus a lock file | launchd-managed XPC services, on-demand launch, sandbox and entitlements integration |
| Portability | Unix sockets exist on Linux, but only macOS on Apple Silicon is built and tested | Apple platforms only |

Why keep the socket design: it works unchanged with plain command-line tools, is easy to test with a scratch socket path and home directory (the release tests do this), and keeps the wire format independent of Apple frameworks, which would matter if a future port were attempted. That is potential portability only; no other platform is supported today. The cost is that Blaze must implement framing, dispatch and compatibility itself, and the system provides no automatic code-signing identity check for the peer.
