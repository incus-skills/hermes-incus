# Hermes Incus

An external terminal-environment backend plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent), using [Incus](https://linuxcontainers.org/incus/) to provide isolated execution environments.

The intended outcome is to make Incus a first-class alternative to Hermes' Docker-backed execution path while preserving Hermes' native terminal, file, code-execution, process, and lifecycle behaviour wherever the upstream plugin contract permits.

## Project status

This repository is at the investigation stage. The upstream Hermes terminal-environment provider interface has been confirmed, but no Incus implementation or Incus-to-Hermes capability mapping has yet been committed.

Start with:
- [Project state](PROJECT-STATE.md) — scope, verified facts, assumptions, and unresolved decisions.
- [Progress](PROGRESS.md) — chronological investigation and implementation trace.

## Architectural context

The plugin is being designed to compose with a wider distributed Hermes-agent architecture: profile-based delegation, external cluster coordination, persistent agents distributed across Incus nodes, and possible movement of Incus execution environments. This context informs design choices around identity, persistence, cleanup, reattachment and lifecycle semantics; it does **not** make those surrounding systems responsibilities of this plugin.

The governing principle is **architectural compatibility without architectural ownership**. See [Decision 0002](docs/decisions/0002-architectural-compatibility-without-ownership.md).

## Design constraint

Do not equate an Incus instance with a Docker container by name alone. Do not equate the Incus-backed terminal environment with the lifetime or identity of a logical Hermes agent. Establish the operational contracts first: identity, lifecycle, persistence, filesystem visibility, command execution, background processes, resource limits, networking, security boundaries, and optional interactive streams. Containers and virtual machines may require distinct implementation paths.

The plugin should remain outside Hermes core unless investigation demonstrates that a generic upstream extension seam is missing. Any such gap should be documented as a generic capability request, not patched with Incus-specific core logic.
