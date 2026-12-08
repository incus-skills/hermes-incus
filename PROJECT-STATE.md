# Project State

## Purpose

Investigate and build an external Hermes Agent terminal-environment plugin backed by Incus. The intended capability is an Incus-based alternative to Hermes' Docker execution environment, integrated through Hermes' supported plugin interfaces rather than an Incus-specific fork of Hermes core.

The repository is the durable record of the investigation. Keep verified upstream behaviour, Incus behaviour, design hypotheses, decisions, and unresolved questions distinguishable.

The wider intended deployment context is a distributed Hermes agent system: thin orchestrator profiles delegate to named agent profiles; external coordination may schedule and coordinate agents across Incus nodes; Incus provides their execution environments; and Headscale/Tailscale may provide node connectivity. This context informs compatibility requirements, but does not expand this plugin's ownership.

## Current status

**Phase:** upstream contract discovery and adapter design.

**Implementation status:** no plugin code exists yet.

**Verified architectural finding:** current Hermes Agent has a first-class terminal-environment provider plugin interface. A standalone plugin repository is the intended extension model for third-party terminal backends. The earlier assumption that a custom terminal provider API might need to be invented is superseded by the upstream source evidence below.

## Upstream reference

- Repository: https://github.com/NousResearch/hermes-agent
- Branch inspected: `main`
- Commit observed: `9dcc0aec470f261d7f37eef53428b0532c01d0e4`
- Inspection date: 2026-12-08
- Treat this commit as the evidence baseline for the initial investigation, not as a permanent compatibility target. Re-check upstream before implementation and before declaring compatibility.

### Verified Hermes facts

1. `agent/terminal_env_provider.py` defines `TerminalEnvironmentProvider`.
2. A plugin registers an instance with `ctx.register_terminal_environment_provider(provider)`.
3. `terminal_backends/backends.py` routes unknown built-in backend names through the registered plugin provider and calls `create_environment(...)`.
4. The provider's `create_environment` contract accepts `cwd`, `timeout`, `task_id`, optional `image`, `container_config`, and `**kwargs`. The latter must tolerate future unknown keys.
5. Provider classification properties include:
   - `is_remote`
   - `is_container`
   - `skip_container_guards`
   - `cache_path_base`
   - `strip_env_keys`
   - `session_isolated_when_nonpersistent`
   - `default_cwd`
   - `supports_streams`
   - `serves_hosted_scopes`
6. The provider interface participates in more than command execution. Hermes documents integration with terminal, code execution, file tools, setup, dashboard backend selection, status/doctor, environment prompt hints, path/cwd handling, background processes, and optional desktop/browser streams.
7. A terminal provider's environment object is used in-process. Hermes documents that terminal providers are not compatible with `plugins.isolation: host` because the live environment object cannot cross that host boundary.
8. Hermes root `AGENTS.md` says new third-party products belong in standalone plugin repositories and plugins must use published APIs / `ctx`, not modify core files.
9. The official Singularity/Apptainer backend is an external plugin in `NousResearch/hermes-official-plugins`. It is a concrete reference implementation and catalog entry, not merely an illustrative example.

### Primary upstream evidence

- [Root contribution and architecture rules](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/AGENTS.md)
- [Plugin-specific rules](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/plugins/AGENTS.md)
- [Terminal provider ABC](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/agent/terminal_env_provider.py)
- [Terminal environment plugin guide](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/website/docs/developer-guide/terminal-environment-plugin.md)
- [Terminal backend factory](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/backends.py)
- [Terminal backend configuration and classification](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/config.py)
- [Plugin context registration API](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/hermes_cli/plugins_context.py)
- [Official Singularity provider](https://github.com/NousResearch/hermes-official-plugins/tree/main/singularity)

## Architectural context and ownership boundary

The plugin is being designed with a wider distributed Hermes-agent architecture in view, including profile-based delegation, external cluster coordination, persistent agents distributed across Incus nodes, and possible movement of their Incus execution environments between nodes. These are context and compatibility pressures, not a mandate for this plugin to implement the surrounding system.

**Architectural compatibility without architectural ownership** is an accepted project constraint (see [Decision 0002](docs/decisions/0002-architectural-compatibility-without-ownership.md)). The plugin owns its bounded Incus/Hermes integration. It does not own agent orchestration, profile delegation, cluster scheduling, leases, heartbeats, capability discovery, reassignment, A2A communication, overlay-network management, or cluster-wide migration policy.

Design implications:
- Do not bind logical agent identity to an Incus node or transient container name where the provider contract permits a stable external identity.
- Distinguish terminal-environment object lifetime from Incus instance lifetime; cleanup must follow explicit ownership/persistence semantics and must not accidentally destroy externally managed persistent agents.
- Keep daemon access, instance references and lifecycle operations composable with external controllers; do not assume the plugin is the sole actor managing an instance.
- Do not embed a scheduler, cluster membership protocol, lease manager, agent supervisor or migration coordinator in the plugin.
- Do not require a particular cluster coordinator, delegation plugin, Headscale/Tailscale deployment or storage topology as a universal plugin dependency.
- Treat migration compatibility as a design consideration for identity, reattachment and lifecycle semantics, not as a requirement to implement migration orchestration.
- Keep these as design constraints and test questions, not speculative features or abstractions. Implement only what the Hermes provider contract and demonstrated Incus integration require.

## Scope under investigation

The phrase "Incus to the same extent as Docker" is not yet reduced to a feature checklist. Investigate the following capabilities separately; do not assume they are all required for a first usable release.

- Selecting an Incus backend through Hermes configuration and setup.
- Creating, starting, resuming, stopping, deleting, and recovering Incus instances.
- Supporting Incus system containers in the first implementation. VM support is deferred by [Decision 0001](docs/decisions/0001-container-first-zfs.md).
- Running foreground commands with correct cwd, environment, timeout, exit status, stdout/stderr, and cancellation semantics.
- Supporting long-lived/background processes and interactive stdin/stdout streams.
- Making Hermes file tools and code execution operate on the same filesystem as terminal commands.
- Defining persistence and identity across turns, sessions, Hermes process restarts, and profiles. Do not equate `task_id` with logical agent identity or `cleanup()` with instance deletion.
- Mapping CPU, memory, disk, and other resource controls.
- Defining network policy and the security boundary for the instance.
- Defining host-path mounts, project/workspace access, and credential/skill visibility.
- Supporting optional screen/computer-use/browser placement if Incus can satisfy the stream contract.
- Providing cheap availability checks, setup instructions, status and doctor diagnostics.
- Testing cleanup, crash recovery, concurrent sessions, and isolation.

## Initial design constraints

- **No implementation contract is frozen yet.** The provider ABC is confirmed; Incus API choices, environment object shape, and lifecycle model are not.
- **Containers first.** The initial implementation and tests target Incus system containers only. VM support is deferred; keep the provider design reasonably extensible but do not introduce VM branches or abstractions without a concrete need.
- **Architectural compatibility without architectural ownership.** The wider distributed-agent architecture informs identity, persistence, cleanup, reattachment and composability decisions. The plugin does not implement orchestration, cluster coordination, agent delegation, A2A, node networking or migration policy.
- **ZFS deployment baseline.** The maintainer has standardized the target cluster on ZFS. Treat this as deployment context, not a plugin-wide storage requirement. Verify Incus 7.4 refresh-migration constraints before relying on them; migration is not an initial plugin feature.
- **Do not infer Docker semantics from matching option names.** Map each Hermes behaviour to an Incus capability and record mismatches explicitly.
- **Preserve the security meaning of provider flags.** In particular, `skip_container_guards` is a security decision, not a convenience switch. An Incus instance with host mounts or privileged configuration may require different approval behaviour.
- **Remote TLS primary; local socket optional.** The maintainer selected remote HTTPS with TLS client certificates as the primary access path, with local Unix-socket access as an optional local mode. See [Decision 0003](docs/decisions/0003-remote-tls-primary.md).
- **Separate API contract from runtime transport.** Use Swagger/OpenAPI as the API reference, the Incus CLI as the initial exec transport candidate, and direct Python REST/WebSocket only where tests demonstrate a CLI gap. Do not introduce a Go dependency into the Python plugin without a demonstrated need for a separate helper. See [transport investigation](docs/investigation/incus-api-cli-client-boundary.md).
- **No Hermes core changes by default.** If an upstream generic seam is missing, first document the gap and the minimal generic extension needed.
- **No credentials in model-readable subprocess environments.** Determine how Hermes provider secret stripping and Incus client authentication interact before implementation.

## Open questions

1. Which remote endpoint/configuration and TLS credential provisioning model should the plugin consume? Remote TLS is primary; local Unix socket is optional. See [Decision 0003](docs/decisions/0003-remote-tls-primary.md).
2. What instance identity and persistence modes are required for the supported Hermes execution contexts? The provider's `task_id` is a context-dependent environment reuse key, not a universal agent identity; see [identity/persistence/cleanup investigation](docs/investigation/identity-persistence-cleanup.md).
3. Which host directories should be mounted into an instance, and under what read/write policy?
4. Should instances be created from images, profiles, pre-existing instances, or a combination?
5. Which Docker capabilities are actually in use / desired in Hermes (resource controls, networking, volumes, host user mapping, image pinning, etc.)?
6. Is optional interactive desktop/browser support in scope, or should the first version focus on shell/file/code execution?
7. What is the intended compatibility floor for Hermes versions?

## Next investigation steps

1. Trace the complete Docker path, including environment implementation, process lifecycle, file synchronization, persistence, mounts, network and security configuration.
2. Validate the Incus CLI exec process contract against Hermes BaseEnvironment (stdin, stdout/stderr, exit status, cancellation, background processes and explicit remote/project selection).
2. Trace the official Singularity plugin as a working external provider, including its environment class and tests.
3. Inspect Incus API and CLI capabilities relevant to those contracts, using the existing Incus API/Swagger knowledge base as a reference where available.
4. Build a capability/semantics matrix: Hermes contract × Docker behaviour × Incus mechanism × evidence × status/gap.
5. Only then define the first implementation slice and test strategy.


## Existing Incus API knowledge base

The project should reuse the user's existing Incus skills repository rather than restating the API from scratch:

- Repository: https://github.com/incus-skills/incus-skills
- Pinned revision inspected: `e9384162632acad6a6472ee06000b12d17de98a9`
- Upstream provenance recorded there: Incus v7.0.1, `lxc/incus/doc/rest-api.yaml`, blob `a16c6804c689d0864cb1989cc43902919c4d3fc3`.
- Relevant skills/references: `core/SKILL.md`; `core/references/async-operations.md`; `core/references/websocket-sessions.md`; `instances/SKILL.md`; `instances/references/endpoints.md`; `lifecycle.md`; `exec.md`; `devices.md`; `security.md`; `limits.md`; `state.md`.
- The skills tree is a selective intent-oriented interface derived from the Swagger specification, with source provenance and conformance artefacts. Treat it as a curated operational knowledge layer, not an exhaustive dump of the API.

Key Incus distinctions already established by that source:

- Mutating calls are asynchronous and return operation URLs; wait for completion.
- Instance creation and start are separate operations.
- Exec is an async operation with transient WebSocket fds for stdin, stdout, stderr and control; all four connections must be established concurrently.
- SFTP is a separate WebSocket session; the CLI handles this protocol for `incus file` operations.
- Incus instances can be containers or VMs, but resource and security semantics differ.
- Container security is unprivileged by default; privileged mode removes the principal UID-mapping boundary.
- Disk mounts are instance devices; changes may require restart. Network interfaces and port forwards are also configured through devices.
- Local Unix-socket and remote TLS client-certificate authentication are distinct access modes.

## Current capability mapping

The first comparison is recorded in [the capability/semantics matrix](docs/investigation/capability-matrix.md). It distinguishes confirmed correspondences from unresolved design choices. In particular, Incus's async lifecycle and WebSocket exec protocol are not equivalent to Docker's create/start and exec CLI semantics, even where both ultimately provide shell execution.

### Daemon access boundary

The deployment location of the Hermes/plugin process remains unanswered. Do not infer it from the intended use of Incus containers or the presence of a multi-node cluster. The design must distinguish process location, daemon endpoint and instance placement, and preserve local Unix-socket and remote TLS access as evidence-backed options until the deployment topology is established. See [daemon access boundary](docs/investigation/daemon-access-boundary.md).

Topology-independent requirements:
- Explicitly select the daemon/client context; do not rely on an unintended ambient default.
- Keep Incus control-plane credentials out of target-instance commands and mounts.
- Distinguish endpoint/authentication failures from missing instances.
- Do not infer placement or scheduling responsibilities from remote daemon support.



## Execution conformance investigation added

Created [execution-conformance-traceability.md](docs/investigation/execution-conformance-traceability.md) to relate Hermes BaseEnvironment requirements, Incus exec modes, the existing incus-skills operational evidence and tests against the target daemon.

The evidence model now distinguishes specification (E1), API-derived documentation (E2), incus-skills operational tests (E3 secondary empirical evidence), open/unverified claims (E4), and hermes-incus target conformance tests (E5 primary evidence). The incus-skills audit process includes spec inspection, endpoint derivation and testing against an operational Incus node API server; E3 is assigned only where the specific test provenance and conditions can be identified.

Recorded-output/non-WebSocket and live WebSocket exec are explicitly distinct modes. The conformance matrix therefore requires a mode dimension and separate checks for result delivery, stdin, cancellation and process lifetime. Hermes timeout handling is a backend termination requirement; local CLI termination must not be equated with remote process-tree termination. `setsid` alone does not provide remote signalling.

The matrix also distinguishes same-environment concurrent exec from lifecycle-operation contention, and treats proposed CLI-to-WebSocket escalation triggers T1–T6 as hypotheses requiring confirmation against actual Hermes call paths. No transport change or implementation decision is made by this investigation.
