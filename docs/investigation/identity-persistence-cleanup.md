# Investigation: Hermes identity, environment reuse and cleanup semantics

- Status: Evidence-backed findings; Incus policy remains undecided
- Hermes source baseline: `NousResearch/hermes-agent` commit `9dcc0aec470f261d7f37eef53428b0532c01d0e4`
- Inspection date: 2026-12-08

## Purpose

Clarify what the existing Hermes terminal-provider contract means by task identity, persistence and cleanup before choosing how an Incus instance should be named, reused, attached to or destroyed.

This is an investigation record, not a decision to make Incus instances profile-scoped, session-scoped, task-scoped or agent-scoped.

## Findings

### 1. `task_id` is an environment routing/reuse key, not a universal agent identity

The provider ABC documents `task_id` as a key used for reuse/persistence. The terminal backend's task-key resolver demonstrates that the effective key depends on execution context:

- task-specific image/environment overrides can retain a task-specific key;
- non-persistent execution can be session-isolated;
- persistent Docker is generally profile-scoped, with workspace-specific variants;
- delegated children can alias a parent environment;
- hosted scopes override the ordinary task key with a stable agent sandbox identity.

Consequently, the raw or effective `task_id` must not be assumed to be a stable logical Hermes-agent identifier, nor should an Incus instance automatically be named directly from it without validating the selected mode.

### 2. Hermes exposes distinct persistence signals, but they do not define an Incus policy by themselves

The provider contract includes:
- `container_config`, including `container_persistent`;
- `session_isolated_when_nonpersistent`, which tells core whether non-persistent environments need per-session identity isolation.

These describe Hermes terminal-environment behaviour. They do not by themselves specify whether an Incus instance should be kept running, stopped but retained, deleted, or merely detached when an environment object is discarded.

### 3. `cleanup()` means backend resource release; its concrete effect is backend-specific

`BaseEnvironment.cleanup()` is documented as releasing backend resources. The core lifecycle invokes it for environment teardown, but the backend determines what release means.

The inspected Docker implementation distinguishes several cases:
- normal persistent cleanup can leave the container running and drop the in-process handle, allowing later reattachment by labels;
- explicit forced teardown stops and removes the container;
- idle reclamation can stop a persistent workspace container without deleting it, allowing later restart and reattachment;
- session-scoped non-persistent containers are removed at session close/idle cleanup.

The official external Singularity plugin provides a different precedent: it creates a runtime instance with a generated instance ID, uses `task_id` to key a persistent overlay filesystem, and stops the runtime instance during `cleanup()`. Its filesystem persistence and runtime-instance persistence are separate.

These examples establish that the provider must implement the selected lifecycle semantics; they do not imply that Incus should copy either backend's policy.

### 4. Hosted agent scopes have a stronger identity contract, but are a distinct Hermes mode

In the inspected upstream hosted-scope implementation, the sandbox identity is `SandboxIdentity(tenant, agent)`; its encoded key replaces the caller's ordinary task ID. Hosted providers must declare `serves_hosted_scopes` and implement a stronger operation interface, including scope-aware `cleanup()`, `stop_idle()`, and long-lived process methods.

For hosted scopes, idle handling suspends the sandbox and retains its workspace; explicit cleanup destroys it. Core enforces scope ownership around operations.

This is evidence that Hermes has a distinct agent-scoped sandbox contract. It is not evidence that an ordinary local Hermes profile using advanced delegation automatically uses hosted scopes. Do not claim hosted-scope support or assume this identity model applies unless that Hermes mode is deliberately targeted and fully implemented.

## Design constraints for hermes-incus

1. Treat `task_id` as the key supplied by Hermes for the selected execution mode, not as a universal logical agent ID.
2. Keep Incus instance identity and placement distinct from any external logical agent identity.
3. Make the effect of environment cleanup explicit for each supported persistence mode. Do not equate dropping an environment object with deleting an Incus instance.
4. Distinguish instances created by the provider from instances it attaches to or operates on. A provider must not delete externally owned instances merely because its environment object is being torn down.
5. If the provider supports reattachment, identify the Incus instance through supported Incus-visible state/configuration rather than private process memory alone.
6. Treat idle suspension and explicit destruction as different operations if the chosen Hermes lifecycle contract requires both.
7. Do not advertise `serves_hosted_scopes` until the complete hosted-scope contract, scope checks and lifecycle semantics are implemented and tested.
8. Do not introduce an agent identity registry, scheduler, supervisor or migration coordinator to solve these adapter-level concerns.

## Unresolved Incus policy questions

- Which Hermes execution modes are in the first supported compatibility target: ordinary task/session/profile reuse, persistent agent process, hosted scope, or some explicit subset?
- For each supported mode, is an Incus instance created by the provider, attached to by configuration, or both?
- What does normal `cleanup()` mean for each ownership/persistence mode: detach, stop, or delete?
- Is there a separate idle-suspension path, and what Hermes interface actually invokes it for a non-hosted plugin backend?
- What state must survive Hermes process restart, and what Incus-visible identity/configuration is sufficient to rediscover the instance?
- How are concurrent environment creations and external controller operations prevented from racing over the same instance?

These questions should be answered against the intended deployment mode and tested Hermes version before finalizing instance identity or persistence.

## Source evidence

- [TerminalEnvironmentProvider ABC](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/agent/terminal_env_provider.py)
- [Terminal backend environment factory](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/backends.py)
- [BaseEnvironment](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/environment.py)
- [Terminal environment lifecycle](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/lifecycle.py)
- [Docker backend](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/docker.py)
- [Hosted-scope contract](https://github.com/NousResearch/hermes-agent/blob/9dcc0aec470f261d7f37eef53428b0532c01d0e4/terminal_backends/hosted_scope.py)
- [External Singularity environment](https://github.com/NousResearch/hermes-official-plugins/blob/main/singularity/singularity_env.py)
- [External Singularity provider](https://github.com/NousResearch/hermes-official-plugins/blob/main/singularity/provider.py)
