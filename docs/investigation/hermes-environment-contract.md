# Hermes Environment Contract — Adapter Notes

This document records the upstream environment abstraction relevant to an Incus implementation. It is not an Incus design decision.

## The important reuse point

Hermes' `BaseEnvironment` is more than an abstract shell wrapper. It owns shared command/session behaviour used by every terminal backend:

- login-shell environment snapshot creation and re-use;
- shell environment persistence policy;
- current-working-directory tracking across commands;
- command wrapping and cwd validation/fallback;
- timeout and interrupt handling;
- stdout/stderr capture and output bounds;
- stdin handling;
- long-lived/background process support through its process mixin;
- default file extraction and realpath helpers.

The upstream abstract methods are `_run_bash(...)` and `cleanup()`. A backend subclass supplies the transport that launches a Bash process in the target environment and releases the backend resource. It should not reimplement Hermes' shared `execute()` path unless a concrete incompatibility is demonstrated.

The upstream public plugin API explicitly lists:
- `agent.terminal_env_provider:TerminalEnvironmentProvider`
- `tools.environments:BaseEnvironment`
- `tools.environments.base:BaseEnvironment`

Prefer the documented public import paths and validate against the Hermes version being targeted. Do not import private implementation modules merely because they are convenient in the current checkout.

## Candidate adapter shape (not yet implemented)

A likely minimal architecture is:

1. `IncusProvider(TerminalEnvironmentProvider)`
   - declares the backend name and display metadata;
   - performs cheap availability checks and a separate fuller requirements check;
   - describes provider classification/security semantics;
   - creates an `IncusEnvironment` for the selected instance identity.

2. `IncusEnvironment(BaseEnvironment)`
   - ensures or attaches to the selected Incus instance;
   - implements `_run_bash()` by launching a local Incus client process that executes Bash inside that instance, or by a deliberately implemented REST/WebSocket transport;
   - implements `cleanup()` according to the chosen persistence policy;
   - optionally implements `exec_prefix()` if the Incus client can provide the exact open-stdin/stdout stream semantics Hermes requires.

3. Plugin entry point
   - registers `IncusProvider()` through `ctx.register_terminal_environment_provider()`;
   - uses a `plugin.yaml` manifest with `kind: backend`;
   - stores non-secret configuration in Hermes plugin settings/config as appropriate, and obtains daemon credentials through a supported secret/config mechanism.

This shape is a working hypothesis supported by the BaseEnvironment ABC and official Singularity plugin. It is not yet evidence that the Incus CLI or REST client satisfies every required process contract.

## Initial transport strategy

Remote TLS is the primary daemon access path; local Unix-socket access is an optional alternate mode. The Incus Swagger/OpenAPI document is the API contract reference, not a runtime dependency. The Incus CLI is the initial exec transport candidate because it already implements the Incus exec WebSocket protocol. Direct Python REST/WebSocket should be introduced only when conformance tests demonstrate a CLI limitation. A Go client would require a separately built helper/service or binding; it is not an ordinary Python dependency and is not justified for v1. See [the API/CLI/client boundary investigation](incus-api-cli-client-boundary.md) and [Decision 0003](../decisions/0003-remote-tls-primary.md).

## Transport choice remains open only at the operation level

### CLI-mediated execution

The Incus CLI already handles the Incus exec WebSocket handshake and framing. A subprocess such as `incus exec <instance> -- bash -c <script>` could provide a relatively small first adapter. The official Singularity plugin uses this general pattern: it launches a local client process for each Bash command and returns that process handle to `BaseEnvironment`.

Questions to test:
- Does the Incus CLI preserve stdin/stdout/stderr and exit status exactly as Hermes expects?
- What flags/mode are needed for non-TTY and interactive stdin?
- Can timeout/cancellation reliably terminate the remote command, not just the local client?
- Does closing the local process always close the Incus exec session and stop the command?
- Can the CLI run without prompting and with a clean, controlled environment?
- How should remote daemon selection and TLS trust be configured without leaking credentials?

### Direct REST/WebSocket execution

The Incus API provides exec over an asynchronous operation and four WebSocket channels. This may provide tighter control over cancellation, process lifetime and remote transport, but requires implementing the operation wait, transient fd retrieval, concurrent channel setup, frame discrimination, and robust close/error handling.

The Incus SFTP WebSocket is a separate protocol. It should not be added merely because it exists: Hermes' BaseEnvironment already supplies a default bounded file-fetch path over command execution. SFTP may become useful for performance or large-file operations, but that needs a demonstrated requirement.

## Task identity, persistence and cleanup semantics

The upstream provider contract and lifecycle implementation make several distinctions that matter to an Incus adapter:

- The provider's `task_id` is documented as a key for reuse/persistence, but core derives it according to execution context. Persistent Docker is commonly profile/workspace-scoped; non-persistent modes can be session-isolated; delegated children can alias a parent environment; hosted scopes replace it with an agent-scoped sandbox key. It is not a universal logical-agent identifier.
- `container_config.container_persistent` and `session_isolated_when_nonpersistent` are Hermes environment policy signals. They do not alone determine whether an Incus instance is detached, stopped, retained or deleted.
- `BaseEnvironment.cleanup()` means release backend resources. The concrete effect is backend-defined. Docker may leave a persistent container running, suspend an idle workspace, or remove a session-scoped container. The external Singularity plugin stops its runtime instance while retaining persistent filesystem state separately.
- Hosted scopes are a distinct, stronger contract: Hermes supplies `SandboxIdentity(tenant, agent)`, requires scope-aware operations including `cleanup()` and `stop_idle()`, and defines idle suspension separately from explicit destruction. Ordinary local profile delegation must not be assumed to use this mode.

Therefore, the Incus adapter must not map `task_id` directly to logical agent identity by default, and must not make environment-object teardown synonymous with Incus instance deletion. See [the focused investigation record](identity-persistence-cleanup.md) for source links and unresolved policy questions.

## Wider-system compatibility and ownership boundary

The wider intended deployment may run persistent Hermes agents in Incus instances distributed across nodes, with external components handling profile delegation and cluster coordination. That context must inform the adapter's lifecycle semantics without turning the adapter into an agent orchestrator.

In particular:
- Keep the lifetime of a Hermes `BaseEnvironment` object distinct from the lifetime of its Incus instance.
- Do not make terminal-session cleanup synonymous with stopping or deleting an instance unless the configured ownership/persistence mode explicitly requires it.
- Where the provider can attach to externally provisioned instances, distinguish attachment from ownership so cleanup cannot destroy resources it did not create or is not authorized to manage.
- Avoid making a logical agent's identity depend solely on a node-local instance name. The provider may use Incus instance references, but external logical identity and cluster registration are not its responsibility.
- Avoid private state that prevents an external controller from inspecting or managing the Incus instance through supported Incus interfaces.
- Do not implement scheduling, cluster membership, leases, health monitoring, profile delegation, A2A, overlay networking or migration orchestration here.

These constraints do not justify inventing a generalized agent lifecycle API before a concrete provider requirement exists.

## Process and lifecycle distinctions

Hermes environment lifecycle is not equivalent to instance lifecycle:

- An environment object may be released while the underlying sandbox remains persistent and reusable.
- `cleanup()` must accurately report whether the sandbox/processes are gone or remain reachable; background-process bookkeeping depends on this.
- `stop_idle()` is a separate optional idle-reclamation operation in the wider backend lifecycle.
- A persistent Incus instance may need to be stopped, not deleted, when idle; a disposable instance may be deleted at session teardown.
- An instance that survives Hermes process restart needs deterministic identity and safe reattachment, not an in-memory random instance name.
- Concurrent sessions must not attach to or delete each other's instances accidentally.

The official Singularity plugin is a useful contrast, not a direct lifecycle template: it uses unique runtime instance names, an overlay directory for persistence, and stops its runtime instance during cleanup. Docker's backend has a more elaborate label-based reattachment and orphan-recovery model.

## Security and scope

- Provider `is_container` is a path/filesystem classification, not proof that an instance is sufficiently isolated to skip command approval.
- `skip_container_guards` defaults to `is_container` in the ABC, but should be explicitly reasoned about for Incus, especially when host disk devices, privileged mode, device passthrough, or remote daemon access are configurable.
- `strip_env_keys` protects vendor/client credentials from model-authored subprocesses. It does not by itself solve Incus daemon authentication, which may be a Unix socket or remote TLS client certificate.
- `serves_hosted_scopes` is a much stronger multi-tenant contract requiring per-agent identity, scoped calls, long-lived process APIs and network isolation. Do not set it merely because Incus supports projects.
- Terminal provider environments are documented as in-process objects; Hermes' `plugins.isolation: host` mode cannot carry the live environment object.

## Evidence

- Hermes BaseEnvironment: [`terminal_backends/environment.py`](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/environment.py)
- Hermes terminal provider: [`agent/terminal_env_provider.py`](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/agent/terminal_env_provider.py)
- Hermes terminal plugin guide: [Terminal Environment Provider Plugins](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/website/docs/developer-guide/terminal-environment-plugin.md)
- Official reference plugin: [Singularity provider and environment](https://github.com/NousResearch/hermes-official-plugins/tree/main/singularity)
- Incus exec/SFTP protocol: [pinned Incus WebSocket session reference](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/core/references/websocket-sessions.md)
