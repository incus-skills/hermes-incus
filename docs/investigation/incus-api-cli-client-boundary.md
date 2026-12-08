# Investigation: Incus API, CLI and client-library boundary

- Status: Initial transport strategy selected for a Python plugin; execution semantics require conformance tests
- Related decision: [0003 — Remote TLS primary, local socket optional](../decisions/0003-remote-tls-primary.md)
- Hermes source baseline: NousResearch/hermes-agent commit 9dcc0aec470f261d7f37eef53428b0532c01d0e4
- Incus API knowledge baseline: incus-skills/incus-skills revision e9384162632acad6a6472ee06000b12d17de98a9, Swagger provenance Incus v7.0.1

## The distinction

The Incus Swagger/OpenAPI document is the API contract and capability reference. It is not itself a runtime dependency and does not imply that the plugin must hand-code every endpoint.

The Incus Go client is a language-specific implementation of that API and its streaming protocols. A Python plugin cannot directly import a Go package as an ordinary Python dependency. Using the Go client would mean introducing a separately built Go helper/sidecar, a language binding, or a Go service boundary. That is materially larger than using REST from Python or invoking the Incus CLI.

## Initial Python-side strategy

1. **Swagger/OpenAPI as the authoritative API reference.** Use it to understand endpoint shapes, async operation semantics, request/response fields and version compatibility.
2. **Remote TLS as primary.** Configure an explicit Incus daemon endpoint and TLS trust. Local Unix-socket access remains an optional alternate mode where the Hermes process has legitimate socket access.
3. **Incus CLI as the initial exec transport candidate.** The CLI already implements the Incus exec operation and WebSocket protocol. The Python provider can launch it as a subprocess and let Hermes BaseEnvironment own shared command/session behaviour.
4. **Choose lifecycle/control transport per demonstrated operation.** The CLI may suffice for create/start/query/stop/delete. Direct REST from Python is justified where a specific operation needs structured responses, reliable operation polling, or control not adequately exposed by the CLI. Do not add a generated Python SDK without verifying coverage, maintenance, version compatibility and authentication behaviour.
5. **No Go dependency in the Python plugin for v1.** Read the Go client as a protocol/reference implementation when useful; do not treat it as an importable Python package.

## Escalation threshold

Move beyond the CLI only when a tested Hermes requirement cannot be met reliably through it. Triggers include:
- Required bidirectional streaming, separate stderr, PTY or signal/cancellation semantics cannot be exposed correctly through the CLI subprocess interface.
- Terminating the local CLI does not reliably close or terminate the remote exec operation as required.
- The provider needs operation/WebSocket lifecycle control that the CLI does not expose.
- A supported deployment cannot install or execute the Incus CLI.
- CLI remote configuration or credential handling cannot meet explicit endpoint, project and secret-isolation requirements.

If escalation is necessary, first consider implementing the required REST/WebSocket protocol in Python, using the Swagger contract and Incus WebSocket-session documentation. Introduce a Go helper based on github.com/lxc/incus/v7/client only if the protocol burden, correctness risk or maintenance cost of Python implementation is demonstrated to be unacceptable and a separate helper process is justified. Such a helper needs a stable IPC contract and packaging/lifecycle tests; it is not a casual dependency addition.

## Exec nuance

Incus exec is an asynchronous API operation. Record-output / non-WebSocket mode can suit bounded commands where the caller waits for completion and retrieves recorded output. It is not equivalent to a live interactive process stream.

Hermes BaseEnvironment supports more than one-shot command capture: stdin, timeouts/interrupts, background processes and optional stream consumers matter. A successful simple REST exec therefore does not prove the full Hermes execution contract. Conversely, do not implement the four-channel WebSocket protocol before testing whether the Incus CLI already provides the required process semantics.

The CLI candidate must be tested for stdout/stderr/exit status, stdin and EOF, cwd/environment, timeout and cancellation effects on the remote process, background-process lifetime, non-interactive operation, explicit remote/project selection, and distinction between client, transport, authentication, daemon operation and instance failures.

## Configuration implications

Keep connection configuration separate from environment persistence: daemon endpoint or explicitly selected remote; authentication material or reference to a provisioned Incus client configuration; Incus project; image and instance profile/configuration; environment reuse and persistence semantics.

Do not assume an empty remote string safely means the mutable CLI default. If local socket access is supported, make it an explicit mode. Do not let model-authored commands alter the provider's daemon target.

A restricted TLS identity should be used where supported by the selected Incus version and authorization model. Client-side project selection is not, by itself, project authorization confinement. Validate exact certificate restriction commands against the minimum supported Incus version before publishing setup instructions.

## Non-goals

- No Go dependency in the Python package merely to call the Incus API.
- No reimplementation of CLI functionality without a demonstrated gap.
- No general-purpose Incus SDK as part of this plugin.
- No agent scheduling, cluster membership or migration orchestration.
- No speculative interactive WebSocket support; prove the Hermes stream contract first.

## Source references

- [Incus REST API / Swagger](https://github.com/lxc/incus/blob/main/doc/rest-api.yaml)
- [Incus Go client](https://github.com/lxc/incus/tree/main/client)
- [Pinned Incus WebSocket session reference](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/core/references/websocket-sessions.md)
- [Hermes BaseEnvironment](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/environment.py)
- [Hermes terminal provider contract](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/agent/terminal_env_provider.py)


## Comparative evidence from incus-skills

The maintainer's separate `incus-skills/incus-skills` project was inspected as an evidence source, not as a proposed dependency or implementation to adopt. The inspected revision is `e9384162632acad6a6472ee06000b12d17de98a9`; its README identifies the knowledge tree as a version-pinned, generated/curated Markdown reference with no runtime dependency, and records Incus v7.0.1 as its API baseline.

The exec references clarify two distinct Incus execution modes:

- **Recorded non-WebSocket exec:** `record-output=true`, `wait-for-websocket=false`; the caller waits for the operation and retrieves recorded stdout/stderr. The reference describes this as suitable for bounded commands that do not need a live session.
- **Live WebSocket exec:** an asynchronous operation exposes transient fd tokens for stdin, stdout, stderr and a control channel. The client must fetch operation metadata promptly and establish all four WebSockets concurrently. The control channel carries JSON control/exit information; the other channels carry raw I/O bytes. The reference says a WebSocket drop should be detected and reconciled against operation state.

This reinforces that recorded output is not a substitute for a live process abstraction. It also identifies the protocol complexity a direct REST/WebSocket implementation would own. It does not prove that Hermes needs a direct implementation: the Incus CLI remains the first candidate to test because it already implements the protocol.

### Hermes-specific correction: preserve Bash, not generic shell semantics

The pinned Hermes `BaseEnvironment` builds a Bash script before calling `_run_bash()`. The environment's shared wrapper relies on Bash-specific behaviour and markers for session environment snapshots, cwd persistence and pipeline status. The Incus adapter must execute the supplied script with Bash (including the appropriate login/non-login mode), not unconditionally replace it with `/bin/sh -c`. The `/bin/sh -c` examples in the Incus skills reference demonstrate how to pass a shell command through the raw Incus API; they do not define the shell required by Hermes.

### Timeout and cancellation implications

Hermes' shared wait loop polls a process-like handle, drains its output, watches for interrupts, and calls the backend's `_kill_process()` when interrupted or timed out. Its process abstraction therefore requires more than starting a command and collecting its final output. A local CLI subprocess that is killed must be tested for the fate of the remote exec operation and its descendants. Killing the local client is not, without evidence, proof that the remote process tree is gone.

The Incus skills reference states that closing all four exec WebSockets ends the exec process/session, but it does not establish process-group semantics for descendants. The supplied reports about child survival, event-listener stream loss in Incus 7.5+, and a keepalive/RST race are useful hypotheses for targeted tests; they are not verified by the inspected skills snapshot. In particular, the skills snapshot is based on Incus v7.0.1, so it cannot validate later 7.5 behaviour.

### What transfers, and what does not

| Evidence from incus-skills | Relevance to hermes-incus |
|---|---|
| Four-channel live exec and transient fd map | Directly informs the REST/WebSocket escalation design and its race/concurrency tests |
| Recorded output is non-live and non-cancellable | Rules out assuming it is equivalent to Hermes' process handle |
| Concurrent WebSocket setup and frame discrimination | Concrete protocol requirements if direct WebSocket transport is ever justified |
| Async operation polling and extension gates | Useful for lifecycle/control API work, subject to the actual supported Incus version |
| Markdown skill architecture, generation pipeline, module boundaries | Not an implementation dependency or architecture requirement for this plugin |
| MCP-facing single-tool abstraction | Not evidence that Hermes needs MCP or that this plugin should become an MCP server |

The current transport decision is unchanged: test the CLI against the actual Hermes contract first. If it fails, isolate the demonstrated gap and compare a Python REST/WebSocket implementation with a separately packaged Go helper. Do not import the skills repository, its abstractions, or its MCP framing into the plugin merely because they are available.

Source references:
- [incus-skills README at inspected revision](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/README.md)
- [Incus exec reference](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/instances/references/exec.md)
- [Incus WebSocket sessions reference](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/core/references/websocket-sessions.md)
- [Hermes BaseEnvironment at pinned baseline](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/environment.py)


## Execution-mode and evidence-traceability refinement

The distinction between recorded-output/non-WebSocket exec and live WebSocket exec is now treated as a first-class contract selector, not merely an output-routing detail. The two modes have different result paths and cancellation semantics. Conformance cases must state the selected mode; Python subprocess capture does not establish which daemon-side mode was used. See [execution conformance and evidence traceability](execution-conformance-traceability.md).

The Incus skills repository's operational documentation is not merely inferred from Swagger: its audit/update workflow includes specification inspection, endpoint derivation and testing against an operational Incus node API server. Such records are secondary empirical evidence (E3) when the specific test provenance and conditions are identifiable. They are not automatically primary evidence for this plugin's target daemon, version, transport or topology. hermes-incus primary verification (E5) is reserved for reproducible tests run against its declared target conditions.

Hermes timeout is enforced in the shared BaseEnvironment wait path, which invokes backend process termination. The adapter must establish the remote effect of terminating the local CLI, including descendants; `setsid` without a remote signalling/control mechanism is insufficient. Reported Incus 7.5 event-stream and keepalive/RST behaviours remain hypotheses until tied to source or reproducible tests.
