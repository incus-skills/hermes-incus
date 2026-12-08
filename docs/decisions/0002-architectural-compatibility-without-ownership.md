# Decision 0002: Architectural compatibility without architectural ownership

- Status: Accepted
- Date: 2026-12-08
- Decision owners: project maintainer

## Context

The intended deployment context is wider than an individual Hermes terminal backend. It may include thin orchestrator profiles using advanced-delegation, named sub-agent profiles, an external Hermes cluster-coordination component, persistent Hermes agents distributed across Incus nodes, and Headscale/Tailscale connectivity. Incus instance movement between nodes is a motivating infrastructure capability.

This context was supplied to inform the design of `hermes-incus`, not to transfer responsibility for the wider system to this plugin.

## Decision

Adopt the principle:

> **Architectural compatibility without architectural ownership.**
>
> The plugin implements its bounded Incus-backed Hermes integration while preserving the lifecycle semantics, identity separation and operational composability needed by surrounding orchestration and coordination systems. It does not implement or take ownership of those systems.

The plugin's responsibility remains the Incus integration required by its supported Hermes extension surface (initially the terminal-environment provider).

## Explicit non-responsibilities

Unless a future, separately justified decision changes scope, the plugin does not implement:

- agent orchestration or profile delegation;
- cluster scheduling, capability discovery or task assignment;
- leases, heartbeats, membership, health monitoring or reassignment;
- Hermes A2A communication;
- Headscale/Tailscale control-plane or node-network management;
- cluster-wide migration policy or coordination;
- a general-purpose agent supervisor or cluster lifecycle manager.

## Design constraints arising from the wider context

The wider architecture is relevant as a source of compatibility requirements:

1. **Identity separation:** do not unnecessarily conflate logical agent identity, Incus instance identity, and node placement.
2. **Lifecycle separation:** a Hermes terminal-environment object's lifetime is not necessarily the Incus instance's lifetime, nor the lifetime of a persistent Hermes agent process.
3. **Ownership-aware cleanup:** distinguish creating an instance from attaching to or operating on an externally provisioned instance. Cleanup must not destroy resources outside the provider's configured ownership.
4. **Reattachment:** avoid assumptions that make it impossible for an environment to reconnect to an existing instance after process/session changes or placement changes, where the supported Hermes contract permits this.
5. **External manageability:** do not hide essential lifecycle state in private plugin-only state when Incus already exposes it through supported interfaces.
6. **Network neutrality:** do not hard-code Headscale/Tailscale or make their management a plugin responsibility.
7. **Migration compatibility:** avoid gratuitous node-local assumptions in identity and lifecycle design. Migration itself remains an Incus/deployment concern unless a concrete provider contract requires otherwise.

These are constraints for evaluating concrete design choices, not requirements to add speculative abstractions or features.

## Consequences

- The existing containers-first decision remains unchanged.
- The provider/environment adapter remains the implementation centre.
- Identity, persistence, cleanup, attachment and reattachment require explicit investigation before implementation.
- External orchestration systems should be able to compose with the plugin using supported Hermes and Incus interfaces, without requiring the plugin to know which coordinator or delegation plugin is present.
- Migration is a motivating compatibility case, not an MVP feature or a promise of seamless agent continuity.

## Revisit conditions

Revisit this decision only if a concrete Hermes provider requirement or demonstrated Incus integration gap requires the plugin to own an adjacent responsibility. Prefer a separate integration or generic upstream interface over absorbing unrelated orchestration logic.

## Related records

- [Project state](../../PROJECT-STATE.md)
- [Capability / semantics matrix](../investigation/capability-matrix.md)
- [Hermes environment contract](../investigation/hermes-environment-contract.md)
- [Decision 0001: Containers first; ZFS as deployment baseline](0001-container-first-zfs.md)
