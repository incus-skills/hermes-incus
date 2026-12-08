# Decision 0003: Remote TLS primary; local socket optional

- Status: Accepted
- Date: 2026-12-08
- Decision owner: project maintainer

## Context

Hermes may run on an Incus member, on a separate host, in CI, or inside an Incus instance. The plugin must not assume the daemon is local to the Hermes process. The intended distributed deployment also needs a connection model that remains usable when process placement changes.

## Decision

Design **remote HTTPS with TLS client-certificate authentication as the primary Incus access path**. Support **local Unix-socket access as an optional local connection mode/optimisation**.

Both modes must address the same provider-level lifecycle and execution semantics. The provider must explicitly select the daemon context; it must not rely on a mutable ambient CLI default remote.

## Authorization and project context

- Configure an explicit Incus project for provider operations.
- Treat client-side project selection and server-side authorization confinement as separate controls.
- Prefer a least-privilege TLS identity restricted to the required project(s), subject to the selected Incus version and authorization model.
- Keep Incus control-plane credentials out of target-instance commands, environment variables and mounts.
- Validate certificate provisioning, rotation and revocation procedures against the actual minimum supported Incus version before publishing setup instructions.

## Consequences

- The plugin is not tied to the host or Incus member on which Hermes runs.
- A reachable remote daemon endpoint and TLS trust material are part of the primary deployment contract.
- Local socket access may be supported without making it the default or requiring it in remote deployments.
- Headscale/Tailscale may provide network reachability but remains deployment-managed and is not a plugin dependency.
- Endpoint identity remains distinct from Incus instance identity and placement.
- This decision does not give the plugin responsibility for cluster scheduling, placement, failover or migration.

## Related investigation

See [daemon access boundary](../investigation/daemon-access-boundary.md) and [Incus API/CLI/client boundary](../investigation/incus-api-cli-client-boundary.md).
