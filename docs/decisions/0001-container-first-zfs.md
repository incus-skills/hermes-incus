# Decision 0001: Containers first; ZFS as deployment baseline

- Status: Accepted
- Date: 2026-12-08
- Decision owners: project maintainer

## Decision

The first implementation targets **Incus system containers only**. VM support is explicitly deferred and must not complicate the first provider/environment implementation.

The deployment baseline is **ZFS-backed Incus storage**. The maintainer has standardized cluster nodes on ZFS. This is an established environment constraint, not a requirement imposed on every possible user of the plugin.

## Rationale

- Hermes sessions primarily need process execution, filesystem access, networking and lifecycle isolation. They do not inherently require a separate guest kernel.
- Incus container operations use the same general instance lifecycle and exec surfaces as VMs, while VM-specific guest execution, boot and storage behaviour are outside the first release.
- Container execution is a closer match to Hermes' Docker-backed environment and reduces the first implementation's number of independent variables.
- A consistent ZFS storage baseline gives the deployment a common storage substrate for the maintainer's intended clustered operation and future migration workflows.
- The provider interface and BaseEnvironment adapter should remain instance-type-neutral where practical, but the first implementation and its tests will assert container semantics only.

## Scope consequences

In scope for the initial implementation:
- launch/create container instances from container images;
- start, inspect, exec, stop, snapshot and delete container instances as required by the chosen lifecycle;
- persist/re-attach instances according to an explicit identity and ownership model;
- define ZFS-related assumptions only where they materially affect lifecycle, snapshots or migration;
- support local and/or remote Incus access only after that configuration scope is decided.

Out of scope for the first implementation:
- VM launch and guest execution;
- VM-specific image selection, firmware, boot and guest-agent concerns;
- VM migration strategy;
- claims of general live migration support.

## Migration note

The maintainer reports that the target cluster is standardized on ZFS and expects to use Incus 7.4 `incus move --refresh` for incremental container migration, with cold migration as a fallback where refresh migration is unavailable.

This is recorded as a deployment premise to verify against the exact Incus version, storage-pool topology, cluster configuration, network path and migration constraints before the plugin depends on it. The plugin's first release does **not** need to implement migration. Migration is an Incus infrastructure concern unless a concrete Hermes lifecycle requirement emerges.

Do not generalize the maintainer's ZFS standardization into a plugin-wide hard requirement. The plugin should detect/report relevant storage capabilities where necessary, rather than silently refusing non-ZFS Incus deployments without a demonstrated technical reason.

## Revisit conditions

Revisit this decision if:
- a concrete Hermes workflow requires a VM-only capability;
- container isolation or device access proves insufficient for the target threat model;
- the provider contract cannot be satisfied reliably with containers;
- the deployment target changes away from ZFS or requires cross-storage migration;
- a future VM adapter can be added without destabilizing the container implementation.

## Related records

- [Project state](../../PROJECT-STATE.md)
- [Capability / semantics matrix](../investigation/capability-matrix.md)
- [Hermes environment contract](../investigation/hermes-environment-contract.md)