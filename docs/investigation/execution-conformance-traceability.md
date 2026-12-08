# Investigation: Hermes–Incus execution conformance and evidence traceability

- Status: Investigation design; no Incus execution conformance has yet been run by hermes-incus
- Hermes baseline: `NousResearch/hermes-agent` commit `9dcc0aec470f261d7f37eef53428b0532c01d0e4`
- Incus knowledge baseline: `incus-skills/incus-skills` revision `e9384162632acad6a6472ee06000b12d17de98a9`
- Related: [API/CLI/client boundary](incus-api-cli-client-boundary.md), [Hermes environment contract](hermes-environment-contract.md), [capability matrix](capability-matrix.md)

## Purpose and boundary

This investigation establishes a traceable relationship between Hermes' actual environment/process requirements, Incus execution mechanisms, the operational knowledge recorded in the separate `incus-skills` repository, and evidence gathered against the target Incus deployment.

The skills repository is a comparative knowledge source, not a dependency, required architecture, or implementation to adopt. Its API auditing/update workflow includes inspection of the upstream specification, derivation of matching endpoints, and subsequent testing against an operational Incus node API server. Its operational records therefore represent secondary empirical evidence where the record's test provenance supports that status; they are not merely untested interpretations of Swagger.

The aim is not to repeat all Incus API tests. It is to establish whether existing operational evidence applies to the daemon version, transport, topology, instance type and conditions relevant to this plugin, then test Hermes-specific gaps and material discrepancies.

## Evidence classes

Evidence class describes provenance, not an absolute ranking of truth. A source may be authoritative for one question and insufficient for another.

| Class | Source | What it establishes | How hermes-incus uses it |
|---|---|---|---|
| E1 — Specification | Upstream Incus Swagger/OpenAPI at a pinned revision | Declared endpoints, fields, operation shapes and documented protocol surface | Contract reference; does not alone establish operational behaviour |
| E2 — Derived | Endpoint mappings and API-derived documentation in incus-skills | Traceable derivation from the pinned specification | Navigation and test-case construction; not independent operational verification |
| E3 — Operational secondary | incus-skills records backed by its endpoint audit and tests against an operational Incus node API server | Empirical observations under the test environment recorded by that project | Reusable secondary evidence when the specific test, daemon version and conditions are identifiable |
| E4 — Open / unverified | Reports, hypotheses, incomplete provenance, or conditions not covered by E3 | A question or risk, not a confirmed property | Must remain explicitly open; do not silently promote to fact |
| E5 — Primary conformance | Tests run by hermes-incus against its declared target configuration, with reproducible artefacts | Behaviour observed under the plugin's own stated test conditions | Primary evidence for the plugin's compatibility claim |

E3 is not automatically assigned to every paragraph or file in incus-skills. The relevant operational test/provenance must be identifiable. If the exact test, daemon version or conditions cannot be recovered, record the claim as E2 or E4 as appropriate. E5 is local to the declared target matrix; it does not prove universal behaviour across all Incus versions or deployments.

## Execution mode is a first-class dimension

Incus exec mode is not merely a local output-routing choice. The selected mode determines the daemon-side execution and result-delivery contract.

| Mode | API shape | Result path | Live I/O | Cancellation interpretation |
|---|---|---|---|---|
| Recorded-output / non-WebSocket | `record-output=true`, `wait-for-websocket=false` | Wait for operation completion and retrieve recorded stdout/stderr; exit status is represented by final operation metadata | No live stdin/stdout session | Do not assume that cancelling/abandoning the client-side wait terminates the command. Verify the exact operation-cancel semantics separately |
| Live WebSocket | `wait-for-websocket=true` | Four transient channels: stdin, stdout, stderr and control; control reports process completion/exit information | Yes; bidirectional stdin and separate output channels | The exec session is tied to the WebSocket lifecycle; the skills reference documents that closing the exec WebSockets ends the process/session. Descendant/process-group behaviour remains a separate question |

The CLI's `--mode` selection and its `auto` behaviour must be made explicit in tests. Do not infer daemon-side mode solely from whether Python captured local stdout/stderr. Each conformance case must record the actual selected CLI mode or API request flags.

## Hermes-side contract to preserve

At the pinned Hermes baseline, `BaseEnvironment` constructs the Bash script and owns shared session behaviour, including cwd/environment snapshots, command wrapping, output handling, timeout/interrupt wait logic and background/stream process support. The Incus adapter must preserve the supplied Bash invocation and its expected login/non-login semantics; it must not add an unconditional `sh -c` wrapper.

The adapter's process-like handle is expected to support the operations Hermes actually invokes (poll/wait, output draining, stdin where applicable, and termination). Optional stream consumers and long-lived processes are a distinct capability from ordinary one-shot `execute()`. Before implementing, verify the exact call paths and whether the relevant Hermes code serializes concurrent calls on one environment; do not assume either serialization or concurrency from the abstract interface alone.

Hermes timeout enforcement is part of the shared wait path. The backend kill hook therefore needs a defined remote effect. Killing the local CLI process is not proof that the remote command or its descendants have terminated. A remote `setsid` alone is not a solution: a separate remote signalling/control path must be able to identify and signal the process group, and must handle races with natural completion.

## Requirements traceability matrix

The matrix is a plan, not a claim that tests have already passed. Every test result must include mode, CLI/API version, daemon version, instance type, connection path, project, test command/input, expected result, observed result and artefact/report reference.

| ID | Hermes requirement / behaviour | Incus mechanism | Mode dimension | Existing evidence | Primary test / unresolved point |
|---|---|---|---|---|---|
| X-01 | Execute supplied command with Hermes Bash semantics | CLI exec or live WS exec invoking the supplied Bash script | Both, where mode supports the behaviour | Hermes source E5? No; pinned source establishes requirement. Incus mode references E3 subject to provenance | Verify exact argv, login mode, quoting, environment and wrapper markers |
| X-02 | Return stdout, stderr and exit status | Recorded output + final operation metadata; or WS stdout/stderr + control | Both | incus-skills exec/WS references E3 subject to test provenance | Test each result path separately; include non-zero exit and signal termination |
| X-03 | Supply stdin and observe EOF | Live stdin WebSocket | Live WS; recorded mode is not equivalent | WS protocol E3 subject to provenance | Empty input, EOF, large/binary input, early command exit |
| X-04 | Enforce timeout and interrupt | Hermes wait loop invokes backend kill hook; WS session close or another remote control mechanism | Both; expected capabilities differ | Hermes requirement from pinned source; remote kill effect E4 | Timeout while running; inspect direct process and descendants; verify partial output and timeout result |
| X-05 | Separate stdout/stderr under load | Recorded output streams or separate WS channels | Both | E3 subject to provenance | Concurrent high-volume writes; byte counts and hashes; detect interleaving/loss |
| X-06 | Preserve output through fast completion | Operation result retrieval or WS drain/close sequence | Both | RST race report E4 until independently sourced/reproduced | Repeated large-output/fast-exit tests; compare exact bytes and hashes |
| X-07 | Handle long silent commands | Operation wait/polling or live WS plus operation/event handling | Both | Reported 7.5+ event-listener issue E4 for target until verified | Run beyond idle/network timeout; record daemon/CLI versions and whether event stream is involved |
| X-08 | Background process lifetime | Remote process/session lifecycle | Primarily live WS for managed process; test detached child separately | Child-survival report E4; no general process-tree guarantee | Distinguish intended detached process from accidental orphan after client cancellation |
| X-09 | CWD/environment continuity | Hermes wrapper markers and environment snapshot, executed in Bash | Both | Hermes source establishes wrapper requirement | Multiple commands on same environment; verify cwd and environment persistence |
| X-10 | Explicit daemon and project selection | CLI named remote/project flags or explicit REST endpoint/project | Both | Incus CLI/API documentation; verify target configuration | Confirm selected endpoint/project and reject accidental mutable-default routing |
| X-11 | Concurrent execute calls on one environment | Multiple exec operations on one instance | Both | Hermes concurrency behaviour not yet established | Inspect callers and run overlapping commands; establish supported concurrency contract |
| X-12 | Lifecycle operation concurrent with exec | Incus instance operations and operation locks | Not an exec-mode-only property | Async operation/lock behaviour E3 subject to provenance | Race start/stop/delete/config with active exec; determine retryable vs terminal failures |
| X-13 | Recover after transport/event disconnect | Operation state and recorded result reconciliation | Both, but WS recovery is more involved | Skills operational guidance E3 subject to provenance; later-version reports E4 | Determine whether result is recoverable without re-execution; never blindly retry side-effecting commands |
| X-14 | Optional long-lived interactive stream support | Hermes stream interface and Incus live exec channels | Live WS | Hermes optional stream contract; Incus WS protocol E3 subject to provenance | Verify actual Hermes stream call path, PTY expectations, resize/signals and lifecycle |
| X-15 | Cleanup releases the intended resource without destroying externally owned state | Incus exec session close vs instance stop/delete; provider ownership/persistence policy | Independent of exec mode | Hermes cleanup semantics already investigated | Test environment cleanup with persistent, session-scoped and externally managed instances |

For each row, status is one of:
- **Open** — mechanism or requirement not yet established.
- **Secondary evidence** — relevant E3 evidence exists, applicability to target conditions not yet confirmed.
- **Primary verified** — E5 test passed under recorded conditions.
- **Conditional** — passed only for explicitly stated versions/configurations.
- **Accepted limitation** — requirement is deliberately unsupported, with rationale and affected capability stated.

A row must not be marked primary verified merely because the CLI command returned zero or because a related API endpoint exists.

## Concurrency and retry semantics

The adapter should document the concurrency guarantees it actually provides. Investigate Hermes callers and the concrete environment lifecycle before deciding whether same-environment `execute()` calls are serialized or may overlap.

Incus instance exec requests and instance lifecycle operations are not interchangeable. A failure reported after an HTTP 202 may be an asynchronous operation failure (for example, an instance busy/lock condition), not a successful lifecycle action. Retry only when the operation's terminal state and error establish that retry is safe. Do not turn every post-202 failure into an unconditional retry.

The environment class docstring should eventually state the verified concurrency contract and which operations are mutually exclusive. This is a consequence of evidence, not a pre-emptive assumption that all execs serialize or that lifecycle operations always queue.

## Escalation criteria: CLI to direct Python REST/WebSocket

The CLI remains the initial candidate. Escalation is capability-specific: implement only a demonstrated missing capability, and retain CLI use for operations it satisfies.

The following are hypotheses to test, not pre-accepted requirements:

| Trigger | Question to resolve | Evidence needed before escalation |
|---|---|---|
| T1 — asynchronous/detached execute | Does Hermes actually require `execute()` to return while a command continues, or is this already handled by its background-process API? | Trace Hermes call path and show CLI cannot meet it |
| T2 — remote signal delivery | Does the required contract include signalling a running remote process without terminating the entire exec session? | Identify a real Hermes caller and demonstrate CLI limitation |
| T3 — partial output on timeout | Must timed-out execution return output already produced? | Inspect BaseEnvironment result construction and test CLI behaviour |
| T4 — nonblocking stdin | Does Hermes require asynchronous stdin multiplexing, or is the synchronous process-handle contract sufficient? | Trace stream consumers and demonstrate blocking/event-loop impact |
| T5 — cancellation correctness | Does closing/killing the CLI reliably terminate the remote command as Hermes expects? | Reproducible CLI-vs-daemon test, including descendants |
| T6 — completion/output integrity | Can CLI return complete output and reliable completion state under supported network conditions? | Reproducible loss or unrecoverable completion ambiguity |

A failed test does not automatically justify WebSocket reimplementation. First determine whether it is a CLI defect, a deployment/configuration issue, a mismatch between Hermes and the selected mode, or an unsupported Hermes capability. If direct Python WebSockets are justified, the implementation must own the four-channel concurrent handshake, transient fd retrieval, connect timeout, partial-connection cleanup, binary/text frame handling, control messages, keepalive, close ordering and operation-state reconciliation. A Go helper remains a separate last-resort architecture decision.

## Test environment and report schema

Every report must record at minimum:

- Hermes commit and relevant provider/environment implementation.
- Incus CLI version and daemon version/build.
- Incus-skills revision and the specific operational reference/test used as secondary evidence.
- Container image, instance type (initial target: system container), Incus project and relevant profile.
- Connection path: remote TLS or local Unix socket; endpoint identifier without secrets.
- Selected exec mode and exact CLI flags or API request parameters.
- Network path/idle timeout conditions when relevant.
- Test ID, command, stdin fixture, timeout, expected result, observed exit/status, stdout/stderr byte counts and hashes.
- Whether the test is repeated and whether failures are deterministic.
- Raw logs/JSON report location and interpretation.

Never include private keys, client certificates, tokens or secret environment values in reports.

## Exit criteria

The investigation is ready to inform the first `IncusEnvironment` implementation when:

1. The Hermes requirements and actual call paths are traced at the selected compatibility baseline.
2. Every applicable E3 finding is mapped to its test provenance and compared with the target daemon/transport/instance conditions.
3. Hermes-specific gaps and version-sensitive hypotheses have targeted tests.
4. Every matrix row is primary verified, explicitly conditional, or an accepted limitation.
5. The selected execution mode and CLI/API boundary satisfy the required contract without relying on undocumented assumptions.
6. Remote timeout/cancellation behaviour is understood well enough that the adapter does not falsely report local CLI termination as remote process termination.
