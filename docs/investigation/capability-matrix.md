# Initial Capability / Semantics Matrix

This is an evidence-backed starting matrix, not a target feature specification. "Known" means supported by the inspected source or the pinned Incus skill record. "Open" means the mapping still needs implementation-level verification.

## Reference baselines

- Hermes Agent: `NousResearch/hermes-agent` commit `9dcc0aec470f261d7f37eef53428b0532c01d0e4`.
- Incus skills: `incus-skills/incus-skills` commit `e9384162632acad6a6472ee06000b12d17de98a9`.
- Incus API source recorded by that skills repository: Incus v7.0.1, `lxc/incus/doc/rest-api.yaml`, blob `a16c6804c689d0864cb1989cc43902919c4d3fc3`.

The Incus skills repository is a selective, intent-oriented interface derived from the Swagger specification, not a complete API catalogue. Its provenance and conformance records should remain attached to any claims we reuse.

## Matrix

| Concern | Hermes / Docker behaviour observed | Incus mechanism evidenced in the pinned skills | Mapping status |
|---|---|---|---|
| Provider registration | External `TerminalEnvironmentProvider` via `ctx.register_terminal_environment_provider()`; factory resolves non-built-in backend names through registry. | Not Incus-specific. | **Known fit:** no core fork expected. |
| Resource identity | Docker reuse labels include profile/task/workspace; Hermes derives the effective environment key by execution context. Hosted scopes instead use `SandboxIdentity(tenant, agent)`. | Incus instances have names and projects; creation is scoped by project. | **Open:** do not treat `task_id` as universal agent identity. Define the Incus lookup key, collision policy, project scope and cross-process reattachment for each supported Hermes mode. |
| Create lifecycle | Docker `run -d` creates and starts a long-lived container in one operation. | Incus create and start are separate operations; state changes return async operation URLs and must be waited on. | **Known semantic difference:** lifecycle must be explicit and async-aware. |
| Resume / reuse | Docker locates labelled prior containers, validates image/network posture, restarts stopped instances, and recreates missing ones. | Incus can query instance config/state and start stopped instances; project is part of instance creation scope. | **Open:** define reattach, image/config drift, missing-instance recovery and race handling. |
| Foreground command | Docker executes shell commands with `docker exec`; Hermes base environment owns command/session semantics. | Incus `POST /1.0/instances/{name}/exec` uses an async operation plus WebSocket fds; the Incus CLI wraps this protocol. | **Known capability, open adapter choice:** CLI vs REST/WebSocket client. |
| Output / exit code | Docker command execution returns stdout/stderr and exit status through Hermes environment contract. | Incus exec WebSocket has stdin/stdout/stderr/control channels; `record-output` can capture output for non-interactive commands when the extension is available. | **Open:** choose reliable output path; handle transient fds and operation failure. |
| Interactive / long-lived process | Docker environment can expose an `exec_prefix()` and supports Hermes stream consumers. | Incus exec is a WebSocket session; all four fds must connect concurrently. Closing exec WebSockets ends the process. | **Potential fit:** must implement concurrency, framing, cancellation, timeouts and close semantics. |
| File tools | Hermes routes file tools through the environment's execution/filesystem behaviour; Docker mounts its writable filesystem and optional host paths. | Incus exposes SFTP over WebSocket and CLI `incus file push/pull/list/delete`; disk devices can mount host paths into an instance. | **Open:** decide whether Hermes file operations use command execution, SFTP, CLI, or a shared filesystem adapter. |
| Host workspace mounts | Docker supports explicit volumes and optional cwd-to-workspace bind mounting; mount identity affects reuse. | Incus `disk` devices bind host sources to instance paths; device changes may require restart. | **Potential fit:** map read/write, path canonicalization, permissions, hotplug and mount identity. |
| Skills / credentials | Docker mounts skills and selected credential files read-only; env forwarding is explicitly filtered and egress credentials have special handling. | Incus disk devices support host path mounts; Incus security/ID mapping controls access. | **Open and security-sensitive:** reproduce least-privilege mounts without exposing host secrets or daemon credentials. |
| CPU / memory / disk | Docker applies CPU and memory cgroup limits, PID limits, shared-memory sizing, optional disk quota (driver-dependent). | Incus has typed CPU/memory/process limits and disk-device I/O limits. Container and VM enforcement differ; VM memory is allocation, not container-style reclaim. | **Partial mapping:** normalize intent, not Docker option names; test containers and VMs separately. |
| Network | Docker can disable networking, set network mode, and uses egress proxy/CA configuration with reuse fingerprinting. | Incus uses NIC devices and network objects; proxy devices provide port forwarding. | **Open:** define isolated/default network policy and egress controls; do not silently equate Incus defaults with Docker's. |
| Security boundary | Docker drops capabilities, applies no-new-privileges/PID limits and treats container as sandbox; Hermes provider flags affect approval behaviour. | Incus containers are unprivileged by default; privileged mode removes primary UID mapping boundary. AppArmor/seccomp and typed security keys govern isolation. | **Critical open decision:** `skip_container_guards` must be justified by the actual Incus profile/mount posture, not merely by `is_container=True`. |
| Persistence / cleanup | `BaseEnvironment.cleanup()` is backend-defined resource release. Docker may leave persistent containers running, suspend idle workspace containers, or remove session-scoped containers. Singularity stops its runtime instance while retaining persistent overlay data separately. | Incus instances and storage volumes persist on the daemon until explicitly stopped/deleted; snapshots and lifecycle are daemon-managed. | **Open:** define detach/stop/delete semantics by supported mode and ownership. Do not equate environment teardown with instance deletion. |
| Idle reclaim | Docker has stop-idle, startup orphan reaping, ownership handback and asynchronous teardown. | Incus supports stop/freeze/snapshot/delete and state/event observation. | **Open:** map Hermes idle cleanup to stop/freeze, not delete, where appropriate; recovery and ownership must be designed. |
| Containers vs VMs | Docker backend is container-specific. | Incus exposes a common instance lifecycle/exec surface, with instance type and image type selected at creation; VM boot, guest and migration semantics still differ. | **Decision 0001:** containers only for the first implementation; no VM branch in the initial adapter. |
| Health / setup | Provider supplies cheap `is_available` / `probe`, setup instructions, post-setup and doctor checks. | Incus API exposes server info/extensions; local Unix socket and remote TLS client-certificate auth are documented in Incus core skill. | **Potential fit:** local/remote endpoint discovery and auth checks need a deliberate configuration model. |
| Daemon access / remote control | Docker backend targets a daemon through its client/runtime configuration. | Incus supports local Unix-socket access and remote HTTPS API access with TLS client certificates. | **Selected:** remote TLS primary; local Unix socket optional. Exact endpoint and credential provisioning remain open. Keep plugin process location, daemon endpoint and instance placement distinct; see [daemon access boundary](daemon-access-boundary.md). |
| Hosted Hermes scopes | Provider ABC has `serves_hosted_scopes`; hosted-scope contract requires per-agent identity, scoped calls, long-lived process methods and network isolation. | Incus has projects, instances, operations and network controls; no Hermes-specific hosted-scope adapter exists yet. | **Out of initial assumption:** do not claim hosted-scope support unless the full contract is implemented and tested. |

## Wider-system compatibility constraints (not plugin-owned features)

The intended deployment context includes profile-based agent delegation, an external cluster coordinator, persistent Hermes agents on multiple Incus nodes, and possible Incus instance migration over an overlay network. This does not add those capabilities to the plugin's feature scope. It changes how some existing mappings must be evaluated:

| Concern | Compatibility question for this plugin | Ownership boundary |
|---|---|---|
| Logical identity | Can an externally managed agent remain identifiable when its Incus instance is reattached or its node placement changes? Avoid treating a node-local name as the only identity. | Logical agent identity and registration belong to the surrounding system. |
| Instance ownership | Can the provider distinguish instances it created from instances it merely attached to or that another controller manages? | The plugin must enforce its own explicit cleanup/ownership contract; it is not the global lifecycle authority. |
| Persistence | Can an instance outlive a terminal-environment object, session or Hermes process when configured to do so? | Persistence policy must be explicit; the plugin does not supervise the Hermes agent process as a cluster service. |
| Reattachment | Can a provider reconnect to a known instance without assuming it is on the original node? | Placement and reattachment orchestration may be external. |
| Migration | Do identity, references and cleanup semantics avoid making migration impossible or unsafe? | Incus performs instance migration; the plugin does not implement cluster-wide migration policy or coordination. |
| Coordination | Can external systems inspect/manage instances without relying on private plugin state? | Scheduling, leases, health, reassignment and membership remain external. |
| Network | Does configuration avoid hard-coding one overlay network or assuming node connectivity is managed here? | Headscale/Tailscale and daemon reachability are deployment concerns, not plugin-managed services. |

These are design constraints and future test questions, not a reason to introduce speculative APIs now. Implement only the smallest mechanisms required by the Hermes provider contract and demonstrated Incus use cases.

## Important protocol details

### Incus operations

- State-changing calls return `202 Accepted` with an operation URL.
- Wait for the operation to complete before assuming the instance/configuration change is visible.
- Creating an instance does not start it; start is a separate state operation.
- A busy-instance failure may surface during operation wait, after the request was accepted. Retry the complete operation after the instance reaches a stable state.

### Incus exec and file sessions

- Exec is a two-phase HTTP + WebSocket operation.
- Its fd map is transient and must be retrieved immediately while the operation is running.
- stdin, stdout, stderr and control WebSockets must connect concurrently.
- Text frames are JSON control messages; binary frames carry raw I/O.
- Closing all exec WebSockets ends the process.
- SFTP is a separate WebSocket protocol session; the Incus CLI handles the details for `incus file` operations.

These are meaningful design constraints for a Hermes adapter. They make it unsafe to treat Incus exec as a simple synchronous HTTP command.

## Immediate follow-up

1. Inspect Hermes `BaseEnvironment` and its process/session wrapper to identify exactly which methods a provider must implement or inherit.
2. Compare the official Singularity environment implementation and tests to identify the minimum viable external-plugin pattern.
3. Decide whether the first adapter uses the Incus CLI as a protocol client or implements the Incus REST/WebSocket interactions directly. The choice should follow required stream and file semantics, not preference alone.
4. Define the initial instance type and daemon connectivity target before choosing identity and persistence.


## Accepted deployment scope

- Initial target: Incus system containers only. VM support is deferred; see [Decision 0001](../decisions/0001-container-first-zfs.md).
- Maintainer deployment baseline: ZFS-backed Incus storage across cluster nodes.
- The reported Incus 7.4 `incus move --refresh` workflow is a deployment-level capability to validate against actual pool/cluster/version conditions. It is not part of the first plugin implementation contract.


## Execution conformance and evidence provenance

The separate [execution conformance traceability investigation](execution-conformance-traceability.md) now records the mode-specific Hermes requirements, evidence classes and test plan. In particular, recorded-output/non-WebSocket exec and live WebSocket exec are distinct execution contracts. Every conformance test must record the selected mode and cannot infer daemon-side behaviour from Python's local pipe capture.

The existing incus-skills operational records are secondary empirical evidence because their audit/update process includes testing against an operational Incus node API server. This is stronger than spec-derived inference, but its applicability depends on the documented test provenance and matching daemon version, instance type, transport, project and topology. hermes-incus primary verification requires its own reproducible tests; the matrix must not silently promote secondary evidence to primary.
