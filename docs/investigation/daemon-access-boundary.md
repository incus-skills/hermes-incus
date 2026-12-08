# Investigation: Incus daemon access boundary

- Status: Evidence-backed options; deployment choice open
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

## Open deployment question

Where will the Hermes process that loads `hermes-incus` run relative to the Incus cluster?

- On an Incus member, with access to its local Unix socket?
- Outside the cluster, connecting to a remote daemon over HTTPS?
- Inside an Incus instance itself, using remote TLS access to control one or more Incus endpoints?
- A mixture, where local access is the default and remote endpoints are explicitly configured?

The answer determines the first supported authentication/configuration path and whether the CLI can rely on an existing Incus client configuration or needs an explicit remote client setup. It does not change the plugin's bounded ownership.

## Source evidence

- [Incus core skill — authentication modes](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/core/SKILL.md)
- [Incus server configuration reference](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/core/references/config.md)
- [Incus instances skill — lifecycle and project scope](https://github.com/incus-skills/incus-skills/blob/e9384162632acad6a6472ee06000b12d17de98a9/instances/SKILL.md)
