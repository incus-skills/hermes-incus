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
