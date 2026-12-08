# Progress

## 2026-12-08 — Repository established and upstream interface confirmed

### Repository

Created the initial project record in `incus-skills/hermes-incus`.

### Investigation

Inspected the upstream Hermes Agent repository at `main`, commit `9dcc0aec470f261d7f37eef53428b0532c01d0e4`.

Confirmed:
- Hermes has a published `TerminalEnvironmentProvider` ABC in `agent/terminal_env_provider.py`.
- Providers register through `ctx.register_terminal_environment_provider()`.
- The terminal backend factory routes non-built-in backend names to plugin providers.
- The provider contract affects terminal, file, code, lifecycle, cwd/path and optional stream integration.
- The terminal provider environment object is in-process; the documented host-isolated plugin mode cannot carry it.
- A first-party external Singularity/Apptainer plugin exists and provides a concrete implementation precedent.
- Hermes contribution policy favours standalone repositories for third-party backends and forbids plugin-specific core modifications.

### Correction to earlier working assumptions

The earlier proposal's API outline was substantially aligned with the current upstream design, but it was initially presented without verification. The interface is now confirmed directly from upstream source. The earlier broad statement that Hermes might not have a native Incus backend remains unverified as a current upstream fact; the inspected built-in backend table includes local, Docker, Modal, Daytona, Vercel Sandbox, SSH, and a device-specific route, while third-party providers are resolved through the plugin registry.

### Not yet established

- Incus container vs VM support scope.
- Local vs remote Incus daemon support.
- Whether the Incus client should use the API, CLI, or both.
- Instance identity, persistence, lifecycle and recovery semantics.
- Mount, credential, networking and security policy.
- Long-lived process and interactive stream implementation.
- Exact Docker parity requirements.
- Hermes compatibility floor.

### Next

Map the actual Docker implementation and Singularity plugin against the provider contract before writing Incus code.


## 2026-12-08 — Existing Incus skills knowledge base connected

Identified and inspected the existing operational Incus skills repository at pinned revision `e9384162632acad6a6472ee06000b12d17de98a9`, whose source provenance points to Incus v7.0.1 Swagger `doc/rest-api.yaml` (blob `a16c6804c689d0864cb1989cc43902919c4d3fc3`). Relevant material includes the core async-operation and WebSocket-session references, plus instance lifecycle, exec, device, security, limits and state references.

The initial matrix now captures the most consequential semantic differences:
- Incus create and start are separate asynchronous operations.
- Incus exec is an async operation with transient stdin/stdout/stderr/control WebSocket channels.
- Incus SFTP is a separate WebSocket session, with the CLI handling protocol details for file operations.
- Incus containers and VMs have different security and resource-limit semantics.
- Incus mounts and network configuration are expressed as instance devices.

Created `docs/investigation/capability-matrix.md` to track Hermes contract, Docker behaviour, Incus mechanism and unresolved mapping separately. No implementation assumptions have been frozen.


## 2026-12-08 — Hermes BaseEnvironment contract traced

Inspected `terminal_backends/environment.py` and the official Singularity plugin implementation.

Confirmed that Hermes `BaseEnvironment` already owns the shared execution/session machinery: shell environment snapshots, cwd tracking, command wrapping, timeout/interrupt handling, output capture, stdin, and long-lived/background process support. The abstract backend responsibilities are principally `_run_bash()` and `cleanup()`; the official Singularity plugin subclasses this base, launches a local client process for each Bash command, and optionally supplies `exec_prefix()` for interactive stream consumers.

This materially narrows the likely Incus adapter. We should reuse Hermes' base environment rather than implement a parallel terminal/session layer. The remaining transport decision is whether to launch the Incus CLI as the local process (letting it handle the exec WebSocket protocol) or implement the REST/WebSocket protocol directly.

Created `docs/investigation/hermes-environment-contract.md` to preserve the exact contract, candidate architecture, transport questions, lifecycle distinctions and security constraints.

Still unresolved: Incus container vs VM scope; local vs remote daemon target; stable instance identity and persistence policy; required Docker feature parity; stream support; Hermes compatibility floor.


## 2026-12-08 — Initial instance scope decided

Accepted [Decision 0001](docs/decisions/0001-container-first-zfs.md):

- First implementation targets Incus system containers only.
- VM support is deferred. The common provider/environment path should not be burdened with speculative VM branches.
- The maintainer's cluster is standardized on ZFS. This is recorded as deployment context, not a universal plugin prerequisite.
- Incus 7.4 `incus move --refresh` and cold-migration expectations are recorded as infrastructure assumptions to verify against exact versions, pool topology and cluster conditions. Migration is not an initial plugin feature.

Updated PROJECT-STATE and the capability matrix to remove the container-vs-VM scope question. The next unresolved architectural decisions are daemon connectivity (local, remote or both) and instance identity/persistence.


## 2026-12-08 — Wider deployment context clarified; plugin ownership remains bounded

The maintainer clarified that the distributed Hermes-agent architecture is a **context-widening input to plugin design**, not an expansion of the plugin's responsibilities.

The intended composition may include thin orchestrator profiles using advanced-delegation, named sub-agent profiles, an external Hermes cluster-coordination component, persistent Hermes agents running in Incus containers across nodes, and Headscale/Tailscale connectivity. This context makes lifecycle, persistence, identity, reattachment and mobility compatibility important design considerations.

Accepted constraint: **architectural compatibility without architectural ownership**.

The plugin remains responsible for its bounded Incus-backed Hermes integration. It must not absorb agent orchestration, profile delegation, cluster scheduling, leases, heartbeats, capability discovery, reassignment, A2A communication, overlay-network management or cluster-wide migration policy.

Design consequences recorded:
- Keep logical agent identity conceptually distinct from an Incus instance name and node placement, to the extent supported by the provider's actual identity contract.
- Distinguish terminal-environment object lifetime from underlying instance lifetime; cleanup and deletion must follow explicit ownership/persistence semantics.
- Avoid assuming the plugin is the only actor that can inspect or manage an instance.
- Preserve composability with external controllers and coordination systems without hard-coding a particular implementation.
- Treat migration as a compatibility consideration, not a plugin-owned orchestration feature.
- Do not add speculative abstractions or implement adjacent systems merely because they appear in the wider architecture.

Created [Decision 0002](docs/decisions/0002-architectural-compatibility-without-ownership.md) and updated project state, README and the capability/semantics matrix accordingly. The containers-first decision remains unchanged.


## 2026-12-08 — Hermes task identity and cleanup semantics investigated

Inspected the pinned Hermes provider ABC, backend factory, environment lifecycle, Docker backend and hosted-scope implementation, alongside the external Singularity provider/environment.

Findings:
- `task_id` is a context-dependent environment-cache/reuse key, not a universal logical agent identifier. The resolver distinguishes task overrides, non-persistent session isolation, profile/workspace-scoped persistent Docker, delegated-child aliases and hosted-agent identity.
- Hosted scopes use a separate `SandboxIdentity(tenant, agent)`; the ordinary task key is replaced. This is a distinct Hermes mode and must not be assumed for ordinary local profile delegation.
- `container_persistent` and `session_isolated_when_nonpersistent` are Hermes policy signals, not a complete Incus lifecycle specification.
- `BaseEnvironment.cleanup()` means backend-defined resource release. Docker can leave a persistent container running, suspend an idle workspace or remove a session-scoped container. The external Singularity plugin stops its runtime instance while persistent filesystem state is retained separately.
- Therefore, environment-object teardown, Incus instance lifetime and logical agent lifetime must remain distinct.

Created [identity-persistence-cleanup.md](docs/investigation/identity-persistence-cleanup.md), refined the environment contract and capability matrix, and clarified the open question in PROJECT-STATE. No Incus persistence policy was selected and no implementation abstraction was added.


## 2026-12-08 — Incus daemon access boundary investigated

Reused the pinned Incus skills knowledge base to confirm the two documented API access modes: local Unix socket and remote HTTPS authenticated by TLS client certificates.

Clarified three distinct locations: the Hermes/plugin process, the Incus daemon endpoint it controls, and the Incus member currently hosting the instance. A multi-node overlay network may provide reachability, but does not determine the plugin's access mode or transfer network management into plugin scope.

Created [daemon-access-boundary.md](docs/investigation/daemon-access-boundary.md), linked it from PROJECT-STATE and updated the capability matrix. The deployment topology remains open; no local-only or remote-only implementation choice has been made.

## 2026-12-08 — Daemon access options separated from deployment choice

Continued the daemon-access investigation without treating the request to proceed as an answer to the deployment-topology question.

The process hosting Hermes, the Incus daemon endpoint, and the member currently hosting an instance are distinct locations. The deployment could place Hermes on an Incus member using the local Unix socket, outside the cluster using remote TLS, inside an Incus instance using remote TLS, or across a mixture of placements. The wider architecture does not establish which applies.

Expanded `docs/investigation/daemon-access-boundary.md` with the option matrix and topology-independent constraints:
- explicit daemon/client target rather than an accidental ambient default;
- separation of control-plane credentials from commands and mounts in target instances;
- least-privilege daemon authority;
- separation of endpoint identity from instance identity and placement;
- no inference of scheduler/failover responsibility from remote access;
- explicit distinction between endpoint/authentication failures and missing instances.

No connection mode, CLI/API transport, or deployment topology has been selected. The next decision still requires the maintainer's intended Hermes process placement and initial access requirements.

## 2026-12-08 — Incus remote configuration and authorization examined

Checked current official Incus documentation in addition to the pinned Incus v7.0.1 skills snapshot.

Findings:
- The CLI supports multiple named remotes, a predefined local remote, mutable default-remote selection, per-remote project selection and remote-specific TLS client credentials.
- Depending on the mutable default remote would make provider operations sensitive to ambient user configuration; the adapter must select its daemon target explicitly.
- A selected/default project is not an authorization boundary. Restricted TLS client certificates can be limited to specified projects.
- The pinned skills snapshot records TLS remote authentication; current official documentation also describes OIDC. Authentication support must be checked against the actual Incus compatibility floor.

The transport comparison now records the CLI as the lower-protocol-complexity candidate because it reuses Incus client configuration and protocol handling, while still requiring explicit endpoint/project selection and tested process semantics. Direct REST/WebSocket remains an option if a demonstrated requirement justifies owning the protocol details.

No CLI/API transport, authentication mode or deployment topology has been selected.



## 2026-12-08 — Remote-first access and API/CLI/client boundary selected

The maintainer selected remote HTTPS/TLS client-certificate access as the primary Incus connection path, with local Unix-socket access as an optional local mode. This removes Hermes process placement as a prerequisite for connecting to Incus while preserving a local optimisation where appropriate. Project selection remains distinct from server-side authorization confinement; least-privilege, project-restricted TLS credentials are preferred where supported by the chosen Incus version.

The API/client boundary is now explicit:
- Swagger/OpenAPI is the API contract and capability reference, not a runtime dependency.
- The Incus CLI is the initial exec transport candidate because it already implements Incus exec and its WebSocket protocol; its behaviour must be tested against Hermes BaseEnvironment.
- Direct Python REST is appropriate for specific lifecycle/control operations when it provides a demonstrated advantage; generated SDKs require a separate coverage/maintenance/version review.
- No Go dependency is planned for the Python plugin v1. The Go client is a reference implementation. A Go helper/sidecar is an escalation only if Python/CLI options demonstrably fail and the helper boundary is justified.

Recorded Decision 0003, updated the daemon-access investigation and project state, and created [incus-api-cli-client-boundary.md](docs/investigation/incus-api-cli-client-boundary.md). The exact remote configuration/credential provisioning mechanism and CLI exec conformance remain open.


## 2026-12-08 — Comparative exec-protocol evidence reviewed from incus-skills

Inspected the user's separate `incus-skills/incus-skills` repository at revision `e9384162632acad6a6472ee06000b12d17de98a9`, specifically its README, instance exec reference, endpoint map, async-operation reference and WebSocket-session reference. This was used as comparative evidence only; no dependency or wholesale adoption is proposed.

Findings relevant to the Hermes adapter:
- Incus recorded-output exec and live WebSocket exec are distinct modes. Recorded output is not a live, cancellable process stream.
- Live exec uses four transient WebSocket channels (stdin, stdout, stderr, control); the client must retrieve the operation metadata promptly and connect all four concurrently.
- The control channel carries control/exit information; I/O channels carry raw bytes. The API reference explicitly calls out concurrent reads/writes, timeout handling, and operation-state checks after a WebSocket drop.
- The inspected skills tree is a Markdown knowledge base with no runtime dependency and is pinned to an Incus v7.0.1 API baseline. It cannot verify claims about later Incus 7.5 behaviour.

Cross-checking the pinned Hermes source exposed an important shell-contract refinement: `BaseEnvironment` supplies a Bash script to `_run_bash()`; the Incus adapter must preserve Bash semantics and the login/non-login mode rather than blindly wrapping commands in `/bin/sh -c`.

Hermes' wait loop also requires a process-like handle with polling, output draining, stdin support and a kill path used on timeout/interruption. Therefore local CLI termination must be tested against remote process and descendant lifetime; it cannot be assumed to kill the remote process tree. The supplied reports about child survival, Incus 7.5 event-listener fragility and a keepalive/RST race remain test hypotheses pending independent verification.

Updated `docs/investigation/incus-api-cli-client-boundary.md` with the comparison and its implications. The selected transport strategy is unchanged: CLI first, direct Python REST/WebSocket only for a demonstrated gap, and no Go runtime dependency without a separate justification.


## 2026-12-08 — Execution conformance and evidence traceability formalised

Created [execution-conformance-traceability.md](docs/investigation/execution-conformance-traceability.md) and integrated it into the API/CLI/client boundary investigation, capability matrix and project state.

The maintainer clarified that the separate incus-skills audit/update process includes inspection of the upstream specification, derivation of matching endpoints, and subsequent testing against an operational Incus node API server. Accordingly, incus-skills operational records are treated as secondary empirical evidence where the specific test provenance and conditions are identifiable—not as merely untested derivations. hermes-incus primary verification remains reserved for reproducible tests against its own declared target conditions.

The new traceability model distinguishes specification (E1), API-derived documentation (E2), incus-skills operational evidence (E3), open/unverified claims (E4), and hermes-incus primary conformance (E5). It makes recorded-output/non-WebSocket and live WebSocket exec separate execution modes and requires a mode dimension in every applicable test. It also records the four-channel handshake, timeout/cancellation implications, remote descendant-process uncertainty, output integrity, long-silent-command hypotheses, explicit endpoint/project selection, concurrency questions and mode-specific result paths.

The proposed CLI-to-WebSocket escalation triggers are explicitly hypotheses pending confirmation against Hermes call paths. No implementation or transport change has been made. The next work is to map the existing incus-skills operational tests to E3 evidence with provenance, then run only the target-specific and Hermes-specific gaps against the selected daemon configuration.
