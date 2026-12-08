# Investigation: Incus daemon access boundary

- Status: Remote TLS primary; local Unix socket supported as an optional local connection mode
- Decision: [0003 — Remote TLS primary, local socket optional](../decisions/0003-remote-tls-primary.md)
- Incus skills source baseline: `incus-skills/incus-skills` revision `e9384162632acad6a6472ee06000b12d17de98a9`
- Underlying API source recorded by that revision: Incus v7.0.1 Swagger `doc/rest-api.yaml`, blob `a16c6804c689d0864cb1989cc43902919c4d3fc3`

## Purpose

Clarify the distinction between the Hermes process's location, the Incus daemon endpoint it controls, and the Incus instance in which commands execute. The wider deployment context includes multiple Incus nodes and a possible Headscale/Tailscale overlay, but does not yet establish where the plugin process runs or how it authenticates to Incus.

## Established access modes

The pinned Incus knowledge base records two distinct API access modes:

1. **Local daemon access:** the local Unix socket.
2. **Remote daemon access:** HTTPS API access authenticated with TLS client certificates.

These are different trust and deployment boundaries, not merely alternate URL spellings.

A local Unix-socket integration assumes the Hermes/plugin process can access the relevant host socket and its permissions. Remote TLS access assumes a reachable daemon HTTPS endpoint and provisioned client trust material. In the intended multi-node deployment, an overlay network may provide reachability between the plugin process and a remote Incus endpoint, but Headscale/Tailscale configuration and network lifecycle remain deployment responsibilities.

## Three locations must not be conflated

- **Hermes/plugin process location:** where the provider code and Incus client run.
- **Incus daemon endpoint:** the local or remote server to which the client authenticates.
- **Instance execution location:** the Incus member on which the target instance currently runs.

These can differ. The provider should not assume that the daemon is local merely because the target is a container, or assume that an instance's current member is a permanent identity.

## Adapter implications

- Keep daemon endpoint selection separate from the logical environment/instance identity.
- Do not hard-code the local Unix socket as the only possible control path.
- Do not require Headscale/Tailscale or manage its control plane; the plugin should consume a configured, reachable Incus endpoint.
- Treat local socket permissions and remote TLS credentials as security-sensitive capabilities. Do not expose Incus client credentials to commands executed inside the target container.
- Keep endpoint and project context explicit enough that a future external controller can manage the same Incus resources through supported Incus interfaces.
- Avoid implementing a generic multi-cluster scheduler or node-selection service. The plugin's provider needs a configured daemon/client context; placement policy may be external.
- Do not assume that a single Incus CLI configuration or a single daemon endpoint automatically provides the desired multi-node failover/migration behaviour.

## Remaining deployment questions

The primary access mode is selected, but these details remain open:

- Which named remote and endpoint configuration mechanism should the plugin consume?
- How are TLS client certificates provisioned, rotated and revoked for each Hermes deployment?
- Is local Unix-socket access enabled only by explicit configuration?
- Which Incus authorization mechanism and minimum version provide the required project confinement?

These questions do not change the remote-first decision or the plugin's bounded ownership.

## Source evidence

- [Incus core skill — authentication modes](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/core/SKILL.md)
- [Incus server configuration reference](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/core/references/config.md)
- [Incus instances skill — lifecycle and project scope](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/instances/SKILL.md)

## Design-independent requirements and deployment options

The deployment location has not been selected. The current evidence supports keeping the following options open rather than treating local and remote access as mutually exclusive product architectures.

| Hermes/plugin process location | Incus access path | What this implies | What remains deployment-specific |
|---|---|---|---|
| On an Incus member | Local Unix socket | The process must be granted access to the daemon socket; socket access is a privileged host capability. | Which member hosts Hermes, socket permissions, local failure domain and whether this is sufficient for the intended cluster operations. |
| Outside the Incus cluster | Remote HTTPS with TLS client certificate | The process needs network reachability to the API endpoint and provisioned client trust material. | Endpoint discovery, certificate issuance/rotation/revocation, network policy and daemon authorization. |
| Inside an Incus instance | Remote HTTPS with TLS client certificate | The process is still a remote API client from the daemon's perspective; container placement does not make the daemon local. | How control-plane credentials are provisioned and protected inside that runtime, and whether the agent should have any direct daemon authority. |
| Mixed / multiple placements | Explicitly configured local or remote access | More than one access mode may be useful, but the provider must not silently select an endpoint based on ambient machine state. | Which modes are supported initially and how endpoint selection is configured per provider/environment. |

These are placement options, not mutually exclusive product architectures. The selected connection priority is remote TLS first, with local Unix-socket access supported when explicitly configured. The wider architecture does not imply that Hermes must run inside the containers it manages, nor that it must run on an Incus member.

### Requirements that do not depend on the selected topology

1. **Explicit control-plane target.** The provider must know which Incus daemon/client context it is using. Avoid silently inheriting an ambient default that could direct lifecycle operations to an unintended daemon.
2. **Separate control and execution credentials.** Incus client credentials belong to the provider's control plane. They must not be forwarded into commands executed inside the target instance or made available through its filesystem mounts.
3. **Least-privilege access.** The chosen Unix-socket or TLS identity should have only the Incus authority required by the configured provider operations. The exact authorization mechanism and scope need separate verification.
4. **Endpoint is not instance identity.** Changing the daemon endpoint or current instance member must not silently redefine the logical environment/instance reference.
5. **No implied scheduler.** Supporting a remote endpoint does not mean the plugin selects cluster members, performs placement, or provides failover. Those remain external or deployment-level concerns.
6. **Transport-independent provider semantics.** Local and remote access should produce the same documented provider-level lifecycle and execution semantics, except where the transport has a real observable limitation.
7. **Failure is explicit.** Unreachable endpoints, authentication failures, certificate errors and daemon-side operation failures must remain distinguishable; they must not be reported as missing instances or trigger destructive recreation.

### Consequences for the implementation choice

The CLI and direct API options remain open. If the CLI is used, the implementation must still make the selected remote/client context explicit and test non-interactive authentication and failure reporting. If the API is used directly, the implementation must own TLS trust configuration and the async-operation/WebSocket mechanics recorded in the Incus skills source. Neither choice removes the need to define the control-plane trust boundary.

A useful first compatibility target may be one explicitly configured daemon context, with local Unix-socket and remote TLS as selectable connection modes. Whether both modes belong in the first release is still a deployment and implementation-scope decision; this investigation does not decide it.

## Incus client configuration and authorization findings

A check against the current official Incus documentation adds detail beyond the pinned v7.0.1 skills snapshot. Treat these as current-documentation findings that still need verification against the actual minimum Incus version chosen for the plugin.

### CLI remote configuration

- The Incus CLI has a predefined `local` remote and supports multiple named remote servers.
- A CLI user can switch the default remote. Therefore an invocation that relies on the default is sensitive to mutable client configuration.
- Remote entries can carry a project selection and remote-specific TLS client certificate/key material.
- The CLI supports remote-specific client credentials, including `--tls-cert` and `--tls-key` on `incus remote add`.
- The remote configuration can be provisioned globally or per user.

**Adapter implication:** if the CLI is used, choose a named endpoint deliberately for each provider configuration and ensure every operation is directed to that endpoint and intended project. Do not depend on whichever remote is currently the CLI default, and do not let an agent-authored command change the provider's control-plane target.

### Project selection is not project confinement

Incus documentation distinguishes a remote's selected/default project from authorization restricting the client to particular projects. A configured `--project` is a selection convenience; it does not by itself confine the certificate. Restricted TLS client certificates can be limited to specified projects.

**Adapter implication:** project selection and authorization must be treated as separate controls. If the provider is expected to operate within a project boundary, enforce that boundary through Incus authorization, not merely a client-side default project.

### Authentication-version qualification

The pinned Incus skills snapshot records Unix-socket access and remote TLS client-certificate authentication. Current official Incus documentation also describes OIDC as a remote authentication method. This is a version-sensitive observation, not a reason to add OIDC support now. Re-check the authentication methods and authorization extensions available in the selected Incus compatibility floor before defining supported credentials.

### Updated transport comparison

| Approach | Reuses | Provider must still own |
|---|---|---|
| Incus CLI | Incus remote configuration, authentication, API calls, async operations and exec/SFTP WebSocket protocol handling. | Explicit remote/project selection, subprocess lifecycle and cancellation verification, output/error mapping, and control-plane credential isolation. |
| Direct REST/WebSocket | The same Incus daemon API without relying on CLI process state or CLI configuration. | Endpoint/TLS/OIDC configuration as supported, trust handling, async operation waits, transient exec fd acquisition, concurrent WebSocket setup, framing, cancellation and close/error handling. |

The CLI therefore remains the lower-protocol-complexity candidate for an initial adapter, but it is not automatically safer: its configuration and default-remote behaviour must be controlled. Direct API access may become justified if the CLI cannot satisfy a demonstrated lifecycle, cancellation, stream or configuration requirement.

The access priority is selected; the exact client implementation and credential provisioning details remain open.

